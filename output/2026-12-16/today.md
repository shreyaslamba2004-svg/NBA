# NBA model · Wed 16 Dec 2026 (US date)

Updated **Thu 17 Dec, 08:19 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-16/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

2 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| UTA @ CHI | player minutes | Buddy Hield projected 16 min; he's averaged 24 in his last 10 | minutes 16 vs 20 this season; new team (was GSW last season); teammates out: Awaka, Sellers, Wilson (~53 min a game) |
| SAS @ TOR | player points | Devin Vassell projected 19.3 pts vs DraftKings line 13.5 | minutes 33 vs 32 this season; scoring 0.58/min vs 0.38 this season, 0.46 last season; teammates out: Fox, Harris, Johnson, Kornet (~86 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| BKN to win | DAL @ BKN | draftkings | 2.59 | 2.44 | 2.71 | 36.9% | 40.9% | 40.9% | +6.0% | -4.4% | 0.9% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett REB over 9.5 (10+) | SAS @ TOR | draftkings | 17.40 | 14.88 | 9.01 | 11.1% | 5.4% | 6.7% | +17.0% | +93.2% | 0.3% |
| RJ Barrett AST over 7.5 (8+) | SAS @ TOR | draftkings | 22.00 | 18.98 | 11.67 | 8.6% | 4.2% | 5.3% | +15.9% | +88.5% | 0.2% |
| Jayson Tatum PA over 54.5 (55+) | WAS @ BOS | draftkings | 22.00 | 19.12 | 11.92 | 8.4% | 4.2% | 5.2% | +15.0% | +84.6% | 0.2% |
| RJ Barrett REB over 7.5 (8+) | SAS @ TOR | draftkings | 6.48 | 5.69 | 3.60 | 27.8% | 14.4% | 17.6% | +13.9% | +80.1% | 0.6% |
| Devin Booker AST over 9.5 (10+) | PHX @ DET | draftkings | 19.40 | 17.21 | 11.08 | 9.0% | 4.8% | 5.8% | +12.7% | +75.2% | 0.2% |
| Shai Gilgeous-Alexander PA over 59.5 (60+) | SAC @ OKC | draftkings | 27.00 | 24.04 | 15.58 | 6.4% | 3.5% | 4.2% | +12.3% | +73.3% | 0.1% |
| RJ Barrett PTS over 29.5 (30+) | SAS @ TOR | draftkings | 13.20 | 11.83 | 7.75 | 12.9% | 7.1% | 8.5% | +11.6% | +70.3% | 0.2% |
| RJ Barrett AST over 5.5 (6+) | SAS @ TOR | draftkings | 6.46 | 5.79 | 3.80 | 26.3% | 14.5% | 17.3% | +11.5% | +69.9% | 0.5% |
| Devin Booker PTS over 39.5 (40+) | PHX @ DET | draftkings | 17.00 | 15.34 | 10.18 | 9.8% | 5.5% | 6.5% | +10.8% | +67.0% | 0.2% |
| Shai Gilgeous-Alexander PRA over 64.5 (65+) | SAC @ OKC | draftkings | 26.00 | 23.47 | 15.64 | 6.4% | 3.6% | 4.3% | +10.6% | +66.2% | 0.1% |
| Kevin Durant AST over 9.5 (10+) | MIL @ HOU | draftkings | 24.00 | 21.74 | 14.55 | 6.9% | 3.9% | 4.6% | +10.3% | +65.0% | 0.1% |
| Cooper Flagg PA over 54.5 (55+) | DAL @ BKN | draftkings | 25.00 | 22.68 | 15.21 | 6.6% | 3.7% | 4.4% | +10.2% | +64.4% | 0.1% |
| Jayson Tatum PR over 54.5 (55+) | WAS @ BOS | draftkings | 16.60 | 15.11 | 10.17 | 9.8% | 5.6% | 6.6% | +9.9% | +63.3% | 0.2% |
| Devin Booker AST over 7.5 (8+) | PHX @ DET | draftkings | 6.64 | 6.07 | 4.13 | 24.2% | 14.1% | 16.5% | +9.3% | +60.8% | 0.4% |
| Scottie Barnes AST over 11.5 (12+) | SAS @ TOR | draftkings | 23.00 | 21.14 | 14.54 | 6.9% | 4.1% | 4.7% | +8.7% | +58.2% | 0.1% |
| Keyonte George PTS over 34.5 (35+) | UTA @ CHI | draftkings | 21.00 | 19.34 | 13.35 | 7.5% | 4.5% | 5.2% | +8.5% | +57.2% | 0.1% |
| Neemias Queta REB over 13.5 (14+) | WAS @ BOS | draftkings | 15.00 | 13.85 | 9.60 | 10.4% | 6.2% | 7.2% | +8.3% | +56.2% | 0.1% |
| Jalen Brunson PA over 54.5 (55+) | NYK @ NOP | draftkings | 25.00 | 23.09 | 16.01 | 6.2% | 3.7% | 4.3% | +8.3% | +56.2% | 0.1% |
| Jalen Brunson PA over 49.5 (50+) | NYK @ NOP | draftkings | 13.60 | 12.59 | 8.77 | 11.4% | 6.9% | 7.9% | +8.0% | +55.1% | 0.2% |
| Cooper Flagg PA over 49.5 (50+) | DAL @ BKN | draftkings | 13.20 | 12.25 | 8.58 | 11.7% | 7.1% | 8.2% | +7.7% | +53.8% | 0.2% |
| Scottie Barnes AST over 9.5 (10+) | SAS @ TOR | draftkings | 8.90 | 8.27 | 5.80 | 17.2% | 10.5% | 12.1% | +7.6% | +53.5% | 0.2% |
| AJ Dybantsa REB over 11.5 (12+) | WAS @ BOS | draftkings | 12.80 | 11.90 | 8.36 | 12.0% | 7.3% | 8.4% | +7.5% | +53.2% | 0.2% |
| Saddiq Bey REB over 5.5 (6+) | NYK @ NOP | draftkings | 6.28 | 5.84 | 4.11 | 24.3% | 14.9% | 17.1% | +7.5% | +52.9% | 0.4% |
| RJ Barrett PTS over 34.5 (35+) | SAS @ TOR | draftkings | 27.00 | 25.19 | 17.75 | 5.6% | 3.5% | 4.0% | +7.3% | +52.1% | 0.1% |
| Egor Demin AST over 5.5 (6+) | DAL @ BKN | draftkings | 11.60 | 10.82 | 7.65 | 13.1% | 8.1% | 9.2% | +7.2% | +51.5% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett AST over 4.5 (5+) | SAS @ TOR | draftkings | 3.56 | 3.36 | 2.43 | 41.2% | 26.2% | 29.8% | +6.0% | +46.7% | 0.6% |
| Devin Booker AST over 6.5 (7+) | PHX @ DET | draftkings | 3.92 | 3.73 | 2.75 | 36.3% | 23.8% | 26.8% | +5.0% | +42.4% | 0.4% |

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| SAS to win | SAS @ TOR | draftkings | 2.35 | Victor Wembanyama | 44.0% | 54.8% | +22.0% |
| GSW to win | GSW @ IND | draftkings | 2.49 | Stephen Curry | 39.7% | 47.6% | +18.6% |
| Kevin Huerter PRA over 19.5 (20+) | PHX @ DET | draftkings | 3.62 | Isaiah Joe | 55.5% | 40.2% | +10.6% |
| Victor Wembanyama AST over 3.5 (4+) | SAS @ TOR | draftkings | 3.03 | Victor Wembanyama | void | 49.6% | +6.3% |
| Kevin Huerter PR over 14.5 (15+) | PHX @ DET | draftkings | 2.71 | Isaiah Joe | 62.5% | 48.6% | +5.7% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| WAS @ BOS | Thu 17 Dec 11:00 | 105.1–115.2 | WAS 24% | 4.25 / 1.31 | BOS -10.5 | 220.5 | BOS -11.5 covers 46%; o217.5 55% |
| LAC @ CHA | Thu 17 Dec 11:00 | 107.6–111.0 | LAC 41% | 2.46 / 1.68 | CHA -3.5 | 218.5 | CHA -3.5 covers 50%; o210.5 66% |
| PHX @ DET | Thu 17 Dec 11:00 | 107.0–109.2 | PHX 44% | 2.28 / 1.78 | DET -2.5 | 215.5 | DET -5.5 covers 41%; o214.5 53% |
| GSW @ IND | Thu 17 Dec 11:00 | 113.3–116.8 | GSW 40% | 2.52 / 1.66 | IND -3.5 | 229.5 | IND -4.5 covers 48%; o228.5 53% |
| CLE @ ORL | Thu 17 Dec 11:00 | 110.4–114.7 | CLE 38% | 2.62 / 1.62 | ORL -4.5 | 225.5 | ORL -2.5 covers 56%; o220.5 59% |
| DAL @ BKN | Thu 17 Dec 11:30 | 115.7–110.9 | DAL 63% | 1.59 / 2.71 | BKN +4.5 | 226.5 | BKN +4.5 covers 49%; o224.5 54% |
| SAS @ TOR | Thu 17 Dec 11:30 | 109.3–111.5 | SAS 44% | 2.27 / 1.79 | TOR -2.5 | 220.5 | TOR -3.5 covers 47%; o217.5 57% |
| UTA @ CHI | Thu 17 Dec 12:00 | 115.9–122.3 | UTA 32% | 3.09 / 1.48 | CHI -6.5 | 237.5 | CHI -1.5 covers 65%; o236.5 53% |
| MIA @ MEM | Thu 17 Dec 12:00 | 116.6–116.7 | MIA 49% | 2.04 / 1.96 | MEM +0.5 | 233.5 | MEM +1.5 covers 54%; o227.5 62% |
| NYK @ NOP | Thu 17 Dec 12:00 | 116.6–108.1 | NYK 73% | 1.38 / 3.66 | NOP +8.5 | 224.5 | NOP +6.5 covers 44%; o224.5 51% |
| SAC @ OKC | Thu 17 Dec 12:00 | 106.6–118.6 | SAC 20% | 5.02 / 1.25 | OKC -11.5 | 225.5 | OKC -14.5 covers 42%; o224.5 52% |
| MIL @ HOU | Thu 17 Dec 12:30 | 106.7–119.0 | MIL 19% | 5.33 / 1.23 | HOU -12.5 | 225.5 | HOU -15.5 covers 41%; o229.5 42% |
| LAL @ MIN | Thu 17 Dec 13:30 | 109.9–111.5 | LAL 45% | 2.21 / 1.82 | MIN -2.5 | 221.5 | MIN -3.5 covers 45%; o223.5 45% |

### WAS @ BOS
Out: Derrick White (BOS), Justin Champagnie (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS)

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Anthony Davis | 99% | 36.1<br><sub>37,40,33,32,33</sub> | 22.4<br><sub>19,37,15,12,25</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 11.6<br><sub>14,16,14,11,13</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>4,4,7,2,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.6<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.5 | 2.2 | 37.0 |
| AJ Dybantsa | 99% | 35.9<br><sub>35,35,35,35,34</sub> | 16.4<br><sub>25,22,16,12,15</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 7.7<br><sub>14,8,10,10,4</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>3,2,2,1,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.3<br><sub>1,2,0,0,3</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 0.5 | 2.4 | 27.3 |
| Kyshawn George | 99% | 34.6<br><sub>30,38,36,33,31</sub> | 15.3<br><sub>28,19,17,12,5</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>6,3,8,7,9</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 4.3<br><sub>7,5,2,5,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.1<br><sub>5,4,3,2,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.9 | 2.5 | 24.9 |
| Trae Young | 99% | 34.1<br><sub>30,35,33,34,31</sub> | 16.8<br><sub>12,15,26,16,17</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>2,2,5,1,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 8.7<br><sub>10,12,12,4,6</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>3,2,5,2,2</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.9 | 0.2 | 2.5 | 28.2 |
| Alex Sarr | 99% | 26.7<br><sub>29,19,29,27,31</sub> | 9.9<br><sub>4,2,6,13,17</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 5.7<br><sub>6,5,5,4,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>2,2,2,4,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>1,0,0,1,3</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 0.5 | 1.3 | 1.1 | 17.4 |
| Bilal Coulibaly | 99% | 19.6<br><sub>19,24,23,22,12</sub> | 5.8<br><sub>0,7,5,7,0</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>1,3,2,2,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>2,0,1,0,1</sub> |  | 0.6<br><sub>0,1,1,1,0</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 0.6 | 0.5 | 0.8 | 9.9 |
| Tre Johnson | 98% | 16.9<br><sub>24,15,20,15,19</sub> | 6.7<br><sub>22,0,11,10,8</sub> |  | 1.5<br><sub>1,1,1,1,2</sub> |  | 0.8<br><sub>1,0,0,1,1</sub> |  | 1.0<br><sub>6,0,3,2,2</sub> |  | 0.4 | 0.1 | 0.7 | 9.0 |
| Will Riley | 98% | 14.9<br><sub>21,22,15,20,18</sub> | 5.1<br><sub>7,10,5,6,5</sub> |  | 1.7<br><sub>2,2,2,1,1</sub> |  | 1.0<br><sub>2,2,1,0,2</sub> |  | 0.5<br><sub>1,1,1,2,1</sub> |  | 0.4 | 0.1 | 0.7 | 7.8 |
| Khris Middleton | 91% | 13.0<br><sub>3,12,16,21,5</sub> | 3.7<br><sub>0,3,5,2,1</sub> |  | 2.0<br><sub>1,2,3,6,0</sub> |  | 1.1<br><sub>1,0,2,3,0</sub> |  | 0.4<br><sub>0,1,0,0,0</sub> |  | 0.3 | 0.1 | 0.7 | 6.8 |
| Bub Carrington | 52% | 12.5<br><sub>-,-,-,-,17</sub> | 3.7<br><sub>-,-,-,-,5</sub> |  | 1.3<br><sub>-,-,-,-,0</sub> |  | 1.5<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.2 | 0.1 | 0.8 | 6.5 |
| Deandre Ayton | 52% | 9.1<br><sub>10,-,-,-,-</sub> | 2.6<br><sub>4,-,-,-,-</sub> |  | 2.6<br><sub>2,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.6 |
| Anthony Gill | 26% | 6.6<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |
| Felix Okpara | 58% | 6.5<br><sub>-,-,-,-,3</sub> | 3.0<br><sub>-,-,-,-,4</sub> |  | 1.5<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.1 | 0.2 | 0.4 | 4.9 |
| John Ukomadu | 52% | 6.3<br><sub>-,-,-,-,3</sub> | 2.4<br><sub>-,-,-,-,1</sub> |  | 1.5<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.3 |
| Tre Mann | 52% | 5.9<br><sub>2,-,-,-,3</sub> | 2.2<br><sub>0,-,-,-,0</sub> |  | 0.8<br><sub>0,-,-,-,1</sub> |  | 0.7<br><sub>0,-,-,-,1</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |

</details>

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 36.5<br><sub>37,37,41,38,-</sub> | 29.4<br><sub>27,33,14,36,-</sub> | 26.5 · –<br><sub>o 52% · u 48%</sub> | 8.9<br><sub>6,10,18,6,-</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 7.6<br><sub>6,3,7,11,-</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 3.4<br><sub>4,7,0,5,-</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.4 | 0.6 | 3.0 | 45.8 |
| Paul George | 91% | 32.1<br><sub>34,34,37,-,25</sub> | 18.7<br><sub>16,9,22,-,10</sub> | 19.5 · –<br><sub>o 46% · u 54%</sub> | 5.3<br><sub>10,5,6,-,3</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 4.3<br><sub>3,3,5,-,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.8<br><sub>0,1,4,-,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.8 | 0.4 | 2.1 | 28.2 |
| Payton Pritchard | 99% | 29.6<br><sub>33,33,27,-,-</sub> | 14.4<br><sub>23,20,7,-,-</sub> | 16.5 · –<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>1,2,1,-,-</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 5.0<br><sub>5,5,2,-,-</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.2<br><sub>1,2,1,-,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.1 | 1.2 | 22.9 |
| Neemias Queta | 99% | 25.5<br><sub>19,27,22,-,27</sub> | 11.9<br><sub>10,8,7,-,17</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 8.6<br><sub>6,6,5,-,7</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>2,3,3,-,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.3<br><sub>1,1,1,-,1</sub> |  | 0.6 | 1.1 | 1.5 | 22.8 |
| Baylor Scheierman | 99% | 25.0<br><sub>16,19,28,30,26</sub> | 9.2<br><sub>4,2,14,12,25</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 5.6<br><sub>5,2,10,5,14</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>3,2,2,3,5</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.6<br><sub>0,0,4,4,5</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.1 | 0.9 | 17.3 |
| Mitchell Robinson | 99% | 22.5<br><sub>22,21,26,28,-</sub> | 6.4<br><sub>4,7,6,7,-</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 8.4<br><sub>5,15,6,7,-</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 0.9<br><sub>0,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.9 | 1.1 | 0.9 | 15.6 |
| Sam Hauser | 99% | 21.7<br><sub>15,13,13,30,22</sub> | 7.8<br><sub>2,3,2,16,14</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>2,2,3,3,1</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.4<br><sub>0,1,0,3,4</sub> |  | 1.6<br><sub>0,1,0,4,4</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.6 | 0.2 | 0.3 | 12.5 |
| Hugo Gonzalez | 88% | 19.7<br><sub>7,12,-,17,28</sub> | 5.6<br><sub>0,11,-,3,6</sub> |  | 4.3<br><sub>0,1,-,6,8</sub> |  | 1.1<br><sub>0,0,-,0,2</sub> |  | 0.6<br><sub>0,2,-,0,0</sub> |  | 0.7 | 0.5 | 0.7 | 11.0 |
| Jordan Walsh | 91% | 16.9<br><sub>19,13,9,13,18</sub> | 5.5<br><sub>17,2,3,5,11</sub> |  | 3.5<br><sub>5,0,0,3,5</sub> |  | 0.8<br><sub>0,0,1,1,0</sub> |  | 0.7<br><sub>3,0,1,1,3</sub> |  | 0.6 | 0.3 | 0.4 | 9.8 |
| Luka Garza | 72% | 14.7<br><sub>4,-,-,17,21</sub> | 7.2<br><sub>2,-,-,2,20</sub> |  | 3.0<br><sub>0,-,-,3,1</sub> |  | 1.3<br><sub>0,-,-,1,3</sub> |  | 0.7<br><sub>0,-,-,0,3</sub> |  | 0.4 | 0.5 | 0.6 | 11.5 |
| Ron Harper Jr. | 64% | 13.4<br><sub>1,-,-,13,20</sub> | 4.9<br><sub>0,-,-,6,6</sub> |  | 1.6<br><sub>0,-,-,1,2</sub> |  | 0.8<br><sub>0,-,-,0,1</sub> |  | 0.7<br><sub>0,-,-,2,2</sub> |  | 0.5 | 0.2 | 0.4 | 7.3 |
| Mike Conley | 58% | 12.6<br><sub>-,-,-,15,10</sub> | 3.8<br><sub>-,-,-,6,0</sub> |  | 1.4<br><sub>-,-,-,1,1</sub> |  | 2.5<br><sub>-,-,-,5,5</sub> |  | 0.5<br><sub>-,-,-,2,0</sub> |  | 0.6 | 0.1 | 0.5 | 7.6 |
| Devin Carter | 52% | 8.6<br><sub>-,-,-,-,4</sub> | 3.5<br><sub>-,-,-,-,0</sub> |  | 1.6<br><sub>-,-,-,-,2</sub> |  | 1.2<br><sub>-,-,-,-,3</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.6 | 6.3 |
| Chris Cenac Jr. | 30% | 8.3<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.8 |

</details>


### LAC @ CHA
Out: PJ Hall (CHA), Kon Knueppel (CHA), Liam McNeeley (CHA), Hannes Steinbach (CHA), Bradley Beal (LAC), Yanic Konan Niederhauser (LAC)

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 98% | 33.7<br><sub>34,-,37,35,41</sub> | 19.7<br><sub>18,-,35,18,22</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>6,-,4,4,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 4.2<br><sub>9,-,4,8,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>4,-,2,2,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.7 | 2.8 | 28.9 |
| Darius Garland | 99% | 31.9<br><sub>33,20,32,34,38</sub> | 18.5<br><sub>28,8,16,22,28</sub> | 19.5 · –<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>2,3,2,1,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 6.3<br><sub>7,8,7,7,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>5,1,1,3,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.2 | 3.3 | 27.3 |
| Rui Hachimura | 99% | 29.5<br><sub>32,-,24,30,33</sub> | 12.7<br><sub>17,-,7,16,14</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 4.9<br><sub>2,-,2,11,8</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>1,-,0,0,1</sub> |  | 1.7<br><sub>3,-,1,3,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.3 | 1.1 | 19.0 |
| Derrick Jones Jr. | 99% | 27.4<br><sub>28,33,30,25,32</sub> | 10.1<br><sub>11,27,9,6,16</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>3,7,5,6,3</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 1.1<br><sub>0,0,1,3,0</sub> |  | 1.1<br><sub>0,4,0,0,4</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.0 | 0.8 | 0.9 | 15.1 |
| Brook Lopez | 99% | 24.0<br><sub>15,29,26,23,27</sub> | 10.4<br><sub>6,26,1,7,0</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>4,11,7,2,2</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>2,2,1,1,2</sub> |  | 1.2<br><sub>2,4,0,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.6 | 1.0 | 0.9 | 16.2 |
| Max Strus | 99% | 22.3<br><sub>30,28,24,21,24</sub> | 7.0<br><sub>3,3,10,5,3</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>5,5,4,4,9</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>4,3,5,1,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>1,1,1,1,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.6 | 0.1 | 0.9 | 12.9 |
| Kris Dunn | 99% | 18.5<br><sub>24,28,21,15,14</sub> | 4.9<br><sub>2,5,5,0,4</sub> |  | 2.6<br><sub>7,2,6,3,0</sub> |  | 2.4<br><sub>1,4,2,4,1</sub> |  | 0.4<br><sub>0,0,1,0,0</sub> |  | 1.3 | 0.2 | 0.9 | 9.9 |
| Keaton Wagler | 99% | 17.6<br><sub>15,29,17,16,17</sub> | 8.7<br><sub>9,29,9,10,7</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>2,3,1,8,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>1,4,1,1,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8<br><sub>1,4,0,1,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 0.6 | 0.1 | 1.4 | 13.2 |
| Isaiah Jackson | 99% | 16.4<br><sub>17,14,22,11,25</sub> | 7.1<br><sub>10,11,10,7,6</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>6,5,4,3,6</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>0,2,1,0,2</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.8 | 0.9 | 12.6 |
| Kobe Sanders | 91% | 14.3<br><sub>-,30,7,14,14</sub> | 4.9<br><sub>-,7,2,6,6</sub> |  | 1.7<br><sub>-,5,1,1,3</sub> |  | 1.1<br><sub>-,2,0,0,1</sub> |  | 0.6<br><sub>-,1,0,2,2</sub> |  | 0.6 | 0.1 | 0.6 | 7.8 |
| Gradey Dick | 38% | 9.1<br><sub>-,11,-,-,-</sub> | 3.6<br><sub>-,2,-,-,-</sub> |  | 1.4<br><sub>-,2,-,-,-</sub> |  | 0.4<br><sub>-,1,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.4 |
| Baba Miller | 58% | 8.7<br><sub>12,18,-,14,-</sub> | 3.9<br><sub>0,4,-,16,-</sub> |  | 1.3<br><sub>2,6,-,2,-</sub> |  | 0.9<br><sub>1,2,-,0,-</sub> |  | 0.1<br><sub>0,1,-,0,-</sub> |  | 0.4 | 0.2 | 0.5 | 6.1 |
| Jalen Pickett | 25% | 6.1<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.4 |
| Blake Wesley | 52% | 5.9<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 3.7 |

</details>

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 33.5<br><sub>32,40,36,32,33</sub> | 17.8<br><sub>9,24,22,8,4</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 8.4<br><sub>3,14,8,14,9</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>1,1,2,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,3,4,2,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.7 | 2.5 | 28.6 |
| Brandon Miller | 99% | 33.2<br><sub>35,29,32,36,33</sub> | 20.7<br><sub>12,18,11,25,23</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>3,4,5,9,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>3,2,3,1,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.0<br><sub>2,2,3,4,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.7 | 2.5 | 28.8 |
| Moussa Diabate | 91% | 30.8<br><sub>31,31,36,30,26</sub> | 10.7<br><sub>10,19,15,11,10</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 10.4<br><sub>9,11,9,10,16</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>3,2,3,1,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 0.9 | 1.4 | 23.7 |
| Coby White | 99% | 29.1<br><sub>30,31,33,33,30</sub> | 19.9<br><sub>25,20,21,16,21</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>3,2,5,2,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>4,3,9,8,6</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>4,4,4,2,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.2 | 3.0 | 27.9 |
| Grayson Allen | 99% | 28.5<br><sub>27,35,34,27,29</sub> | 13.8<br><sub>10,13,15,10,16</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>9,4,2,5,0</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.9<br><sub>3,3,3,1,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>2,2,2,2,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.3 | 1.6 | 19.9 |
| Grant Williams | 96% | 20.3<br><sub>23,19,19,19,22</sub> | 7.0<br><sub>13,0,11,2,8</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>4,4,0,4,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>1,1,0,4,0</sub> |  | 1.0<br><sub>3,0,3,0,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.4 | 0.9 | 11.6 |
| Christian Anderson | 98% | 16.2<br><sub>22,9,7,21,16</sub> | 6.8<br><sub>4,3,2,10,12</sub> |  | 1.8<br><sub>5,0,0,4,3</sub> |  | 2.2<br><sub>3,0,0,1,2</sub> |  | 1.0<br><sub>0,1,0,2,4</sub> |  | 0.5 | 0.2 | 1.0 | 10.7 |
| Ryan Kalkbrenner | 99% | 16.1<br><sub>16,11,13,13,18</sub> | 4.8<br><sub>4,0,2,2,5</sub> |  | 4.2<br><sub>4,2,5,2,3</sub> |  | 1.1<br><sub>2,2,1,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.7 | 10.1 |
| Dennis Schroder | 86% | 15.8<br><sub>-,16,15,21,12</sub> | 5.7<br><sub>-,8,1,12,2</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>-,2,0,1,2</sub> |  | 2.5<br><sub>-,1,2,2,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.5<br><sub>-,1,0,2,0</sub> |  | 0.5 | 0.1 | 1.3 | 9.9 |
| Royce O'Neale | 38% | 13.8<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.5 | 7.2 |
| Sion James | 99% | 13.3<br><sub>13,13,15,8,4</sub> | 3.0<br><sub>6,4,3,0,0</sub> |  | 2.1<br><sub>6,2,4,1,1</sub> |  | 1.2<br><sub>1,0,0,1,0</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.4 | 0.1 | 0.5 | 6.3 |
| Tidjane Salaun | 64% | 11.7<br><sub>11,5,-,-,15</sub> | 4.1<br><sub>6,2,-,-,9</sub> |  | 2.8<br><sub>1,2,-,-,2</sub> |  | 0.6<br><sub>1,0,-,-,0</sub> |  | 0.5<br><sub>1,0,-,-,3</sub> |  | 0.3 | 0.2 | 0.5 | 7.5 |

</details>


### PHX @ DET
Out: Cade Cunningham (DET), Javonte Green (DET), Taurean Prince (DET), Paul Reed (DET), Collin Gillespie (PHX), Mark Williams (PHX)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 107.0–109.2 | PHX 44% | 2.28 / 1.78 | DET -2.5 | 215.5 | DET -5.5 covers 41%; o214.5 53% |
| Expected (weighted by chance each plays) | 106.7–110.6 | PHX 39% | 2.54 / 1.65 | DET -3.5 | 216.5 | DET -5.5 covers 45%; o214.5 55% |
| if Isaiah Joe plays | 105.7–110.9 | PHX 36% | 2.79 / 1.56 | DET -5.5 | 216.5 | DET -5.5 covers 49%; o214.5 54% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Duren (DET) | Questionable | 55% | 18.9 | 11.0 | 6.5 | 1.5 | 0.0 | 0.5 | 0.8 | 1.6 | 19.1 | small |
| Isaiah Joe (DET) | Questionable | 55% | 31.3 | 16.1 | 3.4 | 3.4 | 2.9 | 1.4 | 0.2 | 1.4 | 22.9 | full tables below |
| Luke Kennard (PHX) | Doubtful | 20% | 18.6 | 6.3 | 2.0 | 1.4 | 0.9 | 0.6 | 0.1 | 0.8 | 9.8 | small |

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 37.7<br><sub>35,35,39,36,33</sub> | 26.0<br><sub>31,31,19,22,33</sub> | 23.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>5,0,3,0,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 5.8<br><sub>4,5,7,3,2</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>3,1,1,1,4</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.3 | 3.5 | 35.0 |
| Dillon Brooks | 99% | 33.8<br><sub>27,36,36,31,31</sub> | 19.4<br><sub>20,32,33,28,16</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>3,2,3,4,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>2,0,2,1,4</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>2,3,5,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.2 | 2.0 | 25.6 |
| Miles Bridges | 99% | 33.0<br><sub>28,27,25,29,33</sub> | 16.1<br><sub>13,13,11,26,19</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 6.9<br><sub>4,8,3,6,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>4,2,2,2,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,3,1,2,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.5 | 1.5 | 26.0 |
| Dejounte Murray | 98% | 26.4<br><sub>-,-,18,20,18</sub> | 12.9<br><sub>-,-,12,8,11</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>-,-,2,6,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 4.3<br><sub>-,-,2,4,1</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.2<br><sub>-,-,1,0,1</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.3 | 0.3 | 2.6 | 21.4 |
| Jordan Goodwin | 99% | 24.8<br><sub>27,16,24,22,17</sub> | 8.4<br><sub>5,0,14,10,0</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>7,4,8,2,3</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>7,1,0,2,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>1,0,2,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.5 | 0.3 | 1.1 | 15.9 |
| Khaman Maluach | 99% | 24.4<br><sub>26,25,28,19,24</sub> | 8.1<br><sub>11,10,4,0,12</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 7.5<br><sub>11,7,9,5,10</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 0.9<br><sub>0,3,0,0,3</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 1.3 | 16.5 |
| Oso Ighodaro | 99% | 23.8<br><sub>20,19,19,14,21</sub> | 5.7<br><sub>4,4,3,2,4</sub> | 4.5 · –<br><sub>o 52% · u 48%</sub> | 5.3<br><sub>2,3,4,2,7</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>3,3,2,1,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.7 | 1.3 | 13.4 |
| Ryan Dunn | 99% | 20.9<br><sub>12,19,20,19,24</sub> | 5.3<br><sub>10,2,5,0,4</sub> |  | 4.5<br><sub>7,2,6,2,3</sub> |  | 1.2<br><sub>0,1,1,2,0</sub> |  | 0.6<br><sub>2,0,1,0,0</sub> |  | 0.8 | 0.5 | 0.8 | 11.0 |
| Jamaree Bouyea | 67% | 10.0<br><sub>3,12,1,3,3</sub> | 3.3<br><sub>0,0,0,7,0</sub> |  | 1.2<br><sub>0,1,0,0,1</sub> |  | 1.4<br><sub>0,1,0,1,2</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.6 | 6.0 |
| Rasheer Fleming | 67% | 9.2<br><sub>2,2,1,3,3</sub> | 3.3<br><sub>0,2,0,2,0</sub> |  | 1.6<br><sub>1,0,0,0,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.3 | 0.5 | 5.3 |
| Pat Spencer | 63% | 9.2<br><sub>2,-,1,3,-</sub> | 2.9<br><sub>0,-,0,0,-</sub> |  | 1.1<br><sub>0,-,0,0,-</sub> |  | 1.4<br><sub>0,-,0,1,-</sub> |  | 0.2<br><sub>0,-,0,0,-</sub> |  | 0.4 | 0.1 | 0.7 | 5.4 |
| Duop Reath | 52% | 8.0<br><sub>2,2,-,-,-</sub> | 2.9<br><sub>0,2,-,-,-</sub> |  | 1.7<br><sub>1,3,-,-,-</sub> |  | 0.3<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.9 |
| Drew Timme | 80% | 8.0<br><sub>-,-,-,-,3</sub> | 2.8<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.1 | 0.5 | 4.8 |

</details>

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 35.6<br><sub>35,37,28,33,35</sub> | 20.1<br><sub>24,22,20,23,21</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>3,2,1,2,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 5.9<br><sub>4,3,6,4,3</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.5<br><sub>2,4,4,5,5</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.2 | 0.2 | 2.7 | 30.1 |
| Ausar Thompson | 99% | 33.1<br><sub>33,35,29,30,32</sub> | 14.7<br><sub>11,18,12,9,12</sub> | 10.5 · –<br><sub>o 55% · u 45%</sub> | 8.7<br><sub>4,13,11,8,9</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>6,10,7,2,6</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 2.0 | 1.4 | 2.5 | 29.6 |
| Duncan Robinson | 99% | 32.9<br><sub>27,30,30,32,32</sub> | 16.8<br><sub>12,10,15,18,10</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>1,1,2,3,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>1,3,2,2,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.9<br><sub>1,1,3,3,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.2 | 1.5 | 22.1 |
| Kevin Huerter | 99% | 30.7<br><sub>26,31,31,25,19</sub> | 13.3<br><sub>6,9,9,10,8</sub> | 8.5 · –<br><sub>o 56% · u 44%</sub> | 4.0<br><sub>8,4,7,1,1</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 4.0<br><sub>5,3,3,2,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>0,1,1,2,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.6 | 1.9 | 21.3 |
| John Collins | 99% | 27.9<br><sub>23,28,24,33,18</sub> | 14.7<br><sub>8,14,18,19,8</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 5.7<br><sub>3,3,4,9,1</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>1,0,1,2,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.4<br><sub>0,2,4,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.8 | 1.9 | 21.6 |
| Tolu Smith | 72% | 22.5<br><sub>-,4,24,21,25</sub> | 8.1<br><sub>-,1,11,6,4</sub> |  | 7.8<br><sub>-,1,10,8,9</sub> |  | 1.6<br><sub>-,0,0,4,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.1 | 17.6 |
| Ronald Holland II | 99% | 21.8<br><sub>13,14,19,19,16</sub> | 9.0<br><sub>6,6,8,5,9</sub> |  | 4.4<br><sub>3,3,1,5,3</sub> |  | 1.9<br><sub>2,1,2,2,0</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.5 | 1.3 | 15.3 |
| Ebuka Okorie | 67% | 20.2<br><sub>-,-,20,15,15</sub> | 9.4<br><sub>-,-,5,13,10</sub> |  | 2.1<br><sub>-,-,1,1,0</sub> |  | 1.9<br><sub>-,-,2,1,0</sub> |  | 0.8<br><sub>-,-,0,0,0</sub> |  | 0.8 | 0.1 | 1.2 | 13.4 |
| Elijah Harkless | 52% | 18.3<br><sub>14,13,-,-,-</sub> | 7.0<br><sub>6,0,-,-,-</sub> |  | 2.3<br><sub>1,1,-,-,-</sub> |  | 4.4<br><sub>2,2,-,-,-</sub> |  | 0.7<br><sub>1,0,-,-,-</sub> |  | 0.8 | 0.2 | 1.3 | 13.7 |
| Chaz Lanier | 64% | 16.2<br><sub>-,2,4,-,10</sub> | 5.6<br><sub>-,0,0,-,5</sub> |  | 1.4<br><sub>-,0,1,-,0</sub> |  | 0.8<br><sub>-,0,0,-,0</sub> |  | 0.9<br><sub>-,0,0,-,1</sub> |  | 0.4 | 0.1 | 0.3 | 7.8 |
| Isaac Jones | 38% | 8.1<br><sub>-,-,-,-,5</sub> | 2.5<br><sub>-,-,-,-,4</sub> |  | 2.3<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.5 | 0.4 | 5.3 |

</details>

<details><summary>if Isaiah Joe plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins (DET) | 99% | 33.7<br><sub>35,37,28,33,35</sub> | 18.4<br><sub>24,22,20,23,21</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>3,2,1,2,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 5.5<br><sub>4,3,6,4,3</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>2,4,4,5,5</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 2.3 | 27.7 |
| Ausar Thompson (DET) | 99% | 31.8<br><sub>33,35,29,30,32</sub> | 13.0<br><sub>11,18,12,9,12</sub> | 10.5 · –<br><sub>o 55% · u 45%</sub> | 8.3<br><sub>4,13,11,8,9</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 5.9<br><sub>6,10,7,2,6</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 2.0 | 1.4 | 2.3 | 27.3 |
| Isaiah Joe (DET) | 100% | 31.3<br><sub>36,32,31,32,35</sub> | 16.1<br><sub>15,21,12,5,15</sub> | 14.5 · – | 3.4<br><sub>0,1,5,3,4</sub> | 3.5 | 3.4<br><sub>1,0,8,4,7</sub> | 3.5 | 2.9<br><sub>4,5,2,1,3</sub> | 2.5 | 1.4 | 0.2 | 1.4 | 22.9 |
| Duncan Robinson (DET) | 99% | 31.0<br><sub>27,30,30,32,32</sub> | 14.7<br><sub>12,10,15,18,10</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>1,1,2,3,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>1,3,2,2,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.6<br><sub>1,1,3,3,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.2 | 1.3 | 19.7 |
| Kevin Huerter (DET) | 99% | 28.1<br><sub>26,31,31,25,19</sub> | 11.6<br><sub>6,9,9,10,8</sub> | 8.5 · –<br><sub>o 56% · u 44%</sub> | 3.5<br><sub>8,4,7,1,1</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 3.4<br><sub>5,3,3,2,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>0,1,1,2,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.5 | 1.6 | 18.5 |
| John Collins (DET) | 99% | 26.1<br><sub>23,28,24,33,18</sub> | 13.2<br><sub>8,14,18,19,8</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 5.2<br><sub>3,3,4,9,1</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>1,0,1,2,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.3<br><sub>0,2,4,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.8 | 1.6 | 19.7 |
| Tolu Smith (DET) | 72% | 18.8<br><sub>-,4,24,21,25</sub> | 6.8<br><sub>-,1,11,6,4</sub> |  | 6.5<br><sub>-,1,10,8,9</sub> |  | 1.3<br><sub>-,0,0,4,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.1 | 14.6 |
| Ronald Holland II (DET) | 99% | 18.7<br><sub>13,14,19,19,16</sub> | 7.5<br><sub>6,6,8,5,9</sub> |  | 3.8<br><sub>3,3,1,5,3</sub> |  | 1.6<br><sub>2,1,2,2,0</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.4 | 1.1 | 12.9 |
| Ebuka Okorie (DET) | 67% | 15.3<br><sub>-,-,20,15,15</sub> | 7.1<br><sub>-,-,5,13,10</sub> |  | 1.6<br><sub>-,-,1,1,0</sub> |  | 1.4<br><sub>-,-,2,1,0</sub> |  | 0.6<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.1 | 0.9 | 10.1 |
| Elijah Harkless (DET) | 52% | 12.9<br><sub>14,13,-,-,-</sub> | 4.6<br><sub>6,0,-,-,-</sub> |  | 1.6<br><sub>1,1,-,-,-</sub> |  | 3.0<br><sub>2,2,-,-,-</sub> |  | 0.4<br><sub>1,0,-,-,-</sub> |  | 0.6 | 0.1 | 1.0 | 9.2 |
| Chaz Lanier (DET) | 64% | 12.5<br><sub>-,2,4,-,10</sub> | 4.3<br><sub>-,0,0,-,5</sub> |  | 1.1<br><sub>-,0,1,-,0</sub> |  | 0.7<br><sub>-,0,0,-,0</sub> |  | 0.6<br><sub>-,0,0,-,1</sub> |  | 0.3 | 0.1 | 0.2 | 6.1 |
| Isaac Jones (DET) | 38% | 6.6<br><sub>-,-,-,-,5</sub> | 2.2<br><sub>-,-,-,-,4</sub> |  | 1.9<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.4 | 0.4 | 4.5 |
| Devin Booker (PHX) | 99% | 37.7<br><sub>35,35,39,36,33</sub> | 25.9<br><sub>31,31,19,22,33</sub> | 23.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>5,0,3,0,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 5.8<br><sub>4,5,7,3,2</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>3,1,1,1,4</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.3 | 3.5 | 34.9 |
| Dillon Brooks (PHX) | 99% | 33.8<br><sub>27,36,36,31,31</sub> | 19.3<br><sub>20,32,33,28,16</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>3,2,3,4,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>2,0,2,1,4</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>2,3,5,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.2 | 2.0 | 25.5 |
| Miles Bridges (PHX) | 99% | 32.8<br><sub>28,27,25,29,33</sub> | 16.0<br><sub>13,13,11,26,19</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 6.9<br><sub>4,8,3,6,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>4,2,2,2,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,3,1,2,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.5 | 1.5 | 25.9 |
| Dejounte Murray (PHX) | 98% | 26.5<br><sub>-,-,18,20,18</sub> | 12.8<br><sub>-,-,12,8,11</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>-,-,2,6,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 4.3<br><sub>-,-,2,4,1</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.1<br><sub>-,-,1,0,1</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.3 | 0.3 | 2.5 | 21.4 |
| Jordan Goodwin (PHX) | 99% | 24.7<br><sub>27,16,24,22,17</sub> | 8.3<br><sub>5,0,14,10,0</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>7,4,8,2,3</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>7,1,0,2,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>1,0,2,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.5 | 0.3 | 1.1 | 15.7 |
| Khaman Maluach (PHX) | 99% | 24.4<br><sub>26,25,28,19,24</sub> | 8.0<br><sub>11,10,4,0,12</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 7.5<br><sub>11,7,9,5,10</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 0.9<br><sub>0,3,0,0,3</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 1.3 | 16.4 |
| Oso Ighodaro (PHX) | 99% | 23.9<br><sub>20,19,19,14,21</sub> | 5.7<br><sub>4,4,3,2,4</sub> | 4.5 · –<br><sub>o 52% · u 48%</sub> | 5.4<br><sub>2,3,4,2,7</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>3,3,2,1,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.7 | 1.3 | 13.5 |
| Ryan Dunn (PHX) | 99% | 21.0<br><sub>12,19,20,19,24</sub> | 5.2<br><sub>10,2,5,0,4</sub> |  | 4.6<br><sub>7,2,6,2,3</sub> |  | 1.2<br><sub>0,1,1,2,0</sub> |  | 0.6<br><sub>2,0,1,0,0</sub> |  | 0.8 | 0.5 | 0.8 | 11.0 |
| Jamaree Bouyea (PHX) | 67% | 10.1<br><sub>3,12,1,3,3</sub> | 3.3<br><sub>0,0,0,7,0</sub> |  | 1.2<br><sub>0,1,0,0,1</sub> |  | 1.4<br><sub>0,1,0,1,2</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.6 | 6.0 |
| Rasheer Fleming (PHX) | 67% | 9.2<br><sub>2,2,1,3,3</sub> | 3.3<br><sub>0,2,0,2,0</sub> |  | 1.6<br><sub>1,0,0,0,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 5.3 |
| Pat Spencer (PHX) | 63% | 9.2<br><sub>2,-,1,3,-</sub> | 2.9<br><sub>0,-,0,0,-</sub> |  | 1.1<br><sub>0,-,0,0,-</sub> |  | 1.4<br><sub>0,-,0,1,-</sub> |  | 0.2<br><sub>0,-,0,0,-</sub> |  | 0.4 | 0.1 | 0.7 | 5.4 |
| Duop Reath (PHX) | 52% | 8.0<br><sub>2,2,-,-,-</sub> | 2.9<br><sub>0,2,-,-,-</sub> |  | 1.7<br><sub>1,3,-,-,-</sub> |  | 0.3<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.9 |
| Drew Timme (PHX) | 80% | 8.0<br><sub>-,-,-,-,3</sub> | 2.8<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.1 | 0.5 | 4.9 |

</details>


### GSW @ IND
Out: Johnny Furphy (IND), Quenton Jackson (IND), Ben Sheppard (IND), Jimmy Butler III (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 113.3–116.8 | GSW 40% | 2.52 / 1.66 | IND -3.5 | 229.5 | IND -4.5 covers 48%; o228.5 53% |
| Expected (weighted by chance each plays) | 113.8–116.9 | GSW 40% | 2.49 / 1.67 | IND -3.5 | 230.5 | IND -4.5 covers 47%; o228.5 54% |
| if Stephen Curry plays | 114.4–115.2 | GSW 48% | 2.10 / 1.91 | IND -1.5 | 229.5 | IND -4.5 covers 40%; o228.5 52% |
| if Draymond Green plays | 113.7–116.1 | GSW 43% | 2.34 / 1.75 | IND -2.5 | 229.5 | IND -4.5 covers 45%; o228.5 52% |
| if Tyrese Haliburton plays | 113.0–118.2 | GSW 35% | 2.83 / 1.55 | IND -5.5 | 231.5 | IND -4.5 covers 52%; o228.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephen Curry (GSW) | Questionable | 55% | 30.6 | 26.8 | 3.7 | 4.5 | 4.4 | 1.0 | 0.4 | 2.3 | 34.9 | full tables below |
| Draymond Green (GSW) | Questionable | 55% | 27.6 | 7.4 | 5.5 | 5.9 | 0.9 | 1.0 | 0.7 | 2.3 | 18.7 | full tables below |
| Tyrese Haliburton (IND) | Questionable | 55% | 25.6 | 14.8 | 3.4 | 7.0 | 2.0 | 1.2 | 0.5 | 1.9 | 25.2 | full tables below |

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 98% | 35.6<br><sub>36,37,33,37,30</sub> | 18.3<br><sub>21,12,23,24,4</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 5.7<br><sub>3,9,7,6,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 4.5<br><sub>5,1,7,6,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>3,3,3,4,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.3 | 1.9 | 28.5 |
| Yaxel Lendeborg | 99% | 34.6<br><sub>34,26,33,36,33</sub> | 21.1<br><sub>22,8,25,27,12</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 7.9<br><sub>8,9,9,7,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>3,4,8,9,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>4,0,0,3,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.7 | 3.0 | 33.7 |
| De'Anthony Melton | 88% | 27.1<br><sub>24,22,-,24,25</sub> | 12.7<br><sub>13,6,-,10,19</sub> |  | 4.1<br><sub>1,5,-,3,2</sub> |  | 3.7<br><sub>3,3,-,3,2</sub> |  | 2.0<br><sub>1,0,-,2,5</sub> |  | 1.6 | 0.6 | 2.1 | 20.5 |
| Gui Santos | 98% | 25.0<br><sub>25,22,24,25,22</sub> | 10.8<br><sub>9,13,16,6,6</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>5,8,1,1,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.9<br><sub>3,1,6,4,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>1,2,4,0,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.0 | 0.4 | 1.6 | 18.4 |
| Charles Bassey | 99% | 21.4<br><sub>22,18,21,24,15</sub> | 10.3<br><sub>7,14,14,12,5</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 8.2<br><sub>6,11,9,7,2</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 1.2<br><sub>3,1,0,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.4 | 19.7 |
| Georges Niang | 99% | 20.8<br><sub>14,25,24,18,16</sub> | 8.2<br><sub>5,2,9,6,7</sub> |  | 3.1<br><sub>0,4,3,2,1</sub> |  | 1.4<br><sub>0,0,4,0,2</sub> |  | 1.3<br><sub>1,0,1,2,1</sub> |  | 0.4 | 0.2 | 0.9 | 12.7 |
| Brandon Williams | 96% | 19.0<br><sub>18,15,18,13,15</sub> | 12.5<br><sub>15,13,12,2,22</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>4,1,3,0,1</sub> |  | 2.8<br><sub>2,1,2,0,0</sub> |  | 0.8<br><sub>1,0,1,0,3</sub> |  | 0.7 | 0.4 | 1.5 | 17.6 |
| Will Richard | 64% | 18.2<br><sub>12,9,18,-,-</sub> | 5.3<br><sub>0,0,2,-,-</sub> |  | 2.2<br><sub>4,0,4,-,-</sub> |  | 1.2<br><sub>2,3,0,-,-</sub> |  | 0.6<br><sub>0,0,0,-,-</sub> |  | 0.9 | 0.2 | 0.7 | 8.7 |
| Al Horford | 99% | 17.4<br><sub>16,7,22,21,5</sub> | 5.5<br><sub>5,0,12,5,0</sub> |  | 4.1<br><sub>5,3,4,4,0</sub> |  | 1.9<br><sub>3,0,4,2,0</sub> |  | 0.8<br><sub>1,0,4,1,0</sub> |  | 0.4 | 0.9 | 0.5 | 11.5 |
| Gary Payton II | 97% | 17.2<br><sub>14,-,14,10,14</sub> | 6.3<br><sub>6,-,0,0,4</sub> |  | 3.1<br><sub>2,-,3,4,1</sub> |  | 1.3<br><sub>0,-,1,2,3</sub> |  | 0.5<br><sub>0,-,0,0,0</sub> |  | 0.9 | 0.3 | 0.7 | 10.7 |
| LJ Cryer | 52% | 12.8<br><sub>-,-,3,-,-</sub> | 6.0<br><sub>-,-,6,-,-</sub> |  | 1.1<br><sub>-,-,0,-,-</sub> |  | 1.3<br><sub>-,-,0,-,-</sub> |  | 0.9<br><sub>-,-,2,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 8.4 |
| Graham Ike | 86% | 10.2<br><sub>-,2,-,2,-</sub> | 4.1<br><sub>-,0,-,0,-</sub> |  | 2.5<br><sub>-,1,-,0,-</sub> |  | 1.0<br><sub>-,0,-,0,-</sub> |  | 0.2<br><sub>-,0,-,0,-</sub> |  | 0.4 | 0.5 | 0.6 | 7.7 |
| Malevy Leons | 43% | 8.7<br><sub>-,-,3,-,-</sub> | 2.4<br><sub>-,-,0,-,-</sub> |  | 1.8<br><sub>-,-,2,-,-</sub> |  | 0.6<br><sub>-,-,2,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 4.8 |

</details>

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 98% | 34.2<br><sub>27,35,27,28,38</sub> | 15.3<br><sub>5,10,5,4,11</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>2,2,2,3,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 9.2<br><sub>5,12,6,4,10</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>1,2,1,0,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.2 | 2.8 | 27.4 |
| Pascal Siakam | 98% | 32.6<br><sub>33,33,25,28,30</sub> | 23.4<br><sub>38,24,22,20,19</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>2,8,1,6,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>4,2,4,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>3,3,3,4,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.4 | 2.1 | 33.5 |
| Aaron Nesmith | 91% | 32.3<br><sub>34,32,30,33,34</sub> | 15.1<br><sub>6,16,17,10,32</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>5,4,2,6,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>1,3,4,4,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>1,2,2,2,6</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.5 | 1.6 | 22.4 |
| Ivica Zubac | 97% | 30.1<br><sub>30,19,24,32,36</sub> | 14.1<br><sub>5,12,16,14,28</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 11.6<br><sub>11,4,12,13,16</sub> | 11.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>1,2,4,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.7 | 1.9 | 28.1 |
| Kelly Oubre Jr. | 98% | 29.9<br><sub>31,24,32,33,31</sub> | 13.7<br><sub>17,14,16,14,8</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>4,3,5,7,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>2,2,1,0,2</sub> |  | 1.6<br><sub>3,1,4,2,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.7 | 1.4 | 19.8 |
| Obi Toppin | 98% | 19.4<br><sub>18,16,24,20,18</sub> | 11.2<br><sub>8,8,13,9,9</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>3,2,6,5,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>0,3,1,0,3</sub> |  | 1.4<br><sub>0,2,2,1,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.2 | 1.1 | 16.9 |
| T.J. McConnell | 91% | 17.2<br><sub>18,-,17,15,18</sub> | 8.9<br><sub>14,-,5,4,8</sub> | 9.5 · –<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>3,-,1,1,3</sub> |  | 5.7<br><sub>6,-,6,4,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 0.2<br><sub>0,-,1,0,0</sub> |  | 1.2 | 0.2 | 1.5 | 16.9 |
| Braden Smith | 67% | 14.0<br><sub>-,26,4,-,9</sub> | 4.3<br><sub>-,8,0,-,2</sub> |  | 1.6<br><sub>-,4,0,-,3</sub> |  | 3.1<br><sub>-,11,0,-,1</sub> |  | 0.3<br><sub>-,2,0,-,0</sub> |  | 0.7 | 0.2 | 0.9 | 9.0 |
| Jalen Slawson | 97% | 13.2<br><sub>-,12,4,9,14</sub> | 4.5<br><sub>-,4,3,3,5</sub> |  | 2.8<br><sub>-,2,1,0,2</sub> |  | 1.5<br><sub>-,2,0,2,0</sub> |  | 0.3<br><sub>-,0,0,1,1</sub> |  | 0.7 | 0.6 | 0.7 | 8.8 |
| Jarace Walker | 52% | 12.1<br><sub>-,-,8,-,-</sub> | 5.3<br><sub>-,-,1,-,-</sub> |  | 2.8<br><sub>-,-,3,-,-</sub> |  | 1.4<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.2 | 0.8 | 9.5 |
| Jay Huff | 80% | 11.5<br><sub>-,20,3,16,2</sub> | 5.7<br><sub>-,12,0,13,0</sub> |  | 2.2<br><sub>-,4,2,5,0</sub> |  | 0.8<br><sub>-,0,1,1,0</sub> |  | 0.6<br><sub>-,1,0,3,0</sub> |  | 0.3 | 0.6 | 0.5 | 8.7 |
| Larry Nance Jr. | 84% | 11.1<br><sub>15,8,19,-,10</sub> | 3.9<br><sub>11,6,7,-,0</sub> |  | 2.4<br><sub>6,3,4,-,0</sub> |  | 0.8<br><sub>0,0,1,-,2</sub> |  | 0.4<br><sub>1,1,1,-,0</sub> |  | 0.5 | 0.2 | 0.5 | 7.1 |
| Kobe Brown | 67% | 10.8<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 6.9 |

</details>

<details><summary>if Tyrese Haliburton plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 98% | 35.4<br><sub>36,37,33,37,30</sub> | 18.3<br><sub>21,12,23,24,4</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 5.7<br><sub>3,9,7,6,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 4.5<br><sub>5,1,7,6,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>3,3,3,4,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.3 | 1.9 | 28.5 |
| Yaxel Lendeborg (GSW) | 99% | 34.6<br><sub>34,26,33,36,33</sub> | 20.9<br><sub>22,8,25,27,12</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 7.9<br><sub>8,9,9,7,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>3,4,8,9,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>4,0,0,3,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.7 | 3.0 | 33.5 |
| De'Anthony Melton (GSW) | 88% | 27.1<br><sub>24,22,-,24,25</sub> | 12.7<br><sub>13,6,-,10,19</sub> |  | 4.1<br><sub>1,5,-,3,2</sub> |  | 3.7<br><sub>3,3,-,3,2</sub> |  | 2.0<br><sub>1,0,-,2,5</sub> |  | 1.6 | 0.6 | 2.1 | 20.5 |
| Gui Santos (GSW) | 98% | 25.1<br><sub>25,22,24,25,22</sub> | 10.8<br><sub>9,13,16,6,6</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>5,8,1,1,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.9<br><sub>3,1,6,4,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>1,2,4,0,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.0 | 0.4 | 1.6 | 18.4 |
| Charles Bassey (GSW) | 99% | 21.4<br><sub>22,18,21,24,15</sub> | 10.3<br><sub>7,14,14,12,5</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 8.2<br><sub>6,11,9,7,2</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 1.2<br><sub>3,1,0,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.4 | 19.7 |
| Georges Niang (GSW) | 99% | 20.8<br><sub>14,25,24,18,16</sub> | 8.2<br><sub>5,2,9,6,7</sub> |  | 3.1<br><sub>0,4,3,2,1</sub> |  | 1.4<br><sub>0,0,4,0,2</sub> |  | 1.3<br><sub>1,0,1,2,1</sub> |  | 0.4 | 0.2 | 0.9 | 12.7 |
| Brandon Williams (GSW) | 96% | 19.0<br><sub>18,15,18,13,15</sub> | 12.5<br><sub>15,13,12,2,22</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>4,1,3,0,1</sub> |  | 2.8<br><sub>2,1,2,0,0</sub> |  | 0.9<br><sub>1,0,1,0,3</sub> |  | 0.7 | 0.4 | 1.5 | 17.6 |
| Will Richard (GSW) | 64% | 18.1<br><sub>12,9,18,-,-</sub> | 5.3<br><sub>0,0,2,-,-</sub> |  | 2.2<br><sub>4,0,4,-,-</sub> |  | 1.2<br><sub>2,3,0,-,-</sub> |  | 0.6<br><sub>0,0,0,-,-</sub> |  | 0.9 | 0.2 | 0.7 | 8.7 |
| Al Horford (GSW) | 99% | 17.4<br><sub>16,7,22,21,5</sub> | 5.5<br><sub>5,0,12,5,0</sub> |  | 4.1<br><sub>5,3,4,4,0</sub> |  | 1.9<br><sub>3,0,4,2,0</sub> |  | 0.8<br><sub>1,0,4,1,0</sub> |  | 0.4 | 0.9 | 0.5 | 11.5 |
| Gary Payton II (GSW) | 97% | 17.2<br><sub>14,-,14,10,14</sub> | 6.4<br><sub>6,-,0,0,4</sub> |  | 3.1<br><sub>2,-,3,4,1</sub> |  | 1.3<br><sub>0,-,1,2,3</sub> |  | 0.5<br><sub>0,-,0,0,0</sub> |  | 0.9 | 0.2 | 0.7 | 10.8 |
| LJ Cryer (GSW) | 52% | 12.9<br><sub>-,-,3,-,-</sub> | 6.0<br><sub>-,-,6,-,-</sub> |  | 1.1<br><sub>-,-,0,-,-</sub> |  | 1.3<br><sub>-,-,0,-,-</sub> |  | 1.0<br><sub>-,-,2,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 8.3 |
| Graham Ike (GSW) | 86% | 10.2<br><sub>-,2,-,2,-</sub> | 4.1<br><sub>-,0,-,0,-</sub> |  | 2.5<br><sub>-,1,-,0,-</sub> |  | 1.0<br><sub>-,0,-,0,-</sub> |  | 0.2<br><sub>-,0,-,0,-</sub> |  | 0.4 | 0.5 | 0.6 | 7.7 |
| Malevy Leons (GSW) | 43% | 8.7<br><sub>-,-,3,-,-</sub> | 2.4<br><sub>-,-,0,-,-</sub> |  | 1.8<br><sub>-,-,2,-,-</sub> |  | 0.6<br><sub>-,-,2,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 4.9 |
| Andrew Nembhard (IND) | 98% | 32.3<br><sub>27,35,27,28,38</sub> | 13.6<br><sub>5,10,5,4,11</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>2,2,2,3,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 7.8<br><sub>5,12,6,4,10</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>1,2,1,0,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.2 | 2.4 | 24.1 |
| Pascal Siakam (IND) | 98% | 31.9<br><sub>33,33,25,28,30</sub> | 22.3<br><sub>38,24,22,20,19</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>2,8,1,6,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>4,2,4,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>3,3,3,4,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.4 | 2.0 | 31.8 |
| Aaron Nesmith (IND) | 91% | 30.1<br><sub>34,32,30,33,34</sub> | 13.6<br><sub>6,16,17,10,32</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>5,4,2,6,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.4<br><sub>1,3,4,4,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>1,2,2,2,6</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.4 | 1.3 | 20.0 |
| Ivica Zubac (IND) | 97% | 28.0<br><sub>30,19,24,32,36</sub> | 12.8<br><sub>5,12,16,14,28</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 10.7<br><sub>11,4,12,13,16</sub> | 11.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>1,2,4,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.7 | 1.6 | 25.5 |
| Kelly Oubre Jr. (IND) | 98% | 27.5<br><sub>31,24,32,33,31</sub> | 12.5<br><sub>17,14,16,14,8</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>4,3,5,7,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>2,2,1,0,2</sub> |  | 1.4<br><sub>3,1,4,2,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.6 | 1.1 | 18.0 |
| Tyrese Haliburton (IND) | 100% | 25.6<br><sub>16,-,21,26,-</sub> | 14.8<br><sub>12,-,33,14,-</sub> | 15.5 · – | 3.4<br><sub>2,-,3,2,-</sub> | 3.5 | 7.0<br><sub>6,-,4,8,-</sub> | 7.5 | 2.0<br><sub>2,-,6,2,-</sub> | 2.5 | 1.2 | 0.5 | 1.9 | 25.2 |
| Obi Toppin (IND) | 98% | 18.3<br><sub>18,16,24,20,18</sub> | 10.3<br><sub>8,8,13,9,9</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>3,2,6,5,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>0,3,1,0,3</sub> |  | 1.3<br><sub>0,2,2,1,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.2 | 1.0 | 15.6 |
| T.J. McConnell (IND) | 91% | 15.6<br><sub>18,-,17,15,18</sub> | 7.7<br><sub>14,-,5,4,8</sub> | 9.5 · –<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>3,-,1,1,3</sub> |  | 4.7<br><sub>6,-,6,4,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 0.2<br><sub>0,-,1,0,0</sub> |  | 1.0 | 0.2 | 1.3 | 14.6 |
| Jalen Slawson (IND) | 97% | 12.1<br><sub>-,12,4,9,14</sub> | 4.1<br><sub>-,4,3,3,5</sub> |  | 2.7<br><sub>-,2,1,0,2</sub> |  | 1.3<br><sub>-,2,0,2,0</sub> |  | 0.3<br><sub>-,0,0,1,1</sub> |  | 0.7 | 0.5 | 0.6 | 8.1 |
| Braden Smith (IND) | 67% | 11.8<br><sub>-,26,4,-,9</sub> | 3.4<br><sub>-,8,0,-,2</sub> |  | 1.3<br><sub>-,4,0,-,3</sub> |  | 2.4<br><sub>-,11,0,-,1</sub> |  | 0.2<br><sub>-,2,0,-,0</sub> |  | 0.6 | 0.2 | 0.7 | 7.1 |
| Jarace Walker (IND) | 52% | 9.5<br><sub>-,-,8,-,-</sub> | 4.1<br><sub>-,-,1,-,-</sub> |  | 2.3<br><sub>-,-,3,-,-</sub> |  | 1.1<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.6 | 7.4 |
| Larry Nance Jr. (IND) | 84% | 8.8<br><sub>15,8,19,-,10</sub> | 3.1<br><sub>11,6,7,-,0</sub> |  | 1.9<br><sub>6,3,4,-,0</sub> |  | 0.6<br><sub>0,0,1,-,2</sub> |  | 0.3<br><sub>1,1,1,-,0</sub> |  | 0.4 | 0.1 | 0.4 | 5.6 |
| Jay Huff (IND) | 80% | 8.7<br><sub>-,20,3,16,2</sub> | 4.3<br><sub>-,12,0,13,0</sub> |  | 1.7<br><sub>-,4,2,5,0</sub> |  | 0.6<br><sub>-,0,1,1,0</sub> |  | 0.4<br><sub>-,1,0,3,0</sub> |  | 0.2 | 0.5 | 0.4 | 6.6 |
| Kobe Brown (IND) | 67% | 7.6<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.8 |

</details>

<details><summary>if Stephen Curry plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 98% | 34.3<br><sub>36,37,33,37,30</sub> | 15.9<br><sub>21,12,23,24,4</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 5.4<br><sub>3,9,7,6,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 4.1<br><sub>5,1,7,6,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>3,3,3,4,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.3 | 1.6 | 25.5 |
| Yaxel Lendeborg (GSW) | 99% | 33.5<br><sub>34,26,33,36,33</sub> | 18.4<br><sub>22,8,25,27,12</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 8.0<br><sub>8,9,9,7,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>3,4,8,9,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>4,0,0,3,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.7 | 2.7 | 30.8 |
| Stephen Curry (GSW) | 100% | 30.6<br><sub>-,31,27,30,33</sub> | 26.8<br><sub>-,47,23,24,40</sub> | 26.5 · – | 3.7<br><sub>-,2,1,4,4</sub> | 3.5 | 4.5<br><sub>-,3,6,2,3</sub> | 3.5 | 4.4<br><sub>-,9,6,3,8</sub> | 4.5 | 1.0 | 0.4 | 2.3 | 34.9 |
| De'Anthony Melton (GSW) | 88% | 24.1<br><sub>24,22,-,24,25</sub> | 10.0<br><sub>13,6,-,10,19</sub> |  | 3.7<br><sub>1,5,-,3,2</sub> |  | 3.2<br><sub>3,3,-,3,2</sub> |  | 1.6<br><sub>1,0,-,2,5</sub> |  | 1.3 | 0.5 | 1.7 | 16.9 |
| Gui Santos (GSW) | 98% | 21.6<br><sub>25,22,24,25,22</sub> | 8.8<br><sub>9,13,16,6,6</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>5,8,1,1,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.4<br><sub>3,1,6,4,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.9<br><sub>1,2,4,0,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.8 | 0.3 | 1.3 | 15.3 |
| Charles Bassey (GSW) | 99% | 17.4<br><sub>22,18,21,24,15</sub> | 7.8<br><sub>7,14,14,12,5</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 6.6<br><sub>6,11,9,7,2</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 1.0<br><sub>3,1,0,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.1 | 15.4 |
| Georges Niang (GSW) | 99% | 17.4<br><sub>14,25,24,18,16</sub> | 6.2<br><sub>5,2,9,6,7</sub> |  | 2.6<br><sub>0,4,3,2,1</sub> |  | 1.1<br><sub>0,0,4,0,2</sub> |  | 1.0<br><sub>1,0,1,2,1</sub> |  | 0.3 | 0.2 | 0.7 | 10.0 |
| Brandon Williams (GSW) | 96% | 15.2<br><sub>18,15,18,13,15</sub> | 9.2<br><sub>15,13,12,2,22</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>4,1,3,0,1</sub> |  | 2.2<br><sub>2,1,2,0,0</sub> |  | 0.6<br><sub>1,0,1,0,3</sub> |  | 0.5 | 0.3 | 1.2 | 13.3 |
| Gary Payton II (GSW) | 97% | 13.8<br><sub>14,-,14,10,14</sub> | 4.9<br><sub>6,-,0,0,4</sub> |  | 2.5<br><sub>2,-,3,4,1</sub> |  | 1.0<br><sub>0,-,1,2,3</sub> |  | 0.3<br><sub>0,-,0,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 8.4 |
| Al Horford (GSW) | 99% | 13.5<br><sub>16,7,22,21,5</sub> | 4.0<br><sub>5,0,12,5,0</sub> |  | 3.2<br><sub>5,3,4,4,0</sub> |  | 1.4<br><sub>3,0,4,2,0</sub> |  | 0.5<br><sub>1,0,4,1,0</sub> |  | 0.3 | 0.7 | 0.4 | 8.7 |
| Will Richard (GSW) | 64% | 12.7<br><sub>12,9,18,-,-</sub> | 3.6<br><sub>0,0,2,-,-</sub> |  | 1.6<br><sub>4,0,4,-,-</sub> |  | 0.9<br><sub>2,3,0,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.6 | 0.1 | 0.4 | 6.1 |
| LJ Cryer (GSW) | 52% | 8.4<br><sub>-,-,3,-,-</sub> | 4.0<br><sub>-,-,6,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,2,-,-</sub> |  | 0.2 | 0.0 | 0.4 | 5.6 |
| Graham Ike (GSW) | 86% | 7.1<br><sub>-,2,-,2,-</sub> | 3.0<br><sub>-,0,-,0,-</sub> |  | 1.8<br><sub>-,1,-,0,-</sub> |  | 0.8<br><sub>-,0,-,0,-</sub> |  | 0.1<br><sub>-,0,-,0,-</sub> |  | 0.2 | 0.4 | 0.4 | 5.5 |
| Malevy Leons (GSW) | 43% | 6.4<br><sub>-,-,3,-,-</sub> | 1.8<br><sub>-,-,0,-,-</sub> |  | 1.3<br><sub>-,-,2,-,-</sub> |  | 0.5<br><sub>-,-,2,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 3.6 |
| Andrew Nembhard (IND) | 98% | 34.1<br><sub>27,35,27,28,38</sub> | 15.2<br><sub>5,10,5,4,11</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>2,2,2,3,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 9.1<br><sub>5,12,6,4,10</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>1,2,1,0,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.2 | 2.8 | 27.2 |
| Pascal Siakam (IND) | 98% | 32.7<br><sub>33,33,25,28,30</sub> | 23.2<br><sub>38,24,22,20,19</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>2,8,1,6,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>4,2,4,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>3,3,3,4,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.4 | 2.1 | 33.3 |
| Aaron Nesmith (IND) | 91% | 32.3<br><sub>34,32,30,33,34</sub> | 14.9<br><sub>6,16,17,10,32</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>5,4,2,6,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>1,3,4,4,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>1,2,2,2,6</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.5 | 1.6 | 22.2 |
| Ivica Zubac (IND) | 97% | 30.0<br><sub>30,19,24,32,36</sub> | 13.9<br><sub>5,12,16,14,28</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 11.5<br><sub>11,4,12,13,16</sub> | 11.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>1,2,4,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.7 | 1.8 | 27.8 |
| Kelly Oubre Jr. (IND) | 98% | 29.9<br><sub>31,24,32,33,31</sub> | 13.7<br><sub>17,14,16,14,8</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>4,3,5,7,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>2,2,1,0,2</sub> |  | 1.6<br><sub>3,1,4,2,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.7 | 1.4 | 19.8 |
| Obi Toppin (IND) | 98% | 19.5<br><sub>18,16,24,20,18</sub> | 11.2<br><sub>8,8,13,9,9</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>3,2,6,5,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>0,3,1,0,3</sub> |  | 1.4<br><sub>0,2,2,1,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.2 | 1.1 | 16.9 |
| T.J. McConnell (IND) | 91% | 17.2<br><sub>18,-,17,15,18</sub> | 8.8<br><sub>14,-,5,4,8</sub> | 9.5 · –<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>3,-,1,1,3</sub> |  | 5.6<br><sub>6,-,6,4,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 0.2<br><sub>0,-,1,0,0</sub> |  | 1.2 | 0.2 | 1.5 | 16.7 |
| Braden Smith (IND) | 67% | 13.9<br><sub>-,26,4,-,9</sub> | 4.2<br><sub>-,8,0,-,2</sub> |  | 1.6<br><sub>-,4,0,-,3</sub> |  | 3.1<br><sub>-,11,0,-,1</sub> |  | 0.3<br><sub>-,2,0,-,0</sub> |  | 0.7 | 0.2 | 0.9 | 8.8 |
| Jalen Slawson (IND) | 97% | 13.2<br><sub>-,12,4,9,14</sub> | 4.4<br><sub>-,4,3,3,5</sub> |  | 2.8<br><sub>-,2,1,0,2</sub> |  | 1.5<br><sub>-,2,0,2,0</sub> |  | 0.3<br><sub>-,0,0,1,1</sub> |  | 0.7 | 0.6 | 0.7 | 8.8 |
| Jarace Walker (IND) | 52% | 12.1<br><sub>-,-,8,-,-</sub> | 5.2<br><sub>-,-,1,-,-</sub> |  | 2.8<br><sub>-,-,3,-,-</sub> |  | 1.4<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.2 | 0.8 | 9.4 |
| Jay Huff (IND) | 80% | 11.6<br><sub>-,20,3,16,2</sub> | 5.7<br><sub>-,12,0,13,0</sub> |  | 2.2<br><sub>-,4,2,5,0</sub> |  | 0.8<br><sub>-,0,1,1,0</sub> |  | 0.6<br><sub>-,1,0,3,0</sub> |  | 0.3 | 0.6 | 0.5 | 8.7 |
| Larry Nance Jr. (IND) | 84% | 11.1<br><sub>15,8,19,-,10</sub> | 3.9<br><sub>11,6,7,-,0</sub> |  | 2.4<br><sub>6,3,4,-,0</sub> |  | 0.8<br><sub>0,0,1,-,2</sub> |  | 0.4<br><sub>1,1,1,-,0</sub> |  | 0.5 | 0.2 | 0.5 | 7.1 |
| Kobe Brown (IND) | 67% | 10.9<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 6.9 |

</details>

<details><summary>if Draymond Green plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 98% | 34.3<br><sub>36,37,33,37,30</sub> | 17.6<br><sub>21,12,23,24,4</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 5.4<br><sub>3,9,7,6,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 4.1<br><sub>5,1,7,6,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>3,3,3,4,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.3 | 1.7 | 27.0 |
| Yaxel Lendeborg (GSW) | 99% | 33.2<br><sub>34,26,33,36,33</sub> | 21.1<br><sub>22,8,25,27,12</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 7.9<br><sub>8,9,9,7,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>3,4,8,9,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>4,0,0,3,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.7 | 2.9 | 33.2 |
| Draymond Green (GSW) | 100% | 27.6<br><sub>24,26,-,-,32</sub> | 7.4<br><sub>7,5,-,-,10</sub> | 5.5 · – | 5.5<br><sub>0,10,-,-,4</sub> | 5.5 | 5.9<br><sub>1,9,-,-,7</sub> | 5.5 | 0.9<br><sub>1,0,-,-,1</sub> | 0.5 | 1.0 | 0.7 | 2.3 | 18.7 |
| De'Anthony Melton (GSW) | 88% | 25.1<br><sub>24,22,-,24,25</sub> | 11.8<br><sub>13,6,-,10,19</sub> |  | 3.8<br><sub>1,5,-,3,2</sub> |  | 3.2<br><sub>3,3,-,3,2</sub> |  | 1.9<br><sub>1,0,-,2,5</sub> |  | 1.4 | 0.6 | 1.9 | 18.7 |
| Gui Santos (GSW) | 98% | 21.2<br><sub>25,22,24,25,22</sub> | 9.6<br><sub>9,13,16,6,6</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>5,8,1,1,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.3<br><sub>3,1,6,4,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>1,2,4,0,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.8 | 0.3 | 1.3 | 15.8 |
| Charles Bassey (GSW) | 99% | 17.9<br><sub>22,18,21,24,15</sub> | 9.0<br><sub>7,14,14,12,5</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 6.8<br><sub>6,11,9,7,2</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 1.0<br><sub>3,1,0,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.2 | 16.8 |
| Georges Niang (GSW) | 99% | 17.2<br><sub>14,25,24,18,16</sub> | 7.0<br><sub>5,2,9,6,7</sub> |  | 2.6<br><sub>0,4,3,2,1</sub> |  | 1.1<br><sub>0,0,4,0,2</sub> |  | 1.1<br><sub>1,0,1,2,1</sub> |  | 0.3 | 0.1 | 0.7 | 10.6 |
| Brandon Williams (GSW) | 96% | 16.8<br><sub>18,15,18,13,15</sub> | 11.5<br><sub>15,13,12,2,22</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>4,1,3,0,1</sub> |  | 2.3<br><sub>2,1,2,0,0</sub> |  | 0.8<br><sub>1,0,1,0,3</sub> |  | 0.6 | 0.3 | 1.4 | 15.9 |
| Gary Payton II (GSW) | 97% | 15.3<br><sub>14,-,14,10,14</sub> | 6.0<br><sub>6,-,0,0,4</sub> |  | 2.7<br><sub>2,-,3,4,1</sub> |  | 1.1<br><sub>0,-,1,2,3</sub> |  | 0.4<br><sub>0,-,0,0,0</sub> |  | 0.7 | 0.2 | 0.7 | 9.8 |
| Will Richard (GSW) | 64% | 14.4<br><sub>12,9,18,-,-</sub> | 4.5<br><sub>0,0,2,-,-</sub> |  | 1.7<br><sub>4,0,4,-,-</sub> |  | 0.9<br><sub>2,3,0,-,-</sub> |  | 0.5<br><sub>0,0,0,-,-</sub> |  | 0.7 | 0.2 | 0.5 | 7.1 |
| Al Horford (GSW) | 99% | 14.2<br><sub>16,7,22,21,5</sub> | 4.8<br><sub>5,0,12,5,0</sub> |  | 3.3<br><sub>5,3,4,4,0</sub> |  | 1.5<br><sub>3,0,4,2,0</sub> |  | 0.6<br><sub>1,0,4,1,0</sub> |  | 0.3 | 0.7 | 0.4 | 9.7 |
| LJ Cryer (GSW) | 52% | 9.5<br><sub>-,-,3,-,-</sub> | 4.8<br><sub>-,-,6,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.9<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,2,-,-</sub> |  | 0.2 | 0.0 | 0.4 | 6.4 |
| Graham Ike (GSW) | 86% | 7.1<br><sub>-,2,-,2,-</sub> | 3.1<br><sub>-,0,-,0,-</sub> |  | 1.8<br><sub>-,1,-,0,-</sub> |  | 0.7<br><sub>-,0,-,0,-</sub> |  | 0.1<br><sub>-,0,-,0,-</sub> |  | 0.3 | 0.4 | 0.4 | 5.6 |
| Malevy Leons (GSW) | 43% | 6.5<br><sub>-,-,3,-,-</sub> | 1.9<br><sub>-,-,0,-,-</sub> |  | 1.4<br><sub>-,-,2,-,-</sub> |  | 0.4<br><sub>-,-,2,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 3.7 |
| Andrew Nembhard (IND) | 98% | 34.1<br><sub>27,35,27,28,38</sub> | 15.3<br><sub>5,10,5,4,11</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>2,2,2,3,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 9.1<br><sub>5,12,6,4,10</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>1,2,1,0,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.2 | 2.8 | 27.3 |
| Pascal Siakam (IND) | 98% | 32.6<br><sub>33,33,25,28,30</sub> | 23.2<br><sub>38,24,22,20,19</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>2,8,1,6,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>4,2,4,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>3,3,3,4,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.4 | 2.1 | 33.3 |
| Aaron Nesmith (IND) | 91% | 32.3<br><sub>34,32,30,33,34</sub> | 15.0<br><sub>6,16,17,10,32</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>5,4,2,6,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>1,3,4,4,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>1,2,2,2,6</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.5 | 1.6 | 22.2 |
| Kelly Oubre Jr. (IND) | 98% | 30.0<br><sub>31,24,32,33,31</sub> | 13.7<br><sub>17,14,16,14,8</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>4,3,5,7,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>2,2,1,0,2</sub> |  | 1.6<br><sub>3,1,4,2,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.7 | 1.4 | 19.8 |
| Ivica Zubac (IND) | 97% | 30.0<br><sub>30,19,24,32,36</sub> | 14.0<br><sub>5,12,16,14,28</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 11.6<br><sub>11,4,12,13,16</sub> | 11.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>1,2,4,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.7 | 1.8 | 27.9 |
| Obi Toppin (IND) | 98% | 19.5<br><sub>18,16,24,20,18</sub> | 11.2<br><sub>8,8,13,9,9</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>3,2,6,5,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>0,3,1,0,3</sub> |  | 1.4<br><sub>0,2,2,1,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.2 | 1.1 | 16.9 |
| T.J. McConnell (IND) | 91% | 17.1<br><sub>18,-,17,15,18</sub> | 8.8<br><sub>14,-,5,4,8</sub> | 9.5 · –<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>3,-,1,1,3</sub> |  | 5.6<br><sub>6,-,6,4,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 0.2<br><sub>0,-,1,0,0</sub> |  | 1.2 | 0.2 | 1.5 | 16.7 |
| Braden Smith (IND) | 67% | 13.9<br><sub>-,26,4,-,9</sub> | 4.2<br><sub>-,8,0,-,2</sub> |  | 1.5<br><sub>-,4,0,-,3</sub> |  | 3.1<br><sub>-,11,0,-,1</sub> |  | 0.3<br><sub>-,2,0,-,0</sub> |  | 0.7 | 0.2 | 0.9 | 8.9 |
| Jalen Slawson (IND) | 97% | 13.3<br><sub>-,12,4,9,14</sub> | 4.5<br><sub>-,4,3,3,5</sub> |  | 2.9<br><sub>-,2,1,0,2</sub> |  | 1.5<br><sub>-,2,0,2,0</sub> |  | 0.3<br><sub>-,0,0,1,1</sub> |  | 0.7 | 0.6 | 0.7 | 8.8 |
| Jarace Walker (IND) | 52% | 12.1<br><sub>-,-,8,-,-</sub> | 5.3<br><sub>-,-,1,-,-</sub> |  | 2.8<br><sub>-,-,3,-,-</sub> |  | 1.4<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.2 | 0.8 | 9.5 |
| Jay Huff (IND) | 80% | 11.5<br><sub>-,20,3,16,2</sub> | 5.6<br><sub>-,12,0,13,0</sub> |  | 2.2<br><sub>-,4,2,5,0</sub> |  | 0.8<br><sub>-,0,1,1,0</sub> |  | 0.6<br><sub>-,1,0,3,0</sub> |  | 0.3 | 0.6 | 0.6 | 8.6 |
| Larry Nance Jr. (IND) | 84% | 11.1<br><sub>15,8,19,-,10</sub> | 3.9<br><sub>11,6,7,-,0</sub> |  | 2.4<br><sub>6,3,4,-,0</sub> |  | 0.8<br><sub>0,0,1,-,2</sub> |  | 0.4<br><sub>1,1,1,-,0</sub> |  | 0.5 | 0.2 | 0.5 | 7.1 |
| Kobe Brown (IND) | 67% | 10.8<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 6.9 |

</details>


### CLE @ ORL
Out: Paolo Banchero (ORL), Jonathan Isaac (ORL), Noah Penda (ORL), Franz Wagner (ORL), Nae'Qwan Tomlin (CLE)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| James Harden AST under 6.5 | CLE @ ORL | draftkings | 2.00 | 2.00 | 1.65 | 60.7% | 46.7% | 50.0% | +0.1% | +21.4% | 0.0% |

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell | 99% | 33.1<br><sub>36,37,29,37,36</sub> | 24.1<br><sub>22,31,20,38,23</sub> | 25.5 · –<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>6,5,5,4,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>4,8,3,4,7</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>2,4,2,6,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.5 | 0.4 | 2.7 | 32.9 |
| James Harden | 99% | 32.7<br><sub>32,35,26,37,36</sub> | 17.8<br><sub>19,12,20,16,24</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>5,5,5,3,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 6.0<br><sub>9,5,4,9,9</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>4,4,2,3,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.5 | 3.0 | 28.0 |
| Evan Mobley | 99% | 30.9<br><sub>-,-,25,36,35</sub> | 14.3<br><sub>-,-,2,25,12</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>-,-,6,10,8</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>-,-,1,4,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>-,-,0,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.8 | 1.3 | 1.8 | 24.7 |
| Jarrett Allen | 97% | 26.8<br><sub>32,32,24,24,32</sub> | 11.1<br><sub>22,14,7,4,15</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>12,9,4,3,12</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>1,4,1,0,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.4 | 20.2 |
| Peyton Watson | 96% | 24.2<br><sub>28,31,22,31,21</sub> | 10.1<br><sub>18,18,2,7,10</sub> | 10.5 · –<br><sub>o 45% · u 55%</sub> | 3.5<br><sub>4,4,4,4,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>2,0,1,4,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.1<br><sub>1,4,0,0,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 1.0 | 1.3 | 15.2 |
| Sam Merrill | 99% | 22.3<br><sub>23,26,18,28,30</sub> | 7.6<br><sub>14,5,4,6,12</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>3,0,1,4,2</sub> |  | 1.6<br><sub>2,5,1,2,2</sub> |  | 1.3<br><sub>2,1,0,0,4</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.2 | 0.6 | 11.2 |
| Jaylon Tyson | 84% | 17.6<br><sub>28,24,29,-,13</sub> | 6.4<br><sub>4,3,10,-,0</sub> |  | 2.7<br><sub>5,1,3,-,0</sub> |  | 1.3<br><sub>3,0,2,-,0</sub> |  | 0.8<br><sub>0,1,2,-,0</sub> |  | 0.5 | 0.2 | 1.0 | 10.5 |
| Meleek Thomas | 98% | 17.5<br><sub>16,-,-,21,17</sub> | 8.2<br><sub>5,-,-,6,13</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>2,-,-,3,2</sub> |  | 1.3<br><sub>0,-,-,2,1</sub> |  | 1.1<br><sub>1,-,-,0,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.2 | 0.8 | 11.4 |
| Norchad Omier | 80% | 12.2<br><sub>-,-,17,15,15</sub> | 3.6<br><sub>-,-,8,2,4</sub> |  | 3.9<br><sub>-,-,9,5,5</sub> |  | 0.9<br><sub>-,-,1,2,0</sub> |  | 0.2<br><sub>-,-,1,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 8.4 |
| Tyrese Proctor | 98% | 11.8<br><sub>21,20,27,6,5</sub> | 4.3<br><sub>2,8,6,0,0</sub> |  | 1.4<br><sub>1,2,4,0,1</sub> |  | 1.1<br><sub>2,1,1,0,0</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 6.9 |
| Thomas Bryant | 52% | 9.0<br><sub>16,16,-,-,-</sub> | 4.1<br><sub>7,6,-,-,-</sub> |  | 2.4<br><sub>6,3,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.4<br><sub>1,1,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 6.8 |
| Mario Hezonja | 58% | 8.8<br><sub>-,11,15,-,-</sub> | 3.8<br><sub>-,7,4,-,-</sub> |  | 2.2<br><sub>-,2,5,-,-</sub> |  | 0.8<br><sub>-,0,1,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.7 |
| Craig Porter Jr. | 52% | 7.2<br><sub>3,1,-,-,-</sub> | 1.9<br><sub>0,0,-,-,-</sub> |  | 1.4<br><sub>1,0,-,-,-</sub> |  | 1.1<br><sub>1,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 4.4 |

</details>

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Desmond Bane | 99% | 35.6<br><sub>36,35,34,36,28</sub> | 21.8<br><sub>22,20,19,20,18</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>2,3,2,4,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.0<br><sub>2,3,2,4,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.5<br><sub>7,3,5,4,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.4 | 2.1 | 29.8 |
| Wendell Carter Jr. | 99% | 33.0<br><sub>35,27,31,31,26</sub> | 12.8<br><sub>7,13,18,6,7</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 8.6<br><sub>9,7,11,10,7</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>2,2,0,1,0</sub> |  | 0.9<br><sub>0,1,0,0,1</sub> |  | 0.9 | 0.8 | 1.6 | 23.5 |
| Tristan da Silva | 98% | 32.3<br><sub>31,30,28,32,33</sub> | 15.3<br><sub>23,14,5,15,17</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>8,3,1,3,5</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.2<br><sub>1,1,0,2,5</sub> |  | 2.8<br><sub>7,4,1,5,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.3 | 1.3 | 21.7 |
| Anthony Black | 99% | 31.4<br><sub>32,30,25,30,31</sub> | 15.2<br><sub>11,8,5,10,26</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>8,8,4,8,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.5<br><sub>8,3,6,6,8</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>0,0,1,2,5</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.5 | 0.6 | 2.2 | 25.2 |
| Jalen Suggs | 99% | 29.3<br><sub>23,27,21,27,31</sub> | 13.6<br><sub>4,13,3,22,26</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>3,5,6,5,10</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>4,1,3,4,7</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>1,1,1,5,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.6 | 0.5 | 2.7 | 23.6 |
| Goga Bitadze | 98% | 24.2<br><sub>18,29,26,28,28</sub> | 8.1<br><sub>5,8,6,6,16</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 7.7<br><sub>1,9,9,11,7</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>0,1,0,2,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.5 | 1.2 | 17.6 |
| Kevin Porter Jr. | 86% | 21.0<br><sub>13,14,22,17,21</sub> | 11.8<br><sub>0,5,24,14,10</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 3.5<br><sub>5,4,5,1,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>3,2,3,2,0</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 0.7<br><sub>0,0,3,0,2</sub> |  | 1.2 | 0.2 | 1.8 | 19.4 |
| Nikola Vucevic | 91% | 14.0<br><sub>15,8,10,11,13</sub> | 5.8<br><sub>6,0,0,0,4</sub> |  | 4.1<br><sub>1,2,3,5,5</sub> |  | 1.3<br><sub>0,0,0,1,2</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.6 | 11.2 |
| Jevon Carter | 88% | 12.2<br><sub>-,1,6,6,12</sub> | 4.8<br><sub>-,0,0,3,2</sub> |  | 1.2<br><sub>-,0,0,0,1</sub> |  | 1.4<br><sub>-,0,0,1,3</sub> |  | 0.7<br><sub>-,0,0,0,0</sub> |  | 0.5 | 0.1 | 0.4 | 7.4 |
| Jamal Cain | 67% | 11.4<br><sub>-,1,-,2,4</sub> | 4.5<br><sub>-,0,-,0,3</sub> |  | 2.1<br><sub>-,0,-,0,1</sub> |  | 0.5<br><sub>-,0,-,0,0</sub> |  | 0.4<br><sub>-,0,-,0,1</sub> |  | 0.3 | 0.1 | 0.5 | 7.1 |
| Jase Richardson | 64% | 10.9<br><sub>-,1,-,2,4</sub> | 4.3<br><sub>-,0,-,4,4</sub> |  | 1.1<br><sub>-,0,-,0,0</sub> |  | 1.2<br><sub>-,0,-,0,0</sub> |  | 0.3<br><sub>-,0,-,0,0</sub> |  | 0.4 | 0.1 | 0.5 | 6.6 |
| Alex Morales | 58% | 8.5<br><sub>-,-,-,-,4</sub> | 1.9<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 3.9 |
| Colin Castleton | 52% | 6.7<br><sub>-,-,-,-,4</sub> | 2.2<br><sub>-,-,-,-,0</sub> |  | 2.0<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 4.7 |

</details>


### DAL @ BKN
Out: Drake Powell (BKN), Ben Saraf (BKN), Nolan Traore (BKN), Moritz Wagner (BKN), Sergio de Larrea (DAL), Dereck Lively II (DAL), P.J. Washington (DAL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Caleb Martin AST under 2.5 | DAL @ BKN | draftkings | 2.23 | 2.21 | 1.78 | 56.1% | 41.9% | 45.3% | +0.9% | +25.1% | 0.2% |

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 37.1<br><sub>31,40,41,37,38</sub> | 28.1<br><sub>17,28,38,25,35</sub> | 26.5 · –<br><sub>o 51% · u 49%</sub> | 6.8<br><sub>7,8,7,8,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>5,10,8,10,11</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>2,1,2,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.9 | 1.1 | 3.2 | 42.1 |
| Kyrie Irving | 99% | 34.1<br><sub>29,37,30,35,-</sub> | 21.7<br><sub>15,15,16,18,-</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>2,5,4,4,-</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.9<br><sub>4,6,8,6,-</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.6<br><sub>1,0,2,0,-</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.3 | 0.5 | 1.9 | 30.8 |
| Daniel Gafford | 99% | 28.4<br><sub>18,33,33,31,29</sub> | 12.6<br><sub>2,5,32,22,16</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 7.5<br><sub>1,8,11,9,11</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>3,0,5,1,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.4<br><sub>0,0,3,2,1</sub> |  | 1.2 | 1.8 | 1.4 | 22.2 |
| Zaccharie Risacher | 99% | 26.2<br><sub>25,22,23,15,28</sub> | 9.3<br><sub>3,6,6,3,18</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>2,2,4,1,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.3<br><sub>1,0,2,1,0</sub> |  | 1.1<br><sub>1,0,0,1,2</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.1 | 0.8 | 1.1 | 15.0 |
| Caleb Martin | 98% | 24.1<br><sub>-,-,-,16,28</sub> | 6.6<br><sub>-,-,-,7,4</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>-,-,-,3,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>-,-,-,2,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.8<br><sub>-,-,-,1,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.3 | 0.4 | 0.9 | 12.8 |
| Naji Marshall | 98% | 21.5<br><sub>20,19,5,19,19</sub> | 9.9<br><sub>9,4,0,9,3</sub> |  | 2.8<br><sub>1,5,1,1,3</sub> |  | 2.5<br><sub>0,2,0,1,2</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 1.2 | 0.1 | 1.3 | 15.2 |
| Morez Johnson Jr. | 99% | 19.9<br><sub>23,15,14,18,22</sub> | 7.3<br><sub>8,10,4,9,2</sub> |  | 4.0<br><sub>4,3,2,2,8</sub> |  | 1.7<br><sub>2,1,1,2,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.2 | 1.2 | 13.0 |
| Santi Aldama | 99% | 18.4<br><sub>22,2,32,21,15</sub> | 7.8<br><sub>17,0,5,10,3</sub> |  | 3.9<br><sub>4,0,11,3,1</sub> |  | 1.4<br><sub>0,0,3,1,3</sub> |  | 0.9<br><sub>1,0,1,2,0</sub> |  | 0.6 | 0.4 | 0.9 | 13.1 |
| Walter Clayton Jr. | 98% | 16.4<br><sub>18,12,5,4,21</sub> | 6.5<br><sub>2,2,0,8,16</sub> |  | 2.0<br><sub>2,2,0,0,2</sub> |  | 2.4<br><sub>4,1,1,0,1</sub> |  | 0.8<br><sub>0,0,0,2,2</sub> |  | 0.6 | 0.2 | 1.2 | 10.8 |
| Max Christie | 99% | 16.2<br><sub>22,16,17,14,12</sub> | 6.2<br><sub>17,7,3,3,6</sub> |  | 1.9<br><sub>4,0,2,1,1</sub> |  | 0.9<br><sub>1,0,0,1,0</sub> |  | 0.9<br><sub>5,1,1,1,2</sub> |  | 0.5 | 0.3 | 0.7 | 8.9 |
| Marcus Sasser | 52% | 9.3<br><sub>1,-,-,-,1</sub> | 3.3<br><sub>0,-,-,-,0</sub> |  | 0.9<br><sub>0,-,-,-,0</sub> |  | 1.1<br><sub>0,-,-,-,0</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.3 |
| Moussa Cisse | 58% | 6.5<br><sub>5,-,-,2,1</sub> | 2.1<br><sub>0,-,-,0,2</sub> |  | 2.3<br><sub>0,-,-,1,0</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.5 | 0.3 | 4.6 |

</details>

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 33.0<br><sub>37,31,42,32,35</sub> | 21.3<br><sub>18,24,32,26,25</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 6.4<br><sub>5,8,6,8,11</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>7,4,4,4,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.7<br><sub>0,2,1,2,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.2 | 3.5 | 32.1 |
| Trey Murphy III | 99% | 31.8<br><sub>-,-,34,34,-</sub> | 16.3<br><sub>-,-,22,12,-</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>-,-,5,4,-</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>-,-,2,3,-</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>-,-,5,2,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.4 | 1.8 | 24.1 |
| Mikel Brown Jr. | 99% | 27.6<br><sub>29,29,34,30,31</sub> | 14.8<br><sub>24,12,29,18,22</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>6,1,1,5,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>3,3,5,4,8</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 2.2<br><sub>5,2,5,4,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.2 | 2.2 | 22.0 |
| Noah Clowney | 99% | 26.5<br><sub>27,27,31,28,38</sub> | 10.8<br><sub>12,9,9,9,21</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>6,4,3,3,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>2,1,1,2,1</sub> |  | 1.5<br><sub>2,0,2,2,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.7 | 0.7 | 1.2 | 16.6 |
| Day'Ron Sharpe | 99% | 26.1<br><sub>28,28,34,27,27</sub> | 10.1<br><sub>8,4,2,13,5</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 8.8<br><sub>3,9,13,9,8</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>8,5,3,1,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 0.2<br><sub>0,0,0,1,0</sub> |  | 1.2 | 1.0 | 1.9 | 22.8 |
| Egor Demin | 99% | 21.9<br><sub>18,20,17,17,27</sub> | 10.2<br><sub>3,6,5,10,19</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>1,3,0,0,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 3.2<br><sub>6,3,2,4,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>1,0,0,2,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.3 | 1.8 | 15.9 |
| Danny Wolf | 98% | 21.5<br><sub>27,26,33,32,15</sub> | 8.6<br><sub>11,22,21,8,0</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>11,10,12,6,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>1,4,5,4,0</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.2<br><sub>2,6,6,2,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.5 | 0.5 | 1.3 | 15.9 |
| Jordan Poole | 97% | 20.4<br><sub>-,-,17,8,23</sub> | 10.9<br><sub>-,-,8,3,10</sub> |  | 1.9<br><sub>-,-,3,1,1</sub> |  | 2.8<br><sub>-,-,3,2,2</sub> |  | 1.7<br><sub>-,-,1,1,2</sub> |  | 0.7 | 0.2 | 1.5 | 15.6 |
| Keon Ellis | 98% | 18.4<br><sub>24,18,16,10,23</sub> | 5.0<br><sub>8,9,0,0,0</sub> |  | 2.0<br><sub>4,0,4,1,2</sub> |  | 1.3<br><sub>2,0,1,0,2</sub> |  | 0.7<br><sub>2,1,0,0,0</sub> |  | 0.9 | 0.4 | 0.6 | 8.3 |
| Grant Nelson | 97% | 15.2<br><sub>9,15,16,-,21</sub> | 3.4<br><sub>0,6,2,-,6</sub> |  | 3.2<br><sub>3,3,3,-,2</sub> |  | 1.9<br><sub>1,3,5,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.5 | 0.9 | 0.8 | 8.4 |
| Chaney Johnson | 63% | 7.6<br><sub>-,-,-,9,1</sub> | 2.4<br><sub>-,-,-,3,0</sub> |  | 1.3<br><sub>-,-,-,1,0</sub> |  | 0.5<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,1,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.2 |
| Josh Minott | 52% | 7.2<br><sub>-,5,-,8,-</sub> | 3.5<br><sub>-,0,-,3,-</sub> |  | 1.2<br><sub>-,1,-,0,-</sub> |  | 0.4<br><sub>-,1,-,0,-</sub> |  | 0.4<br><sub>-,0,-,1,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.1 |
| Tyler Bilodeau | 58% | 5.8<br><sub>-,5,1,5,-</sub> | 2.8<br><sub>-,3,0,0,-</sub> |  | 1.3<br><sub>-,2,0,2,-</sub> |  | 0.4<br><sub>-,0,0,0,-</sub> |  | 0.2<br><sub>-,1,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.5 |

</details>


### SAS @ TOR
Out: Trayce Jackson-Davis (TOR), Kawhi Leonard (TOR), De'Aaron Fox (SAS), Tobias Harris (SAS), Keldon Johnson (SAS), Luke Kornet (SAS)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.3–111.5 | SAS 44% | 2.27 / 1.79 | TOR -2.5 | 220.5 | TOR -3.5 covers 47%; o217.5 57% |
| Expected (weighted by chance each plays) | 110.1–109.5 | SAS 52% | 1.91 / 2.10 | TOR +1.5 | 219.5 | TOR -3.5 covers 38%; o217.5 54% |
| if Jamison Battle plays | 109.4–112.2 | SAS 42% | 2.36 / 1.74 | TOR -3.5 | 221.5 | TOR -3.5 covers 49%; o217.5 59% |
| if Collin Murray-Boyles plays | 109.3–112.1 | SAS 42% | 2.36 / 1.74 | TOR -3.5 | 221.5 | TOR -3.5 covers 49%; o217.5 58% |
| if Victor Wembanyama plays | 109.4–107.7 | SAS 55% | 1.83 / 2.21 | TOR +2.5 | 217.5 | TOR -3.5 covers 36%; o217.5 49% |
| if Dylan Harper plays | 109.9–111.0 | SAS 47% | 2.13 / 1.89 | TOR -1.5 | 220.5 | TOR -3.5 covers 44%; o217.5 57% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamison Battle (TOR) | Questionable | 55% | 24.0 | 9.9 | 3.9 | 1.0 | 1.7 | 0.5 | 0.1 | 0.6 | 14.8 | full tables below |
| Collin Murray-Boyles (TOR) | Questionable | 55% | 22.2 | 9.9 | 5.2 | 1.6 | 0.4 | 1.0 | 0.8 | 1.2 | 16.6 | full tables below |
| Victor Wembanyama (SAS) | Questionable | 55% | 35.1 | 34.7 | 12.7 | 3.7 | 2.4 | 1.3 | 2.7 | 3.2 | 51.1 | full tables below |
| Dylan Harper (SAS) | Questionable | 55% | 30.8 | 21.4 | 5.1 | 4.3 | 1.1 | 1.0 | 0.3 | 2.6 | 30.8 | full tables below |

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle | 99% | 33.8<br><sub>34,32,36,40,36</sub> | 25.1<br><sub>14,20,15,17,23</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>9,4,5,6,6</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 7.8<br><sub>4,4,5,6,14</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>3,2,3,1,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.3 | 3.9 | 38.9 |
| Devin Vassell | 99% | 33.4<br><sub>32,35,32,38,36</sub> | 19.3<br><sub>7,16,13,12,16</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 4.3<br><sub>2,3,6,5,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 3.8<br><sub>2,5,3,1,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.3<br><sub>1,3,3,2,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.4 | 0.5 | 1.6 | 27.4 |
| Julian Champagnie | 99% | 32.0<br><sub>21,32,30,30,32</sub> | 15.4<br><sub>6,6,5,2,6</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 5.5<br><sub>2,7,5,4,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>2,2,3,0,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>2,2,1,0,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.5 | 1.4 | 23.1 |
| Carter Bryant | 98% | 31.9<br><sub>14,17,22,31,26</sub> | 11.7<br><sub>0,0,7,6,5</sub> |  | 5.5<br><sub>0,2,3,6,3</sub> |  | 2.2<br><sub>0,1,0,2,3</sub> |  | 1.6<br><sub>0,0,1,1,1</sub> |  | 0.7 | 0.7 | 1.6 | 19.4 |
| Harrison Barnes | 88% | 26.3<br><sub>-,11,14,19,13</sub> | 11.2<br><sub>-,0,0,4,4</sub> |  | 3.0<br><sub>-,2,2,2,2</sub> |  | 1.8<br><sub>-,3,0,1,1</sub> |  | 1.4<br><sub>-,0,0,0,1</sub> |  | 0.6 | 0.2 | 1.1 | 15.9 |
| Jordan McLaughlin | 88% | 24.8<br><sub>-,11,6,15,15</sub> | 9.0<br><sub>-,8,0,1,5</sub> |  | 3.0<br><sub>-,1,1,2,1</sub> |  | 3.4<br><sub>-,0,0,3,4</sub> |  | 0.9<br><sub>-,2,0,0,1</sub> |  | 1.5 | 0.2 | 1.4 | 15.4 |
| Tarris Reed Jr. | 71% | 22.3<br><sub>-,11,9,3,18</sub> | 8.6<br><sub>-,0,0,0,8</sub> |  | 8.1<br><sub>-,6,2,1,4</sub> |  | 1.1<br><sub>-,0,0,0,0</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.6 | 0.8 | 1.5 | 17.7 |
| Ja'Kobi Gillespie | 64% | 20.8<br><sub>-,-,-,24,11</sub> | 7.9<br><sub>-,-,-,17,0</sub> |  | 2.0<br><sub>-,-,-,1,1</sub> |  | 2.4<br><sub>-,-,-,2,2</sub> |  | 1.3<br><sub>-,-,-,5,0</sub> |  | 1.0 | 0.2 | 0.7 | 12.3 |
| David Jones Garcia | 38% | 17.1<br><sub>-,1,-,-,-</sub> | 7.8<br><sub>-,0,-,-,-</sub> |  | 3.0<br><sub>-,2,-,-,-</sub> |  | 1.9<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.9 | 0.2 | 1.2 | 12.7 |
| Maliq Brown | 47% | 14.2<br><sub>-,-,-,-,-</sub> | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.5 | 0.6 | 3.9 |

</details>

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scottie Barnes | 91% | 37.8<br><sub>-,39,38,35,36</sub> | 26.6<br><sub>-,54,27,24,29</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 7.7<br><sub>-,7,6,14,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 7.1<br><sub>-,7,11,6,6</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.0<br><sub>-,1,0,0,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.6 | 1.2 | 2.9 | 41.4 |
| RJ Barrett | 99% | 35.1<br><sub>-,-,23,29,-</sub> | 21.4<br><sub>-,-,17,16,-</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 6.3<br><sub>-,-,3,2,-</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>-,-,3,5,-</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>-,-,2,2,-</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.3 | 2.2 | 32.0 |
| Immanuel Quickley | 98% | 34.5<br><sub>-,32,35,33,32</sub> | 18.0<br><sub>-,8,16,12,17</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>-,4,7,5,5</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 7.3<br><sub>-,10,11,11,2</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>-,1,3,1,0</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.1 | 1.6 | 29.6 |
| Ja'Kobe Walter | 99% | 33.0<br><sub>20,30,33,36,30</sub> | 11.3<br><sub>8,5,5,21,2</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>2,4,3,6,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>0,1,3,1,2</sub> |  | 1.9<br><sub>1,1,1,3,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.2 | 0.9 | 17.1 |
| Jakob Poeltl | 98% | 30.0<br><sub>30,34,23,33,29</sub> | 12.2<br><sub>16,18,10,14,10</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 8.7<br><sub>10,10,9,13,1</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>5,2,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.9 | 1.4 | 23.2 |
| Jamal Shead | 99% | 23.7<br><sub>37,26,21,20,18</sub> | 8.5<br><sub>23,3,10,9,3</sub> |  | 1.9<br><sub>1,3,2,1,0</sub> |  | 5.1<br><sub>9,8,4,3,0</sub> |  | 1.0<br><sub>2,0,1,1,1</sub> |  | 0.8 | 0.2 | 1.4 | 15.5 |
| Allen Graves | 99% | 21.3<br><sub>37,20,16,13,15</sub> | 6.7<br><sub>25,0,2,0,7</sub> |  | 4.0<br><sub>8,4,3,3,2</sub> |  | 0.9<br><sub>3,0,1,0,0</sub> |  | 0.8<br><sub>3,0,0,0,1</sub> |  | 0.8 | 0.3 | 0.6 | 11.6 |
| Alijah Martin | 91% | 15.2<br><sub>32,19,5,17,16</sub> | 5.1<br><sub>12,9,5,5,3</sub> |  | 2.1<br><sub>3,1,1,4,3</sub> |  | 0.9<br><sub>3,1,0,1,1</sub> |  | 0.5<br><sub>0,0,1,1,1</sub> |  | 0.6 | 0.2 | 0.7 | 8.2 |
| Malachi Smith | 34% | 13.8<br><sub>16,-,-,-,15</sub> | 4.6<br><sub>10,-,-,-,8</sub> |  | 2.1<br><sub>3,-,-,-,2</sub> |  | 1.6<br><sub>0,-,-,-,1</sub> |  | 0.5<br><sub>0,-,-,-,2</sub> |  | 0.5 | 0.2 | 0.5 | 8.4 |
| Kyle Anderson | 48% | 11.4<br><sub>10,-,-,-,5</sub> | 3.4<br><sub>2,-,-,-,2</sub> |  | 2.2<br><sub>3,-,-,-,1</sub> |  | 1.9<br><sub>3,-,-,-,1</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.5 | 0.3 | 0.5 | 7.5 |
| Nate Bittle | 64% | 11.0<br><sub>9,-,-,7,11</sub> | 3.4<br><sub>0,-,-,2,3</sub> |  | 1.9<br><sub>0,-,-,1,0</sub> |  | 0.7<br><sub>0,-,-,0,1</sub> |  | 0.3<br><sub>0,-,-,0,1</sub> |  | 0.3 | 0.4 | 0.6 | 6.0 |

</details>

<details><summary>if Victor Wembanyama plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle (SAS) | 99% | 35.5<br><sub>34,32,36,40,36</sub> | 21.7<br><sub>14,20,15,17,23</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>9,4,5,6,6</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 7.6<br><sub>4,4,5,6,14</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>3,2,3,1,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.3 | 3.7 | 35.0 |
| Devin Vassell (SAS) | 99% | 35.2<br><sub>32,35,32,38,36</sub> | 16.0<br><sub>7,16,13,12,16</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 4.3<br><sub>2,3,6,5,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 3.3<br><sub>2,5,3,1,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.4<br><sub>1,3,3,2,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.4 | 0.5 | 1.4 | 23.5 |
| Victor Wembanyama (SAS) | 100% | 35.1<br><sub>36,35,39,39,31</sub> | 34.7<br><sub>40,35,30,46,39</sub> | 31.5 · – | 12.7<br><sub>6,14,14,15,12</sub> | 11.5 | 3.7<br><sub>2,1,1,8,1</sub> | 2.5 | 2.4<br><sub>3,4,2,2,2</sub> | 1.5 | 1.3 | 2.7 | 3.2 | 51.1 |
| Julian Champagnie (SAS) | 99% | 33.1<br><sub>21,32,30,30,32</sub> | 11.7<br><sub>6,6,5,2,6</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>2,7,5,4,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.0<br><sub>2,2,3,0,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>2,2,1,0,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.5 | 1.1 | 19.0 |
| Carter Bryant (SAS) | 98% | 28.8<br><sub>14,17,22,31,26</sub> | 8.1<br><sub>0,0,7,6,5</sub> |  | 4.8<br><sub>0,2,3,6,3</sub> |  | 1.8<br><sub>0,1,0,2,3</sub> |  | 1.2<br><sub>0,0,1,1,1</sub> |  | 0.6 | 0.6 | 1.1 | 14.7 |
| Harrison Barnes (SAS) | 88% | 21.5<br><sub>-,11,14,19,13</sub> | 7.2<br><sub>-,0,0,4,4</sub> |  | 2.5<br><sub>-,2,2,2,2</sub> |  | 1.3<br><sub>-,3,0,1,1</sub> |  | 0.9<br><sub>-,0,0,0,1</sub> |  | 0.5 | 0.2 | 0.7 | 11.1 |
| Jordan McLaughlin (SAS) | 88% | 19.1<br><sub>-,11,6,15,15</sub> | 5.6<br><sub>-,8,0,1,5</sub> |  | 2.3<br><sub>-,1,1,2,1</sub> |  | 2.5<br><sub>-,0,0,3,4</sub> |  | 0.5<br><sub>-,2,0,0,1</sub> |  | 1.1 | 0.2 | 0.8 | 10.5 |
| Ja'Kobi Gillespie (SAS) | 64% | 15.9<br><sub>-,-,-,24,11</sub> | 4.7<br><sub>-,-,-,17,0</sub> |  | 1.5<br><sub>-,-,-,1,1</sub> |  | 1.8<br><sub>-,-,-,2,2</sub> |  | 0.8<br><sub>-,-,-,5,0</sub> |  | 0.8 | 0.1 | 0.4 | 7.9 |
| Tarris Reed Jr. (SAS) | 71% | 15.2<br><sub>-,11,9,3,18</sub> | 4.1<br><sub>-,0,0,0,8</sub> |  | 5.2<br><sub>-,6,2,1,4</sub> |  | 0.7<br><sub>-,0,0,0,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.6 | 0.8 | 10.0 |
| Maliq Brown (SAS) | 47% | 9.6<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 2.7 |
| David Jones Garcia (SAS) | 38% | 8.9<br><sub>-,1,-,-,-</sub> | 3.2<br><sub>-,0,-,-,-</sub> |  | 1.6<br><sub>-,2,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 5.8 |
| Scottie Barnes (TOR) | 91% | 37.8<br><sub>-,39,38,35,36</sub> | 26.2<br><sub>-,54,27,24,29</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 7.7<br><sub>-,7,6,14,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 7.0<br><sub>-,7,11,6,6</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.0<br><sub>-,1,0,0,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.6 | 1.2 | 2.8 | 41.0 |
| RJ Barrett (TOR) | 99% | 35.1<br><sub>-,-,23,29,-</sub> | 20.9<br><sub>-,-,17,16,-</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 6.3<br><sub>-,-,3,2,-</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 4.4<br><sub>-,-,3,5,-</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>-,-,2,2,-</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.3 | 2.2 | 31.6 |
| Immanuel Quickley (TOR) | 98% | 34.5<br><sub>-,32,35,33,32</sub> | 17.7<br><sub>-,8,16,12,17</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>-,4,7,5,5</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 7.3<br><sub>-,10,11,11,2</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>-,1,3,1,0</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.1 | 1.6 | 29.3 |
| Ja'Kobe Walter (TOR) | 99% | 33.0<br><sub>20,30,33,36,30</sub> | 11.1<br><sub>8,5,5,21,2</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>2,4,3,6,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>0,1,3,1,2</sub> |  | 1.9<br><sub>1,1,1,3,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.2 | 0.9 | 16.9 |
| Jakob Poeltl (TOR) | 98% | 30.0<br><sub>30,34,23,33,29</sub> | 12.0<br><sub>16,18,10,14,10</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 8.7<br><sub>10,10,9,13,1</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>5,2,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.9 | 1.4 | 22.9 |
| Jamal Shead (TOR) | 99% | 23.7<br><sub>37,26,21,20,18</sub> | 8.3<br><sub>23,3,10,9,3</sub> |  | 1.9<br><sub>1,3,2,1,0</sub> |  | 5.0<br><sub>9,8,4,3,0</sub> |  | 1.0<br><sub>2,0,1,1,1</sub> |  | 0.8 | 0.2 | 1.4 | 15.2 |
| Allen Graves (TOR) | 99% | 21.3<br><sub>37,20,16,13,15</sub> | 6.6<br><sub>25,0,2,0,7</sub> |  | 4.1<br><sub>8,4,3,3,2</sub> |  | 0.9<br><sub>3,0,1,0,0</sub> |  | 0.8<br><sub>3,0,0,0,1</sub> |  | 0.8 | 0.3 | 0.6 | 11.6 |
| Alijah Martin (TOR) | 91% | 15.2<br><sub>32,19,5,17,16</sub> | 5.1<br><sub>12,9,5,5,3</sub> |  | 2.2<br><sub>3,1,1,4,3</sub> |  | 0.9<br><sub>3,1,0,1,1</sub> |  | 0.5<br><sub>0,0,1,1,1</sub> |  | 0.6 | 0.2 | 0.7 | 8.1 |
| Malachi Smith (TOR) | 34% | 13.7<br><sub>16,-,-,-,15</sub> | 4.6<br><sub>10,-,-,-,8</sub> |  | 2.1<br><sub>3,-,-,-,2</sub> |  | 1.6<br><sub>0,-,-,-,1</sub> |  | 0.4<br><sub>0,-,-,-,2</sub> |  | 0.5 | 0.1 | 0.4 | 8.3 |
| Kyle Anderson (TOR) | 48% | 11.5<br><sub>10,-,-,-,5</sub> | 3.4<br><sub>2,-,-,-,2</sub> |  | 2.2<br><sub>3,-,-,-,1</sub> |  | 1.9<br><sub>3,-,-,-,1</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.5 | 0.3 | 0.5 | 7.4 |
| Nate Bittle (TOR) | 64% | 11.1<br><sub>9,-,-,7,11</sub> | 3.3<br><sub>0,-,-,2,3</sub> |  | 1.9<br><sub>0,-,-,1,0</sub> |  | 0.6<br><sub>0,-,-,0,1</sub> |  | 0.3<br><sub>0,-,-,0,1</sub> |  | 0.3 | 0.5 | 0.6 | 5.8 |

</details>

<details><summary>if Jamison Battle plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle (SAS) | 99% | 33.8<br><sub>34,32,36,40,36</sub> | 25.1<br><sub>14,20,15,17,23</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>9,4,5,6,6</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 7.8<br><sub>4,4,5,6,14</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>3,2,3,1,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.3 | 3.9 | 38.9 |
| Devin Vassell (SAS) | 99% | 33.4<br><sub>32,35,32,38,36</sub> | 19.3<br><sub>7,16,13,12,16</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 4.3<br><sub>2,3,6,5,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 3.8<br><sub>2,5,3,1,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.4<br><sub>1,3,3,2,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.4 | 0.5 | 1.7 | 27.4 |
| Julian Champagnie (SAS) | 99% | 32.0<br><sub>21,32,30,30,32</sub> | 15.3<br><sub>6,6,5,2,6</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 5.5<br><sub>2,7,5,4,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>2,2,3,0,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>2,2,1,0,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.5 | 1.4 | 23.0 |
| Carter Bryant (SAS) | 98% | 31.9<br><sub>14,17,22,31,26</sub> | 11.7<br><sub>0,0,7,6,5</sub> |  | 5.5<br><sub>0,2,3,6,3</sub> |  | 2.2<br><sub>0,1,0,2,3</sub> |  | 1.6<br><sub>0,0,1,1,1</sub> |  | 0.7 | 0.7 | 1.6 | 19.4 |
| Harrison Barnes (SAS) | 88% | 26.3<br><sub>-,11,14,19,13</sub> | 11.2<br><sub>-,0,0,4,4</sub> |  | 3.1<br><sub>-,2,2,2,2</sub> |  | 1.7<br><sub>-,3,0,1,1</sub> |  | 1.4<br><sub>-,0,0,0,1</sub> |  | 0.6 | 0.2 | 1.1 | 16.0 |
| Jordan McLaughlin (SAS) | 88% | 24.8<br><sub>-,11,6,15,15</sub> | 9.0<br><sub>-,8,0,1,5</sub> |  | 3.0<br><sub>-,1,1,2,1</sub> |  | 3.4<br><sub>-,0,0,3,4</sub> |  | 0.9<br><sub>-,2,0,0,1</sub> |  | 1.5 | 0.2 | 1.4 | 15.4 |
| Tarris Reed Jr. (SAS) | 71% | 22.4<br><sub>-,11,9,3,18</sub> | 8.6<br><sub>-,0,0,0,8</sub> |  | 8.1<br><sub>-,6,2,1,4</sub> |  | 1.1<br><sub>-,0,0,0,0</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.6 | 0.8 | 1.5 | 17.8 |
| Ja'Kobi Gillespie (SAS) | 64% | 20.8<br><sub>-,-,-,24,11</sub> | 7.9<br><sub>-,-,-,17,0</sub> |  | 2.1<br><sub>-,-,-,1,1</sub> |  | 2.4<br><sub>-,-,-,2,2</sub> |  | 1.3<br><sub>-,-,-,5,0</sub> |  | 1.0 | 0.2 | 0.7 | 12.4 |
| David Jones Garcia (SAS) | 38% | 17.1<br><sub>-,1,-,-,-</sub> | 7.8<br><sub>-,0,-,-,-</sub> |  | 3.0<br><sub>-,2,-,-,-</sub> |  | 1.9<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.9 | 0.2 | 1.1 | 12.6 |
| Maliq Brown (SAS) | 47% | 14.2<br><sub>-,-,-,-,-</sub> | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.5 | 0.6 | 3.9 |
| Scottie Barnes (TOR) | 91% | 36.2<br><sub>-,39,38,35,36</sub> | 25.5<br><sub>-,54,27,24,29</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>-,7,6,14,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 6.8<br><sub>-,7,11,6,6</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 0.9<br><sub>-,1,0,0,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.5 | 1.1 | 2.8 | 39.8 |
| RJ Barrett (TOR) | 99% | 33.8<br><sub>-,-,23,29,-</sub> | 20.4<br><sub>-,-,17,16,-</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 6.1<br><sub>-,-,3,2,-</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>-,-,3,5,-</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>-,-,2,2,-</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.7 | 0.3 | 2.1 | 30.8 |
| Immanuel Quickley (TOR) | 98% | 33.1<br><sub>-,32,35,33,32</sub> | 16.9<br><sub>-,8,16,12,17</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>-,4,7,5,5</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 7.1<br><sub>-,10,11,11,2</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>-,1,3,1,0</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.1 | 1.5 | 28.2 |
| Ja'Kobe Walter (TOR) | 99% | 31.4<br><sub>20,30,33,36,30</sub> | 10.6<br><sub>8,5,5,21,2</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>2,4,3,6,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>0,1,3,1,2</sub> |  | 1.8<br><sub>1,1,1,3,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.2 | 0.8 | 16.2 |
| Jakob Poeltl (TOR) | 98% | 28.5<br><sub>30,34,23,33,29</sub> | 11.6<br><sub>16,18,10,14,10</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 8.3<br><sub>10,10,9,13,1</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>5,2,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.8 | 1.3 | 22.1 |
| Jamison Battle (TOR) | 100% | 24.0<br><sub>31,25,22,17,30</sub> | 9.9<br><sub>10,14,23,7,15</sub> |  | 3.9<br><sub>7,5,2,4,11</sub> |  | 1.0<br><sub>0,2,0,1,2</sub> |  | 1.7<br><sub>2,3,7,1,2</sub> |  | 0.5 | 0.1 | 0.6 | 14.8 |
| Jamal Shead (TOR) | 99% | 21.2<br><sub>37,26,21,20,18</sub> | 7.5<br><sub>23,3,10,9,3</sub> |  | 1.6<br><sub>1,3,2,1,0</sub> |  | 4.7<br><sub>9,8,4,3,0</sub> |  | 0.9<br><sub>2,0,1,1,1</sub> |  | 0.8 | 0.2 | 1.3 | 13.8 |
| Allen Graves (TOR) | 99% | 18.3<br><sub>37,20,16,13,15</sub> | 5.8<br><sub>25,0,2,0,7</sub> |  | 3.5<br><sub>8,4,3,3,2</sub> |  | 0.8<br><sub>3,0,1,0,0</sub> |  | 0.6<br><sub>3,0,0,0,1</sub> |  | 0.7 | 0.2 | 0.5 | 10.0 |
| Alijah Martin (TOR) | 91% | 13.9<br><sub>32,19,5,17,16</sub> | 4.8<br><sub>12,9,5,5,3</sub> |  | 1.9<br><sub>3,1,1,4,3</sub> |  | 0.8<br><sub>3,1,0,1,1</sub> |  | 0.4<br><sub>0,0,1,1,1</sub> |  | 0.5 | 0.2 | 0.7 | 7.6 |
| Malachi Smith (TOR) | 34% | 12.4<br><sub>16,-,-,-,15</sub> | 4.3<br><sub>10,-,-,-,8</sub> |  | 1.9<br><sub>3,-,-,-,2</sub> |  | 1.5<br><sub>0,-,-,-,1</sub> |  | 0.4<br><sub>0,-,-,-,2</sub> |  | 0.4 | 0.1 | 0.4 | 7.7 |
| Nate Bittle (TOR) | 64% | 9.1<br><sub>9,-,-,7,11</sub> | 2.9<br><sub>0,-,-,2,3</sub> |  | 1.6<br><sub>0,-,-,1,0</sub> |  | 0.6<br><sub>0,-,-,0,1</sub> |  | 0.2<br><sub>0,-,-,0,1</sub> |  | 0.3 | 0.4 | 0.5 | 5.0 |
| Kyle Anderson (TOR) | 48% | 7.9<br><sub>10,-,-,-,5</sub> | 2.4<br><sub>2,-,-,-,2</sub> |  | 1.5<br><sub>3,-,-,-,1</sub> |  | 1.4<br><sub>3,-,-,-,1</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 5.3 |

</details>

<details><summary>if Dylan Harper plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle (SAS) | 99% | 34.7<br><sub>34,32,36,40,36</sub> | 23.4<br><sub>14,20,15,17,23</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>9,4,5,6,6</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>4,4,5,6,14</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>3,2,3,1,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.3 | 3.7 | 36.4 |
| Devin Vassell (SAS) | 99% | 34.2<br><sub>32,35,32,38,36</sub> | 17.6<br><sub>7,16,13,12,16</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 4.3<br><sub>2,3,6,5,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 3.2<br><sub>2,5,3,1,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.4<br><sub>1,3,3,2,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.4 | 0.5 | 1.5 | 25.1 |
| Julian Champagnie (SAS) | 99% | 33.2<br><sub>21,32,30,30,32</sub> | 13.6<br><sub>6,6,5,2,6</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 5.5<br><sub>2,7,5,4,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.0<br><sub>2,2,3,0,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>2,2,1,0,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.5 | 1.2 | 21.1 |
| Dylan Harper (SAS) | 100% | 30.8<br><sub>36,8,32,-,-</sub> | 21.4<br><sub>31,5,11,-,-</sub> | 19.5 · – | 5.1<br><sub>3,1,4,-,-</sub> | 4.5 | 4.3<br><sub>4,0,7,-,-</sub> | 4.5 | 1.1<br><sub>2,0,0,-,-</sub> | 0.5 | 1.0 | 0.3 | 2.6 | 30.8 |
| Carter Bryant (SAS) | 98% | 30.2<br><sub>14,17,22,31,26</sub> | 9.8<br><sub>0,0,7,6,5</sub> |  | 5.1<br><sub>0,2,3,6,3</sub> |  | 1.9<br><sub>0,1,0,2,3</sub> |  | 1.4<br><sub>0,0,1,1,1</sub> |  | 0.6 | 0.7 | 1.2 | 16.8 |
| Harrison Barnes (SAS) | 88% | 22.6<br><sub>-,11,14,19,13</sub> | 8.7<br><sub>-,0,0,4,4</sub> |  | 2.6<br><sub>-,2,2,2,2</sub> |  | 1.4<br><sub>-,3,0,1,1</sub> |  | 1.0<br><sub>-,0,0,0,1</sub> |  | 0.5 | 0.2 | 0.8 | 12.7 |
| Jordan McLaughlin (SAS) | 88% | 19.1<br><sub>-,11,6,15,15</sub> | 6.2<br><sub>-,8,0,1,5</sub> |  | 2.4<br><sub>-,1,1,2,1</sub> |  | 2.5<br><sub>-,0,0,3,4</sub> |  | 0.6<br><sub>-,2,0,0,1</sub> |  | 1.1 | 0.2 | 0.8 | 11.0 |
| Tarris Reed Jr. (SAS) | 71% | 16.3<br><sub>-,11,9,3,18</sub> | 5.6<br><sub>-,0,0,0,8</sub> |  | 5.8<br><sub>-,6,2,1,4</sub> |  | 0.7<br><sub>-,0,0,0,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.6 | 0.9 | 12.2 |
| Ja'Kobi Gillespie (SAS) | 64% | 16.0<br><sub>-,-,-,24,11</sub> | 5.5<br><sub>-,-,-,17,0</sub> |  | 1.6<br><sub>-,-,-,1,1</sub> |  | 1.6<br><sub>-,-,-,2,2</sub> |  | 0.9<br><sub>-,-,-,5,0</sub> |  | 0.7 | 0.1 | 0.5 | 8.7 |
| David Jones Garcia (SAS) | 38% | 11.2<br><sub>-,1,-,-,-</sub> | 4.5<br><sub>-,0,-,-,-</sub> |  | 2.0<br><sub>-,2,-,-,-</sub> |  | 1.3<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.6 | 0.2 | 0.7 | 7.8 |
| Maliq Brown (SAS) | 47% | 11.0<br><sub>-,-,-,-,-</sub> | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 3.2 |
| Scottie Barnes (TOR) | 91% | 37.8<br><sub>-,39,38,35,36</sub> | 26.4<br><sub>-,54,27,24,29</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 7.7<br><sub>-,7,6,14,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 7.0<br><sub>-,7,11,6,6</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.0<br><sub>-,1,0,0,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.6 | 1.2 | 2.8 | 41.2 |
| RJ Barrett (TOR) | 99% | 35.1<br><sub>-,-,23,29,-</sub> | 21.4<br><sub>-,-,17,16,-</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 6.3<br><sub>-,-,3,2,-</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 4.4<br><sub>-,-,3,5,-</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>-,-,2,2,-</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.3 | 2.2 | 32.0 |
| Immanuel Quickley (TOR) | 98% | 34.5<br><sub>-,32,35,33,32</sub> | 17.9<br><sub>-,8,16,12,17</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>-,4,7,5,5</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 7.3<br><sub>-,10,11,11,2</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>-,1,3,1,0</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.1 | 1.6 | 29.6 |
| Ja'Kobe Walter (TOR) | 99% | 33.0<br><sub>20,30,33,36,30</sub> | 11.2<br><sub>8,5,5,21,2</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>2,4,3,6,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>0,1,3,1,2</sub> |  | 1.9<br><sub>1,1,1,3,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.2 | 0.9 | 17.1 |
| Jakob Poeltl (TOR) | 98% | 29.9<br><sub>30,34,23,33,29</sub> | 12.1<br><sub>16,18,10,14,10</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 8.7<br><sub>10,10,9,13,1</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>5,2,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.9 | 1.4 | 23.1 |
| Jamal Shead (TOR) | 99% | 23.7<br><sub>37,26,21,20,18</sub> | 8.5<br><sub>23,3,10,9,3</sub> |  | 1.9<br><sub>1,3,2,1,0</sub> |  | 5.1<br><sub>9,8,4,3,0</sub> |  | 1.0<br><sub>2,0,1,1,1</sub> |  | 0.8 | 0.2 | 1.4 | 15.5 |
| Allen Graves (TOR) | 99% | 21.3<br><sub>37,20,16,13,15</sub> | 6.7<br><sub>25,0,2,0,7</sub> |  | 4.0<br><sub>8,4,3,3,2</sub> |  | 0.9<br><sub>3,0,1,0,0</sub> |  | 0.8<br><sub>3,0,0,0,1</sub> |  | 0.8 | 0.3 | 0.6 | 11.6 |
| Alijah Martin (TOR) | 91% | 15.1<br><sub>32,19,5,17,16</sub> | 5.2<br><sub>12,9,5,5,3</sub> |  | 2.1<br><sub>3,1,1,4,3</sub> |  | 0.9<br><sub>3,1,0,1,1</sub> |  | 0.5<br><sub>0,0,1,1,1</sub> |  | 0.5 | 0.2 | 0.7 | 8.2 |
| Malachi Smith (TOR) | 34% | 13.7<br><sub>16,-,-,-,15</sub> | 4.7<br><sub>10,-,-,-,8</sub> |  | 2.1<br><sub>3,-,-,-,2</sub> |  | 1.6<br><sub>0,-,-,-,1</sub> |  | 0.5<br><sub>0,-,-,-,2</sub> |  | 0.4 | 0.1 | 0.4 | 8.3 |
| Kyle Anderson (TOR) | 48% | 11.5<br><sub>10,-,-,-,5</sub> | 3.4<br><sub>2,-,-,-,2</sub> |  | 2.2<br><sub>3,-,-,-,1</sub> |  | 1.9<br><sub>3,-,-,-,1</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.5 | 0.3 | 0.5 | 7.5 |
| Nate Bittle (TOR) | 64% | 11.1<br><sub>9,-,-,7,11</sub> | 3.4<br><sub>0,-,-,2,3</sub> |  | 1.9<br><sub>0,-,-,1,0</sub> |  | 0.6<br><sub>0,-,-,0,1</sub> |  | 0.3<br><sub>0,-,-,0,1</sub> |  | 0.3 | 0.5 | 0.6 | 5.9 |

</details>

<details><summary>if Collin Murray-Boyles plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle (SAS) | 99% | 33.8<br><sub>34,32,36,40,36</sub> | 25.1<br><sub>14,20,15,17,23</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>9,4,5,6,6</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 7.8<br><sub>4,4,5,6,14</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>3,2,3,1,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.3 | 3.9 | 38.9 |
| Devin Vassell (SAS) | 99% | 33.3<br><sub>32,35,32,38,36</sub> | 19.2<br><sub>7,16,13,12,16</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 4.3<br><sub>2,3,6,5,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 3.8<br><sub>2,5,3,1,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.3<br><sub>1,3,3,2,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.4 | 0.5 | 1.7 | 27.3 |
| Julian Champagnie (SAS) | 99% | 32.0<br><sub>21,32,30,30,32</sub> | 15.3<br><sub>6,6,5,2,6</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 5.5<br><sub>2,7,5,4,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>2,2,3,0,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>2,2,1,0,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.5 | 1.4 | 23.0 |
| Carter Bryant (SAS) | 98% | 31.9<br><sub>14,17,22,31,26</sub> | 11.7<br><sub>0,0,7,6,5</sub> |  | 5.5<br><sub>0,2,3,6,3</sub> |  | 2.2<br><sub>0,1,0,2,3</sub> |  | 1.6<br><sub>0,0,1,1,1</sub> |  | 0.7 | 0.7 | 1.6 | 19.4 |
| Harrison Barnes (SAS) | 88% | 26.3<br><sub>-,11,14,19,13</sub> | 11.2<br><sub>-,0,0,4,4</sub> |  | 3.0<br><sub>-,2,2,2,2</sub> |  | 1.7<br><sub>-,3,0,1,1</sub> |  | 1.4<br><sub>-,0,0,0,1</sub> |  | 0.6 | 0.2 | 1.1 | 15.9 |
| Jordan McLaughlin (SAS) | 88% | 24.8<br><sub>-,11,6,15,15</sub> | 9.0<br><sub>-,8,0,1,5</sub> |  | 3.0<br><sub>-,1,1,2,1</sub> |  | 3.4<br><sub>-,0,0,3,4</sub> |  | 0.9<br><sub>-,2,0,0,1</sub> |  | 1.5 | 0.2 | 1.4 | 15.4 |
| Tarris Reed Jr. (SAS) | 71% | 22.4<br><sub>-,11,9,3,18</sub> | 8.6<br><sub>-,0,0,0,8</sub> |  | 8.2<br><sub>-,6,2,1,4</sub> |  | 1.1<br><sub>-,0,0,0,0</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.5 | 0.8 | 1.5 | 17.8 |
| Ja'Kobi Gillespie (SAS) | 64% | 20.6<br><sub>-,-,-,24,11</sub> | 7.9<br><sub>-,-,-,17,0</sub> |  | 2.0<br><sub>-,-,-,1,1</sub> |  | 2.4<br><sub>-,-,-,2,2</sub> |  | 1.3<br><sub>-,-,-,5,0</sub> |  | 1.0 | 0.2 | 0.7 | 12.3 |
| David Jones Garcia (SAS) | 38% | 17.1<br><sub>-,1,-,-,-</sub> | 7.7<br><sub>-,0,-,-,-</sub> |  | 3.0<br><sub>-,2,-,-,-</sub> |  | 1.9<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.9 | 0.2 | 1.2 | 12.5 |
| Maliq Brown (SAS) | 47% | 14.1<br><sub>-,-,-,-,-</sub> | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.5 | 0.6 | 3.8 |
| Scottie Barnes (TOR) | 91% | 36.3<br><sub>-,39,38,35,36</sub> | 25.4<br><sub>-,54,27,24,29</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>-,7,6,14,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 6.8<br><sub>-,7,11,6,6</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 0.9<br><sub>-,1,0,0,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.5 | 1.1 | 2.7 | 39.6 |
| RJ Barrett (TOR) | 99% | 34.0<br><sub>-,-,23,29,-</sub> | 20.3<br><sub>-,-,17,16,-</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 6.1<br><sub>-,-,3,2,-</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>-,-,3,5,-</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>-,-,2,2,-</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.7 | 0.3 | 2.1 | 30.7 |
| Immanuel Quickley (TOR) | 98% | 33.2<br><sub>-,32,35,33,32</sub> | 16.9<br><sub>-,8,16,12,17</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>-,4,7,5,5</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 7.0<br><sub>-,10,11,11,2</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>-,1,3,1,0</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.1 | 1.5 | 28.1 |
| Ja'Kobe Walter (TOR) | 99% | 31.3<br><sub>20,30,33,36,30</sub> | 10.6<br><sub>8,5,5,21,2</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>2,4,3,6,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>0,1,3,1,2</sub> |  | 1.7<br><sub>1,1,1,3,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.2 | 0.8 | 16.2 |
| Jakob Poeltl (TOR) | 98% | 28.5<br><sub>30,34,23,33,29</sub> | 11.6<br><sub>16,18,10,14,10</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 8.2<br><sub>10,10,9,13,1</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>5,2,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.9 | 1.3 | 22.1 |
| Collin Murray-Boyles (TOR) | 100% | 22.2<br><sub>-,14,25,-,-</sub> | 9.9<br><sub>-,6,15,-,-</sub> |  | 5.2<br><sub>-,4,5,-,-</sub> |  | 1.6<br><sub>-,2,1,-,-</sub> |  | 0.4<br><sub>-,1,1,-,-</sub> |  | 1.0 | 0.8 | 1.2 | 16.6 |
| Jamal Shead (TOR) | 99% | 21.2<br><sub>37,26,21,20,18</sub> | 7.4<br><sub>23,3,10,9,3</sub> |  | 1.6<br><sub>1,3,2,1,0</sub> |  | 4.6<br><sub>9,8,4,3,0</sub> |  | 0.8<br><sub>2,0,1,1,1</sub> |  | 0.8 | 0.2 | 1.3 | 13.7 |
| Allen Graves (TOR) | 99% | 18.3<br><sub>37,20,16,13,15</sub> | 5.8<br><sub>25,0,2,0,7</sub> |  | 3.5<br><sub>8,4,3,3,2</sub> |  | 0.8<br><sub>3,0,1,0,0</sub> |  | 0.7<br><sub>3,0,0,0,1</sub> |  | 0.6 | 0.2 | 0.5 | 10.0 |
| Alijah Martin (TOR) | 91% | 13.8<br><sub>32,19,5,17,16</sub> | 4.8<br><sub>12,9,5,5,3</sub> |  | 1.9<br><sub>3,1,1,4,3</sub> |  | 0.8<br><sub>3,1,0,1,1</sub> |  | 0.4<br><sub>0,0,1,1,1</sub> |  | 0.5 | 0.1 | 0.7 | 7.5 |
| Malachi Smith (TOR) | 34% | 12.3<br><sub>16,-,-,-,15</sub> | 4.2<br><sub>10,-,-,-,8</sub> |  | 1.9<br><sub>3,-,-,-,2</sub> |  | 1.5<br><sub>0,-,-,-,1</sub> |  | 0.4<br><sub>0,-,-,-,2</sub> |  | 0.4 | 0.1 | 0.4 | 7.7 |
| Nate Bittle (TOR) | 64% | 9.0<br><sub>9,-,-,7,11</sub> | 2.9<br><sub>0,-,-,2,3</sub> |  | 1.6<br><sub>0,-,-,1,0</sub> |  | 0.5<br><sub>0,-,-,0,1</sub> |  | 0.2<br><sub>0,-,-,0,1</sub> |  | 0.2 | 0.3 | 0.5 | 5.0 |
| Kyle Anderson (TOR) | 48% | 7.7<br><sub>10,-,-,-,5</sub> | 2.3<br><sub>2,-,-,-,2</sub> |  | 1.4<br><sub>3,-,-,-,1</sub> |  | 1.3<br><sub>3,-,-,-,1</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 5.0 |

</details>


### UTA @ CHI
Out: Tobe Awaka (CHI), Jaylin Sellers (CHI), Caleb Wilson (CHI), Josh Green (UTA), Darryn Peterson (UTA)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jusuf Nurkic AST under 5.5 | UTA @ CHI | draftkings | 2.00 | 1.99 | 1.63 | 61.4% | 46.7% | 50.2% | +0.4% | +22.8% | 0.1% |
| Norman Powell PRA under 28.5 | UTA @ CHI | draftkings | 1.87 | 1.87 | 1.54 | 65.0% | 50.0% | 53.5% | +0.1% | +21.5% | 0.0% |

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 35.5<br><sub>40,36,36,32,38</sub> | 21.2<br><sub>19,22,26,12,25</sub> | 18.5 · –<br><sub>o 53% · u 47%</sub> | 4.0<br><sub>3,5,4,2,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.9<br><sub>3,7,13,8,8</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 2.4<br><sub>1,1,4,0,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.3 | 3.0 | 32.1 |
| Lauri Markkanen | 98% | 32.1<br><sub>-,-,29,23,35</sub> | 20.4<br><sub>-,-,24,9,19</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 6.5<br><sub>-,-,5,4,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>-,-,0,2,0</sub> |  | 2.6<br><sub>-,-,3,0,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.5 | 1.6 | 28.7 |
| Ace Bailey | 99% | 30.9<br><sub>38,32,36,18,33</sub> | 14.1<br><sub>13,23,14,8,17</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>8,5,2,3,3</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>4,2,1,0,2</sub> |  | 1.8<br><sub>1,2,2,0,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.8 | 1.4 | 21.1 |
| Brice Sensabaugh | 99% | 23.3<br><sub>28,34,24,30,22</sub> | 12.3<br><sub>12,19,13,35,6</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>0,4,3,9,6</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>3,0,3,0,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>2,3,3,6,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.2 | 1.5 | 17.7 |
| Jusuf Nurkic | 96% | 23.1<br><sub>22,19,22,25,21</sub> | 9.2<br><sub>5,6,8,15,2</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 9.5<br><sub>4,8,11,11,9</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 5.0<br><sub>2,7,6,6,6</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 0.5<br><sub>0,0,0,1,0</sub> |  | 1.1 | 0.6 | 2.2 | 23.8 |
| Svi Mykhailiuk | 72% | 21.0<br><sub>-,-,-,18,25</sub> | 7.6<br><sub>-,-,-,9,6</sub> |  | 2.4<br><sub>-,-,-,0,1</sub> |  | 1.7<br><sub>-,-,-,1,2</sub> |  | 1.2<br><sub>-,-,-,3,0</sub> |  | 0.7 | 0.1 | 0.9 | 11.7 |
| Jaren Jackson Jr. | 98% | 21.0<br><sub>-,-,-,-,17</sub> | 13.2<br><sub>-,-,-,-,13</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>-,-,-,-,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.9 | 0.9 | 1.8 | 18.9 |
| Jaxson Hayes | 96% | 21.0<br><sub>25,26,26,19,21</sub> | 8.2<br><sub>16,18,19,5,16</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>10,9,2,9,3</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>3,2,4,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.9 | 1.0 | 15.3 |
| Cam Thomas | 96% | 13.4<br><sub>19,14,18,9,12</sub> | 7.2<br><sub>17,4,8,7,10</sub> |  | 1.5<br><sub>0,2,4,1,2</sub> |  | 1.7<br><sub>2,3,3,1,2</sub> |  | 0.7<br><sub>2,1,0,1,2</sub> |  | 0.4 | 0.1 | 0.9 | 10.4 |
| Isaiah Collier | 52% | 12.0<br><sub>-,18,-,10,-</sub> | 4.7<br><sub>-,11,-,3,-</sub> |  | 1.7<br><sub>-,4,-,1,-</sub> |  | 3.3<br><sub>-,5,-,5,-</sub> |  | 0.2<br><sub>-,2,-,1,-</sub> |  | 0.6 | 0.2 | 1.1 | 9.7 |
| Josh Okogie | 99% | 11.6<br><sub>17,13,6,14,6</sub> | 3.2<br><sub>5,2,0,0,0</sub> |  | 1.7<br><sub>3,0,0,2,1</sub> |  | 0.8<br><sub>1,3,0,3,2</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.7 | 0.2 | 0.5 | 5.7 |
| Kyle Filipowski | 71% | 10.1<br><sub>13,16,8,5,-</sub> | 5.0<br><sub>0,10,2,7,-</sub> |  | 3.4<br><sub>4,7,2,1,-</sub> |  | 1.1<br><sub>0,0,0,1,-</sub> |  | 0.3<br><sub>0,1,0,1,-</sub> |  | 0.4 | 0.2 | 0.7 | 9.6 |
| Mo Bamba | 52% | 9.7<br><sub>-,3,-,5,-</sub> | 3.1<br><sub>-,0,-,2,-</sub> |  | 3.4<br><sub>-,0,-,1,-</sub> |  | 0.5<br><sub>-,0,-,1,-</sub> |  | 0.1<br><sub>-,0,-,0,-</sub> |  | 0.2 | 0.7 | 0.5 | 7.0 |

</details>

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell | 98% | 28.1<br><sub>-,-,26,-,34</sub> | 20.5<br><sub>-,-,14,-,34</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>-,-,1,-,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>-,-,2,-,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>-,-,1,-,5</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.2 | 1.8 | 25.9 |
| Josh Giddey | 99% | 26.3<br><sub>26,-,32,26,30</sub> | 12.5<br><sub>12,-,18,9,14</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 6.5<br><sub>7,-,8,3,8</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 8.3<br><sub>5,-,4,11,7</sub> | 9.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>2,-,3,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.6 | 2.4 | 27.3 |
| Matas Buzelis | 99% | 26.2<br><sub>30,21,26,37,22</sub> | 16.0<br><sub>16,8,10,18,12</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 5.1<br><sub>4,4,2,8,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>3,3,5,2,0</sub> |  | 2.0<br><sub>1,2,2,3,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 1.2 | 1.7 | 23.1 |
| Jalen Smith | 99% | 23.9<br><sub>26,18,24,24,29</sub> | 12.2<br><sub>13,2,14,4,4</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>10,5,9,10,7</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>4,1,1,4,3</sub> |  | 1.8<br><sub>2,0,3,0,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.9 | 1.1 | 21.8 |
| Isaac Okoro | 99% | 23.8<br><sub>18,19,34,28,27</sub> | 8.7<br><sub>5,1,9,18,12</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>0,4,3,7,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>3,2,2,2,2</sub> |  | 1.0<br><sub>1,0,1,3,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.5 | 0.7 | 13.6 |
| Nic Claxton | 99% | 19.2<br><sub>17,18,24,24,25</sub> | 8.0<br><sub>4,11,5,15,6</sub> |  | 5.0<br><sub>5,3,6,5,6</sub> |  | 1.7<br><sub>0,0,2,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 0.8 | 14.6 |
| Tre Jones | 99% | 19.0<br><sub>19,24,20,25,18</sub> | 11.7<br><sub>13,10,17,11,13</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>4,5,3,0,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>1,6,1,5,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.9 | 0.2 | 1.1 | 18.3 |
| Patrick Williams | 98% | 16.7<br><sub>14,18,18,16,22</sub> | 6.2<br><sub>6,5,0,3,10</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>1,1,1,0,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>0,2,3,2,0</sub> |  | 0.8<br><sub>2,1,0,1,2</sub> |  | 0.7 | 0.4 | 0.8 | 10.1 |
| Buddy Hield | 97% | 15.7<br><sub>30,16,22,18,13</sub> | 8.8<br><sub>17,11,10,14,6</sub> |  | 2.5<br><sub>8,1,5,3,2</sub> |  | 1.4<br><sub>1,0,1,1,1</sub> |  | 1.5<br><sub>5,3,1,4,2</sub> |  | 0.7 | 0.2 | 0.7 | 12.8 |
| Noa Essengue | 98% | 12.8<br><sub>25,19,13,15,20</sub> | 6.2<br><sub>9,6,9,4,9</sub> |  | 2.9<br><sub>4,3,2,3,2</sub> |  | 0.7<br><sub>0,1,0,1,2</sub> |  | 0.6<br><sub>1,2,1,0,1</sub> |  | 0.6 | 0.2 | 0.7 | 9.8 |
| Jordan Hawkins | 91% | 12.5<br><sub>21,12,-,28,-</sub> | 6.5<br><sub>0,3,-,19,-</sub> |  | 1.5<br><sub>1,1,-,1,-</sub> |  | 1.0<br><sub>2,3,-,0,-</sub> |  | 0.8<br><sub>0,0,-,3,-</sub> |  | 0.4 | 0.2 | 0.5 | 8.9 |
| Zach Collins | 48% | 8.0<br><sub>3,12,-,-,-</sub> | 3.6<br><sub>5,7,-,-,-</sub> |  | 2.3<br><sub>1,1,-,-,-</sub> |  | 0.9<br><sub>1,0,-,-,-</sub> |  | 0.2<br><sub>1,1,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 6.8 |
| Leonard Miller | 52% | 8.0<br><sub>9,12,-,-,-</sub> | 4.0<br><sub>4,2,-,-,-</sub> |  | 2.2<br><sub>4,2,-,-,-</sub> |  | 0.6<br><sub>2,1,-,-,-</sub> |  | 0.3<br><sub>1,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 6.8 |
| Dailyn Swain | 52% | 6.4<br><sub>3,24,-,-,-</sub> | 2.9<br><sub>0,12,-,-,-</sub> |  | 0.9<br><sub>0,2,-,-,-</sub> |  | 0.9<br><sub>1,3,-,-,-</sub> |  | 0.2<br><sub>0,2,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.8 |
| Orlando Robinson | 25% | 6.1<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.3 |
| Drew Peterson | 47% | 5.0<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 2.8 |

</details>


### MIA @ MEM
Out: Cameron Boozer (MEM), GG Jackson (MEM), Ty Jerome (MEM)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bam Adebayo AST over 3.5 (4+) | MIA @ MEM | draftkings | 2.33 | 2.32 | 1.92 | 52.0% | 40.4% | 43.1% | +0.5% | +21.2% | 0.1% |
| Kris Murray STL under 0.5 | MIA @ MEM | draftkings | 2.80 | 2.79 | 2.29 | 43.6% | 33.4% | 35.8% | +0.2% | +22.2% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 116.6–116.7 | MIA 49% | 2.04 / 1.96 | MEM +0.5 | 233.5 | MEM +1.5 covers 54%; o227.5 62% |
| Expected (weighted by chance each plays) | 116.4–116.6 | MIA 49% | 2.04 / 1.96 | MEM +0.5 | 232.5 | MEM +1.5 covers 54%; o227.5 61% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Lawson Lovering (MEM) | Day-To-Day | 70% | 6.0 | 2.0 | 1.5 | 0.3 | 0.0 | 0.2 | 0.1 | 0.4 | 3.8 | small |

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell | 99% | 35.8<br><sub>37,34,24,38,35</sub> | 14.7<br><sub>16,11,7,15,10</sub> | 12.5 · –<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>2,2,3,1,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 8.4<br><sub>12,8,5,7,14</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>2,1,1,1,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.4 | 2.5 | 25.8 |
| Bam Adebayo | 99% | 35.0<br><sub>35,34,23,31,35</sub> | 19.7<br><sub>23,20,20,11,30</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 9.5<br><sub>13,1,11,14,7</sub> | 8.5<br><sub>o 56% · u 44%</sub> | 3.8<br><sub>9,1,6,2,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>2,1,3,0,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.3 | 0.9 | 1.6 | 33.0 |
| Giannis Antetokounmpo | 88% | 33.7<br><sub>34,-,27,33,33</sub> | 27.1<br><sub>29,-,21,23,28</sub> | 28.5 · –<br><sub>o 46% · u 54%</sub> | 12.5<br><sub>13,-,4,16,13</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 5.5<br><sub>3,-,7,7,10</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 0.5<br><sub>1,-,0,1,0</sub> |  | 1.1 | 1.2 | 3.5 | 45.2 |
| Pelle Larsson | 96% | 26.5<br><sub>17,29,23,-,28</sub> | 10.6<br><sub>0,14,10,-,7</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>1,6,1,-,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.8<br><sub>2,2,1,-,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.9<br><sub>0,0,0,-,0</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 0.9 | 0.2 | 1.5 | 16.6 |
| Klay Thompson | 98% | 25.2<br><sub>29,19,23,22,28</sub> | 12.9<br><sub>18,6,12,15,14</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>4,1,4,1,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.0<br><sub>1,4,5,0,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>3,0,4,3,4</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.7 | 1.0 | 16.9 |
| Andrew Wiggins | 99% | 20.6<br><sub>18,21,22,19,18</sub> | 8.0<br><sub>8,10,12,5,6</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 2.7<br><sub>1,5,3,0,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>0,2,3,0,0</sub> |  | 1.0<br><sub>1,2,2,1,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.7 | 0.7 | 0.9 | 12.1 |
| Ryan Conwell | 98% | 19.7<br><sub>27,20,19,28,20</sub> | 8.1<br><sub>13,8,19,17,9</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>2,3,0,4,0</sub> |  | 1.3<br><sub>3,1,1,0,2</sub> |  | 1.2<br><sub>3,2,5,4,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.1 | 0.9 | 11.4 |
| Bobby Portis | 99% | 15.0<br><sub>14,17,21,15,15</sub> | 6.4<br><sub>8,11,10,12,3</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>8,6,5,7,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>1,0,0,0,0</sub> |  | 0.8<br><sub>2,1,2,4,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.4 | 0.2 | 0.6 | 11.5 |
| Nikola Jovic | 82% | 13.1<br><sub>13,27,13,17,16</sub> | 5.1<br><sub>0,12,8,6,15</sub> |  | 2.4<br><sub>1,5,2,4,2</sub> |  | 1.5<br><sub>3,9,3,1,0</sub> |  | 0.6<br><sub>0,2,2,2,4</sub> |  | 0.4 | 0.3 | 0.7 | 9.0 |
| Dru Smith | 63% | 11.5<br><sub>-,3,23,10,13</sub> | 3.7<br><sub>-,0,6,0,3</sub> |  | 1.6<br><sub>-,0,4,1,2</sub> |  | 1.5<br><sub>-,0,6,0,0</sub> |  | 0.3<br><sub>-,0,0,0,1</sub> |  | 0.8 | 0.2 | 0.6 | 6.9 |
| Myron Gardner | 72% | 9.6<br><sub>15,15,3,27,-</sub> | 2.9<br><sub>10,6,0,0,-</sub> |  | 2.2<br><sub>0,4,0,7,-</sub> |  | 0.7<br><sub>0,0,0,3,-</sub> |  | 0.2<br><sub>2,0,0,0,-</sub> |  | 0.3 | 0.3 | 0.4 | 5.8 |
| Tim Hardaway Jr. | 30% | 8.5<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.8 |
| Simone Fontecchio | 48% | 8.2<br><sub>-,17,8,-,-</sub> | 3.8<br><sub>-,10,6,-,-</sub> |  | 1.4<br><sub>-,3,0,-,-</sub> |  | 0.6<br><sub>-,1,1,-,-</sub> |  | 0.4<br><sub>-,2,2,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.8 |
| Keshad Johnson | 52% | 6.1<br><sub>-,-,6,-,-</sub> | 2.6<br><sub>-,-,0,-,-</sub> |  | 1.4<br><sub>-,-,2,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.4 |
| Nick Richards | 43% | 5.8<br><sub>-,4,7,-,-</sub> | 2.5<br><sub>-,2,8,-,-</sub> |  | 2.2<br><sub>-,2,3,-,-</sub> |  | 0.3<br><sub>-,0,1,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 4.9 |
| Vladislav Goldin | 38% | 5.3<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.4 | 4.1 |
| Tre Donaldson | 38% | 5.2<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.8 | 2.8 |

</details>

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 99% | 31.0<br><sub>32,28,34,30,36</sub> | 20.0<br><sub>12,9,17,25,44</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 8.0<br><sub>10,8,8,11,6</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>3,2,4,7,6</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.5<br><sub>2,1,3,6,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.5 | 2.4 | 32.0 |
| Cam Spencer | 99% | 30.3<br><sub>28,32,37,29,35</sub> | 16.5<br><sub>10,24,15,25,12</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>7,5,6,3,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 7.1<br><sub>5,7,6,8,6</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>2,5,1,5,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.2 | 1.9 | 27.0 |
| Jaylen Wells | 99% | 24.9<br><sub>23,26,26,20,23</sub> | 11.3<br><sub>10,9,7,8,6</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>3,6,4,4,0</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>2,1,1,3,2</sub> |  | 1.6<br><sub>2,2,1,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.2 | 0.8 | 15.9 |
| Kris Murray | 98% | 23.1<br><sub>30,27,23,28,26</sub> | 6.1<br><sub>3,9,5,8,4</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>7,7,1,9,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>0,4,1,3,4</sub> |  | 0.6<br><sub>0,1,1,1,0</sub> |  | 0.9 | 0.4 | 0.8 | 11.8 |
| Jerami Grant | 99% | 21.6<br><sub>-,-,-,17,25</sub> | 11.8<br><sub>-,-,-,7,18</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>-,-,-,1,3</sub> |  | 1.5<br><sub>-,-,-,2,2</sub> |  | 1.6<br><sub>-,-,-,1,4</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.5 | 0.5 | 1.2 | 15.4 |
| Zach Edey | 96% | 21.4<br><sub>22,22,19,23,26</sub> | 9.9<br><sub>8,9,5,19,10</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 8.0<br><sub>5,7,11,8,6</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 1.0<br><sub>0,1,1,2,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.4 | 18.9 |
| Taylor Hendricks | 98% | 18.8<br><sub>22,18,28,21,14</sub> | 8.6<br><sub>12,8,10,6,6</sub> |  | 3.8<br><sub>4,5,7,2,2</sub> |  | 1.0<br><sub>0,0,2,0,0</sub> |  | 0.9<br><sub>2,1,0,0,1</sub> |  | 0.7 | 0.4 | 1.0 | 13.4 |
| Isaiah Stewart | 99% | 18.4<br><sub>18,21,20,19,20</sub> | 9.4<br><sub>6,13,8,10,15</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>5,7,6,4,8</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>0,2,0,0,1</sub> |  | 0.6<br><sub>0,0,0,1,2</sub> |  | 0.3 | 1.0 | 1.1 | 14.7 |
| Javon Small | 99% | 17.5<br><sub>16,8,11,19,14</sub> | 9.1<br><sub>4,6,5,17,13</sub> |  | 2.7<br><sub>3,3,3,5,1</sub> |  | 3.8<br><sub>1,1,3,9,7</sub> |  | 1.1<br><sub>1,0,1,3,1</sub> |  | 0.6 | 0.2 | 1.2 | 15.7 |
| Scotty Pippen Jr. | 98% | 15.2<br><sub>-,-,19,14,10</sub> | 8.0<br><sub>-,-,11,6,6</sub> |  | 2.1<br><sub>-,-,1,3,0</sub> |  | 2.6<br><sub>-,-,1,3,1</sub> |  | 0.8<br><sub>-,-,2,0,2</sub> |  | 0.8 | 0.2 | 1.4 | 12.7 |
| Jahmai Mashack | 88% | 13.0<br><sub>16,23,11,11,11</sub> | 3.1<br><sub>5,0,0,0,1</sub> |  | 1.7<br><sub>4,4,2,2,2</sub> |  | 1.4<br><sub>3,0,2,1,0</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.2 | 0.8 | 6.2 |
| Olivier-Maxence Prosper | 67% | 9.2<br><sub>-,6,12,4,-</sub> | 4.5<br><sub>-,0,8,3,-</sub> |  | 1.8<br><sub>-,2,1,0,-</sub> |  | 0.5<br><sub>-,0,0,0,-</sub> |  | 0.3<br><sub>-,0,1,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.8 |
| Quinten Post | 58% | 6.2<br><sub>-,2,1,4,-</sub> | 2.5<br><sub>-,0,0,2,-</sub> |  | 1.5<br><sub>-,1,1,1,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.2 |

</details>


### NYK @ NOP
Out: Bennedict Mathurin (NOP), Karlo Matkovic (NOP), Jaron Pierre Jr. (NOP), Jordan Clarkson (NYK), Mohamed Diawara (NYK), Miles McBride (NYK)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Saddiq Bey REB over 3.5 (4+) | NYK @ NOP | draftkings | 2.26 | 2.22 | 1.77 | 56.4% | 41.4% | 45.0% | +1.7% | +27.5% | 0.3% |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 35.6<br><sub>38,38,37,37,36</sub> | 28.5<br><sub>13,37,22,24,17</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>3,3,1,3,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 6.3<br><sub>9,7,5,6,3</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>1,3,1,2,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.2 | 2.7 | 37.8 |
| Mikal Bridges | 99% | 34.0<br><sub>35,31,33,38,41</sub> | 14.6<br><sub>16,11,20,16,30</sub> | 12.5 · –<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>3,2,4,7,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>2,8,2,4,3</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.9<br><sub>4,1,1,4,6</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.7 | 1.3 | 21.9 |
| OG Anunoby | 99% | 33.9<br><sub>37,-,-,26,31</sub> | 17.4<br><sub>20,-,-,21,17</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>12,-,-,8,5</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>7,-,-,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.4<br><sub>3,-,-,7,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.5 | 1.1 | 1.5 | 25.4 |
| Karl-Anthony Towns | 99% | 32.9<br><sub>-,33,38,31,28</sub> | 21.3<br><sub>-,20,33,15,17</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 13.0<br><sub>-,13,10,15,13</sub> | 12.5<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>-,2,6,1,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.7<br><sub>-,1,3,0,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.0 | 1.0 | 2.6 | 38.4 |
| Josh Hart | 99% | 31.6<br><sub>35,34,27,32,27</sub> | 9.9<br><sub>17,15,11,2,4</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 6.8<br><sub>5,8,2,5,7</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>3,4,5,1,9</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>5,3,1,0,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.3 | 1.4 | 21.4 |
| Landry Shamet | 99% | 30.9<br><sub>28,34,35,26,34</sub> | 11.5<br><sub>11,15,15,3,19</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>3,2,7,2,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>3,2,1,1,2</sub> |  | 2.3<br><sub>2,3,4,1,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.2 | 1.0 | 16.1 |
| Tyler Kolek | 67% | 13.4<br><sub>-,-,-,17,12</sub> | 4.6<br><sub>-,-,-,11,3</sub> |  | 1.7<br><sub>-,-,-,1,2</sub> |  | 3.5<br><sub>-,-,-,4,4</sub> |  | 0.5<br><sub>-,-,-,1,0</sub> |  | 0.5 | 0.1 | 0.8 | 9.8 |
| James Wiseman | 76% | 11.8<br><sub>19,2,-,6,17</sub> | 4.2<br><sub>6,0,-,1,6</sub> |  | 3.9<br><sub>3,1,-,3,6</sub> |  | 0.5<br><sub>1,0,-,0,2</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.8 | 0.7 | 8.6 |
| Jose Alvarado | 72% | 11.7<br><sub>10,9,11,6,-</sub> | 4.3<br><sub>0,0,5,0,-</sub> |  | 1.4<br><sub>1,0,0,0,-</sub> |  | 1.8<br><sub>2,0,2,0,-</sub> |  | 0.5<br><sub>0,0,1,0,-</sub> |  | 0.6 | 0.1 | 0.7 | 7.5 |
| Andre Drummond | 76% | 11.5<br><sub>-,13,10,12,-</sub> | 3.5<br><sub>-,6,0,2,-</sub> |  | 5.3<br><sub>-,5,1,5,-</sub> |  | 0.7<br><sub>-,1,0,0,-</sub> |  | 0.1<br><sub>-,0,0,0,-</sub> |  | 0.4 | 0.6 | 0.6 | 9.5 |
| Pacome Dadiet | 58% | 8.0<br><sub>-,-,4,-,2</sub> | 3.0<br><sub>-,-,0,-,0</sub> |  | 1.2<br><sub>-,-,0,-,0</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.8 |
| Jaden Akins | 30% | 7.0<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 0.9 |
| Dalton Knecht | 52% | 6.6<br><sub>-,-,3,-,4</sub> | 2.4<br><sub>-,-,0,-,0</sub> |  | 1.1<br><sub>-,-,0,-,0</sub> |  | 0.4<br><sub>-,-,0,-,1</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.1 | 0.2 | 4.0 |
| Tyler Nickel | 63% | 5.8<br><sub>-,6,-,-,-</sub> | 2.3<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.9 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. | 98% | 35.0<br><sub>-,-,42,34,33</sub> | 18.6<br><sub>-,-,21,28,13</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>-,-,13,7,2</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>-,-,2,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.8<br><sub>-,-,3,3,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.4 | 1.9 | 27.3 |
| Zion Williamson | 96% | 33.5<br><sub>35,32,39,35,34</sub> | 21.1<br><sub>18,29,31,23,24</sub> | 21.5 · –<br><sub>o 46% · u 54%</sub> | 6.0<br><sub>5,9,5,3,5</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>5,3,6,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 0.6<br><sub>0,2,1,0,2</sub> |  | 1.2 | 0.9 | 2.2 | 30.5 |
| Jeremiah Fears | 99% | 29.6<br><sub>34,25,24,23,30</sub> | 14.7<br><sub>20,14,4,12,14</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>7,4,2,5,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>10,3,2,4,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>0,2,0,2,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.6 | 2.4 | 23.3 |
| Jalen Green | 99% | 28.4<br><sub>-,28,31,26,30</sub> | 14.0<br><sub>-,19,12,4,21</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>-,2,4,3,6</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>-,1,4,2,4</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.5<br><sub>-,3,2,0,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.3 | 1.9 | 20.4 |
| Saddiq Bey | 99% | 27.4<br><sub>32,27,32,16,23</sub> | 12.3<br><sub>20,7,11,7,5</sub> | 8.5 · –<br><sub>o 55% · u 45%</sub> | 4.1<br><sub>4,3,5,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>3,4,2,2,1</sub> |  | 1.7<br><sub>3,2,3,1,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.2 | 0.8 | 18.4 |
| Derik Queen | 99% | 22.1<br><sub>20,15,24,28,24</sub> | 10.8<br><sub>12,7,14,14,14</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 6.7<br><sub>10,4,5,10,7</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>1,2,1,5,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.1 | 1.9 | 19.7 |
| Herbert Jones | 99% | 21.9<br><sub>-,15,29,24,18</sub> | 5.7<br><sub>-,3,3,8,0</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>-,3,3,3,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>-,1,1,1,1</sub> |  | 0.7<br><sub>-,1,1,1,0</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 1.0 | 0.3 | 1.0 | 9.8 |
| Yves Missi | 99% | 17.7<br><sub>17,13,20,19,17</sub> | 4.7<br><sub>2,2,7,8,6</sub> | 4.5 · –<br><sub>o 47% · u 53%</sub> | 5.9<br><sub>9,5,5,10,8</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.0<br><sub>1,0,0,2,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.0 | 0.7 | 11.5 |
| Bryce McGowens | 76% | 15.6<br><sub>31,15,-,23,17</sub> | 5.6<br><sub>22,10,-,13,2</sub> |  | 1.7<br><sub>6,1,-,2,1</sub> |  | 0.9<br><sub>3,0,-,3,0</sub> |  | 0.6<br><sub>3,2,-,2,0</sub> |  | 0.6 | 0.2 | 0.4 | 8.1 |
| Trendon Watford | 96% | 14.2<br><sub>18,18,14,11,16</sub> | 4.5<br><sub>2,3,4,5,4</sub> |  | 2.8<br><sub>4,5,0,3,4</sub> |  | 1.2<br><sub>1,2,0,1,2</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 0.4 | 0.4 | 0.8 | 8.4 |
| DeAndre Jordan | 23% | 9.2<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 3.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 6.0 |
| Terance Mann | 38% | 7.6<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.2 |

</details>


### SAC @ OKC
Out: Chet Holmgren (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Jonathan Mogbo (SAC), Ben Simmons (SAC)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.6–118.6 | SAC 20% | 5.02 / 1.25 | OKC -11.5 | 225.5 | OKC -14.5 covers 42%; o224.5 52% |
| Expected (weighted by chance each plays) | 105.9–119.1 | SAC 18% | 5.62 / 1.22 | OKC -13.5 | 225.5 | OKC -14.5 covers 46%; o224.5 51% |
| if Isaiah Hartenstein plays | 105.5–119.8 | SAC 15% | 6.51 / 1.18 | OKC -14.5 | 225.5 | OKC -14.5 covers 49%; o224.5 52% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Isaiah Hartenstein (OKC) | Questionable | 55% | 25.5 | 9.3 | 10.7 | 3.3 | 0.0 | 1.0 | 0.8 | 1.5 | 23.3 | full tables below |

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 34.6<br><sub>40,34,37,41,38</sub> | 20.8<br><sub>32,23,22,29,36</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>2,3,3,8,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>7,4,5,7,5</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>2,4,2,4,7</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.3 | 3.0 | 30.2 |
| De'Andre Hunter | 96% | 31.3<br><sub>36,35,37,37,34</sub> | 13.5<br><sub>7,9,26,25,14</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>1,2,10,4,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>3,2,4,1,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>0,1,3,3,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.2 | 1.6 | 19.9 |
| Keegan Murray | 99% | 29.3<br><sub>34,30,36,38,-</sub> | 10.7<br><sub>14,6,17,15,-</sub> | 12.5 · –<br><sub>o 43% · u 57%</sub> | 5.0<br><sub>7,5,6,9,-</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>1,3,2,2,-</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>1,0,5,2,-</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.8 | 1.0 | 17.2 |
| Zach LaVine | 91% | 29.0<br><sub>-,-,-,-,32</sub> | 15.9<br><sub>-,-,-,-,20</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>-,-,-,-,8</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.7 | 0.3 | 2.0 | 21.5 |
| Domantas Sabonis | 99% | 26.3<br><sub>16,33,30,29,19</sub> | 12.2<br><sub>6,21,8,5,6</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 10.8<br><sub>7,11,13,13,7</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>2,6,4,1,1</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.3 | 2.4 | 26.9 |
| Precious Achiuwa | 99% | 19.8<br><sub>35,7,30,20,25</sub> | 8.4<br><sub>14,2,9,9,8</sub> |  | 5.3<br><sub>8,2,5,7,6</sub> |  | 1.1<br><sub>4,0,2,1,0</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.5 | 0.9 | 14.8 |
| Maxime Raynaud | 98% | 19.8<br><sub>-,11,15,19,24</sub> | 9.7<br><sub>-,6,4,11,16</sub> |  | 5.2<br><sub>-,2,2,3,6</sub> |  | 1.4<br><sub>-,2,5,2,5</sub> |  | 0.3<br><sub>-,0,0,0,2</sub> |  | 0.5 | 0.3 | 1.2 | 16.2 |
| Leaky Black | 98% | 14.8<br><sub>9,22,16,15,19</sub> | 3.5<br><sub>2,9,4,2,1</sub> |  | 2.6<br><sub>2,4,1,2,4</sub> |  | 1.1<br><sub>1,2,0,0,4</sub> |  | 0.4<br><sub>0,1,0,0,0</sub> |  | 0.8 | 0.4 | 0.5 | 7.2 |
| Emanuel Sharp | 99% | 13.9<br><sub>12,29,9,11,19</sub> | 4.3<br><sub>6,17,0,9,2</sub> |  | 1.3<br><sub>0,4,1,1,1</sub> |  | 0.7<br><sub>0,1,0,0,1</sub> |  | 0.5<br><sub>2,3,0,1,0</sub> |  | 0.6 | 0.2 | 0.7 | 6.4 |
| Malik Monk | 67% | 12.7<br><sub>-,-,-,12,8</sub> | 6.3<br><sub>-,-,-,4,0</sub> |  | 1.2<br><sub>-,-,-,1,0</sub> |  | 2.0<br><sub>-,-,-,1,0</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.2 | 1.0 | 9.6 |
| Gabe Vincent | 91% | 12.6<br><sub>14,14,15,17,15</sub> | 4.4<br><sub>12,6,9,0,0</sub> |  | 1.0<br><sub>1,0,0,0,4</sub> |  | 1.2<br><sub>0,1,5,3,1</sub> |  | 0.6<br><sub>3,2,1,0,0</sub> |  | 0.4 | 0.1 | 0.7 | 6.7 |
| Dylan Cardwell | 84% | 8.6<br><sub>30,6,3,-,5</sub> | 2.3<br><sub>10,0,0,-,2</sub> |  | 2.9<br><sub>10,1,1,-,0</sub> |  | 0.5<br><sub>0,0,0,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.5 | 0.4 | 5.8 |
| Daeqwon Plowden | 64% | 7.9<br><sub>14,19,13,-,2</sub> | 3.1<br><sub>2,2,3,-,5</sub> |  | 0.9<br><sub>1,3,1,-,1</sub> |  | 0.4<br><sub>1,1,0,-,0</sub> |  | 0.3<br><sub>0,0,1,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.4 |
| Alex Karaban | 38% | 6.5<br><sub>-,-,-,-,-</sub> | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.6 |

</details>

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 34.4<br><sub>36,36,38,33,36</sub> | 32.7<br><sub>31,33,23,25,32</sub> | 31.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>6,7,5,9,1</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 6.5<br><sub>6,8,13,2,4</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>2,2,1,3,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.8 | 2.2 | 43.6 |
| Ajay Mitchell | 99% | 31.9<br><sub>35,31,36,32,35</sub> | 18.2<br><sub>16,13,17,25,14</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>6,2,2,3,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>7,4,6,4,3</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>1,1,1,1,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.4 | 0.4 | 1.7 | 26.9 |
| Jared McCain | 99% | 29.6<br><sub>25,27,33,34,30</sub> | 16.3<br><sub>20,12,21,20,17</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>3,0,3,1,2</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.9<br><sub>1,1,3,1,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>2,2,4,2,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.2 | 1.2 | 21.3 |
| Aday Mara | 67% | 26.2<br><sub>-,21,26,25,33</sub> | 12.6<br><sub>-,12,14,10,17</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 9.5<br><sub>-,8,14,12,12</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>-,2,1,2,4</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.5 | 1.9 | 1.5 | 24.3 |
| Alex Caruso | 91% | 25.7<br><sub>25,27,30,28,30</sub> | 11.0<br><sub>16,19,9,5,11</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>3,4,2,4,7</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 3.2<br><sub>0,4,5,2,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.6<br><sub>3,2,1,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.5 | 0.6 | 1.2 | 18.0 |
| Kenrich Williams | 99% | 23.7<br><sub>21,23,27,24,25</sub> | 9.4<br><sub>9,10,9,8,6</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>6,1,6,5,6</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>0,1,1,1,2</sub> |  | 1.4<br><sub>1,3,3,2,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.3 | 0.8 | 15.9 |
| Bennett Stirtz | 99% | 20.5<br><sub>27,20,10,23,24</sub> | 8.8<br><sub>9,6,12,20,11</sub> |  | 2.1<br><sub>2,2,1,3,3</sub> |  | 1.5<br><sub>3,1,0,1,1</sub> |  | 1.5<br><sub>3,0,4,3,3</sub> |  | 0.8 | 0.2 | 0.6 | 12.3 |
| Jaylin Williams | 83% | 16.4<br><sub>-,-,-,-,15</sub> | 4.8<br><sub>-,-,-,-,4</sub> |  | 4.1<br><sub>-,-,-,-,5</sub> |  | 1.7<br><sub>-,-,-,-,1</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.5 | 0.6 | 10.6 |
| Josh Dix | 58% | 12.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 6.0 |
| Micah Peavy | 98% | 11.8<br><sub>15,17,10,1,-</sub> | 3.0<br><sub>0,0,0,0,-</sub> |  | 2.4<br><sub>1,5,2,0,-</sub> |  | 0.5<br><sub>1,1,1,0,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.2 | 0.3 | 5.9 |
| Nique Clifford | 80% | 11.3<br><sub>17,11,-,8,3</sub> | 3.6<br><sub>2,2,-,0,0</sub> |  | 1.9<br><sub>6,5,-,1,0</sub> |  | 0.8<br><sub>0,1,-,0,0</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.5 | 0.1 | 0.5 | 6.3 |
| Nikola Topic | 80% | 8.0<br><sub>-,-,-,1,9</sub> | 2.6<br><sub>-,-,-,0,4</sub> |  | 1.0<br><sub>-,-,-,0,1</sub> |  | 1.5<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.6 | 5.1 |
| Brooks Barnhizer | 52% | 7.1<br><sub>6,1,-,1,-</sub> | 2.1<br><sub>0,2,-,0,-</sub> |  | 1.7<br><sub>2,0,-,1,-</sub> |  | 0.5<br><sub>0,0,-,0,-</sub> |  | 0.1<br><sub>0,0,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.3 |

</details>

<details><summary>if Isaiah Hartenstein plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander (OKC) | 99% | 32.2<br><sub>36,36,38,33,36</sub> | 30.4<br><sub>31,33,23,25,32</sub> | 31.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>6,7,5,9,1</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 6.5<br><sub>6,8,13,2,4</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>2,2,1,3,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.2 | 0.8 | 2.1 | 40.9 |
| Ajay Mitchell (OKC) | 99% | 28.9<br><sub>35,31,36,32,35</sub> | 16.8<br><sub>16,13,17,25,14</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>6,2,2,3,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>7,4,6,4,3</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.1<br><sub>1,1,1,1,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.3 | 0.3 | 1.6 | 24.8 |
| Jared McCain (OKC) | 99% | 27.1<br><sub>25,27,33,34,30</sub> | 15.3<br><sub>20,12,21,20,17</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>3,0,3,1,2</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.8<br><sub>1,1,3,1,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>2,2,4,2,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.2 | 1.1 | 19.9 |
| Isaiah Hartenstein (OKC) | 100% | 25.5<br><sub>33,26,30,29,-</sub> | 9.3<br><sub>6,2,8,10,-</sub> | 8.5 · – | 10.7<br><sub>13,11,13,12,-</sub> | 11.5 | 3.3<br><sub>1,3,0,2,-</sub> | 3.5 | 0.0<br><sub>0,0,0,0,-</sub> |  | 1.0 | 0.8 | 1.5 | 23.3 |
| Aday Mara (OKC) | 67% | 23.6<br><sub>-,21,26,25,33</sub> | 12.1<br><sub>-,12,14,10,17</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 8.8<br><sub>-,8,14,12,12</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>-,2,1,2,4</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.5 | 1.7 | 1.4 | 23.1 |
| Alex Caruso (OKC) | 91% | 23.1<br><sub>25,27,30,28,30</sub> | 10.4<br><sub>16,19,9,5,11</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>3,4,2,4,7</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 3.0<br><sub>0,4,5,2,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.5<br><sub>3,2,1,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.5 | 1.1 | 16.8 |
| Kenrich Williams (OKC) | 99% | 21.5<br><sub>21,23,27,24,25</sub> | 9.1<br><sub>9,10,9,8,6</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>6,1,6,5,6</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>0,1,1,1,2</sub> |  | 1.3<br><sub>1,3,3,2,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 0.2 | 0.7 | 15.2 |
| Bennett Stirtz (OKC) | 99% | 19.1<br><sub>27,20,10,23,24</sub> | 8.5<br><sub>9,6,12,20,11</sub> |  | 1.9<br><sub>2,2,1,3,3</sub> |  | 1.6<br><sub>3,1,0,1,1</sub> |  | 1.5<br><sub>3,0,4,3,3</sub> |  | 0.8 | 0.2 | 0.6 | 12.0 |
| Jaylin Williams (OKC) | 83% | 15.4<br><sub>-,-,-,-,15</sub> | 5.1<br><sub>-,-,-,-,4</sub> |  | 3.9<br><sub>-,-,-,-,5</sub> |  | 1.8<br><sub>-,-,-,-,1</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.4 | 0.7 | 10.8 |
| Josh Dix (OKC) | 58% | 9.4<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.8 |
| Nique Clifford (OKC) | 80% | 8.8<br><sub>17,11,-,8,3</sub> | 3.2<br><sub>2,2,-,0,0</sub> |  | 1.5<br><sub>6,5,-,1,0</sub> |  | 0.7<br><sub>0,1,-,0,0</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 5.4 |
| Micah Peavy (OKC) | 98% | 8.1<br><sub>15,17,10,1,-</sub> | 2.2<br><sub>0,0,0,0,-</sub> |  | 1.7<br><sub>1,5,2,0,-</sub> |  | 0.3<br><sub>1,1,1,0,-</sub> |  | 0.1<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.3 |
| Nikola Topic (OKC) | 80% | 6.8<br><sub>-,-,-,1,9</sub> | 2.4<br><sub>-,-,-,0,4</sub> |  | 0.8<br><sub>-,-,-,0,1</sub> |  | 1.4<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.0 | 0.7 | 4.7 |
| Brooks Barnhizer (OKC) | 52% | 6.1<br><sub>6,1,-,1,-</sub> | 2.0<br><sub>0,2,-,0,-</sub> |  | 1.5<br><sub>2,0,-,1,-</sub> |  | 0.5<br><sub>0,0,-,0,-</sub> |  | 0.1<br><sub>0,0,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |
| Darius Acuff Jr. (SAC) | 99% | 34.6<br><sub>40,34,37,41,38</sub> | 20.7<br><sub>32,23,22,29,36</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>2,3,3,8,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>7,4,5,7,5</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>2,4,2,4,7</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.3 | 3.0 | 30.2 |
| De'Andre Hunter (SAC) | 96% | 31.2<br><sub>36,35,37,37,34</sub> | 13.4<br><sub>7,9,26,25,14</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>1,2,10,4,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>3,2,4,1,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>0,1,3,3,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.2 | 1.6 | 19.8 |
| Keegan Murray (SAC) | 99% | 29.3<br><sub>34,30,36,38,-</sub> | 10.6<br><sub>14,6,17,15,-</sub> | 12.5 · –<br><sub>o 43% · u 57%</sub> | 5.0<br><sub>7,5,6,9,-</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>1,3,2,2,-</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>1,0,5,2,-</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.7 | 1.0 | 17.2 |
| Zach LaVine (SAC) | 91% | 29.1<br><sub>-,-,-,-,32</sub> | 15.9<br><sub>-,-,-,-,20</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>-,-,-,-,8</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.7 | 0.3 | 2.0 | 21.4 |
| Domantas Sabonis (SAC) | 99% | 26.2<br><sub>16,33,30,29,19</sub> | 12.0<br><sub>6,21,8,5,6</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 10.7<br><sub>7,11,13,13,7</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>2,6,4,1,1</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.3 | 2.4 | 26.6 |
| Precious Achiuwa (SAC) | 99% | 19.7<br><sub>35,7,30,20,25</sub> | 8.3<br><sub>14,2,9,9,8</sub> |  | 5.3<br><sub>8,2,5,7,6</sub> |  | 1.1<br><sub>4,0,2,1,0</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.5 | 1.0 | 14.7 |
| Maxime Raynaud (SAC) | 98% | 19.7<br><sub>-,11,15,19,24</sub> | 9.6<br><sub>-,6,4,11,16</sub> |  | 5.1<br><sub>-,2,2,3,6</sub> |  | 1.4<br><sub>-,2,5,2,5</sub> |  | 0.3<br><sub>-,0,0,0,2</sub> |  | 0.4 | 0.3 | 1.2 | 16.1 |
| Leaky Black (SAC) | 98% | 14.8<br><sub>9,22,16,15,19</sub> | 3.5<br><sub>2,9,4,2,1</sub> |  | 2.6<br><sub>2,4,1,2,4</sub> |  | 1.1<br><sub>1,2,0,0,4</sub> |  | 0.4<br><sub>0,1,0,0,0</sub> |  | 0.8 | 0.4 | 0.5 | 7.2 |
| Emanuel Sharp (SAC) | 99% | 13.9<br><sub>12,29,9,11,19</sub> | 4.3<br><sub>6,17,0,9,2</sub> |  | 1.3<br><sub>0,4,1,1,1</sub> |  | 0.7<br><sub>0,1,0,0,1</sub> |  | 0.5<br><sub>2,3,0,1,0</sub> |  | 0.6 | 0.2 | 0.7 | 6.4 |
| Malik Monk (SAC) | 67% | 12.7<br><sub>-,-,-,12,8</sub> | 6.3<br><sub>-,-,-,4,0</sub> |  | 1.2<br><sub>-,-,-,1,0</sub> |  | 2.0<br><sub>-,-,-,1,0</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.2 | 1.0 | 9.5 |
| Gabe Vincent (SAC) | 91% | 12.6<br><sub>14,14,15,17,15</sub> | 4.5<br><sub>12,6,9,0,0</sub> |  | 1.0<br><sub>1,0,0,0,4</sub> |  | 1.2<br><sub>0,1,5,3,1</sub> |  | 0.6<br><sub>3,2,1,0,0</sub> |  | 0.4 | 0.1 | 0.7 | 6.7 |
| Dylan Cardwell (SAC) | 84% | 8.6<br><sub>30,6,3,-,5</sub> | 2.3<br><sub>10,0,0,-,2</sub> |  | 2.9<br><sub>10,1,1,-,0</sub> |  | 0.5<br><sub>0,0,0,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.5 | 0.4 | 5.7 |
| Daeqwon Plowden (SAC) | 64% | 7.9<br><sub>14,19,13,-,2</sub> | 3.0<br><sub>2,2,3,-,5</sub> |  | 0.9<br><sub>1,3,1,-,1</sub> |  | 0.4<br><sub>1,1,0,-,0</sub> |  | 0.3<br><sub>0,0,1,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.3 |
| Alex Karaban (SAC) | 38% | 6.7<br><sub>-,-,-,-,-</sub> | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 2.7 |

</details>


### MIL @ HOU
Out: Nate Ament (MIL), Kasparas Jakucionis (MIL), Jaime Jaquez Jr. (MIL), Kam Jones (MIL), Myles Turner (MIL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.7–119.0 | MIL 19% | 5.33 / 1.23 | HOU -12.5 | 225.5 | HOU -15.5 covers 41%; o229.5 42% |
| Expected (weighted by chance each plays) | 105.9–120.2 | MIL 15% | 6.61 / 1.18 | HOU -14.5 | 226.5 | HOU -15.5 covers 47%; o229.5 43% |
| if Alperen Sengun plays | 105.4–121.3 | MIL 13% | 7.77 / 1.15 | HOU -15.5 | 226.5 | HOU -15.5 covers 51%; o229.5 44% |
| if Kyle Kuzma plays | 107.1–118.6 | MIL 20% | 4.90 / 1.26 | HOU -11.5 | 225.5 | HOU -15.5 covers 39%; o229.5 42% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Alperen Sengun (HOU) | Questionable | 55% | 33.8 | 22.2 | 9.6 | 8.1 | 0.7 | 1.3 | 0.9 | 2.7 | 39.9 | full tables below |
| Kyle Kuzma (MIL) | Questionable | 55% | 28.6 | 14.2 | 4.7 | 2.7 | 1.6 | 0.8 | 0.4 | 1.8 | 21.6 | full tables below |

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 99% | 34.6<br><sub>35,30,38,32,27</sub> | 23.0<br><sub>19,20,25,17,8</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>5,4,5,1,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 5.3<br><sub>7,3,7,4,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>3,4,5,3,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.2 | 3.2 | 32.3 |
| Kel'el Ware | 99% | 31.1<br><sub>30,32,28,27,32</sub> | 14.8<br><sub>18,8,9,13,12</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 9.8<br><sub>13,9,10,9,8</sub> | 9.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>2,1,1,0,3</sub> |  | 1.3<br><sub>0,0,3,1,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.0 | 1.2 | 1.7 | 26.6 |
| Ryan Rollins | 99% | 30.8<br><sub>33,29,17,20,32</sub> | 16.7<br><sub>13,12,4,5,24</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>0,5,1,2,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>6,5,2,2,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>3,2,0,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.4 | 2.7 | 26.0 |
| Pete Nance | 98% | 28.2<br><sub>18,13,22,29,26</sub> | 8.5<br><sub>8,5,10,12,3</sub> |  | 4.2<br><sub>5,2,3,3,1</sub> |  | 2.1<br><sub>2,0,1,3,2</sub> |  | 1.3<br><sub>2,1,2,4,1</sub> |  | 0.7 | 0.5 | 0.9 | 14.9 |
| Brayden Burries | 99% | 27.6<br><sub>19,22,26,25,25</sub> | 14.2<br><sub>10,7,13,14,21</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>9,3,8,1,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>1,5,2,4,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>1,1,1,2,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.2 | 1.6 | 23.1 |
| Ousmane Dieng | 88% | 24.2<br><sub>23,26,11,17,16</sub> | 9.3<br><sub>7,9,4,2,4</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>3,6,1,1,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>4,6,1,5,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>1,1,1,0,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.3 | 1.4 | 16.9 |
| AJ Green | 91% | 22.9<br><sub>20,17,15,15,22</sub> | 8.4<br><sub>12,13,5,6,10</sub> |  | 2.1<br><sub>4,2,1,1,2</sub> |  | 1.6<br><sub>2,1,1,2,1</sub> |  | 1.7<br><sub>4,4,1,2,2</sub> |  | 0.4 | 0.1 | 0.8 | 12.2 |
| Caris LeVert | 67% | 20.6<br><sub>-,4,-,5,25</sub> | 6.6<br><sub>-,0,-,0,3</sub> |  | 2.4<br><sub>-,0,-,0,3</sub> |  | 2.0<br><sub>-,0,-,1,2</sub> |  | 0.7<br><sub>-,0,-,0,1</sub> |  | 0.8 | 0.5 | 0.9 | 10.9 |
| Cormac Ryan | 52% | 18.7<br><sub>-,-,-,5,-</sub> | 8.0<br><sub>-,-,-,6,-</sub> |  | 2.2<br><sub>-,-,-,2,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 1.2<br><sub>-,-,-,2,-</sub> |  | 0.7 | 0.2 | 1.1 | 11.7 |
| Gary Trent Jr. | 38% | 17.1<br><sub>-,-,-,-,-</sub> | 7.0<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.1 | 0.6 | 9.1 |
| Jericho Sims | 58% | 15.4<br><sub>-,7,-,12,3</sub> | 3.0<br><sub>-,1,-,2,0</sub> |  | 3.8<br><sub>-,1,-,6,0</sub> |  | 1.2<br><sub>-,0,-,1,0</sub> |  | 0.0<br><sub>-,0,-,0,0</sub> |  | 0.3 | 0.2 | 0.8 | 8.0 |

</details>

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Amen Thompson | 96% | 36.1<br><sub>36,31,27,38,42</sub> | 20.1<br><sub>18,11,12,31,26</sub> | 16.5 · –<br><sub>o 54% · u 46%</sub> | 8.2<br><sub>2,7,8,7,17</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>1,4,1,1,6</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 0.6<br><sub>1,0,0,2,2</sub> |  | 1.5 | 0.7 | 1.9 | 33.2 |
| Kevin Durant | 99% | 35.8<br><sub>39,30,34,38,37</sub> | 26.7<br><sub>23,15,33,26,27</sub> | 22.5 · –<br><sub>o 52% · u 48%</sub> | 5.8<br><sub>6,1,3,3,9</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>9,3,8,6,3</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>3,0,5,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.8 | 2.7 | 38.2 |
| Jabari Smith Jr. | 99% | 35.0<br><sub>24,36,30,34,38</sub> | 17.9<br><sub>14,20,17,9,17</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 7.3<br><sub>4,6,5,9,8</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>0,3,1,1,4</sub> |  | 2.5<br><sub>2,1,5,0,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.7 | 0.8 | 1.2 | 27.7 |
| Fred VanVleet | 67% | 32.2<br><sub>-,24,29,34,-</sub> | 14.7<br><sub>-,9,8,3,-</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>-,2,3,1,-</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 6.7<br><sub>-,8,6,7,-</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.8<br><sub>-,1,2,1,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.5 | 1.3 | 24.6 |
| Tari Eason | 99% | 29.6<br><sub>26,19,23,23,37</sub> | 13.5<br><sub>13,8,11,10,16</sub> |  | 7.4<br><sub>11,6,6,4,7</sub> |  | 2.2<br><sub>3,0,0,1,3</sub> |  | 1.5<br><sub>0,1,3,0,2</sub> |  | 1.4 | 0.9 | 1.4 | 23.1 |
| Marcus Smart | 91% | 27.9<br><sub>28,25,19,23,33</sub> | 9.9<br><sub>11,2,3,10,9</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>2,4,3,3,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>4,2,3,3,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>0,0,0,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.4 | 0.5 | 1.9 | 17.4 |
| Reed Sheppard | 98% | 21.6<br><sub>21,24,18,13,19</sub> | 10.6<br><sub>12,18,14,0,0</sub> |  | 2.1<br><sub>1,2,2,0,1</sub> |  | 2.9<br><sub>1,3,1,2,0</sub> |  | 1.9<br><sub>2,4,4,0,0</sub> |  | 1.2 | 0.4 | 0.9 | 15.7 |
| Steven Adams | 64% | 19.6<br><sub>16,9,15,-,18</sub> | 5.5<br><sub>1,3,6,-,6</sub> |  | 7.8<br><sub>3,2,6,-,13</sub> |  | 1.4<br><sub>1,0,0,-,2</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.7 | 0.6 | 0.8 | 14.7 |
| Bogdan Bogdanovic | 64% | 13.7<br><sub>12,-,10,-,10</sub> | 5.3<br><sub>8,-,2,-,6</sub> |  | 1.6<br><sub>1,-,2,-,0</sub> |  | 1.5<br><sub>0,-,2,-,0</sub> |  | 0.8<br><sub>2,-,0,-,2</sub> |  | 0.5 | 0.1 | 0.5 | 8.4 |
| Clint Capela | 52% | 12.3<br><sub>-,-,1,4,-</sub> | 3.5<br><sub>-,-,0,0,-</sub> |  | 4.5<br><sub>-,-,0,0,-</sub> |  | 1.0<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.5 | 0.7 | 0.5 | 9.1 |
| Oscar Tshiebwe | 58% | 11.9<br><sub>-,-,-,-,-</sub> | 4.6<br><sub>-,-,-,-,-</sub> |  | 5.1<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.3 | 0.5 | 10.6 |
| Isaiah Crawford | 58% | 9.2<br><sub>-,2,1,-,6</sub> | 3.0<br><sub>-,0,0,-,0</sub> |  | 1.9<br><sub>-,0,0,-,0</sub> |  | 0.6<br><sub>-,0,0,-,1</sub> |  | 0.3<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 5.5 |
| Jae'Sean Tate | 48% | 7.9<br><sub>-,2,1,-,-</sub> | 2.5<br><sub>-,0,0,-,-</sub> |  | 1.8<br><sub>-,0,0,-,-</sub> |  | 0.6<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.9 |
| Bruce Thornton | 52% | 7.5<br><sub>-,2,1,-,-</sub> | 3.2<br><sub>-,0,0,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.9 |

</details>

<details><summary>if Kyle Kuzma plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Amen Thompson (HOU) | 96% | 36.2<br><sub>36,31,27,38,42</sub> | 20.3<br><sub>18,11,12,31,26</sub> | 16.5 · –<br><sub>o 54% · u 46%</sub> | 8.2<br><sub>2,7,8,7,17</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>1,4,1,1,6</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 0.6<br><sub>1,0,0,2,2</sub> |  | 1.5 | 0.7 | 1.9 | 33.4 |
| Kevin Durant (HOU) | 99% | 35.8<br><sub>39,30,34,38,37</sub> | 26.5<br><sub>23,15,33,26,27</sub> | 22.5 · –<br><sub>o 52% · u 48%</sub> | 5.8<br><sub>6,1,3,3,9</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>9,3,8,6,3</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>3,0,5,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.8 | 2.6 | 38.0 |
| Jabari Smith Jr. (HOU) | 99% | 35.0<br><sub>24,36,30,34,38</sub> | 17.9<br><sub>14,20,17,9,17</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 7.4<br><sub>4,6,5,9,8</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>0,3,1,1,4</sub> |  | 2.5<br><sub>2,1,5,0,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.7 | 0.8 | 1.2 | 27.7 |
| Fred VanVleet (HOU) | 67% | 32.2<br><sub>-,24,29,34,-</sub> | 14.6<br><sub>-,9,8,3,-</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>-,2,3,1,-</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 6.7<br><sub>-,8,6,7,-</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.8<br><sub>-,1,2,1,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.5 | 1.3 | 24.5 |
| Tari Eason (HOU) | 99% | 29.6<br><sub>26,19,23,23,37</sub> | 13.5<br><sub>13,8,11,10,16</sub> |  | 7.4<br><sub>11,6,6,4,7</sub> |  | 2.2<br><sub>3,0,0,1,3</sub> |  | 1.5<br><sub>0,1,3,0,2</sub> |  | 1.4 | 0.9 | 1.4 | 23.2 |
| Marcus Smart (HOU) | 91% | 27.9<br><sub>28,25,19,23,33</sub> | 9.9<br><sub>11,2,3,10,9</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>2,4,3,3,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>4,2,3,3,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>0,0,0,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.5 | 1.9 | 17.3 |
| Reed Sheppard (HOU) | 98% | 21.6<br><sub>21,24,18,13,19</sub> | 10.6<br><sub>12,18,14,0,0</sub> |  | 2.1<br><sub>1,2,2,0,1</sub> |  | 2.9<br><sub>1,3,1,2,0</sub> |  | 1.9<br><sub>2,4,4,0,0</sub> |  | 1.2 | 0.4 | 0.9 | 15.6 |
| Steven Adams (HOU) | 64% | 19.6<br><sub>16,9,15,-,18</sub> | 5.5<br><sub>1,3,6,-,6</sub> |  | 7.7<br><sub>3,2,6,-,13</sub> |  | 1.4<br><sub>1,0,0,-,2</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.7 | 0.5 | 0.8 | 14.7 |
| Bogdan Bogdanovic (HOU) | 64% | 13.6<br><sub>12,-,10,-,10</sub> | 5.3<br><sub>8,-,2,-,6</sub> |  | 1.5<br><sub>1,-,2,-,0</sub> |  | 1.5<br><sub>0,-,2,-,0</sub> |  | 0.8<br><sub>2,-,0,-,2</sub> |  | 0.5 | 0.1 | 0.6 | 8.3 |
| Clint Capela (HOU) | 52% | 12.4<br><sub>-,-,1,4,-</sub> | 3.5<br><sub>-,-,0,0,-</sub> |  | 4.5<br><sub>-,-,0,0,-</sub> |  | 1.0<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.5 | 0.7 | 0.5 | 9.1 |
| Oscar Tshiebwe (HOU) | 58% | 11.9<br><sub>-,-,-,-,-</sub> | 4.6<br><sub>-,-,-,-,-</sub> |  | 5.1<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.3 | 0.5 | 10.6 |
| Isaiah Crawford (HOU) | 58% | 9.3<br><sub>-,2,1,-,6</sub> | 3.0<br><sub>-,0,0,-,0</sub> |  | 1.9<br><sub>-,0,0,-,0</sub> |  | 0.5<br><sub>-,0,0,-,1</sub> |  | 0.3<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 5.5 |
| Jae'Sean Tate (HOU) | 48% | 7.9<br><sub>-,2,1,-,-</sub> | 2.5<br><sub>-,0,0,-,-</sub> |  | 1.8<br><sub>-,0,0,-,-</sub> |  | 0.6<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.9 |
| Bruce Thornton (HOU) | 52% | 7.5<br><sub>-,2,1,-,-</sub> | 3.2<br><sub>-,0,0,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.0 |
| Tyler Herro (MIL) | 99% | 33.9<br><sub>35,30,38,32,27</sub> | 21.5<br><sub>19,20,25,17,8</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>5,4,5,1,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 5.0<br><sub>7,3,7,4,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>3,4,5,3,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.2 | 2.9 | 30.4 |
| Kel'el Ware (MIL) | 99% | 29.6<br><sub>30,32,28,27,32</sub> | 13.5<br><sub>18,8,9,13,12</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 9.5<br><sub>13,9,10,9,8</sub> | 9.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>2,1,1,0,3</sub> |  | 1.2<br><sub>0,0,3,1,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.0 | 1.2 | 1.6 | 24.8 |
| Ryan Rollins (MIL) | 99% | 29.4<br><sub>33,29,17,20,32</sub> | 14.8<br><sub>13,12,4,5,24</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>0,5,1,2,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>6,5,2,2,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>3,2,0,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.4 | 2.5 | 23.5 |
| Kyle Kuzma (MIL) | 100% | 28.6<br><sub>30,16,26,-,-</sub> | 14.2<br><sub>23,4,10,-,-</sub> | 12.5 · – | 4.7<br><sub>8,0,2,-,-</sub> | 4.5 | 2.7<br><sub>4,0,2,-,-</sub> | 1.5 | 1.6<br><sub>3,0,1,-,-</sub> | 1.5 | 0.8 | 0.4 | 1.8 | 21.6 |
| Brayden Burries (MIL) | 99% | 26.3<br><sub>19,22,26,25,25</sub> | 13.1<br><sub>10,7,13,14,21</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>9,3,8,1,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>1,5,2,4,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.3<br><sub>1,1,1,2,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.2 | 1.5 | 21.6 |
| Pete Nance (MIL) | 98% | 25.4<br><sub>18,13,22,29,26</sub> | 7.4<br><sub>8,5,10,12,3</sub> |  | 3.7<br><sub>5,2,3,3,1</sub> |  | 1.9<br><sub>2,0,1,3,2</sub> |  | 1.1<br><sub>2,1,2,4,1</sub> |  | 0.6 | 0.4 | 0.8 | 13.0 |
| Ousmane Dieng (MIL) | 88% | 20.1<br><sub>23,26,11,17,16</sub> | 7.4<br><sub>7,9,4,2,4</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>3,6,1,1,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>4,6,1,5,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 0.9<br><sub>1,1,1,0,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.6 | 0.2 | 1.2 | 13.6 |
| AJ Green (MIL) | 91% | 19.3<br><sub>20,17,15,15,22</sub> | 6.9<br><sub>12,13,5,6,10</sub> |  | 1.8<br><sub>4,2,1,1,2</sub> |  | 1.3<br><sub>2,1,1,2,1</sub> |  | 1.4<br><sub>4,4,1,2,2</sub> |  | 0.4 | 0.1 | 0.6 | 10.1 |
| Caris LeVert (MIL) | 67% | 17.7<br><sub>-,4,-,5,25</sub> | 5.3<br><sub>-,0,-,0,3</sub> |  | 2.0<br><sub>-,0,-,0,3</sub> |  | 1.7<br><sub>-,0,-,1,2</sub> |  | 0.6<br><sub>-,0,-,0,1</sub> |  | 0.7 | 0.4 | 0.7 | 9.0 |
| Cormac Ryan (MIL) | 52% | 15.0<br><sub>-,-,-,5,-</sub> | 6.7<br><sub>-,-,-,6,-</sub> |  | 1.8<br><sub>-,-,-,2,-</sub> |  | 1.1<br><sub>-,-,-,1,-</sub> |  | 1.0<br><sub>-,-,-,2,-</sub> |  | 0.6 | 0.1 | 0.9 | 9.6 |
| Gary Trent Jr. (MIL) | 38% | 13.5<br><sub>-,-,-,-,-</sub> | 5.3<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 7.0 |
| Jericho Sims (MIL) | 58% | 12.7<br><sub>-,7,-,12,3</sub> | 2.6<br><sub>-,1,-,2,0</sub> |  | 3.1<br><sub>-,1,-,6,0</sub> |  | 0.9<br><sub>-,0,-,1,0</sub> |  | 0.0<br><sub>-,0,-,0,0</sub> |  | 0.2 | 0.2 | 0.7 | 6.6 |

</details>

<details><summary>if Alperen Sengun plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant (HOU) | 99% | 34.5<br><sub>39,30,34,38,37</sub> | 23.5<br><sub>23,15,33,26,27</sub> | 22.5 · –<br><sub>o 52% · u 48%</sub> | 5.4<br><sub>6,1,3,3,9</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>9,3,8,6,3</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>3,0,5,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.9 | 2.4 | 34.0 |
| Amen Thompson (HOU) | 96% | 34.3<br><sub>36,31,27,38,42</sub> | 18.6<br><sub>18,11,12,31,26</sub> | 16.5 · –<br><sub>o 54% · u 46%</sub> | 7.7<br><sub>2,7,8,7,17</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>1,4,1,1,6</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 0.6<br><sub>1,0,0,2,2</sub> |  | 1.5 | 0.7 | 1.7 | 30.5 |
| Alperen Sengun (HOU) | 100% | 33.8<br><sub>39,37,33,33,-</sub> | 22.2<br><sub>19,35,21,18,-</sub> | 20.5 · – | 9.6<br><sub>10,12,10,8,-</sub> | 9.5 | 8.1<br><sub>8,8,11,11,-</sub> | 7.5 | 0.7<br><sub>0,1,0,0,-</sub> |  | 1.3 | 0.9 | 2.7 | 39.9 |
| Jabari Smith Jr. (HOU) | 99% | 32.6<br><sub>24,36,30,34,38</sub> | 15.5<br><sub>14,20,17,9,17</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 6.8<br><sub>4,6,5,9,8</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>0,3,1,1,4</sub> |  | 2.2<br><sub>2,1,5,0,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.7 | 0.8 | 1.1 | 24.2 |
| Fred VanVleet (HOU) | 67% | 29.5<br><sub>-,24,29,34,-</sub> | 12.4<br><sub>-,9,8,3,-</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>-,2,3,1,-</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 6.0<br><sub>-,8,6,7,-</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>-,1,2,1,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.3 | 0.4 | 1.1 | 21.3 |
| Tari Eason (HOU) | 99% | 24.6<br><sub>26,19,23,23,37</sub> | 10.7<br><sub>13,8,11,10,16</sub> |  | 6.0<br><sub>11,6,6,4,7</sub> |  | 1.7<br><sub>3,0,0,1,3</sub> |  | 1.2<br><sub>0,1,3,0,2</sub> |  | 1.1 | 0.8 | 1.1 | 18.4 |
| Marcus Smart (HOU) | 91% | 23.5<br><sub>28,25,19,23,33</sub> | 8.1<br><sub>11,2,3,10,9</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>2,4,3,3,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>4,2,3,3,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>0,0,0,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.2 | 0.4 | 1.5 | 14.0 |
| Reed Sheppard (HOU) | 98% | 17.8<br><sub>21,24,18,13,19</sub> | 8.4<br><sub>12,18,14,0,0</sub> |  | 1.7<br><sub>1,2,2,0,1</sub> |  | 2.3<br><sub>1,3,1,2,0</sub> |  | 1.5<br><sub>2,4,4,0,0</sub> |  | 1.0 | 0.4 | 0.7 | 12.4 |
| Steven Adams (HOU) | 64% | 14.8<br><sub>16,9,15,-,18</sub> | 4.4<br><sub>1,3,6,-,6</sub> |  | 5.9<br><sub>3,2,6,-,13</sub> |  | 1.1<br><sub>1,0,0,-,2</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.6 | 0.4 | 0.6 | 11.3 |
| Bogdan Bogdanovic (HOU) | 64% | 10.8<br><sub>12,-,10,-,10</sub> | 4.3<br><sub>8,-,2,-,6</sub> |  | 1.2<br><sub>1,-,2,-,0</sub> |  | 1.2<br><sub>0,-,2,-,0</sub> |  | 0.6<br><sub>2,-,0,-,2</sub> |  | 0.4 | 0.1 | 0.4 | 6.7 |
| Clint Capela (HOU) | 52% | 7.5<br><sub>-,-,1,4,-</sub> | 2.4<br><sub>-,-,0,0,-</sub> |  | 2.8<br><sub>-,-,0,0,-</sub> |  | 0.6<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.4 | 0.3 | 5.7 |
| Oscar Tshiebwe (HOU) | 58% | 7.3<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 3.1<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 6.8 |
| Isaiah Crawford (HOU) | 58% | 6.5<br><sub>-,2,1,-,6</sub> | 2.4<br><sub>-,0,0,-,0</sub> |  | 1.4<br><sub>-,0,0,-,0</sub> |  | 0.4<br><sub>-,0,0,-,1</sub> |  | 0.2<br><sub>-,0,0,-,0</sub> |  | 0.2 | 0.2 | 0.2 | 4.1 |
| Jae'Sean Tate (HOU) | 48% | 6.2<br><sub>-,2,1,-,-</sub> | 2.1<br><sub>-,0,0,-,-</sub> |  | 1.5<br><sub>-,0,0,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.0 |
| Bruce Thornton (HOU) | 52% | 5.7<br><sub>-,2,1,-,-</sub> | 2.6<br><sub>-,0,0,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.2 |
| Tyler Herro (MIL) | 99% | 34.6<br><sub>35,30,38,32,27</sub> | 22.8<br><sub>19,20,25,17,8</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>5,4,5,1,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 5.3<br><sub>7,3,7,4,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>3,4,5,3,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.2 | 3.2 | 32.2 |
| Kel'el Ware (MIL) | 99% | 31.0<br><sub>30,32,28,27,32</sub> | 14.6<br><sub>18,8,9,13,12</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 9.8<br><sub>13,9,10,9,8</sub> | 9.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>2,1,1,0,3</sub> |  | 1.3<br><sub>0,0,3,1,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.0 | 1.2 | 1.7 | 26.4 |
| Ryan Rollins (MIL) | 99% | 30.8<br><sub>33,29,17,20,32</sub> | 16.5<br><sub>13,12,4,5,24</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>0,5,1,2,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>6,5,2,2,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>3,2,0,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.4 | 2.7 | 25.9 |
| Pete Nance (MIL) | 98% | 28.3<br><sub>18,13,22,29,26</sub> | 8.4<br><sub>8,5,10,12,3</sub> |  | 4.2<br><sub>5,2,3,3,1</sub> |  | 2.1<br><sub>2,0,1,3,2</sub> |  | 1.3<br><sub>2,1,2,4,1</sub> |  | 0.7 | 0.5 | 0.9 | 14.8 |
| Brayden Burries (MIL) | 99% | 27.5<br><sub>19,22,26,25,25</sub> | 14.0<br><sub>10,7,13,14,21</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>9,3,8,1,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>1,5,2,4,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>1,1,1,2,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.2 | 1.6 | 22.8 |
| Ousmane Dieng (MIL) | 88% | 24.3<br><sub>23,26,11,17,16</sub> | 9.3<br><sub>7,9,4,2,4</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>3,6,1,1,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>4,6,1,5,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>1,1,1,0,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.3 | 1.5 | 16.8 |
| AJ Green (MIL) | 91% | 22.9<br><sub>20,17,15,15,22</sub> | 8.4<br><sub>12,13,5,6,10</sub> |  | 2.2<br><sub>4,2,1,1,2</sub> |  | 1.6<br><sub>2,1,1,2,1</sub> |  | 1.7<br><sub>4,4,1,2,2</sub> |  | 0.4 | 0.1 | 0.8 | 12.2 |
| Caris LeVert (MIL) | 67% | 20.5<br><sub>-,4,-,5,25</sub> | 6.6<br><sub>-,0,-,0,3</sub> |  | 2.4<br><sub>-,0,-,0,3</sub> |  | 1.9<br><sub>-,0,-,1,2</sub> |  | 0.7<br><sub>-,0,-,0,1</sub> |  | 0.8 | 0.5 | 0.9 | 10.9 |
| Cormac Ryan (MIL) | 52% | 18.5<br><sub>-,-,-,5,-</sub> | 7.8<br><sub>-,-,-,6,-</sub> |  | 2.2<br><sub>-,-,-,2,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 1.2<br><sub>-,-,-,2,-</sub> |  | 0.7 | 0.2 | 1.1 | 11.5 |
| Gary Trent Jr. (MIL) | 38% | 17.1<br><sub>-,-,-,-,-</sub> | 7.0<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.1 | 0.6 | 9.1 |
| Jericho Sims (MIL) | 58% | 15.3<br><sub>-,7,-,12,3</sub> | 3.0<br><sub>-,1,-,2,0</sub> |  | 3.8<br><sub>-,1,-,6,0</sub> |  | 1.2<br><sub>-,0,-,1,0</sub> |  | 0.0<br><sub>-,0,-,0,0</sub> |  | 0.3 | 0.2 | 0.8 | 8.0 |

</details>


### LAL @ MIN
Out: Joan Beringer (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Terrence Shannon Jr. (MIN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.9–111.5 | LAL 45% | 2.21 / 1.82 | MIN -2.5 | 221.5 | MIN -3.5 covers 45%; o223.5 45% |
| Expected (weighted by chance each plays) | 111.3–112.6 | LAL 46% | 2.19 / 1.84 | MIN -2.5 | 223.5 | MIN -3.5 covers 46%; o223.5 50% |
| if Luka Doncic plays | 112.1–112.8 | LAL 48% | 2.09 / 1.91 | MIN -1.5 | 224.5 | MIN -3.5 covers 43%; o223.5 53% |
| if Bones Hyland plays | 109.9–112.9 | LAL 42% | 2.40 / 1.71 | MIN -3.5 | 222.5 | MIN -3.5 covers 49%; o223.5 48% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic (LAL) | Questionable | 55% | 36.0 | 31.9 | 7.1 | 6.9 | 4.0 | 1.8 | 0.5 | 4.3 | 45.9 | full tables below |
| Bones Hyland (MIN) | Questionable | 55% | 26.8 | 16.9 | 3.2 | 4.4 | 3.2 | 1.1 | 0.4 | 2.1 | 24.6 | full tables below |
| Jaylen Clark (MIN) | Questionable | 55% | 14.0 | 4.5 | 1.8 | 0.8 | 0.5 | 0.8 | 0.1 | 0.5 | 7.1 | small |

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 37.9<br><sub>40,38,39,35,36</sub> | 27.3<br><sub>18,19,26,34,31</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>0,4,5,3,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.9<br><sub>4,4,6,7,10</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>3,2,2,0,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.5 | 3.7 | 37.7 |
| Quentin Grimes | 99% | 34.0<br><sub>22,32,21,39,40</sub> | 15.6<br><sub>6,14,14,24,19</sub> |  | 3.8<br><sub>1,2,1,2,8</sub> |  | 3.5<br><sub>4,4,2,3,5</sub> |  | 1.9<br><sub>1,2,2,2,5</sub> |  | 1.0 | 0.4 | 2.1 | 22.8 |
| Walker Kessler | 99% | 33.6<br><sub>32,32,33,35,34</sub> | 12.7<br><sub>10,11,6,12,10</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 11.8<br><sub>12,10,11,12,10</sub> | 10.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>1,0,6,4,2</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.0 | 2.3 | 1.8 | 26.9 |
| Jake LaRavia | 99% | 26.7<br><sub>25,19,21,24,29</sub> | 7.5<br><sub>5,2,11,2,15</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>7,4,2,4,8</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>2,2,1,3,3</sub> |  | 0.8<br><sub>1,0,2,0,2</sub> |  | 1.3 | 0.6 | 1.2 | 13.8 |
| Matisse Thybulle | 99% | 25.8<br><sub>22,11,25,26,27</sub> | 7.4<br><sub>14,2,3,10,9</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>4,1,3,5,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>0,0,2,3,0</sub> |  | 1.1<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 2.5 | 0.8 | 1.2 | 11.5 |
| Ziaire Williams | 99% | 21.4<br><sub>17,25,26,21,17</sub> | 8.8<br><sub>7,20,17,5,4</sub> |  | 2.5<br><sub>5,4,3,2,3</sub> |  | 1.2<br><sub>0,1,2,0,3</sub> |  | 1.1<br><sub>1,5,5,1,0</sub> |  | 1.0 | 0.3 | 1.0 | 12.5 |
| Sandro Mamukelashvili | 99% | 20.1<br><sub>28,17,14,17,22</sub> | 9.3<br><sub>17,7,6,10,9</sub> |  | 4.0<br><sub>6,2,6,1,3</sub> |  | 1.2<br><sub>2,1,0,0,1</sub> |  | 1.0<br><sub>5,1,1,2,0</sub> |  | 0.7 | 0.5 | 0.8 | 14.5 |
| Collin Sexton | 99% | 19.7<br><sub>10,12,11,20,18</sub> | 12.7<br><sub>2,9,7,16,9</sub> |  | 2.1<br><sub>2,3,1,3,1</sub> |  | 2.2<br><sub>0,2,0,2,4</sub> |  | 1.1<br><sub>0,0,1,1,3</sub> |  | 0.8 | 0.2 | 1.8 | 17.0 |
| Jarred Vanderbilt | 80% | 11.0<br><sub>8,9,9,-,4</sub> | 2.4<br><sub>0,0,0,-,2</sub> |  | 3.1<br><sub>3,3,0,-,3</sub> |  | 0.7<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.5 | 0.2 | 0.6 | 6.2 |
| Carson Cooper | 38% | 10.0<br><sub>-,-,-,13,-</sub> | 3.1<br><sub>-,-,-,4,-</sub> |  | 3.0<br><sub>-,-,-,4,-</sub> |  | 1.4<br><sub>-,-,-,4,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.6 | 7.5 |
| Adou Thiero | 67% | 9.6<br><sub>-,6,4,9,11</sub> | 2.7<br><sub>-,0,0,2,3</sub> |  | 2.1<br><sub>-,0,1,2,1</sub> |  | 0.6<br><sub>-,0,0,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.4 | 0.6 | 5.4 |
| Cameron Carr | 38% | 9.0<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.4 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Kevon Looney | 16% | 7.6<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.7 |
| Jaden Hardy | 16% | 7.4<br><sub>-,-,-,-,-</sub> | 4.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.6 | 5.3 |
| Chris Manon | 52% | 6.2<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.1 |

</details>

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 37.4<br><sub>29,34,35,36,36</sub> | 20.7<br><sub>10,10,21,23,18</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>2,2,5,2,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 5.0<br><sub>2,3,2,8,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>0,2,1,4,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.4 | 0.3 | 2.5 | 29.9 |
| Jaden McDaniels | 88% | 37.3<br><sub>37,-,39,30,39</sub> | 18.7<br><sub>11,-,7,11,21</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 6.7<br><sub>12,-,5,4,13</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 4.0<br><sub>7,-,7,4,7</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>1,-,0,1,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.5 | 0.9 | 2.7 | 29.4 |
| Jonathan Kuminga | 97% | 35.2<br><sub>34,38,28,35,29</sub> | 16.8<br><sub>16,21,9,25,7</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>9,5,4,6,3</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>4,3,2,2,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>2,1,1,5,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.6 | 2.4 | 25.5 |
| Rudy Gobert | 91% | 35.1<br><sub>-,32,36,35,36</sub> | 11.5<br><sub>-,9,11,12,9</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 12.1<br><sub>-,7,13,9,12</sub> | 10.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>-,2,1,6,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.0<br><sub>-,0,0,0,0</sub> |  | 1.0 | 1.2 | 1.6 | 25.9 |
| LaMelo Ball | 99% | 34.2<br><sub>-,-,-,-,30</sub> | 23.0<br><sub>-,-,-,-,29</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>-,-,-,-,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 7.5<br><sub>-,-,-,-,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>-,-,-,-,7</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.5 | 0.3 | 3.8 | 35.5 |
| Trey Lyles | 99% | 27.2<br><sub>20,36,23,29,18</sub> | 9.3<br><sub>5,17,10,2,11</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>3,10,7,6,4</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>0,0,1,0,0</sub> |  | 1.4<br><sub>1,3,2,0,2</sub> |  | 0.8 | 0.4 | 0.9 | 16.8 |
| Zyon Pullin | 88% | 19.2<br><sub>16,9,17,25,15</sub> | 8.1<br><sub>8,3,12,25,4</sub> |  | 2.1<br><sub>2,1,3,1,1</sub> |  | 2.7<br><sub>3,0,1,4,3</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.7 | 0.1 | 1.1 | 12.8 |
| Johni Broome | 58% | 11.8<br><sub>-,-,12,13,4</sub> | 4.0<br><sub>-,-,2,5,0</sub> |  | 2.9<br><sub>-,-,5,3,0</sub> |  | 0.4<br><sub>-,-,0,0,0</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.3 | 0.7 | 7.3 |
| Cody Williams | 52% | 9.1<br><sub>9,10,-,2,-</sub> | 0.9<br><sub>0,2,-,0,-</sub> |  | 1.2<br><sub>2,0,-,0,-</sub> |  | 0.3<br><sub>0,1,-,0,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.3 | 0.3 | 0.4 | 2.4 |
| Rocco Zikarsky | 35% | 8.0<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.8 | 0.4 | 5.4 |
| Isaiah Evans | 38% | 7.1<br><sub>-,-,-,2,-</sub> | 6.1<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 7.8 |

</details>

<details><summary>if Luka Doncic plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic (LAL) | 100% | 36.0<br><sub>37,38,37,-,-</sub> | 31.9<br><sub>26,45,27,-,-</sub> | 32.5 · – | 7.1<br><sub>1,12,10,-,-</sub> | 7.5 | 6.9<br><sub>9,11,8,-,-</sub> | 7.5 | 4.0<br><sub>2,7,3,-,-</sub> | 3.5 | 1.8 | 0.5 | 4.3 | 45.9 |
| Austin Reaves (LAL) | 99% | 35.4<br><sub>40,38,39,35,36</sub> | 21.8<br><sub>18,19,26,34,31</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>0,4,5,3,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.6<br><sub>4,4,6,7,10</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>3,2,2,0,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.4 | 3.1 | 30.6 |
| Walker Kessler (LAL) | 99% | 30.6<br><sub>32,32,33,35,34</sub> | 10.2<br><sub>10,11,6,12,10</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 10.7<br><sub>12,10,11,12,10</sub> | 10.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,0,6,4,2</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.1 | 1.5 | 22.7 |
| Quentin Grimes (LAL) | 99% | 28.6<br><sub>22,32,21,39,40</sub> | 11.0<br><sub>6,14,14,24,19</sub> |  | 3.1<br><sub>1,2,1,2,8</sub> |  | 2.5<br><sub>4,4,2,3,5</sub> |  | 1.4<br><sub>1,2,2,2,5</sub> |  | 0.8 | 0.4 | 1.6 | 16.6 |
| Jake LaRavia (LAL) | 99% | 23.6<br><sub>25,19,21,24,29</sub> | 6.2<br><sub>5,2,11,2,15</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>7,4,2,4,8</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>2,2,1,3,3</sub> |  | 0.6<br><sub>1,0,2,0,2</sub> |  | 1.1 | 0.5 | 0.9 | 11.6 |
| Matisse Thybulle (LAL) | 99% | 20.9<br><sub>22,11,25,26,27</sub> | 5.4<br><sub>14,2,3,10,9</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>4,1,3,5,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>0,0,2,3,0</sub> |  | 0.7<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.9 | 0.6 | 0.8 | 8.7 |
| Ziaire Williams (LAL) | 99% | 17.6<br><sub>17,25,26,21,17</sub> | 6.2<br><sub>7,20,17,5,4</sub> |  | 2.1<br><sub>5,4,3,2,3</sub> |  | 0.9<br><sub>0,1,2,0,3</sub> |  | 0.8<br><sub>1,5,5,1,0</sub> |  | 0.9 | 0.2 | 0.7 | 9.3 |
| Sandro Mamukelashvili (LAL) | 99% | 17.3<br><sub>28,17,14,17,22</sub> | 6.5<br><sub>17,7,6,10,9</sub> |  | 3.5<br><sub>6,2,6,1,3</sub> |  | 1.0<br><sub>2,1,0,0,1</sub> |  | 0.7<br><sub>5,1,1,2,0</sub> |  | 0.6 | 0.5 | 0.7 | 11.0 |
| Collin Sexton (LAL) | 99% | 15.7<br><sub>10,12,11,20,18</sub> | 8.6<br><sub>2,9,7,16,9</sub> |  | 1.7<br><sub>2,3,1,3,1</sub> |  | 1.6<br><sub>0,2,0,2,4</sub> |  | 0.8<br><sub>0,0,1,1,3</sub> |  | 0.6 | 0.1 | 1.3 | 11.9 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| AK Okereke (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Carson Cooper (LAL) | 38% | 7.0<br><sub>-,-,-,13,-</sub> | 2.1<br><sub>-,-,-,4,-</sub> |  | 2.1<br><sub>-,-,-,4,-</sub> |  | 0.9<br><sub>-,-,-,4,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.1 |
| Jarred Vanderbilt (LAL) | 80% | 7.0<br><sub>8,9,9,-,4</sub> | 1.4<br><sub>0,0,0,-,2</sub> |  | 1.9<br><sub>3,3,0,-,3</sub> |  | 0.4<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.8 |
| Adou Thiero (LAL) | 67% | 6.9<br><sub>-,6,4,9,11</sub> | 1.9<br><sub>-,0,0,2,3</sub> |  | 1.5<br><sub>-,0,1,2,1</sub> |  | 0.4<br><sub>-,0,0,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.4 | 3.8 |
| Kevon Looney (LAL) | 16% | 6.5<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |
| Cameron Carr (LAL) | 38% | 6.1<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |
| Jaden Hardy (LAL) | 16% | 5.9<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.0 | 0.4 | 4.5 |
| Chris Manon (LAL) | 52% | 5.3<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 2.8 |
| Ayo Dosunmu (MIN) | 99% | 37.4<br><sub>29,34,35,36,36</sub> | 20.8<br><sub>10,10,21,23,18</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>2,2,5,2,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 5.0<br><sub>2,3,2,8,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>0,2,1,4,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.4 | 0.3 | 2.5 | 30.1 |
| Jaden McDaniels (MIN) | 88% | 37.3<br><sub>37,-,39,30,39</sub> | 18.8<br><sub>11,-,7,11,21</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 6.7<br><sub>12,-,5,4,13</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 4.0<br><sub>7,-,7,4,7</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>1,-,0,1,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.5 | 0.9 | 2.7 | 29.4 |
| Jonathan Kuminga (MIN) | 97% | 35.2<br><sub>34,38,28,35,29</sub> | 16.9<br><sub>16,21,9,25,7</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>9,5,4,6,3</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>4,3,2,2,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>2,1,1,5,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.6 | 2.4 | 25.6 |
| Rudy Gobert (MIN) | 91% | 35.1<br><sub>-,32,36,35,36</sub> | 11.6<br><sub>-,9,11,12,9</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 12.1<br><sub>-,7,13,9,12</sub> | 10.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>-,2,1,6,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.0<br><sub>-,0,0,0,0</sub> |  | 1.0 | 1.2 | 1.6 | 26.0 |
| LaMelo Ball (MIN) | 99% | 34.2<br><sub>-,-,-,-,30</sub> | 23.1<br><sub>-,-,-,-,29</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>-,-,-,-,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 7.4<br><sub>-,-,-,-,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>-,-,-,-,7</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.5 | 0.3 | 3.8 | 35.7 |
| Trey Lyles (MIN) | 99% | 27.2<br><sub>20,36,23,29,18</sub> | 9.4<br><sub>5,17,10,2,11</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>3,10,7,6,4</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>0,0,1,0,0</sub> |  | 1.4<br><sub>1,3,2,0,2</sub> |  | 0.8 | 0.4 | 0.9 | 16.9 |
| Zyon Pullin (MIN) | 88% | 19.2<br><sub>16,9,17,25,15</sub> | 8.1<br><sub>8,3,12,25,4</sub> |  | 2.1<br><sub>2,1,3,1,1</sub> |  | 2.6<br><sub>3,0,1,4,3</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.7 | 0.1 | 1.1 | 12.9 |
| Johni Broome (MIN) | 58% | 11.9<br><sub>-,-,12,13,4</sub> | 4.1<br><sub>-,-,2,5,0</sub> |  | 2.9<br><sub>-,-,5,3,0</sub> |  | 0.4<br><sub>-,-,0,0,0</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.3 | 0.7 | 7.4 |
| Cody Williams (MIN) | 52% | 9.0<br><sub>9,10,-,2,-</sub> | 0.9<br><sub>0,2,-,0,-</sub> |  | 1.2<br><sub>2,0,-,0,-</sub> |  | 0.3<br><sub>0,1,-,0,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.3 | 0.2 | 0.4 | 2.4 |
| Rocco Zikarsky (MIN) | 35% | 8.1<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.8 | 0.4 | 5.4 |
| Isaiah Evans (MIN) | 38% | 7.2<br><sub>-,-,-,2,-</sub> | 6.1<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 7.9 |

</details>

<details><summary>if Bones Hyland plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves (LAL) | 99% | 37.9<br><sub>40,38,39,35,36</sub> | 27.3<br><sub>18,19,26,34,31</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>0,4,5,3,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.8<br><sub>4,4,6,7,10</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>3,2,2,0,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.5 | 3.7 | 37.7 |
| Quentin Grimes (LAL) | 99% | 34.0<br><sub>22,32,21,39,40</sub> | 15.6<br><sub>6,14,14,24,19</sub> |  | 3.7<br><sub>1,2,1,2,8</sub> |  | 3.4<br><sub>4,4,2,3,5</sub> |  | 1.9<br><sub>1,2,2,2,5</sub> |  | 1.0 | 0.4 | 2.1 | 22.8 |
| Walker Kessler (LAL) | 99% | 33.6<br><sub>32,32,33,35,34</sub> | 12.7<br><sub>10,11,6,12,10</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 11.7<br><sub>12,10,11,12,10</sub> | 10.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>1,0,6,4,2</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.0 | 2.2 | 1.8 | 26.8 |
| Jake LaRavia (LAL) | 99% | 26.7<br><sub>25,19,21,24,29</sub> | 7.5<br><sub>5,2,11,2,15</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>7,4,2,4,8</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>2,2,1,3,3</sub> |  | 0.8<br><sub>1,0,2,0,2</sub> |  | 1.3 | 0.6 | 1.2 | 13.8 |
| Matisse Thybulle (LAL) | 99% | 25.9<br><sub>22,11,25,26,27</sub> | 7.5<br><sub>14,2,3,10,9</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>4,1,3,5,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>0,0,2,3,0</sub> |  | 1.1<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 2.5 | 0.8 | 1.2 | 11.6 |
| Ziaire Williams (LAL) | 99% | 21.4<br><sub>17,25,26,21,17</sub> | 8.8<br><sub>7,20,17,5,4</sub> |  | 2.6<br><sub>5,4,3,2,3</sub> |  | 1.2<br><sub>0,1,2,0,3</sub> |  | 1.1<br><sub>1,5,5,1,0</sub> |  | 1.0 | 0.3 | 1.0 | 12.5 |
| Sandro Mamukelashvili (LAL) | 99% | 20.1<br><sub>28,17,14,17,22</sub> | 9.3<br><sub>17,7,6,10,9</sub> |  | 4.0<br><sub>6,2,6,1,3</sub> |  | 1.2<br><sub>2,1,0,0,1</sub> |  | 1.0<br><sub>5,1,1,2,0</sub> |  | 0.7 | 0.5 | 0.8 | 14.5 |
| Collin Sexton (LAL) | 99% | 19.7<br><sub>10,12,11,20,18</sub> | 12.7<br><sub>2,9,7,16,9</sub> |  | 2.1<br><sub>2,3,1,3,1</sub> |  | 2.2<br><sub>0,2,0,2,4</sub> |  | 1.1<br><sub>0,0,1,1,3</sub> |  | 0.8 | 0.2 | 1.8 | 17.0 |
| Jarred Vanderbilt (LAL) | 80% | 10.9<br><sub>8,9,9,-,4</sub> | 2.3<br><sub>0,0,0,-,2</sub> |  | 3.1<br><sub>3,3,0,-,3</sub> |  | 0.7<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.5 | 0.2 | 0.6 | 6.1 |
| Carson Cooper (LAL) | 38% | 9.9<br><sub>-,-,-,13,-</sub> | 3.1<br><sub>-,-,-,4,-</sub> |  | 3.0<br><sub>-,-,-,4,-</sub> |  | 1.4<br><sub>-,-,-,4,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.6 | 7.5 |
| Adou Thiero (LAL) | 67% | 9.6<br><sub>-,6,4,9,11</sub> | 2.7<br><sub>-,0,0,2,3</sub> |  | 2.1<br><sub>-,0,1,2,1</sub> |  | 0.6<br><sub>-,0,0,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.4 | 0.6 | 5.4 |
| Cameron Carr (LAL) | 38% | 8.9<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.3 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.1 |
| AK Okereke (LAL) | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Kevon Looney (LAL) | 16% | 7.9<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.9 |
| Jaden Hardy (LAL) | 16% | 7.2<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.2 |
| Chris Manon (LAL) | 52% | 6.2<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.1 |
| Ayo Dosunmu (MIN) | 99% | 36.4<br><sub>29,34,35,36,36</sub> | 18.7<br><sub>10,10,21,23,18</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>2,2,5,2,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.1<br><sub>2,3,2,8,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>0,2,1,4,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3 | 0.4 | 2.3 | 26.9 |
| Jaden McDaniels (MIN) | 88% | 36.4<br><sub>37,-,39,30,39</sub> | 17.3<br><sub>11,-,7,11,21</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>12,-,5,4,13</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.7<br><sub>7,-,7,4,7</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>1,-,0,1,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.5 | 0.8 | 2.3 | 27.4 |
| Jonathan Kuminga (MIN) | 97% | 34.2<br><sub>34,38,28,35,29</sub> | 15.1<br><sub>16,21,9,25,7</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>9,5,4,6,3</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>4,3,2,2,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>2,1,1,5,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.6 | 2.2 | 23.3 |
| Rudy Gobert (MIN) | 91% | 33.9<br><sub>-,32,36,35,36</sub> | 10.8<br><sub>-,9,11,12,9</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 11.4<br><sub>-,7,13,9,12</sub> | 10.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>-,2,1,6,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.4 | 24.4 |
| LaMelo Ball (MIN) | 99% | 32.3<br><sub>-,-,-,-,30</sub> | 19.7<br><sub>-,-,-,-,29</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>-,-,-,-,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 6.5<br><sub>-,-,-,-,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>-,-,-,-,7</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.4 | 0.2 | 3.4 | 31.2 |
| Bones Hyland (MIN) | 100% | 26.8<br><sub>25,28,25,34,25</sub> | 16.9<br><sub>32,17,21,28,20</sub> |  | 3.2<br><sub>2,5,3,5,8</sub> |  | 4.4<br><sub>3,4,1,6,5</sub> |  | 3.2<br><sub>8,3,6,7,4</sub> |  | 1.1 | 0.4 | 2.1 | 24.6 |
| Trey Lyles (MIN) | 99% | 24.2<br><sub>20,36,23,29,18</sub> | 8.0<br><sub>5,17,10,2,11</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>3,10,7,6,4</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>0,0,1,0,0</sub> |  | 1.2<br><sub>1,3,2,0,2</sub> |  | 0.7 | 0.3 | 0.8 | 14.5 |
| Zyon Pullin (MIN) | 88% | 16.1<br><sub>16,9,17,25,15</sub> | 6.6<br><sub>8,3,12,25,4</sub> |  | 1.8<br><sub>2,1,3,1,1</sub> |  | 2.0<br><sub>3,0,1,4,3</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.1 | 0.9 | 10.4 |
| Johni Broome (MIN) | 58% | 8.6<br><sub>-,-,12,13,4</sub> | 2.8<br><sub>-,-,2,5,0</sub> |  | 2.2<br><sub>-,-,5,3,0</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.2 | 0.5 | 5.3 |
| Cody Williams (MIN) | 52% | 7.1<br><sub>9,10,-,2,-</sub> | 0.6<br><sub>0,2,-,0,-</sub> |  | 0.9<br><sub>2,0,-,0,-</sub> |  | 0.3<br><sub>0,1,-,0,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 1.8 |
| Rocco Zikarsky (MIN) | 35% | 6.8<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.6 | 0.4 | 4.7 |
| Isaiah Evans (MIN) | 38% | 5.9<br><sub>-,-,-,2,-</sub> | 5.0<br><sub>-,-,-,0,-</sub> |  | 1.1<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 6.4 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-16/`._
