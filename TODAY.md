# NBA model · Wed 16 Dec 2026 (US date)

Updated **Thu 17 Dec, 02:54 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-16/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

2 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| UTA @ CHI | player minutes | Buddy Hield projected 16 min; he's averaged 24 in his last 10 | minutes 16 vs 20 this season; new team (was GSW last season); teammates out: Awaka, Sellers, Wilson (~53 min a game) |
| SAS @ TOR | player points | RJ Barrett projected 20.4 pts vs DraftKings line 14.5 | minutes 34 vs 33 this season; scoring 0.60/min vs 0.61 this season, 0.64 last season; teammates out: Leonard (~26 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett PTS over 29.5 (30+) | SAS @ TOR | draftkings | 22.00 | 16.75 | 8.66 | 11.5% | 4.2% | 6.0% | +31.3% | +154.0% | 0.4% |
| RJ Barrett AST over 7.5 (8+) | SAS @ TOR | draftkings | 23.00 | 19.65 | 11.90 | 8.4% | 4.1% | 5.1% | +17.0% | +93.2% | 0.2% |
| Shai Gilgeous-Alexander PTS over 49.5 (50+) | SAC @ OKC | draftkings | 24.00 | 20.66 | 12.66 | 7.9% | 3.9% | 4.8% | +16.2% | +89.6% | 0.2% |
| RJ Barrett REB over 9.5 (10+) | SAS @ TOR | draftkings | 18.00 | 15.70 | 9.82 | 10.2% | 5.2% | 6.4% | +14.6% | +83.2% | 0.2% |
| Jalen Brunson PR over 49.5 (50+) | NYK @ NOP | draftkings | 25.00 | 22.08 | 14.10 | 7.1% | 3.7% | 4.5% | +13.2% | +77.3% | 0.1% |
| Jalen Brunson PR over 44.5 (45+) | NYK @ NOP | draftkings | 13.20 | 11.74 | 7.58 | 13.2% | 7.1% | 8.5% | +12.5% | +74.1% | 0.3% |
| RJ Barrett REB over 7.5 (8+) | SAS @ TOR | draftkings | 6.71 | 5.99 | 3.89 | 25.7% | 13.9% | 16.7% | +12.1% | +72.4% | 0.5% |
| RJ Barrett AST over 5.5 (6+) | SAS @ TOR | draftkings | 6.81 | 6.08 | 3.96 | 25.3% | 13.7% | 16.4% | +12.0% | +72.0% | 0.5% |
| Devin Booker PA over 44.5 (45+) | PHX @ DET | draftkings | 14.40 | 12.90 | 8.45 | 11.8% | 6.5% | 7.8% | +11.6% | +70.4% | 0.2% |
| Devin Booker AST over 9.5 (10+) | PHX @ DET | draftkings | 19.60 | 17.61 | 11.58 | 8.6% | 4.8% | 5.7% | +11.3% | +69.2% | 0.1% |
| Keyonte George PTS over 34.5 (35+) | UTA @ CHI | draftkings | 22.00 | 19.76 | 13.03 | 7.7% | 4.2% | 5.1% | +11.2% | +68.8% | 0.1% |
| Daniss Jenkins PRA over 39.5 (40+) | PHX @ DET | draftkings | 17.20 | 15.62 | 10.50 | 9.5% | 5.4% | 6.4% | +10.1% | +63.9% | 0.2% |
| Kevin Huerter PRA over 24.5 (25+) | PHX @ DET | draftkings | 9.10 | 8.29 | 5.58 | 17.9% | 10.3% | 12.1% | +9.9% | +63.0% | 0.3% |
| Devin Booker PTS over 39.5 (40+) | PHX @ DET | draftkings | 16.80 | 15.31 | 10.33 | 9.7% | 5.6% | 6.5% | +9.8% | +62.6% | 0.1% |
| Devin Booker PA over 49.5 (50+) | PHX @ DET | draftkings | 26.00 | 23.70 | 16.00 | 6.2% | 3.6% | 4.2% | +9.7% | +62.5% | 0.1% |
| Kevin Durant AST over 9.5 (10+) | MIL @ HOU | draftkings | 24.00 | 21.93 | 14.88 | 6.7% | 3.9% | 4.6% | +9.5% | +61.3% | 0.1% |
| Kevin Huerter AST over 5.5 (6+) | PHX @ DET | draftkings | 10.10 | 9.26 | 6.32 | 15.8% | 9.2% | 10.8% | +9.1% | +59.8% | 0.2% |
| Keyonte George PRA over 44.5 (45+) | UTA @ CHI | draftkings | 13.60 | 12.52 | 8.62 | 11.6% | 6.9% | 8.0% | +8.6% | +57.8% | 0.2% |
| Daniss Jenkins AST over 9.5 (10+) | PHX @ DET | draftkings | 19.00 | 17.48 | 12.06 | 8.3% | 4.9% | 5.7% | +8.6% | +57.6% | 0.1% |
| Shai Gilgeous-Alexander PR over 54.5 (55+) | SAC @ OKC | draftkings | 20.40 | 18.80 | 12.97 | 7.7% | 4.6% | 5.3% | +8.5% | +57.3% | 0.1% |
| Keyonte George PA over 39.5 (40+) | UTA @ CHI | draftkings | 12.80 | 11.81 | 8.16 | 12.3% | 7.3% | 8.5% | +8.4% | +56.9% | 0.2% |
| Daniss Jenkins PRA over 34.5 (35+) | PHX @ DET | draftkings | 7.80 | 7.21 | 5.00 | 20.0% | 12.0% | 13.9% | +8.2% | +55.9% | 0.3% |
| Devin Booker AST over 7.5 (8+) | PHX @ DET | draftkings | 6.61 | 6.12 | 4.27 | 23.4% | 14.1% | 16.3% | +7.9% | +54.7% | 0.4% |
| Anthony Davis AST over 5.5 (6+) | WAS @ BOS | draftkings | 14.60 | 13.53 | 9.46 | 10.6% | 6.4% | 7.4% | +7.8% | +54.4% | 0.1% |
| Scottie Barnes AST over 9.5 (10+) | SAS @ TOR | draftkings | 9.40 | 8.72 | 6.09 | 16.4% | 9.9% | 11.5% | +7.8% | +54.3% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett AST over 4.5 (5+) | SAS @ TOR | draftkings | 3.73 | 3.51 | 2.52 | 39.6% | 25.1% | 28.5% | +6.3% | +47.7% | 0.6% |

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| GSW to win | GSW @ IND | draftkings | 2.36 | Stephen Curry | 39.7% | 47.6% | +12.4% |
| RJ Barrett PR over 24.5 (25+) | SAS @ TOR | draftkings | 3.46 | Collin Murray-Boyles | 54.0% | 45.5% | +11.3% |
| RJ Barrett PTS over 19.5 (20+) | SAS @ TOR | draftkings | 3.60 | Collin Murray-Boyles | 48.8% | 41.5% | +8.8% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Huerter PRA over 19.5 (20+) | PHX @ DET | draftkings | 3.81 | 3.56 | 2.52 | 39.6% | 24.5% | 28.1% | +7.0% | +51.0% | 0.6% |
| Saddiq Bey PR over 11.5 (12+) | NYK @ NOP | draftkings | 1.88 | 1.80 | 1.32 | 75.5% | 49.6% | 55.7% | +5.0% | +42.4% | 1.4% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| WAS @ BOS | Thu 17 Dec 11:00 | 103.9–116.0 | WAS 19% | 5.22 / 1.24 | BOS -12.5 | 219.5 | BOS -11.5 covers 52%; o216.5 57% |
| LAC @ CHA | Thu 17 Dec 11:00 | 107.6–111.0 | LAC 41% | 2.46 / 1.68 | CHA -3.5 | 218.5 | CHA -3.5 covers 50%; o212.5 62% |
| PHX @ DET | Thu 17 Dec 11:00 | 105.7–110.9 | PHX 36% | 2.79 / 1.56 | DET -5.5 | 216.5 | DET -5.5 covers 49%; o214.5 54% |
| GSW @ IND | Thu 17 Dec 11:00 | 113.3–116.8 | GSW 40% | 2.52 / 1.66 | IND -3.5 | 229.5 | IND -3.5 covers 51%; o229.5 51% |
| CLE @ ORL | Thu 17 Dec 11:00 | 110.3–115.0 | CLE 37% | 2.72 / 1.58 | ORL -4.5 | 225.5 | ORL -4.5 covers 51%; o218.5 64% |
| DAL @ BKN | Thu 17 Dec 11:30 | 113.8–110.8 | DAL 58% | 1.71 / 2.41 | BKN +3.5 | 224.5 | BKN +3.5 covers 51%; o224.5 50% |
| SAS @ TOR | Thu 17 Dec 11:30 | 110.7–108.8 | SAS 55% | 1.80 / 2.24 | TOR +2.5 | 219.5 | TOR -1.5 covers 41%; o217.5 54% |
| UTA @ CHI | Thu 17 Dec 12:00 | 116.5–122.1 | UTA 35% | 2.88 / 1.53 | CHI -5.5 | 238.5 | CHI -1.5 covers 62%; o235.5 56% |
| MIA @ MEM | Thu 17 Dec 12:00 | 116.8–115.5 | MIA 53% | 1.88 / 2.13 | MEM +1.5 | 232.5 | MEM +2.5 covers 53%; o227.5 60% |
| NYK @ NOP | Thu 17 Dec 12:00 | 116.6–108.1 | NYK 73% | 1.38 / 3.66 | NOP +8.5 | 224.5 | NOP +6.5 covers 44%; o222.5 55% |
| SAC @ OKC | Thu 17 Dec 12:00 | 106.1–118.9 | SAC 18% | 5.49 / 1.22 | OKC -12.5 | 225.5 | OKC -13.5 covers 48%; o224.5 51% |
| MIL @ HOU | Thu 17 Dec 12:30 | 107.1–118.6 | MIL 20% | 4.90 / 1.26 | HOU -11.5 | 225.5 | HOU -14.5 covers 42%; o228.5 44% |
| LAL @ MIN | Thu 17 Dec 13:30 | 109.6–112.5 | LAL 42% | 2.39 / 1.72 | MIN -3.5 | 221.5 | MIN -3.5 covers 49%; o224.5 45% |

### WAS @ BOS
Out: Justin Champagnie (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Sam Hauser 3PM under 1.5 | WAS @ BOS | draftkings | 2.35 | 2.32 | 1.85 | 54.1% | 39.8% | 43.2% | +1.4% | +27.2% | 0.3% |
| Anthony Davis AST over 2.5 (3+) | WAS @ BOS | draftkings | 2.14 | 2.12 | 1.74 | 57.6% | 44.0% | 47.2% | +1.0% | +23.2% | 0.2% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 103.9–116.0 | WAS 19% | 5.22 / 1.24 | BOS -12.5 | 219.5 | BOS -11.5 covers 52%; o216.5 57% |
| Expected (weighted by chance each plays) | 104.3–115.8 | WAS 20% | 4.91 / 1.26 | BOS -11.5 | 219.5 | BOS -11.5 covers 50%; o216.5 58% |
| if Derrick White plays | 103.5–117.3 | WAS 16% | 6.29 / 1.19 | BOS -13.5 | 220.5 | BOS -11.5 covers 57%; o216.5 59% |
| if Alex Sarr plays | 105.1–115.2 | WAS 24% | 4.25 / 1.31 | BOS -10.5 | 220.5 | BOS -11.5 covers 46%; o216.5 58% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Derrick White (BOS) | Doubtful | 20% | 29.6 | 14.0 | 3.6 | 5.1 | 2.0 | 1.0 | 0.8 | 1.2 | 22.7 | full tables below |
| Alex Sarr (WAS) | Questionable | 55% | 26.8 | 9.8 | 5.7 | 1.9 | 1.2 | 0.5 | 1.2 | 1.1 | 17.4 | full tables below |

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa | 99% | 37.0<br><sub>35,35,35,35,34</sub> | 17.3<br><sub>25,22,16,12,15</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 7.9<br><sub>14,8,10,10,4</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>3,2,2,1,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.4<br><sub>1,2,0,0,3</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 0.5 | 2.5 | 28.5 |
| Anthony Davis | 99% | 36.7<br><sub>37,40,33,32,33</sub> | 23.3<br><sub>19,37,15,12,25</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 11.8<br><sub>14,16,14,11,13</sub> | 10.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>4,4,7,2,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.6<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.5 | 2.2 | 38.2 |
| Kyshawn George | 99% | 35.6<br><sub>30,38,36,33,31</sub> | 15.9<br><sub>28,19,17,12,5</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>6,3,8,7,9</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 4.5<br><sub>7,5,2,5,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>5,4,3,2,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.9 | 2.6 | 25.9 |
| Trae Young | 99% | 35.1<br><sub>30,35,33,34,31</sub> | 17.6<br><sub>12,15,26,16,17</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>2,2,5,1,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 9.1<br><sub>10,12,12,4,6</sub> | 7.5<br><sub>o 57% · u 43%</sub> | 2.5<br><sub>3,2,5,2,2</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.9 | 0.2 | 2.6 | 29.5 |
| Bilal Coulibaly | 99% | 23.5<br><sub>19,24,23,22,12</sub> | 6.9<br><sub>0,7,5,7,0</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>1,3,2,2,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>2,0,1,0,1</sub> |  | 0.8<br><sub>0,1,1,1,0</sub> | 0.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.7 | 1.0 | 11.7 |
| Tre Johnson | 98% | 19.3<br><sub>24,15,20,15,19</sub> | 7.6<br><sub>22,0,11,10,8</sub> |  | 1.8<br><sub>1,1,1,1,2</sub> |  | 0.9<br><sub>1,0,0,1,1</sub> |  | 1.2<br><sub>6,0,3,2,2</sub> |  | 0.4 | 0.1 | 0.7 | 10.3 |
| Will Riley | 98% | 16.9<br><sub>21,22,15,20,18</sub> | 5.9<br><sub>7,10,5,6,5</sub> |  | 2.0<br><sub>2,2,2,1,1</sub> |  | 1.2<br><sub>2,2,1,0,2</sub> |  | 0.7<br><sub>1,1,1,2,1</sub> |  | 0.4 | 0.2 | 0.8 | 9.0 |
| Khris Middleton | 91% | 15.9<br><sub>3,12,16,21,5</sub> | 4.6<br><sub>0,3,5,2,1</sub> |  | 2.4<br><sub>1,2,3,6,0</sub> |  | 1.4<br><sub>1,0,2,3,0</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.1 | 0.9 | 8.4 |
| Bub Carrington | 52% | 14.3<br><sub>-,-,-,-,17</sub> | 4.3<br><sub>-,-,-,-,5</sub> |  | 1.6<br><sub>-,-,-,-,0</sub> |  | 1.7<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,1</sub> |  | 0.3 | 0.1 | 0.8 | 7.6 |
| Deandre Ayton | 52% | 12.4<br><sub>10,-,-,-,-</sub> | 3.5<br><sub>4,-,-,-,-</sub> |  | 3.5<br><sub>2,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 7.5 |
| Anthony Gill | 26% | 8.5<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.8 |
| Felix Okpara | 58% | 7.7<br><sub>-,-,-,-,3</sub> | 3.3<br><sub>-,-,-,-,4</sub> |  | 1.8<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.3 | 0.4 | 5.6 |
| John Ukomadu | 52% | 7.6<br><sub>-,-,-,-,3</sub> | 2.6<br><sub>-,-,-,-,1</sub> |  | 1.8<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.3 | 0.3 | 4.8 |
| Tre Mann | 52% | 7.5<br><sub>2,-,-,-,3</sub> | 2.6<br><sub>0,-,-,-,0</sub> |  | 1.1<br><sub>0,-,-,-,1</sub> |  | 0.8<br><sub>0,-,-,-,1</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |

</details>

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 36.6<br><sub>37,37,41,38,-</sub> | 29.6<br><sub>27,33,14,36,-</sub> | 26.5 · –<br><sub>o 52% · u 48%</sub> | 8.9<br><sub>6,10,18,6,-</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>6,3,7,11,-</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 3.4<br><sub>4,7,0,5,-</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.4 | 0.6 | 3.0 | 46.0 |
| Paul George | 91% | 32.1<br><sub>34,34,37,-,25</sub> | 18.8<br><sub>16,9,22,-,10</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>10,5,6,-,3</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.2<br><sub>3,3,5,-,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.8<br><sub>0,1,4,-,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.8 | 0.4 | 2.1 | 28.4 |
| Payton Pritchard | 92% | 29.6<br><sub>33,33,27,-,-</sub> | 14.6<br><sub>23,20,7,-,-</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>1,2,1,-,-</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>5,5,2,-,-</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>1,2,1,-,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.1 | 1.2 | 22.9 |
| Neemias Queta | 99% | 25.5<br><sub>19,27,22,-,27</sub> | 12.0<br><sub>10,8,7,-,17</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 8.6<br><sub>6,6,5,-,7</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>2,3,3,-,4</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.3<br><sub>1,1,1,-,1</sub> |  | 0.6 | 1.1 | 1.5 | 22.9 |
| Baylor Scheierman | 99% | 24.9<br><sub>16,19,28,30,26</sub> | 9.3<br><sub>4,2,14,12,25</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 5.6<br><sub>5,2,10,5,14</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>3,2,2,3,5</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.6<br><sub>0,0,4,4,5</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.1 | 0.9 | 17.4 |
| Mitchell Robinson | 99% | 22.4<br><sub>22,21,26,28,-</sub> | 6.4<br><sub>4,7,6,7,-</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 8.3<br><sub>5,15,6,7,-</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 0.9<br><sub>0,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.8 | 1.1 | 0.9 | 15.6 |
| Sam Hauser | 99% | 21.5<br><sub>15,13,13,30,22</sub> | 7.7<br><sub>2,3,2,16,14</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>2,2,3,3,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>0,1,0,3,4</sub> |  | 1.5<br><sub>0,1,0,4,4</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.6 | 0.2 | 0.3 | 12.4 |
| Hugo Gonzalez | 88% | 19.7<br><sub>7,12,-,17,28</sub> | 5.7<br><sub>0,11,-,3,6</sub> |  | 4.3<br><sub>0,1,-,6,8</sub> |  | 1.1<br><sub>0,0,-,0,2</sub> |  | 0.6<br><sub>0,2,-,0,0</sub> |  | 0.8 | 0.5 | 0.7 | 11.1 |
| Jordan Walsh | 91% | 16.9<br><sub>19,13,9,13,18</sub> | 5.6<br><sub>17,2,3,5,11</sub> |  | 3.5<br><sub>5,0,0,3,5</sub> |  | 0.8<br><sub>0,0,1,1,0</sub> |  | 0.7<br><sub>3,0,1,1,3</sub> |  | 0.6 | 0.3 | 0.4 | 9.9 |
| Luka Garza | 72% | 14.7<br><sub>4,-,-,17,21</sub> | 7.2<br><sub>2,-,-,2,20</sub> |  | 3.0<br><sub>0,-,-,3,1</sub> |  | 1.3<br><sub>0,-,-,1,3</sub> |  | 0.7<br><sub>0,-,-,0,3</sub> |  | 0.4 | 0.5 | 0.6 | 11.5 |
| Ron Harper Jr. | 64% | 13.4<br><sub>1,-,-,13,20</sub> | 5.0<br><sub>0,-,-,6,6</sub> |  | 1.6<br><sub>0,-,-,1,2</sub> |  | 0.8<br><sub>0,-,-,0,1</sub> |  | 0.7<br><sub>0,-,-,2,2</sub> |  | 0.5 | 0.2 | 0.4 | 7.4 |
| Mike Conley | 58% | 12.8<br><sub>-,-,-,15,10</sub> | 3.9<br><sub>-,-,-,6,0</sub> |  | 1.4<br><sub>-,-,-,1,1</sub> |  | 2.5<br><sub>-,-,-,5,5</sub> |  | 0.5<br><sub>-,-,-,2,0</sub> |  | 0.6 | 0.1 | 0.5 | 7.8 |
| Devin Carter | 52% | 8.5<br><sub>-,-,-,-,4</sub> | 3.5<br><sub>-,-,-,-,0</sub> |  | 1.6<br><sub>-,-,-,-,2</sub> |  | 1.2<br><sub>-,-,-,-,3</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.6 | 6.2 |
| Chris Cenac Jr. | 30% | 8.4<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.9 |

</details>

<details><summary>if Derrick White plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 99% | 34.4<br><sub>37,37,41,38,-</sub> | 26.6<br><sub>27,33,14,36,-</sub> | 26.5 · –<br><sub>o 52% · u 48%</sub> | 8.8<br><sub>6,10,18,6,-</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 7.1<br><sub>6,3,7,11,-</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 3.4<br><sub>4,7,0,5,-</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.6 | 2.8 | 42.5 |
| Derrick White (BOS) | 100% | 29.6<br><sub>34,32,36,36,31</sub> | 14.0<br><sub>12,16,19,22,23</sub> |  | 3.6<br><sub>6,1,4,0,4</sub> |  | 5.1<br><sub>8,5,2,4,9</sub> |  | 2.0<br><sub>2,2,4,3,3</sub> |  | 1.0 | 0.8 | 1.2 | 22.7 |
| Paul George (BOS) | 91% | 29.5<br><sub>34,34,37,-,25</sub> | 16.9<br><sub>16,9,22,-,10</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>10,5,6,-,3</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.1<br><sub>3,3,5,-,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.7<br><sub>0,1,4,-,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.6 | 0.3 | 2.0 | 26.0 |
| Payton Pritchard (BOS) | 92% | 26.1<br><sub>33,33,27,-,-</sub> | 13.1<br><sub>23,20,7,-,-</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>1,2,1,-,-</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 4.5<br><sub>5,5,2,-,-</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>1,2,1,-,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.6 | 0.1 | 1.1 | 20.6 |
| Neemias Queta (BOS) | 99% | 23.2<br><sub>19,27,22,-,27</sub> | 11.4<br><sub>10,8,7,-,17</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 8.2<br><sub>6,6,5,-,7</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>2,3,3,-,4</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.3<br><sub>1,1,1,-,1</sub> |  | 0.6 | 1.0 | 1.3 | 21.8 |
| Baylor Scheierman (BOS) | 99% | 20.4<br><sub>16,19,28,30,26</sub> | 8.3<br><sub>4,2,14,12,25</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>5,2,10,5,14</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>3,2,2,3,5</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.3<br><sub>0,0,4,4,5</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.1 | 0.7 | 15.1 |
| Sam Hauser (BOS) | 99% | 19.0<br><sub>15,13,13,30,22</sub> | 7.5<br><sub>2,3,2,16,14</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>2,2,3,3,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.3<br><sub>0,1,0,3,4</sub> |  | 1.4<br><sub>0,1,0,4,4</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.5 | 0.2 | 0.3 | 11.8 |
| Mitchell Robinson (BOS) | 99% | 18.3<br><sub>22,21,26,28,-</sub> | 5.6<br><sub>4,7,6,7,-</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 7.0<br><sub>5,15,6,7,-</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 0.7<br><sub>0,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.7 | 0.9 | 0.7 | 13.3 |
| Hugo Gonzalez (BOS) | 88% | 14.7<br><sub>7,12,-,17,28</sub> | 4.7<br><sub>0,11,-,3,6</sub> |  | 3.5<br><sub>0,1,-,6,8</sub> |  | 0.9<br><sub>0,0,-,0,2</sub> |  | 0.5<br><sub>0,2,-,0,0</sub> |  | 0.6 | 0.4 | 0.6 | 9.0 |
| Jordan Walsh (BOS) | 91% | 13.5<br><sub>19,13,9,13,18</sub> | 5.1<br><sub>17,2,3,5,11</sub> |  | 3.0<br><sub>5,0,0,3,5</sub> |  | 0.7<br><sub>0,0,1,1,0</sub> |  | 0.6<br><sub>3,0,1,1,3</sub> |  | 0.5 | 0.2 | 0.3 | 8.7 |
| Luka Garza (BOS) | 72% | 13.4<br><sub>4,-,-,17,21</sub> | 7.0<br><sub>2,-,-,2,20</sub> |  | 3.0<br><sub>0,-,-,3,1</sub> |  | 1.2<br><sub>0,-,-,1,3</sub> |  | 0.7<br><sub>0,-,-,0,3</sub> |  | 0.4 | 0.4 | 0.6 | 11.2 |
| Mike Conley (BOS) | 58% | 10.1<br><sub>-,-,-,15,10</sub> | 3.5<br><sub>-,-,-,6,0</sub> |  | 1.2<br><sub>-,-,-,1,1</sub> |  | 2.2<br><sub>-,-,-,5,5</sub> |  | 0.4<br><sub>-,-,-,2,0</sub> |  | 0.5 | 0.1 | 0.4 | 6.8 |
| Ron Harper Jr. (BOS) | 64% | 9.4<br><sub>1,-,-,13,20</sub> | 3.9<br><sub>0,-,-,6,6</sub> |  | 1.3<br><sub>0,-,-,1,2</sub> |  | 0.6<br><sub>0,-,-,0,1</sub> |  | 0.5<br><sub>0,-,-,2,2</sub> |  | 0.4 | 0.2 | 0.3 | 5.8 |
| Devin Carter (BOS) | 52% | 7.2<br><sub>-,-,-,-,4</sub> | 3.2<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,3</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.5 | 5.7 |
| Chris Cenac Jr. (BOS) | 30% | 6.8<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.1 |
| AJ Dybantsa (WAS) | 99% | 37.0<br><sub>35,35,35,35,34</sub> | 17.3<br><sub>25,22,16,12,15</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 7.9<br><sub>14,8,10,10,4</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>3,2,2,1,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.4<br><sub>1,2,0,0,3</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 0.5 | 2.5 | 28.4 |
| Anthony Davis (WAS) | 99% | 36.7<br><sub>37,40,33,32,33</sub> | 23.2<br><sub>19,37,15,12,25</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 11.9<br><sub>14,16,14,11,13</sub> | 10.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>4,4,7,2,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.6<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.5 | 2.2 | 38.2 |
| Kyshawn George (WAS) | 99% | 35.5<br><sub>30,38,36,33,31</sub> | 15.9<br><sub>28,19,17,12,5</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>6,3,8,7,9</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 4.4<br><sub>7,5,2,5,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>5,4,3,2,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.9 | 2.6 | 25.8 |
| Trae Young (WAS) | 99% | 35.1<br><sub>30,35,33,34,31</sub> | 17.5<br><sub>12,15,26,16,17</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>2,2,5,1,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 9.1<br><sub>10,12,12,4,6</sub> | 7.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>3,2,5,2,2</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.9 | 0.2 | 2.6 | 29.4 |
| Bilal Coulibaly (WAS) | 99% | 23.5<br><sub>19,24,23,22,12</sub> | 6.9<br><sub>0,7,5,7,0</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>1,3,2,2,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>2,0,1,0,1</sub> |  | 0.8<br><sub>0,1,1,1,0</sub> | 0.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.7 | 1.0 | 11.6 |
| Tre Johnson (WAS) | 98% | 19.2<br><sub>24,15,20,15,19</sub> | 7.5<br><sub>22,0,11,10,8</sub> |  | 1.8<br><sub>1,1,1,1,2</sub> |  | 0.9<br><sub>1,0,0,1,1</sub> |  | 1.2<br><sub>6,0,3,2,2</sub> |  | 0.4 | 0.1 | 0.7 | 10.2 |
| Will Riley (WAS) | 98% | 16.9<br><sub>21,22,15,20,18</sub> | 5.9<br><sub>7,10,5,6,5</sub> |  | 2.0<br><sub>2,2,2,1,1</sub> |  | 1.2<br><sub>2,2,1,0,2</sub> |  | 0.7<br><sub>1,1,1,2,1</sub> |  | 0.4 | 0.2 | 0.8 | 9.1 |
| Khris Middleton (WAS) | 91% | 15.9<br><sub>3,12,16,21,5</sub> | 4.6<br><sub>0,3,5,2,1</sub> |  | 2.4<br><sub>1,2,3,6,0</sub> |  | 1.4<br><sub>1,0,2,3,0</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.1 | 0.9 | 8.4 |
| Bub Carrington (WAS) | 52% | 14.3<br><sub>-,-,-,-,17</sub> | 4.3<br><sub>-,-,-,-,5</sub> |  | 1.6<br><sub>-,-,-,-,0</sub> |  | 1.7<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,1</sub> |  | 0.3 | 0.1 | 0.8 | 7.6 |
| Deandre Ayton (WAS) | 52% | 12.5<br><sub>10,-,-,-,-</sub> | 3.5<br><sub>4,-,-,-,-</sub> |  | 3.5<br><sub>2,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 7.5 |
| Anthony Gill (WAS) | 26% | 8.5<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.8 |
| Felix Okpara (WAS) | 58% | 7.7<br><sub>-,-,-,-,3</sub> | 3.4<br><sub>-,-,-,-,4</sub> |  | 1.8<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.3 | 0.4 | 5.6 |
| John Ukomadu (WAS) | 52% | 7.7<br><sub>-,-,-,-,3</sub> | 2.6<br><sub>-,-,-,-,1</sub> |  | 1.8<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.3 | 0.3 | 4.9 |
| Tre Mann (WAS) | 52% | 7.6<br><sub>2,-,-,-,3</sub> | 2.6<br><sub>0,-,-,-,0</sub> |  | 1.0<br><sub>0,-,-,-,1</sub> |  | 0.8<br><sub>0,-,-,-,1</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |

</details>

<details><summary>if Alex Sarr plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 99% | 36.5<br><sub>37,37,41,38,-</sub> | 29.5<br><sub>27,33,14,36,-</sub> | 26.5 · –<br><sub>o 52% · u 48%</sub> | 8.8<br><sub>6,10,18,6,-</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 7.5<br><sub>6,3,7,11,-</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 3.4<br><sub>4,7,0,5,-</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.4 | 0.6 | 3.0 | 45.9 |
| Paul George (BOS) | 91% | 32.1<br><sub>34,34,37,-,25</sub> | 18.7<br><sub>16,9,22,-,10</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>10,5,6,-,3</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.3<br><sub>3,3,5,-,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.8<br><sub>0,1,4,-,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.8 | 0.4 | 2.1 | 28.4 |
| Payton Pritchard (BOS) | 92% | 29.6<br><sub>33,33,27,-,-</sub> | 14.5<br><sub>23,20,7,-,-</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>1,2,1,-,-</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>5,5,2,-,-</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>1,2,1,-,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.1 | 1.2 | 22.8 |
| Neemias Queta (BOS) | 99% | 25.5<br><sub>19,27,22,-,27</sub> | 11.9<br><sub>10,8,7,-,17</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 8.6<br><sub>6,6,5,-,7</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>2,3,3,-,4</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.3<br><sub>1,1,1,-,1</sub> |  | 0.6 | 1.1 | 1.5 | 22.8 |
| Baylor Scheierman (BOS) | 99% | 25.0<br><sub>16,19,28,30,26</sub> | 9.3<br><sub>4,2,14,12,25</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 5.6<br><sub>5,2,10,5,14</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>3,2,2,3,5</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.6<br><sub>0,0,4,4,5</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.1 | 0.9 | 17.4 |
| Mitchell Robinson (BOS) | 99% | 22.5<br><sub>22,21,26,28,-</sub> | 6.4<br><sub>4,7,6,7,-</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 8.3<br><sub>5,15,6,7,-</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 0.9<br><sub>0,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.9 | 1.1 | 0.9 | 15.6 |
| Sam Hauser (BOS) | 99% | 21.7<br><sub>15,13,13,30,22</sub> | 7.8<br><sub>2,3,2,16,14</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>2,2,3,3,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>0,1,0,3,4</sub> |  | 1.6<br><sub>0,1,0,4,4</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.6 | 0.2 | 0.3 | 12.5 |
| Hugo Gonzalez (BOS) | 88% | 19.7<br><sub>7,12,-,17,28</sub> | 5.7<br><sub>0,11,-,3,6</sub> |  | 4.3<br><sub>0,1,-,6,8</sub> |  | 1.1<br><sub>0,0,-,0,2</sub> |  | 0.6<br><sub>0,2,-,0,0</sub> |  | 0.8 | 0.5 | 0.7 | 11.1 |
| Jordan Walsh (BOS) | 91% | 16.9<br><sub>19,13,9,13,18</sub> | 5.6<br><sub>17,2,3,5,11</sub> |  | 3.5<br><sub>5,0,0,3,5</sub> |  | 0.8<br><sub>0,0,1,1,0</sub> |  | 0.7<br><sub>3,0,1,1,3</sub> |  | 0.6 | 0.3 | 0.4 | 9.8 |
| Luka Garza (BOS) | 72% | 14.7<br><sub>4,-,-,17,21</sub> | 7.2<br><sub>2,-,-,2,20</sub> |  | 3.0<br><sub>0,-,-,3,1</sub> |  | 1.2<br><sub>0,-,-,1,3</sub> |  | 0.7<br><sub>0,-,-,0,3</sub> |  | 0.4 | 0.5 | 0.6 | 11.5 |
| Ron Harper Jr. (BOS) | 64% | 13.4<br><sub>1,-,-,13,20</sub> | 4.9<br><sub>0,-,-,6,6</sub> |  | 1.7<br><sub>0,-,-,1,2</sub> |  | 0.8<br><sub>0,-,-,0,1</sub> |  | 0.7<br><sub>0,-,-,2,2</sub> |  | 0.5 | 0.2 | 0.4 | 7.4 |
| Mike Conley (BOS) | 58% | 12.6<br><sub>-,-,-,15,10</sub> | 3.8<br><sub>-,-,-,6,0</sub> |  | 1.4<br><sub>-,-,-,1,1</sub> |  | 2.5<br><sub>-,-,-,5,5</sub> |  | 0.5<br><sub>-,-,-,2,0</sub> |  | 0.6 | 0.1 | 0.5 | 7.7 |
| Devin Carter (BOS) | 52% | 8.6<br><sub>-,-,-,-,4</sub> | 3.5<br><sub>-,-,-,-,0</sub> |  | 1.6<br><sub>-,-,-,-,2</sub> |  | 1.3<br><sub>-,-,-,-,3</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.6 | 6.3 |
| Chris Cenac Jr. (BOS) | 30% | 8.3<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.8 |
| Anthony Davis (WAS) | 99% | 36.0<br><sub>37,40,33,32,33</sub> | 22.4<br><sub>19,37,15,12,25</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 11.5<br><sub>14,16,14,11,13</sub> | 10.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>4,4,7,2,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.6<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.6 | 2.2 | 36.9 |
| AJ Dybantsa (WAS) | 99% | 35.8<br><sub>35,35,35,35,34</sub> | 16.5<br><sub>25,22,16,12,15</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 7.6<br><sub>14,8,10,10,4</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>3,2,2,1,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.3<br><sub>1,2,0,0,3</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 0.5 | 2.4 | 27.3 |
| Kyshawn George (WAS) | 99% | 34.5<br><sub>30,38,36,33,31</sub> | 15.4<br><sub>28,19,17,12,5</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>6,3,8,7,9</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 4.3<br><sub>7,5,2,5,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>5,4,3,2,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.9 | 2.5 | 25.0 |
| Trae Young (WAS) | 99% | 33.9<br><sub>30,35,33,34,31</sub> | 16.8<br><sub>12,15,26,16,17</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>2,2,5,1,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 8.7<br><sub>10,12,12,4,6</sub> | 7.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>3,2,5,2,2</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.8 | 0.2 | 2.5 | 28.1 |
| Alex Sarr (WAS) | 100% | 26.8<br><sub>29,19,29,27,31</sub> | 9.8<br><sub>4,2,6,13,17</sub> | 7.5 · – | 5.7<br><sub>6,5,5,4,4</sub> | 5.5 | 1.9<br><sub>2,2,2,4,2</sub> | 1.5 | 1.2<br><sub>1,0,0,1,3</sub> | 0.5 | 0.5 | 1.2 | 1.1 | 17.4 |
| Bilal Coulibaly (WAS) | 99% | 19.7<br><sub>19,24,23,22,12</sub> | 5.8<br><sub>0,7,5,7,0</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>1,3,2,2,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.1<br><sub>2,0,1,0,1</sub> |  | 0.6<br><sub>0,1,1,1,0</sub> | 0.5<br><sub>o 55% · u 45%</sub> | 0.6 | 0.5 | 0.8 | 9.8 |
| Tre Johnson (WAS) | 98% | 16.9<br><sub>24,15,20,15,19</sub> | 6.7<br><sub>22,0,11,10,8</sub> |  | 1.6<br><sub>1,1,1,1,2</sub> |  | 0.8<br><sub>1,0,0,1,1</sub> |  | 1.0<br><sub>6,0,3,2,2</sub> |  | 0.3 | 0.1 | 0.7 | 9.0 |
| Will Riley (WAS) | 98% | 14.8<br><sub>21,22,15,20,18</sub> | 5.1<br><sub>7,10,5,6,5</sub> |  | 1.7<br><sub>2,2,2,1,1</sub> |  | 1.0<br><sub>2,2,1,0,2</sub> |  | 0.5<br><sub>1,1,1,2,1</sub> |  | 0.4 | 0.1 | 0.7 | 7.8 |
| Khris Middleton (WAS) | 91% | 13.0<br><sub>3,12,16,21,5</sub> | 3.6<br><sub>0,3,5,2,1</sub> |  | 2.0<br><sub>1,2,3,6,0</sub> |  | 1.1<br><sub>1,0,2,3,0</sub> |  | 0.4<br><sub>0,1,0,0,0</sub> |  | 0.3 | 0.1 | 0.8 | 6.7 |
| Bub Carrington (WAS) | 52% | 12.5<br><sub>-,-,-,-,17</sub> | 3.7<br><sub>-,-,-,-,5</sub> |  | 1.3<br><sub>-,-,-,-,0</sub> |  | 1.5<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.2 | 0.1 | 0.8 | 6.5 |
| Deandre Ayton (WAS) | 52% | 9.2<br><sub>10,-,-,-,-</sub> | 2.7<br><sub>4,-,-,-,-</sub> |  | 2.6<br><sub>2,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 5.6 |
| Anthony Gill (WAS) | 26% | 6.6<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |
| Felix Okpara (WAS) | 58% | 6.4<br><sub>-,-,-,-,3</sub> | 2.9<br><sub>-,-,-,-,4</sub> |  | 1.5<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.1 | 0.2 | 0.4 | 4.9 |
| John Ukomadu (WAS) | 52% | 6.4<br><sub>-,-,-,-,3</sub> | 2.4<br><sub>-,-,-,-,1</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.3 |
| Tre Mann (WAS) | 52% | 6.0<br><sub>2,-,-,-,3</sub> | 2.2<br><sub>0,-,-,-,0</sub> |  | 0.8<br><sub>0,-,-,-,1</sub> |  | 0.7<br><sub>0,-,-,-,1</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.7 |

</details>


### LAC @ CHA
Out: PJ Hall (CHA), Kon Knueppel (CHA), Liam McNeeley (CHA), Hannes Steinbach (CHA), Bradley Beal (LAC), Yanic Konan Niederhauser (LAC)

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 98% | 33.7<br><sub>34,-,37,35,41</sub> | 19.7<br><sub>18,-,35,18,22</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>6,-,4,4,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.2<br><sub>9,-,4,8,6</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>4,-,2,2,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.7 | 2.8 | 28.9 |
| Darius Garland | 99% | 31.9<br><sub>33,20,32,34,38</sub> | 18.5<br><sub>28,8,16,22,28</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>2,3,2,1,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 6.3<br><sub>7,8,7,7,7</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>5,1,1,3,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.2 | 3.3 | 27.3 |
| Rui Hachimura | 99% | 29.5<br><sub>32,-,24,30,33</sub> | 12.7<br><sub>17,-,7,16,14</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>2,-,2,11,8</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>1,-,0,0,1</sub> |  | 1.7<br><sub>3,-,1,3,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.3 | 1.1 | 19.0 |
| Derrick Jones Jr. | 99% | 27.4<br><sub>28,33,30,25,32</sub> | 10.1<br><sub>11,27,9,6,16</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,7,5,6,3</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 1.1<br><sub>0,0,1,3,0</sub> |  | 1.1<br><sub>0,4,0,0,4</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.0 | 0.8 | 0.9 | 15.1 |
| Brook Lopez | 99% | 24.0<br><sub>15,29,26,23,27</sub> | 10.4<br><sub>6,26,1,7,0</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>4,11,7,2,2</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>2,2,1,1,2</sub> |  | 1.2<br><sub>2,4,0,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.6 | 1.0 | 0.9 | 16.2 |
| Max Strus | 99% | 22.3<br><sub>30,28,24,21,24</sub> | 7.0<br><sub>3,3,10,5,3</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>5,5,4,4,9</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>4,3,5,1,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>1,1,1,1,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.6 | 0.1 | 0.9 | 12.9 |
| Kris Dunn | 99% | 18.5<br><sub>24,28,21,15,14</sub> | 4.9<br><sub>2,5,5,0,4</sub> |  | 2.6<br><sub>7,2,6,3,0</sub> |  | 2.4<br><sub>1,4,2,4,1</sub> |  | 0.4<br><sub>0,0,1,0,0</sub> |  | 1.3 | 0.2 | 0.9 | 9.9 |
| Keaton Wagler | 99% | 17.6<br><sub>15,29,17,16,17</sub> | 8.7<br><sub>9,29,9,10,7</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>2,3,1,8,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>1,4,1,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8<br><sub>1,4,0,1,1</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.6 | 0.1 | 1.4 | 13.2 |
| Isaiah Jackson | 99% | 16.4<br><sub>17,14,22,11,25</sub> | 7.1<br><sub>10,11,10,7,6</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>6,5,4,3,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>0,2,1,0,2</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.8 | 0.9 | 12.6 |
| Kobe Sanders | 91% | 14.3<br><sub>-,30,7,14,14</sub> | 4.9<br><sub>-,7,2,6,6</sub> |  | 1.7<br><sub>-,5,1,1,3</sub> |  | 1.1<br><sub>-,2,0,0,1</sub> |  | 0.6<br><sub>-,1,0,2,2</sub> |  | 0.6 | 0.1 | 0.6 | 7.8 |
| Gradey Dick | 38% | 9.1<br><sub>-,11,-,-,-</sub> | 3.6<br><sub>-,2,-,-,-</sub> |  | 1.4<br><sub>-,2,-,-,-</sub> |  | 0.4<br><sub>-,1,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.4 |
| Baba Miller | 58% | 8.7<br><sub>12,18,-,14,-</sub> | 3.9<br><sub>0,4,-,16,-</sub> |  | 1.3<br><sub>2,6,-,2,-</sub> |  | 0.9<br><sub>1,2,-,0,-</sub> |  | 0.1<br><sub>0,1,-,0,-</sub> |  | 0.4 | 0.2 | 0.5 | 6.1 |
| Jalen Pickett | 25% | 6.1<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.4 |
| Blake Wesley | 52% | 5.9<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 3.7 |

</details>

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 33.5<br><sub>32,40,36,32,33</sub> | 17.8<br><sub>9,24,22,8,4</sub> | 15.5 · –<br><sub>o 54% · u 46%</sub> | 8.4<br><sub>3,14,8,14,9</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>1,1,2,1,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>1,3,4,2,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.7 | 2.5 | 28.6 |
| Brandon Miller | 99% | 33.2<br><sub>35,29,32,36,33</sub> | 20.7<br><sub>12,18,11,25,23</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>3,4,5,9,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>3,2,3,1,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.0<br><sub>2,2,3,4,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.7 | 2.5 | 28.8 |
| Moussa Diabate | 91% | 30.8<br><sub>31,31,36,30,26</sub> | 10.7<br><sub>10,19,15,11,10</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 10.4<br><sub>9,11,9,10,16</sub> | 10.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>3,2,3,1,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 0.9 | 1.4 | 23.7 |
| Coby White | 99% | 29.1<br><sub>30,31,33,33,30</sub> | 19.9<br><sub>25,20,21,16,21</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>3,2,5,2,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>4,3,9,8,6</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>4,4,4,2,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.2 | 3.0 | 27.9 |
| Grayson Allen | 99% | 28.5<br><sub>27,35,34,27,29</sub> | 13.8<br><sub>10,13,15,10,16</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>9,4,2,5,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.9<br><sub>3,3,3,1,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>2,2,2,2,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.3 | 1.6 | 19.9 |
| Grant Williams | 96% | 20.3<br><sub>23,19,19,19,22</sub> | 7.0<br><sub>13,0,11,2,8</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>4,4,0,4,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>1,1,0,4,0</sub> |  | 1.0<br><sub>3,0,3,0,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.6 | 0.4 | 0.9 | 11.6 |
| Christian Anderson | 98% | 16.2<br><sub>22,9,7,21,16</sub> | 6.8<br><sub>4,3,2,10,12</sub> |  | 1.8<br><sub>5,0,0,4,3</sub> |  | 2.2<br><sub>3,0,0,1,2</sub> |  | 1.0<br><sub>0,1,0,2,4</sub> |  | 0.5 | 0.2 | 1.0 | 10.7 |
| Ryan Kalkbrenner | 99% | 16.1<br><sub>16,11,13,13,18</sub> | 4.8<br><sub>4,0,2,2,5</sub> |  | 4.2<br><sub>4,2,5,2,3</sub> |  | 1.1<br><sub>2,2,1,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.7 | 10.1 |
| Dennis Schroder | 86% | 15.8<br><sub>-,16,15,21,12</sub> | 5.7<br><sub>-,8,1,12,2</sub> | 6.5 · –<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>-,2,0,1,2</sub> |  | 2.5<br><sub>-,1,2,2,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.5<br><sub>-,1,0,2,0</sub> |  | 0.5 | 0.1 | 1.3 | 9.9 |
| Royce O'Neale | 38% | 13.8<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.5 | 7.2 |
| Sion James | 99% | 13.3<br><sub>13,13,15,8,4</sub> | 3.0<br><sub>6,4,3,0,0</sub> |  | 2.1<br><sub>6,2,4,1,1</sub> |  | 1.2<br><sub>1,0,0,1,0</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.4 | 0.1 | 0.5 | 6.3 |
| Tidjane Salaun | 64% | 11.7<br><sub>11,5,-,-,15</sub> | 4.1<br><sub>6,2,-,-,9</sub> |  | 2.8<br><sub>1,2,-,-,2</sub> |  | 0.6<br><sub>1,0,-,-,0</sub> |  | 0.5<br><sub>1,0,-,-,3</sub> |  | 0.3 | 0.2 | 0.5 | 7.5 |

</details>


### PHX @ DET
Out: Cade Cunningham (DET), Javonte Green (DET), Taurean Prince (DET), Paul Reed (DET), Collin Gillespie (PHX), Mark Williams (PHX)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Huerter AST over 2.5 (3+) | PHX @ DET | draftkings | 1.88 | 1.87 | 1.55 | 64.4% | 50.0% | 53.4% | +0.2% | +21.0% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 105.7–110.9 | PHX 36% | 2.79 / 1.56 | DET -5.5 | 216.5 | DET -5.5 covers 49%; o214.5 54% |
| Expected (weighted by chance each plays) | 106.0–111.1 | PHX 36% | 2.78 / 1.56 | DET -5.5 | 216.5 | DET -5.5 covers 49%; o214.5 55% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Duren (DET) | Questionable | 55% | 17.9 | 10.6 | 6.3 | 1.4 | 0.0 | 0.5 | 0.8 | 1.6 | 18.4 | small |
| Luke Kennard (PHX) | Doubtful | 20% | 18.7 | 6.3 | 2.1 | 1.4 | 0.9 | 0.6 | 0.1 | 0.8 | 9.8 | small |

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 37.7<br><sub>35,35,39,36,33</sub> | 25.8<br><sub>31,31,19,22,33</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>5,0,3,0,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 5.8<br><sub>4,5,7,3,2</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>3,1,1,1,4</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.3 | 3.5 | 34.9 |
| Dillon Brooks | 99% | 33.7<br><sub>27,36,36,31,31</sub> | 19.2<br><sub>20,32,33,28,16</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>3,2,3,4,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>2,0,2,1,4</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.2<br><sub>2,3,5,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.2 | 2.0 | 25.4 |
| Miles Bridges | 99% | 32.9<br><sub>28,27,25,29,33</sub> | 15.9<br><sub>13,13,11,26,19</sub> | 13.5 · –<br><sub>o 54% · u 46%</sub> | 6.9<br><sub>4,8,3,6,8</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>4,2,2,2,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,3,1,2,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.5 | 1.5 | 25.8 |
| Dejounte Murray | 98% | 26.5<br><sub>-,-,18,20,18</sub> | 12.8<br><sub>-,-,12,8,11</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>-,-,2,6,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.3<br><sub>-,-,2,4,1</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.2<br><sub>-,-,1,0,1</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 1.3 | 0.3 | 2.6 | 21.4 |
| Jordan Goodwin | 99% | 24.7<br><sub>27,16,24,22,17</sub> | 8.3<br><sub>5,0,14,10,0</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>7,4,8,2,3</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>7,1,0,2,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>1,0,2,2,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.5 | 0.3 | 1.1 | 15.8 |
| Khaman Maluach | 99% | 24.5<br><sub>26,25,28,19,24</sub> | 8.0<br><sub>11,10,4,0,12</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 7.5<br><sub>11,7,9,5,10</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 0.9<br><sub>0,3,0,0,3</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 1.4 | 16.5 |
| Oso Ighodaro | 99% | 23.8<br><sub>20,19,19,14,21</sub> | 5.6<br><sub>4,4,3,2,4</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 5.4<br><sub>2,3,4,2,7</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>3,3,2,1,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.7 | 1.3 | 13.4 |
| Ryan Dunn | 99% | 21.0<br><sub>12,19,20,19,24</sub> | 5.2<br><sub>10,2,5,0,4</sub> |  | 4.6<br><sub>7,2,6,2,3</sub> |  | 1.2<br><sub>0,1,1,2,0</sub> |  | 0.6<br><sub>2,0,1,0,0</sub> |  | 0.9 | 0.5 | 0.8 | 11.0 |
| Jamaree Bouyea | 67% | 10.1<br><sub>3,12,1,3,3</sub> | 3.3<br><sub>0,0,0,7,0</sub> |  | 1.2<br><sub>0,1,0,0,1</sub> |  | 1.4<br><sub>0,1,0,1,2</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.6 | 6.0 |
| Rasheer Fleming | 67% | 9.2<br><sub>2,2,1,3,3</sub> | 3.3<br><sub>0,2,0,2,0</sub> |  | 1.6<br><sub>1,0,0,0,0</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.3 | 0.5 | 5.3 |
| Pat Spencer | 63% | 9.2<br><sub>2,-,1,3,-</sub> | 2.9<br><sub>0,-,0,0,-</sub> |  | 1.1<br><sub>0,-,0,0,-</sub> |  | 1.4<br><sub>0,-,0,1,-</sub> |  | 0.2<br><sub>0,-,0,0,-</sub> |  | 0.4 | 0.1 | 0.7 | 5.4 |
| Duop Reath | 52% | 8.1<br><sub>2,2,-,-,-</sub> | 2.9<br><sub>0,2,-,-,-</sub> |  | 1.7<br><sub>1,3,-,-,-</sub> |  | 0.3<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.9 |
| Drew Timme | 80% | 8.1<br><sub>-,-,-,-,3</sub> | 2.8<br><sub>-,-,-,-,0</sub> |  | 1.5<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.1 | 0.5 | 4.9 |

</details>

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 33.7<br><sub>35,37,28,33,35</sub> | 18.4<br><sub>24,22,20,23,21</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 3.8<br><sub>3,2,1,2,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 5.6<br><sub>4,3,6,4,3</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.3<br><sub>2,4,4,5,5</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.2 | 0.2 | 2.3 | 27.8 |
| Ausar Thompson | 99% | 31.8<br><sub>33,35,29,30,32</sub> | 13.0<br><sub>11,18,12,9,12</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 8.3<br><sub>4,13,11,8,9</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 6.0<br><sub>6,10,7,2,6</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 2.0 | 1.3 | 2.3 | 27.3 |
| Isaiah Joe | 98% | 31.4<br><sub>36,32,31,32,35</sub> | 16.1<br><sub>15,21,12,5,15</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>0,1,5,3,4</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.4<br><sub>1,0,8,4,7</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.9<br><sub>4,5,2,1,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.4 | 0.2 | 1.4 | 22.9 |
| Duncan Robinson | 99% | 31.2<br><sub>27,30,30,32,32</sub> | 15.0<br><sub>12,10,15,18,10</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>1,1,2,3,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>1,3,2,2,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.6<br><sub>1,1,3,3,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.2 | 1.3 | 20.0 |
| Kevin Huerter | 99% | 28.1<br><sub>26,31,31,25,19</sub> | 11.7<br><sub>6,9,9,10,8</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 3.5<br><sub>8,4,7,1,1</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.5<br><sub>5,3,3,2,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>0,1,1,2,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.5 | 1.6 | 18.6 |
| John Collins | 99% | 26.3<br><sub>23,28,24,33,18</sub> | 13.3<br><sub>8,14,18,19,8</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 5.3<br><sub>3,3,4,9,1</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>1,0,1,2,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.3<br><sub>0,2,4,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.8 | 1.7 | 19.8 |
| Tolu Smith | 72% | 18.8<br><sub>-,4,24,21,25</sub> | 6.8<br><sub>-,1,11,6,4</sub> |  | 6.5<br><sub>-,1,10,8,9</sub> |  | 1.3<br><sub>-,0,0,4,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.1 | 14.6 |
| Ronald Holland II | 99% | 18.8<br><sub>13,14,19,19,16</sub> | 7.6<br><sub>6,6,8,5,9</sub> |  | 3.8<br><sub>3,3,1,5,3</sub> |  | 1.6<br><sub>2,1,2,2,0</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.4 | 1.1 | 12.9 |
| Ebuka Okorie | 67% | 15.3<br><sub>-,-,20,15,15</sub> | 7.3<br><sub>-,-,5,13,10</sub> |  | 1.6<br><sub>-,-,1,1,0</sub> |  | 1.4<br><sub>-,-,2,1,0</sub> |  | 0.6<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.1 | 0.9 | 10.3 |
| Elijah Harkless | 52% | 13.1<br><sub>14,13,-,-,-</sub> | 4.7<br><sub>6,0,-,-,-</sub> |  | 1.6<br><sub>1,1,-,-,-</sub> |  | 3.1<br><sub>2,2,-,-,-</sub> |  | 0.4<br><sub>1,0,-,-,-</sub> |  | 0.6 | 0.2 | 1.0 | 9.4 |
| Chaz Lanier | 64% | 12.4<br><sub>-,2,4,-,10</sub> | 4.3<br><sub>-,0,0,-,5</sub> |  | 1.1<br><sub>-,0,1,-,0</sub> |  | 0.7<br><sub>-,0,0,-,0</sub> |  | 0.6<br><sub>-,0,0,-,1</sub> |  | 0.3 | 0.1 | 0.2 | 6.0 |
| Isaac Jones | 38% | 6.6<br><sub>-,-,-,-,5</sub> | 2.2<br><sub>-,-,-,-,4</sub> |  | 1.9<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.4 | 0.4 | 4.5 |

</details>


### GSW @ IND
Out: Johnny Furphy (IND), Quenton Jackson (IND), Ben Sheppard (IND), Jimmy Butler III (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 113.3–116.8 | GSW 40% | 2.52 / 1.66 | IND -3.5 | 229.5 | IND -3.5 covers 51%; o229.5 51% |
| Expected (weighted by chance each plays) | 113.8–116.9 | GSW 40% | 2.49 / 1.67 | IND -3.5 | 230.5 | IND -3.5 covers 50%; o229.5 52% |
| if Stephen Curry plays | 114.4–115.2 | GSW 48% | 2.10 / 1.91 | IND -1.5 | 229.5 | IND -3.5 covers 43%; o229.5 50% |
| if Draymond Green plays | 113.7–116.1 | GSW 43% | 2.34 / 1.75 | IND -2.5 | 229.5 | IND -3.5 covers 48%; o229.5 50% |
| if Tyrese Haliburton plays | 113.0–118.2 | GSW 35% | 2.83 / 1.55 | IND -5.5 | 231.5 | IND -3.5 covers 56%; o229.5 53% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephen Curry (GSW) | Questionable | 55% | 30.6 | 26.8 | 3.7 | 4.5 | 4.4 | 1.0 | 0.4 | 2.3 | 34.9 | full tables below |
| Draymond Green (GSW) | Questionable | 55% | 27.6 | 7.4 | 5.5 | 5.9 | 0.9 | 1.0 | 0.7 | 2.3 | 18.7 | full tables below |
| Tyrese Haliburton (IND) | Questionable | 55% | 25.6 | 14.8 | 3.4 | 7.0 | 2.0 | 1.2 | 0.5 | 1.9 | 25.2 | full tables below |

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 98% | 35.6<br><sub>36,37,33,37,30</sub> | 18.3<br><sub>21,12,23,24,4</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 5.7<br><sub>3,9,7,6,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.5<br><sub>5,1,7,6,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>3,3,3,4,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.3 | 1.9 | 28.5 |
| Yaxel Lendeborg | 99% | 34.6<br><sub>34,26,33,36,33</sub> | 21.1<br><sub>22,8,25,27,12</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 7.9<br><sub>8,9,9,7,8</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>3,4,8,9,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>4,0,0,3,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.7 | 3.0 | 33.7 |
| De'Anthony Melton | 88% | 27.1<br><sub>24,22,-,24,25</sub> | 12.7<br><sub>13,6,-,10,19</sub> |  | 4.1<br><sub>1,5,-,3,2</sub> |  | 3.7<br><sub>3,3,-,3,2</sub> |  | 2.0<br><sub>1,0,-,2,5</sub> |  | 1.6 | 0.6 | 2.1 | 20.5 |
| Gui Santos | 98% | 25.0<br><sub>25,22,24,25,22</sub> | 10.8<br><sub>9,13,16,6,6</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>5,8,1,1,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.9<br><sub>3,1,6,4,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>1,2,4,0,0</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.0 | 0.4 | 1.6 | 18.4 |
| Charles Bassey | 99% | 21.4<br><sub>22,18,21,24,15</sub> | 10.3<br><sub>7,14,14,12,5</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 8.2<br><sub>6,11,9,7,2</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 1.2<br><sub>3,1,0,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.4 | 19.7 |
| Georges Niang | 99% | 20.8<br><sub>14,25,24,18,16</sub> | 8.2<br><sub>5,2,9,6,7</sub> |  | 3.1<br><sub>0,4,3,2,1</sub> |  | 1.4<br><sub>0,0,4,0,2</sub> |  | 1.3<br><sub>1,0,1,2,1</sub> |  | 0.4 | 0.2 | 0.9 | 12.7 |
| Brandon Williams | 96% | 19.0<br><sub>18,15,18,13,15</sub> | 12.5<br><sub>15,13,12,2,22</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>4,1,3,0,1</sub> |  | 2.8<br><sub>2,1,2,0,0</sub> |  | 0.8<br><sub>1,0,1,0,3</sub> |  | 0.7 | 0.4 | 1.5 | 17.6 |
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
| Andrew Nembhard | 98% | 34.2<br><sub>27,35,27,28,38</sub> | 15.3<br><sub>5,10,5,4,11</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>2,2,2,3,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 9.2<br><sub>5,12,6,4,10</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>1,2,1,0,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.2 | 2.8 | 27.4 |
| Pascal Siakam | 98% | 32.6<br><sub>33,33,25,28,30</sub> | 23.4<br><sub>38,24,22,20,19</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>2,8,1,6,5</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>4,2,4,3,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>3,3,3,4,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.4 | 2.1 | 33.5 |
| Aaron Nesmith | 91% | 32.3<br><sub>34,32,30,33,34</sub> | 15.1<br><sub>6,16,17,10,32</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>5,4,2,6,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.9<br><sub>1,3,4,4,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>1,2,2,2,6</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.5 | 1.6 | 22.4 |
| Ivica Zubac | 97% | 30.1<br><sub>30,19,24,32,36</sub> | 14.1<br><sub>5,12,16,14,28</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 11.6<br><sub>11,4,12,13,16</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>1,2,4,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.7 | 1.9 | 28.1 |
| Kelly Oubre Jr. | 98% | 29.9<br><sub>31,24,32,33,31</sub> | 13.7<br><sub>17,14,16,14,8</sub> |  | 4.6<br><sub>4,3,5,7,4</sub> |  | 1.5<br><sub>2,2,1,0,2</sub> |  | 1.6<br><sub>3,1,4,2,2</sub> |  | 1.2 | 0.7 | 1.4 | 19.8 |
| Obi Toppin | 98% | 19.4<br><sub>18,16,24,20,18</sub> | 11.2<br><sub>8,8,13,9,9</sub> |  | 3.8<br><sub>3,2,6,5,4</sub> |  | 1.8<br><sub>0,3,1,0,3</sub> |  | 1.4<br><sub>0,2,2,1,1</sub> |  | 0.6 | 0.2 | 1.1 | 16.9 |
| T.J. McConnell | 91% | 17.2<br><sub>18,-,17,15,18</sub> | 8.9<br><sub>14,-,5,4,8</sub> |  | 2.3<br><sub>3,-,1,1,3</sub> |  | 5.7<br><sub>6,-,6,4,2</sub> |  | 0.2<br><sub>0,-,1,0,0</sub> |  | 1.2 | 0.2 | 1.5 | 16.9 |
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
| Brandin Podziemski (GSW) | 98% | 35.4<br><sub>36,37,33,37,30</sub> | 18.3<br><sub>21,12,23,24,4</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 5.7<br><sub>3,9,7,6,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.5<br><sub>5,1,7,6,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>3,3,3,4,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.3 | 1.9 | 28.5 |
| Yaxel Lendeborg (GSW) | 99% | 34.6<br><sub>34,26,33,36,33</sub> | 20.9<br><sub>22,8,25,27,12</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 7.9<br><sub>8,9,9,7,8</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>3,4,8,9,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>4,0,0,3,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.7 | 3.0 | 33.5 |
| De'Anthony Melton (GSW) | 88% | 27.1<br><sub>24,22,-,24,25</sub> | 12.7<br><sub>13,6,-,10,19</sub> |  | 4.1<br><sub>1,5,-,3,2</sub> |  | 3.7<br><sub>3,3,-,3,2</sub> |  | 2.0<br><sub>1,0,-,2,5</sub> |  | 1.6 | 0.6 | 2.1 | 20.5 |
| Gui Santos (GSW) | 98% | 25.1<br><sub>25,22,24,25,22</sub> | 10.8<br><sub>9,13,16,6,6</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>5,8,1,1,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.9<br><sub>3,1,6,4,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>1,2,4,0,0</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.0 | 0.4 | 1.6 | 18.4 |
| Charles Bassey (GSW) | 99% | 21.4<br><sub>22,18,21,24,15</sub> | 10.3<br><sub>7,14,14,12,5</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 8.2<br><sub>6,11,9,7,2</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 1.2<br><sub>3,1,0,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.4 | 19.7 |
| Georges Niang (GSW) | 99% | 20.8<br><sub>14,25,24,18,16</sub> | 8.2<br><sub>5,2,9,6,7</sub> |  | 3.1<br><sub>0,4,3,2,1</sub> |  | 1.4<br><sub>0,0,4,0,2</sub> |  | 1.3<br><sub>1,0,1,2,1</sub> |  | 0.4 | 0.2 | 0.9 | 12.7 |
| Brandon Williams (GSW) | 96% | 19.0<br><sub>18,15,18,13,15</sub> | 12.5<br><sub>15,13,12,2,22</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>4,1,3,0,1</sub> |  | 2.8<br><sub>2,1,2,0,0</sub> |  | 0.9<br><sub>1,0,1,0,3</sub> |  | 0.7 | 0.4 | 1.5 | 17.6 |
| Will Richard (GSW) | 64% | 18.1<br><sub>12,9,18,-,-</sub> | 5.3<br><sub>0,0,2,-,-</sub> |  | 2.2<br><sub>4,0,4,-,-</sub> |  | 1.2<br><sub>2,3,0,-,-</sub> |  | 0.6<br><sub>0,0,0,-,-</sub> |  | 0.9 | 0.2 | 0.7 | 8.7 |
| Al Horford (GSW) | 99% | 17.4<br><sub>16,7,22,21,5</sub> | 5.5<br><sub>5,0,12,5,0</sub> |  | 4.1<br><sub>5,3,4,4,0</sub> |  | 1.9<br><sub>3,0,4,2,0</sub> |  | 0.8<br><sub>1,0,4,1,0</sub> |  | 0.4 | 0.9 | 0.5 | 11.5 |
| Gary Payton II (GSW) | 97% | 17.2<br><sub>14,-,14,10,14</sub> | 6.4<br><sub>6,-,0,0,4</sub> |  | 3.1<br><sub>2,-,3,4,1</sub> |  | 1.3<br><sub>0,-,1,2,3</sub> |  | 0.5<br><sub>0,-,0,0,0</sub> |  | 0.9 | 0.2 | 0.7 | 10.8 |
| LJ Cryer (GSW) | 52% | 12.9<br><sub>-,-,3,-,-</sub> | 6.0<br><sub>-,-,6,-,-</sub> |  | 1.1<br><sub>-,-,0,-,-</sub> |  | 1.3<br><sub>-,-,0,-,-</sub> |  | 1.0<br><sub>-,-,2,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 8.3 |
| Graham Ike (GSW) | 86% | 10.2<br><sub>-,2,-,2,-</sub> | 4.1<br><sub>-,0,-,0,-</sub> |  | 2.5<br><sub>-,1,-,0,-</sub> |  | 1.0<br><sub>-,0,-,0,-</sub> |  | 0.2<br><sub>-,0,-,0,-</sub> |  | 0.4 | 0.5 | 0.6 | 7.7 |
| Malevy Leons (GSW) | 43% | 8.7<br><sub>-,-,3,-,-</sub> | 2.4<br><sub>-,-,0,-,-</sub> |  | 1.8<br><sub>-,-,2,-,-</sub> |  | 0.6<br><sub>-,-,2,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 4.9 |
| Andrew Nembhard (IND) | 98% | 32.3<br><sub>27,35,27,28,38</sub> | 13.6<br><sub>5,10,5,4,11</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>2,2,2,3,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 7.8<br><sub>5,12,6,4,10</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>1,2,1,0,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.2 | 2.4 | 24.1 |
| Pascal Siakam (IND) | 98% | 31.9<br><sub>33,33,25,28,30</sub> | 22.3<br><sub>38,24,22,20,19</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>2,8,1,6,5</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>4,2,4,3,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>3,3,3,4,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.4 | 2.0 | 31.8 |
| Aaron Nesmith (IND) | 91% | 30.1<br><sub>34,32,30,33,34</sub> | 13.6<br><sub>6,16,17,10,32</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>5,4,2,6,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.4<br><sub>1,3,4,4,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>1,2,2,2,6</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.4 | 1.3 | 20.0 |
| Ivica Zubac (IND) | 97% | 28.0<br><sub>30,19,24,32,36</sub> | 12.8<br><sub>5,12,16,14,28</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 10.7<br><sub>11,4,12,13,16</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>1,2,4,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.7 | 1.6 | 25.5 |
| Kelly Oubre Jr. (IND) | 98% | 27.5<br><sub>31,24,32,33,31</sub> | 12.5<br><sub>17,14,16,14,8</sub> |  | 4.2<br><sub>4,3,5,7,4</sub> |  | 1.3<br><sub>2,2,1,0,2</sub> |  | 1.4<br><sub>3,1,4,2,2</sub> |  | 1.1 | 0.6 | 1.1 | 18.0 |
| Tyrese Haliburton (IND) | 100% | 25.6<br><sub>16,-,21,26,-</sub> | 14.8<br><sub>12,-,33,14,-</sub> | 15.5 · – | 3.4<br><sub>2,-,3,2,-</sub> | 3.5 | 7.0<br><sub>6,-,4,8,-</sub> | 6.5 | 2.0<br><sub>2,-,6,2,-</sub> | 1.5 | 1.2 | 0.5 | 1.9 | 25.2 |
| Obi Toppin (IND) | 98% | 18.3<br><sub>18,16,24,20,18</sub> | 10.3<br><sub>8,8,13,9,9</sub> |  | 3.7<br><sub>3,2,6,5,4</sub> |  | 1.6<br><sub>0,3,1,0,3</sub> |  | 1.3<br><sub>0,2,2,1,1</sub> |  | 0.6 | 0.2 | 1.0 | 15.6 |
| T.J. McConnell (IND) | 91% | 15.6<br><sub>18,-,17,15,18</sub> | 7.7<br><sub>14,-,5,4,8</sub> |  | 2.2<br><sub>3,-,1,1,3</sub> |  | 4.7<br><sub>6,-,6,4,2</sub> |  | 0.2<br><sub>0,-,1,0,0</sub> |  | 1.0 | 0.2 | 1.3 | 14.6 |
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
| Brandin Podziemski (GSW) | 98% | 34.3<br><sub>36,37,33,37,30</sub> | 15.9<br><sub>21,12,23,24,4</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>3,9,7,6,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>5,1,7,6,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>3,3,3,4,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.3 | 1.6 | 25.5 |
| Yaxel Lendeborg (GSW) | 99% | 33.5<br><sub>34,26,33,36,33</sub> | 18.4<br><sub>22,8,25,27,12</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 8.0<br><sub>8,9,9,7,8</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>3,4,8,9,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>4,0,0,3,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.7 | 2.7 | 30.8 |
| Stephen Curry (GSW) | 100% | 30.6<br><sub>-,31,27,30,33</sub> | 26.8<br><sub>-,47,23,24,40</sub> | 25.5 · – | 3.7<br><sub>-,2,1,4,4</sub> | 3.5 | 4.5<br><sub>-,3,6,2,3</sub> | 3.5 | 4.4<br><sub>-,9,6,3,8</sub> | 4.5 | 1.0 | 0.4 | 2.3 | 34.9 |
| De'Anthony Melton (GSW) | 88% | 24.1<br><sub>24,22,-,24,25</sub> | 10.0<br><sub>13,6,-,10,19</sub> |  | 3.7<br><sub>1,5,-,3,2</sub> |  | 3.2<br><sub>3,3,-,3,2</sub> |  | 1.6<br><sub>1,0,-,2,5</sub> |  | 1.3 | 0.5 | 1.7 | 16.9 |
| Gui Santos (GSW) | 98% | 21.6<br><sub>25,22,24,25,22</sub> | 8.8<br><sub>9,13,16,6,6</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>5,8,1,1,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>3,1,6,4,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9<br><sub>1,2,4,0,0</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.8 | 0.3 | 1.3 | 15.3 |
| Charles Bassey (GSW) | 99% | 17.4<br><sub>22,18,21,24,15</sub> | 7.8<br><sub>7,14,14,12,5</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 6.6<br><sub>6,11,9,7,2</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 1.0<br><sub>3,1,0,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.1 | 15.4 |
| Georges Niang (GSW) | 99% | 17.4<br><sub>14,25,24,18,16</sub> | 6.2<br><sub>5,2,9,6,7</sub> |  | 2.6<br><sub>0,4,3,2,1</sub> |  | 1.1<br><sub>0,0,4,0,2</sub> |  | 1.0<br><sub>1,0,1,2,1</sub> |  | 0.3 | 0.2 | 0.7 | 10.0 |
| Brandon Williams (GSW) | 96% | 15.2<br><sub>18,15,18,13,15</sub> | 9.2<br><sub>15,13,12,2,22</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>4,1,3,0,1</sub> |  | 2.2<br><sub>2,1,2,0,0</sub> |  | 0.6<br><sub>1,0,1,0,3</sub> |  | 0.5 | 0.3 | 1.2 | 13.3 |
| Gary Payton II (GSW) | 97% | 13.8<br><sub>14,-,14,10,14</sub> | 4.9<br><sub>6,-,0,0,4</sub> |  | 2.5<br><sub>2,-,3,4,1</sub> |  | 1.0<br><sub>0,-,1,2,3</sub> |  | 0.3<br><sub>0,-,0,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 8.4 |
| Al Horford (GSW) | 99% | 13.5<br><sub>16,7,22,21,5</sub> | 4.0<br><sub>5,0,12,5,0</sub> |  | 3.2<br><sub>5,3,4,4,0</sub> |  | 1.4<br><sub>3,0,4,2,0</sub> |  | 0.5<br><sub>1,0,4,1,0</sub> |  | 0.3 | 0.7 | 0.4 | 8.7 |
| Will Richard (GSW) | 64% | 12.7<br><sub>12,9,18,-,-</sub> | 3.6<br><sub>0,0,2,-,-</sub> |  | 1.6<br><sub>4,0,4,-,-</sub> |  | 0.9<br><sub>2,3,0,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.6 | 0.1 | 0.4 | 6.1 |
| LJ Cryer (GSW) | 52% | 8.4<br><sub>-,-,3,-,-</sub> | 4.0<br><sub>-,-,6,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,2,-,-</sub> |  | 0.2 | 0.0 | 0.4 | 5.6 |
| Graham Ike (GSW) | 86% | 7.1<br><sub>-,2,-,2,-</sub> | 3.0<br><sub>-,0,-,0,-</sub> |  | 1.8<br><sub>-,1,-,0,-</sub> |  | 0.8<br><sub>-,0,-,0,-</sub> |  | 0.1<br><sub>-,0,-,0,-</sub> |  | 0.2 | 0.4 | 0.4 | 5.5 |
| Malevy Leons (GSW) | 43% | 6.4<br><sub>-,-,3,-,-</sub> | 1.8<br><sub>-,-,0,-,-</sub> |  | 1.3<br><sub>-,-,2,-,-</sub> |  | 0.5<br><sub>-,-,2,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 3.6 |
| Andrew Nembhard (IND) | 98% | 34.1<br><sub>27,35,27,28,38</sub> | 15.2<br><sub>5,10,5,4,11</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>2,2,2,3,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 9.1<br><sub>5,12,6,4,10</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>1,2,1,0,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.2 | 2.8 | 27.2 |
| Pascal Siakam (IND) | 98% | 32.7<br><sub>33,33,25,28,30</sub> | 23.2<br><sub>38,24,22,20,19</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>2,8,1,6,5</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>4,2,4,3,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>3,3,3,4,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.4 | 2.1 | 33.3 |
| Aaron Nesmith (IND) | 91% | 32.3<br><sub>34,32,30,33,34</sub> | 14.9<br><sub>6,16,17,10,32</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>5,4,2,6,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.9<br><sub>1,3,4,4,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>1,2,2,2,6</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.5 | 1.6 | 22.2 |
| Ivica Zubac (IND) | 97% | 30.0<br><sub>30,19,24,32,36</sub> | 13.9<br><sub>5,12,16,14,28</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 11.5<br><sub>11,4,12,13,16</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>1,2,4,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.7 | 1.8 | 27.8 |
| Kelly Oubre Jr. (IND) | 98% | 29.9<br><sub>31,24,32,33,31</sub> | 13.7<br><sub>17,14,16,14,8</sub> |  | 4.6<br><sub>4,3,5,7,4</sub> |  | 1.5<br><sub>2,2,1,0,2</sub> |  | 1.6<br><sub>3,1,4,2,2</sub> |  | 1.2 | 0.7 | 1.4 | 19.8 |
| Obi Toppin (IND) | 98% | 19.5<br><sub>18,16,24,20,18</sub> | 11.2<br><sub>8,8,13,9,9</sub> |  | 3.9<br><sub>3,2,6,5,4</sub> |  | 1.8<br><sub>0,3,1,0,3</sub> |  | 1.4<br><sub>0,2,2,1,1</sub> |  | 0.6 | 0.2 | 1.1 | 16.9 |
| T.J. McConnell (IND) | 91% | 17.2<br><sub>18,-,17,15,18</sub> | 8.8<br><sub>14,-,5,4,8</sub> |  | 2.3<br><sub>3,-,1,1,3</sub> |  | 5.6<br><sub>6,-,6,4,2</sub> |  | 0.2<br><sub>0,-,1,0,0</sub> |  | 1.2 | 0.2 | 1.5 | 16.7 |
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
| Brandin Podziemski (GSW) | 98% | 34.3<br><sub>36,37,33,37,30</sub> | 17.6<br><sub>21,12,23,24,4</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>3,9,7,6,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>5,1,7,6,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>3,3,3,4,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.3 | 1.7 | 27.0 |
| Yaxel Lendeborg (GSW) | 99% | 33.2<br><sub>34,26,33,36,33</sub> | 21.1<br><sub>22,8,25,27,12</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 7.9<br><sub>8,9,9,7,8</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>3,4,8,9,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>4,0,0,3,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.7 | 2.9 | 33.2 |
| Draymond Green (GSW) | 100% | 27.6<br><sub>24,26,-,-,32</sub> | 7.4<br><sub>7,5,-,-,10</sub> | 5.5 · – | 5.5<br><sub>0,10,-,-,4</sub> | 5.5 | 5.9<br><sub>1,9,-,-,7</sub> | 6.5 | 0.9<br><sub>1,0,-,-,1</sub> | 0.5 | 1.0 | 0.7 | 2.3 | 18.7 |
| De'Anthony Melton (GSW) | 88% | 25.1<br><sub>24,22,-,24,25</sub> | 11.8<br><sub>13,6,-,10,19</sub> |  | 3.8<br><sub>1,5,-,3,2</sub> |  | 3.2<br><sub>3,3,-,3,2</sub> |  | 1.9<br><sub>1,0,-,2,5</sub> |  | 1.4 | 0.6 | 1.9 | 18.7 |
| Gui Santos (GSW) | 98% | 21.2<br><sub>25,22,24,25,22</sub> | 9.6<br><sub>9,13,16,6,6</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>5,8,1,1,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.3<br><sub>3,1,6,4,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0<br><sub>1,2,4,0,0</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.8 | 0.3 | 1.3 | 15.8 |
| Charles Bassey (GSW) | 99% | 17.9<br><sub>22,18,21,24,15</sub> | 9.0<br><sub>7,14,14,12,5</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 6.8<br><sub>6,11,9,7,2</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 1.0<br><sub>3,1,0,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.2 | 16.8 |
| Georges Niang (GSW) | 99% | 17.2<br><sub>14,25,24,18,16</sub> | 7.0<br><sub>5,2,9,6,7</sub> |  | 2.6<br><sub>0,4,3,2,1</sub> |  | 1.1<br><sub>0,0,4,0,2</sub> |  | 1.1<br><sub>1,0,1,2,1</sub> |  | 0.3 | 0.1 | 0.7 | 10.6 |
| Brandon Williams (GSW) | 96% | 16.8<br><sub>18,15,18,13,15</sub> | 11.5<br><sub>15,13,12,2,22</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>4,1,3,0,1</sub> |  | 2.3<br><sub>2,1,2,0,0</sub> |  | 0.8<br><sub>1,0,1,0,3</sub> |  | 0.6 | 0.3 | 1.4 | 15.9 |
| Gary Payton II (GSW) | 97% | 15.3<br><sub>14,-,14,10,14</sub> | 6.0<br><sub>6,-,0,0,4</sub> |  | 2.7<br><sub>2,-,3,4,1</sub> |  | 1.1<br><sub>0,-,1,2,3</sub> |  | 0.4<br><sub>0,-,0,0,0</sub> |  | 0.7 | 0.2 | 0.7 | 9.8 |
| Will Richard (GSW) | 64% | 14.4<br><sub>12,9,18,-,-</sub> | 4.5<br><sub>0,0,2,-,-</sub> |  | 1.7<br><sub>4,0,4,-,-</sub> |  | 0.9<br><sub>2,3,0,-,-</sub> |  | 0.5<br><sub>0,0,0,-,-</sub> |  | 0.7 | 0.2 | 0.5 | 7.1 |
| Al Horford (GSW) | 99% | 14.2<br><sub>16,7,22,21,5</sub> | 4.8<br><sub>5,0,12,5,0</sub> |  | 3.3<br><sub>5,3,4,4,0</sub> |  | 1.5<br><sub>3,0,4,2,0</sub> |  | 0.6<br><sub>1,0,4,1,0</sub> |  | 0.3 | 0.7 | 0.4 | 9.7 |
| LJ Cryer (GSW) | 52% | 9.5<br><sub>-,-,3,-,-</sub> | 4.8<br><sub>-,-,6,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.9<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,2,-,-</sub> |  | 0.2 | 0.0 | 0.4 | 6.4 |
| Graham Ike (GSW) | 86% | 7.1<br><sub>-,2,-,2,-</sub> | 3.1<br><sub>-,0,-,0,-</sub> |  | 1.8<br><sub>-,1,-,0,-</sub> |  | 0.7<br><sub>-,0,-,0,-</sub> |  | 0.1<br><sub>-,0,-,0,-</sub> |  | 0.3 | 0.4 | 0.4 | 5.6 |
| Malevy Leons (GSW) | 43% | 6.5<br><sub>-,-,3,-,-</sub> | 1.9<br><sub>-,-,0,-,-</sub> |  | 1.4<br><sub>-,-,2,-,-</sub> |  | 0.4<br><sub>-,-,2,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 3.7 |
| Andrew Nembhard (IND) | 98% | 34.1<br><sub>27,35,27,28,38</sub> | 15.3<br><sub>5,10,5,4,11</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>2,2,2,3,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 9.1<br><sub>5,12,6,4,10</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>1,2,1,0,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.2 | 2.8 | 27.3 |
| Pascal Siakam (IND) | 98% | 32.6<br><sub>33,33,25,28,30</sub> | 23.2<br><sub>38,24,22,20,19</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>2,8,1,6,5</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>4,2,4,3,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>3,3,3,4,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.4 | 2.1 | 33.3 |
| Aaron Nesmith (IND) | 91% | 32.3<br><sub>34,32,30,33,34</sub> | 15.0<br><sub>6,16,17,10,32</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>5,4,2,6,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.9<br><sub>1,3,4,4,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>1,2,2,2,6</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.5 | 1.6 | 22.2 |
| Kelly Oubre Jr. (IND) | 98% | 30.0<br><sub>31,24,32,33,31</sub> | 13.7<br><sub>17,14,16,14,8</sub> |  | 4.6<br><sub>4,3,5,7,4</sub> |  | 1.5<br><sub>2,2,1,0,2</sub> |  | 1.6<br><sub>3,1,4,2,2</sub> |  | 1.2 | 0.7 | 1.4 | 19.8 |
| Ivica Zubac (IND) | 97% | 30.0<br><sub>30,19,24,32,36</sub> | 14.0<br><sub>5,12,16,14,28</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 11.6<br><sub>11,4,12,13,16</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>1,2,4,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.7 | 1.8 | 27.9 |
| Obi Toppin (IND) | 98% | 19.5<br><sub>18,16,24,20,18</sub> | 11.2<br><sub>8,8,13,9,9</sub> |  | 3.9<br><sub>3,2,6,5,4</sub> |  | 1.8<br><sub>0,3,1,0,3</sub> |  | 1.4<br><sub>0,2,2,1,1</sub> |  | 0.6 | 0.2 | 1.1 | 16.9 |
| T.J. McConnell (IND) | 91% | 17.1<br><sub>18,-,17,15,18</sub> | 8.8<br><sub>14,-,5,4,8</sub> |  | 2.3<br><sub>3,-,1,1,3</sub> |  | 5.6<br><sub>6,-,6,4,2</sub> |  | 0.2<br><sub>0,-,1,0,0</sub> |  | 1.2 | 0.2 | 1.5 | 16.7 |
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
| Donovan Mitchell PRA under 34.5 | CLE @ ORL | draftkings | 1.92 | 1.92 | 1.58 | 63.4% | 48.7% | 52.2% | +0.1% | +21.6% | 0.0% |

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell | 99% | 32.6<br><sub>36,37,29,37,36</sub> | 23.4<br><sub>22,31,20,38,23</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>6,5,5,4,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.5<br><sub>4,8,3,4,7</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.4<br><sub>2,4,2,6,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.5 | 0.4 | 2.5 | 32.0 |
| James Harden | 99% | 32.3<br><sub>32,35,26,37,36</sub> | 17.7<br><sub>19,12,20,16,24</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>5,5,5,3,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 5.9<br><sub>9,5,4,9,9</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>4,4,2,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.5 | 3.0 | 27.7 |
| Evan Mobley | 99% | 30.3<br><sub>-,-,25,36,35</sub> | 13.8<br><sub>-,-,2,25,12</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 7.0<br><sub>-,-,6,10,8</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>-,-,1,4,4</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>-,-,0,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.8 | 1.3 | 1.8 | 23.9 |
| Jarrett Allen | 97% | 26.6<br><sub>32,32,24,24,32</sub> | 11.2<br><sub>22,14,7,4,15</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>12,9,4,3,12</sub> | 8.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>1,4,1,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.4 | 20.2 |
| Peyton Watson | 96% | 23.8<br><sub>28,31,22,31,21</sub> | 9.9<br><sub>18,18,2,7,10</sub> |  | 3.4<br><sub>4,4,4,4,2</sub> |  | 1.6<br><sub>2,0,1,4,0</sub> |  | 1.1<br><sub>1,4,0,0,0</sub> |  | 0.7 | 1.0 | 1.3 | 14.9 |
| Sam Merrill | 99% | 21.6<br><sub>23,26,18,28,30</sub> | 7.3<br><sub>14,5,4,6,12</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>3,0,1,4,2</sub> |  | 1.5<br><sub>2,5,1,2,2</sub> |  | 1.2<br><sub>2,1,0,0,4</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.7 | 0.2 | 0.6 | 10.8 |
| Meleek Thomas | 98% | 17.4<br><sub>16,-,-,21,17</sub> | 8.0<br><sub>5,-,-,6,13</sub> |  | 1.9<br><sub>2,-,-,3,2</sub> |  | 1.3<br><sub>0,-,-,2,1</sub> |  | 1.1<br><sub>1,-,-,0,2</sub> |  | 0.8 | 0.2 | 0.8 | 11.2 |
| Jaylon Tyson | 84% | 17.3<br><sub>28,24,29,-,13</sub> | 6.3<br><sub>4,3,10,-,0</sub> |  | 2.6<br><sub>5,1,3,-,0</sub> |  | 1.3<br><sub>3,0,2,-,0</sub> |  | 0.8<br><sub>0,1,2,-,0</sub> |  | 0.5 | 0.2 | 0.9 | 10.2 |
| Norchad Omier | 80% | 12.1<br><sub>-,-,17,15,15</sub> | 3.7<br><sub>-,-,8,2,4</sub> |  | 3.8<br><sub>-,-,9,5,5</sub> |  | 1.0<br><sub>-,-,1,2,0</sub> |  | 0.2<br><sub>-,-,1,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 8.5 |
| Tyrese Proctor | 98% | 11.7<br><sub>21,20,27,6,5</sub> | 4.2<br><sub>2,8,6,0,0</sub> |  | 1.4<br><sub>1,2,4,0,1</sub> |  | 1.2<br><sub>2,1,1,0,0</sub> |  | 0.4<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 6.8 |
| Thomas Bryant | 52% | 8.9<br><sub>16,16,-,-,-</sub> | 4.0<br><sub>7,6,-,-,-</sub> |  | 2.4<br><sub>6,3,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.4<br><sub>1,1,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 6.8 |
| Mario Hezonja | 58% | 8.7<br><sub>-,11,15,-,-</sub> | 3.6<br><sub>-,7,4,-,-</sub> |  | 2.2<br><sub>-,2,5,-,-</sub> |  | 0.7<br><sub>-,0,1,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.5 |
| Craig Porter Jr. | 52% | 7.1<br><sub>3,1,-,-,-</sub> | 1.8<br><sub>0,0,-,-,-</sub> |  | 1.4<br><sub>1,0,-,-,-</sub> |  | 1.1<br><sub>1,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 4.3 |
| Zack Austin | 76% | 6.6<br><sub>3,4,9,5,-</sub> | 2.9<br><sub>3,0,6,2,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.4<br><sub>0,1,0,0,-</sub> |  | 0.3<br><sub>1,0,1,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.5 |
| Ernest Udeh Jr. | 58% | 6.0<br><sub>-,1,-,-,-</sub> | 0.3<br><sub>-,0,-,-,-</sub> |  | 2.9<br><sub>-,1,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 1.9 | 0.2 | 2.2 | 3.7 |
| Khalifa Diop | 52% | 5.4<br><sub>3,1,-,-,-</sub> | 2.4<br><sub>0,1,-,-,-</sub> |  | 1.2<br><sub>1,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 4.0 |

</details>

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Desmond Bane | 99% | 35.5<br><sub>36,35,34,36,28</sub> | 21.8<br><sub>22,20,19,20,18</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>2,3,2,4,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 4.0<br><sub>2,3,2,4,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.5<br><sub>7,3,5,4,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.4 | 2.1 | 29.8 |
| Wendell Carter Jr. | 99% | 33.0<br><sub>35,27,31,31,26</sub> | 12.8<br><sub>7,13,18,6,7</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 8.5<br><sub>9,7,11,10,7</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>2,2,0,1,0</sub> |  | 0.9<br><sub>0,1,0,0,1</sub> |  | 0.9 | 0.8 | 1.6 | 23.5 |
| Tristan da Silva | 98% | 32.4<br><sub>31,30,28,32,33</sub> | 15.4<br><sub>23,14,5,15,17</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>8,3,1,3,5</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.2<br><sub>1,1,0,2,5</sub> |  | 2.8<br><sub>7,4,1,5,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.3 | 1.2 | 21.8 |
| Anthony Black | 99% | 31.4<br><sub>32,30,25,30,31</sub> | 15.3<br><sub>11,8,5,10,26</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>8,8,4,8,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.4<br><sub>8,3,6,6,8</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.5<br><sub>0,0,1,2,5</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.5 | 0.6 | 2.2 | 25.2 |
| Jalen Suggs | 99% | 29.4<br><sub>23,27,21,27,31</sub> | 13.6<br><sub>4,13,3,22,26</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 4.8<br><sub>3,5,6,5,10</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>4,1,3,4,7</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>1,1,1,5,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.6 | 0.5 | 2.7 | 23.6 |
| Goga Bitadze | 98% | 24.2<br><sub>18,29,26,28,28</sub> | 8.0<br><sub>5,8,6,6,16</sub> | 9.5 · –<br><sub>o 43% · u 57%</sub> | 7.7<br><sub>1,9,9,11,7</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>0,1,0,2,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.5 | 1.2 | 17.5 |
| Kevin Porter Jr. | 86% | 21.0<br><sub>13,14,22,17,21</sub> | 11.9<br><sub>0,5,24,14,10</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>5,4,5,1,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>3,2,3,2,0</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 0.7<br><sub>0,0,3,0,2</sub> |  | 1.3 | 0.2 | 1.8 | 19.5 |
| Nikola Vucevic | 91% | 14.1<br><sub>15,8,10,11,13</sub> | 5.8<br><sub>6,0,0,0,4</sub> |  | 4.0<br><sub>1,2,3,5,5</sub> |  | 1.4<br><sub>0,0,0,1,2</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.6 | 11.2 |
| Jevon Carter | 88% | 12.2<br><sub>-,1,6,6,12</sub> | 4.8<br><sub>-,0,0,3,2</sub> |  | 1.1<br><sub>-,0,0,0,1</sub> |  | 1.4<br><sub>-,0,0,1,3</sub> |  | 0.7<br><sub>-,0,0,0,0</sub> |  | 0.5 | 0.1 | 0.4 | 7.4 |
| Jamal Cain | 67% | 11.4<br><sub>-,1,-,2,4</sub> | 4.5<br><sub>-,0,-,0,3</sub> |  | 2.1<br><sub>-,0,-,0,1</sub> |  | 0.5<br><sub>-,0,-,0,0</sub> |  | 0.4<br><sub>-,0,-,0,1</sub> |  | 0.3 | 0.1 | 0.5 | 7.1 |
| Jase Richardson | 64% | 10.9<br><sub>-,1,-,2,4</sub> | 4.3<br><sub>-,0,-,4,4</sub> |  | 1.1<br><sub>-,0,-,0,0</sub> |  | 1.2<br><sub>-,0,-,0,0</sub> |  | 0.3<br><sub>-,0,-,0,0</sub> |  | 0.4 | 0.1 | 0.5 | 6.6 |
| Alex Morales | 58% | 8.4<br><sub>-,-,-,-,4</sub> | 1.9<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 3.9 |
| Colin Castleton | 52% | 6.6<br><sub>-,-,-,-,4</sub> | 2.2<br><sub>-,-,-,-,0</sub> |  | 2.0<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 4.6 |

</details>


### DAL @ BKN
Out: Drake Powell (BKN), Ben Saraf (BKN), Nolan Traore (BKN), Moritz Wagner (BKN), Sergio de Larrea (DAL), Dereck Lively II (DAL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 113.8–110.8 | DAL 58% | 1.71 / 2.41 | BKN +3.5 | 224.5 | BKN +3.5 covers 51%; o224.5 50% |
| Expected (weighted by chance each plays) | 115.1–110.9 | DAL 61% | 1.63 / 2.58 | BKN +4.5 | 225.5 | BKN +3.5 covers 48%; o224.5 53% |
| if Kyrie Irving plays | 115.8–110.9 | DAL 63% | 1.58 / 2.73 | BKN +5.5 | 226.5 | BKN +3.5 covers 45%; o224.5 54% |
| if P.J. Washington plays | 115.1–110.8 | DAL 62% | 1.62 / 2.61 | BKN +4.5 | 225.5 | BKN +3.5 covers 47%; o224.5 53% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kyrie Irving (DAL) | Questionable | 55% | 33.9 | 21.7 | 4.2 | 4.8 | 2.6 | 1.3 | 0.5 | 1.9 | 30.7 | full tables below |
| Jett Howard (DAL) | Questionable | 55% | 9.1 | 4.1 | 1.0 | 0.5 | 0.5 | 0.2 | 0.1 | 0.5 | 5.7 | small |
| P.J. Washington (DAL) | Doubtful | 20% | 31.6 | 14.9 | 6.3 | 1.7 | 1.9 | 1.0 | 0.9 | 1.7 | 22.9 | full tables below |

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 37.4<br><sub>31,40,41,37,38</sub> | 29.9<br><sub>17,28,38,25,35</sub> | 27.5 · –<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>7,8,7,8,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 7.7<br><sub>5,10,8,10,11</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>2,1,2,0,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.8 | 1.0 | 3.7 | 44.5 |
| Daniel Gafford | 99% | 30.0<br><sub>18,33,33,31,29</sub> | 14.1<br><sub>2,5,32,22,16</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 8.2<br><sub>1,8,11,9,11</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>3,0,5,1,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.4<br><sub>0,0,3,2,1</sub> |  | 1.3 | 1.9 | 1.6 | 24.6 |
| Zaccharie Risacher | 99% | 28.2<br><sub>25,22,23,15,28</sub> | 10.6<br><sub>3,6,6,3,18</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>2,2,4,1,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.4<br><sub>1,0,2,1,0</sub> |  | 1.2<br><sub>1,0,0,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.2 | 0.8 | 1.3 | 16.7 |
| Caleb Martin | 98% | 26.2<br><sub>-,-,-,16,28</sub> | 7.5<br><sub>-,-,-,7,4</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.9<br><sub>-,-,-,3,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>-,-,-,2,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.9<br><sub>-,-,-,1,0</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 1.3 | 0.4 | 1.1 | 14.2 |
| Naji Marshall | 98% | 24.5<br><sub>20,19,5,19,19</sub> | 12.2<br><sub>9,4,0,9,3</sub> |  | 3.2<br><sub>1,5,1,1,3</sub> |  | 3.0<br><sub>0,2,0,1,2</sub> |  | 0.8<br><sub>0,0,0,1,0</sub> |  | 1.3 | 0.1 | 1.6 | 18.4 |
| Morez Johnson Jr. | 99% | 23.8<br><sub>23,15,14,18,22</sub> | 9.3<br><sub>8,10,4,9,2</sub> |  | 4.8<br><sub>4,3,2,2,8</sub> |  | 2.2<br><sub>2,1,1,2,1</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.3 | 1.5 | 16.3 |
| Santi Aldama | 99% | 22.3<br><sub>22,2,32,21,15</sub> | 9.8<br><sub>17,0,5,10,3</sub> |  | 4.6<br><sub>4,0,11,3,1</sub> |  | 1.8<br><sub>0,0,3,1,3</sub> |  | 1.2<br><sub>1,0,1,2,0</sub> |  | 0.7 | 0.5 | 1.1 | 16.3 |
| Walter Clayton Jr. | 98% | 21.2<br><sub>18,12,5,4,21</sub> | 8.8<br><sub>2,2,0,8,16</sub> |  | 2.6<br><sub>2,2,0,0,2</sub> |  | 3.2<br><sub>4,1,1,0,1</sub> |  | 1.1<br><sub>0,0,0,2,2</sub> |  | 0.8 | 0.2 | 1.6 | 14.6 |
| Max Christie | 99% | 20.6<br><sub>22,16,17,14,12</sub> | 8.3<br><sub>17,7,3,3,6</sub> |  | 2.3<br><sub>4,0,2,1,1</sub> |  | 1.2<br><sub>1,0,0,1,0</sub> |  | 1.4<br><sub>5,1,1,1,2</sub> |  | 0.6 | 0.3 | 0.9 | 11.8 |
| Marcus Sasser | 52% | 14.6<br><sub>1,-,-,-,1</sub> | 5.4<br><sub>0,-,-,-,0</sub> |  | 1.3<br><sub>0,-,-,-,0</sub> |  | 1.7<br><sub>0,-,-,-,0</sub> |  | 0.7<br><sub>0,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.7 | 8.4 |
| Moussa Cisse | 58% | 8.9<br><sub>5,-,-,2,1</sub> | 2.8<br><sub>0,-,-,0,2</sub> |  | 3.0<br><sub>0,-,-,1,0</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.7 | 0.5 | 6.2 |
| Tobi Lawal | 52% | 8.1<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.7 |

</details>

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 33.0<br><sub>37,31,42,32,35</sub> | 21.3<br><sub>18,24,32,26,25</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 6.3<br><sub>5,8,6,8,11</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>7,4,4,4,1</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.7<br><sub>0,2,1,2,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.2 | 3.5 | 32.2 |
| Trey Murphy III | 99% | 31.8<br><sub>-,-,34,34,-</sub> | 16.3<br><sub>-,-,22,12,-</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>-,-,5,4,-</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>-,-,2,3,-</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>-,-,5,2,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.4 | 1.8 | 24.1 |
| Mikel Brown Jr. | 99% | 27.6<br><sub>29,29,34,30,31</sub> | 14.8<br><sub>24,12,29,18,22</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>6,1,1,5,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>3,3,5,4,8</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 2.3<br><sub>5,2,5,4,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.1 | 2.2 | 22.0 |
| Noah Clowney | 99% | 26.5<br><sub>27,27,31,28,38</sub> | 10.8<br><sub>12,9,9,9,21</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>6,4,3,3,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>2,1,1,2,1</sub> |  | 1.6<br><sub>2,0,2,2,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.7 | 0.7 | 1.2 | 16.5 |
| Day'Ron Sharpe | 92% | 26.1<br><sub>28,28,34,27,27</sub> | 10.1<br><sub>8,4,2,13,5</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 8.8<br><sub>3,9,13,9,8</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>8,5,3,1,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.3<br><sub>0,0,0,1,0</sub> |  | 1.2 | 1.0 | 1.9 | 22.8 |
| Egor Demin | 99% | 21.9<br><sub>18,20,17,17,27</sub> | 10.2<br><sub>3,6,5,10,19</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>1,3,0,0,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 3.2<br><sub>6,3,2,4,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>1,0,0,2,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.3 | 1.8 | 15.9 |
| Danny Wolf | 98% | 21.5<br><sub>27,26,33,32,15</sub> | 8.7<br><sub>11,22,21,8,0</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>11,10,12,6,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>1,4,5,4,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.2<br><sub>2,6,6,2,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.5 | 0.5 | 1.3 | 15.9 |
| Jordan Poole | 97% | 20.4<br><sub>-,-,17,8,23</sub> | 10.9<br><sub>-,-,8,3,10</sub> |  | 1.9<br><sub>-,-,3,1,1</sub> |  | 2.8<br><sub>-,-,3,2,2</sub> |  | 1.7<br><sub>-,-,1,1,2</sub> |  | 0.7 | 0.2 | 1.5 | 15.6 |
| Keon Ellis | 98% | 18.4<br><sub>24,18,16,10,23</sub> | 5.0<br><sub>8,9,0,0,0</sub> |  | 2.0<br><sub>4,0,4,1,2</sub> |  | 1.3<br><sub>2,0,1,0,2</sub> |  | 0.7<br><sub>2,1,0,0,0</sub> |  | 0.9 | 0.4 | 0.6 | 8.3 |
| Grant Nelson | 97% | 15.2<br><sub>9,15,16,-,21</sub> | 3.4<br><sub>0,6,2,-,6</sub> |  | 3.2<br><sub>3,3,3,-,2</sub> |  | 1.9<br><sub>1,3,5,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.5 | 0.9 | 0.8 | 8.5 |
| Chaney Johnson | 63% | 7.6<br><sub>-,-,-,9,1</sub> | 2.4<br><sub>-,-,-,3,0</sub> |  | 1.2<br><sub>-,-,-,1,0</sub> |  | 0.5<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,1,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.2 |
| Josh Minott | 52% | 7.1<br><sub>-,5,-,8,-</sub> | 3.5<br><sub>-,0,-,3,-</sub> |  | 1.2<br><sub>-,1,-,0,-</sub> |  | 0.4<br><sub>-,1,-,0,-</sub> |  | 0.4<br><sub>-,0,-,1,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.1 |
| Tyler Bilodeau | 58% | 5.8<br><sub>-,5,1,5,-</sub> | 2.8<br><sub>-,3,0,0,-</sub> |  | 1.3<br><sub>-,2,0,2,-</sub> |  | 0.4<br><sub>-,0,0,0,-</sub> |  | 0.2<br><sub>-,1,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.5 |

</details>

<details><summary>if P.J. Washington plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle (BKN) | 99% | 33.0<br><sub>37,31,42,32,35</sub> | 21.3<br><sub>18,24,32,26,25</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 6.4<br><sub>5,8,6,8,11</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>7,4,4,4,1</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.7<br><sub>0,2,1,2,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.2 | 3.5 | 32.2 |
| Trey Murphy III (BKN) | 99% | 31.8<br><sub>-,-,34,34,-</sub> | 16.4<br><sub>-,-,22,12,-</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>-,-,5,4,-</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>-,-,2,3,-</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>-,-,5,2,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.4 | 1.8 | 24.1 |
| Mikel Brown Jr. (BKN) | 99% | 27.6<br><sub>29,29,34,30,31</sub> | 14.8<br><sub>24,12,29,18,22</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>6,1,1,5,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>3,3,5,4,8</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 2.2<br><sub>5,2,5,4,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.2 | 2.2 | 22.0 |
| Noah Clowney (BKN) | 99% | 26.5<br><sub>27,27,31,28,38</sub> | 10.7<br><sub>12,9,9,9,21</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>6,4,3,3,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>2,1,1,2,1</sub> |  | 1.5<br><sub>2,0,2,2,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.7 | 0.7 | 1.2 | 16.5 |
| Day'Ron Sharpe (BKN) | 92% | 26.1<br><sub>28,28,34,27,27</sub> | 10.1<br><sub>8,4,2,13,5</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 8.8<br><sub>3,9,13,9,8</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>8,5,3,1,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.3<br><sub>0,0,0,1,0</sub> |  | 1.2 | 1.1 | 1.9 | 22.9 |
| Egor Demin (BKN) | 99% | 21.9<br><sub>18,20,17,17,27</sub> | 10.2<br><sub>3,6,5,10,19</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>1,3,0,0,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 3.2<br><sub>6,3,2,4,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>1,0,0,2,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.3 | 1.8 | 15.9 |
| Danny Wolf (BKN) | 98% | 21.5<br><sub>27,26,33,32,15</sub> | 8.7<br><sub>11,22,21,8,0</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>11,10,12,6,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>1,4,5,4,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.3<br><sub>2,6,6,2,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.5 | 0.5 | 1.3 | 15.9 |
| Jordan Poole (BKN) | 97% | 20.4<br><sub>-,-,17,8,23</sub> | 10.9<br><sub>-,-,8,3,10</sub> |  | 1.9<br><sub>-,-,3,1,1</sub> |  | 2.8<br><sub>-,-,3,2,2</sub> |  | 1.7<br><sub>-,-,1,1,2</sub> |  | 0.7 | 0.2 | 1.5 | 15.6 |
| Keon Ellis (BKN) | 98% | 18.4<br><sub>24,18,16,10,23</sub> | 5.1<br><sub>8,9,0,0,0</sub> |  | 2.0<br><sub>4,0,4,1,2</sub> |  | 1.3<br><sub>2,0,1,0,2</sub> |  | 0.7<br><sub>2,1,0,0,0</sub> |  | 0.9 | 0.4 | 0.6 | 8.3 |
| Grant Nelson (BKN) | 97% | 15.2<br><sub>9,15,16,-,21</sub> | 3.4<br><sub>0,6,2,-,6</sub> |  | 3.2<br><sub>3,3,3,-,2</sub> |  | 1.9<br><sub>1,3,5,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.5 | 0.9 | 0.8 | 8.5 |
| Chaney Johnson (BKN) | 63% | 7.6<br><sub>-,-,-,9,1</sub> | 2.4<br><sub>-,-,-,3,0</sub> |  | 1.3<br><sub>-,-,-,1,0</sub> |  | 0.5<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,1,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.2 |
| Josh Minott (BKN) | 52% | 7.2<br><sub>-,5,-,8,-</sub> | 3.5<br><sub>-,0,-,3,-</sub> |  | 1.2<br><sub>-,1,-,0,-</sub> |  | 0.4<br><sub>-,1,-,0,-</sub> |  | 0.4<br><sub>-,0,-,1,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.1 |
| Tyler Bilodeau (BKN) | 58% | 5.8<br><sub>-,5,1,5,-</sub> | 2.7<br><sub>-,3,0,0,-</sub> |  | 1.3<br><sub>-,2,0,2,-</sub> |  | 0.4<br><sub>-,0,0,0,-</sub> |  | 0.2<br><sub>-,1,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.4 |
| Cooper Flagg (DAL) | 99% | 36.5<br><sub>31,40,41,37,38</sub> | 29.8<br><sub>17,28,38,25,35</sub> | 27.5 · –<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>7,8,7,8,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 7.6<br><sub>5,10,8,10,11</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>2,1,2,0,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.9 | 1.0 | 3.4 | 43.9 |
| P.J. Washington (DAL) | 100% | 31.6<br><sub>21,44,39,28,27</sub> | 14.9<br><sub>11,19,18,15,14</sub> |  | 6.3<br><sub>7,8,8,5,7</sub> |  | 1.7<br><sub>2,0,2,0,1</sub> |  | 1.9<br><sub>1,4,4,3,2</sub> |  | 1.0 | 0.9 | 1.7 | 22.9 |
| Daniel Gafford (DAL) | 99% | 27.5<br><sub>18,33,33,31,29</sub> | 12.9<br><sub>2,5,32,22,16</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 7.3<br><sub>1,8,11,9,11</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>3,0,5,1,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.3<br><sub>0,0,3,2,1</sub> |  | 1.2 | 1.7 | 1.5 | 22.3 |
| Zaccharie Risacher (DAL) | 99% | 25.0<br><sub>25,22,23,15,28</sub> | 9.3<br><sub>3,6,6,3,18</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>2,2,4,1,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.3<br><sub>1,0,2,1,0</sub> |  | 1.1<br><sub>1,0,0,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.7 | 1.1 | 14.8 |
| Caleb Martin (DAL) | 98% | 22.6<br><sub>-,-,-,16,28</sub> | 6.6<br><sub>-,-,-,7,4</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>-,-,-,3,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>-,-,-,2,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.8<br><sub>-,-,-,1,0</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 1.2 | 0.4 | 0.9 | 12.5 |
| Naji Marshall (DAL) | 98% | 20.2<br><sub>20,19,5,19,19</sub> | 9.9<br><sub>9,4,0,9,3</sub> |  | 2.6<br><sub>1,5,1,1,3</sub> |  | 2.5<br><sub>0,2,0,1,2</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 1.1 | 0.1 | 1.3 | 15.0 |
| Walter Clayton Jr. (DAL) | 98% | 18.3<br><sub>18,12,5,4,21</sub> | 7.5<br><sub>2,2,0,8,16</sub> |  | 2.2<br><sub>2,2,0,0,2</sub> |  | 2.9<br><sub>4,1,1,0,1</sub> |  | 0.9<br><sub>0,0,0,2,2</sub> |  | 0.7 | 0.2 | 1.4 | 12.7 |
| Morez Johnson Jr. (DAL) | 99% | 18.3<br><sub>23,15,14,18,22</sub> | 7.2<br><sub>8,10,4,9,2</sub> |  | 3.7<br><sub>4,3,2,2,8</sub> |  | 1.7<br><sub>2,1,1,2,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.2 | 1.1 | 12.5 |
| Santi Aldama (DAL) | 99% | 17.6<br><sub>22,2,32,21,15</sub> | 7.8<br><sub>17,0,5,10,3</sub> |  | 3.6<br><sub>4,0,11,3,1</sub> |  | 1.5<br><sub>0,0,3,1,3</sub> |  | 0.9<br><sub>1,0,1,2,0</sub> |  | 0.6 | 0.4 | 0.9 | 13.0 |
| Max Christie (DAL) | 99% | 17.4<br><sub>22,16,17,14,12</sub> | 7.0<br><sub>17,7,3,3,6</sub> |  | 1.9<br><sub>4,0,2,1,1</sub> |  | 1.1<br><sub>1,0,0,1,0</sub> |  | 1.1<br><sub>5,1,1,1,2</sub> |  | 0.5 | 0.3 | 0.8 | 10.0 |
| Marcus Sasser (DAL) | 52% | 10.0<br><sub>1,-,-,-,1</sub> | 3.7<br><sub>0,-,-,-,0</sub> |  | 0.9<br><sub>0,-,-,-,0</sub> |  | 1.3<br><sub>0,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.5 | 5.9 |
| Moussa Cisse (DAL) | 58% | 6.5<br><sub>5,-,-,2,1</sub> | 2.1<br><sub>0,-,-,0,2</sub> |  | 2.2<br><sub>0,-,-,1,0</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.5 | 0.3 | 4.6 |
| Tobi Lawal (DAL) | 52% | 6.3<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.8 |

</details>

<details><summary>if Kyrie Irving plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle (BKN) | 99% | 33.0<br><sub>37,31,42,32,35</sub> | 21.4<br><sub>18,24,32,26,25</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 6.4<br><sub>5,8,6,8,11</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>7,4,4,4,1</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.7<br><sub>0,2,1,2,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.2 | 3.5 | 32.3 |
| Trey Murphy III (BKN) | 99% | 31.8<br><sub>-,-,34,34,-</sub> | 16.3<br><sub>-,-,22,12,-</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>-,-,5,4,-</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>-,-,2,3,-</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>-,-,5,2,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.4 | 1.8 | 24.0 |
| Mikel Brown Jr. (BKN) | 99% | 27.6<br><sub>29,29,34,30,31</sub> | 14.8<br><sub>24,12,29,18,22</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>6,1,1,5,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>3,3,5,4,8</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 2.2<br><sub>5,2,5,4,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.1 | 2.2 | 22.1 |
| Noah Clowney (BKN) | 99% | 26.5<br><sub>27,27,31,28,38</sub> | 10.8<br><sub>12,9,9,9,21</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>6,4,3,3,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>2,1,1,2,1</sub> |  | 1.5<br><sub>2,0,2,2,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.7 | 0.7 | 1.2 | 16.6 |
| Day'Ron Sharpe (BKN) | 92% | 26.1<br><sub>28,28,34,27,27</sub> | 10.1<br><sub>8,4,2,13,5</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 8.8<br><sub>3,9,13,9,8</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>8,5,3,1,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.2<br><sub>0,0,0,1,0</sub> |  | 1.2 | 1.1 | 1.9 | 22.8 |
| Egor Demin (BKN) | 99% | 21.9<br><sub>18,20,17,17,27</sub> | 10.3<br><sub>3,6,5,10,19</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>1,3,0,0,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 3.2<br><sub>6,3,2,4,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>1,0,0,2,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.3 | 1.8 | 16.0 |
| Danny Wolf (BKN) | 98% | 21.5<br><sub>27,26,33,32,15</sub> | 8.7<br><sub>11,22,21,8,0</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>11,10,12,6,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>1,4,5,4,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.2<br><sub>2,6,6,2,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.5 | 0.5 | 1.3 | 15.9 |
| Jordan Poole (BKN) | 97% | 20.4<br><sub>-,-,17,8,23</sub> | 11.0<br><sub>-,-,8,3,10</sub> |  | 1.9<br><sub>-,-,3,1,1</sub> |  | 2.8<br><sub>-,-,3,2,2</sub> |  | 1.7<br><sub>-,-,1,1,2</sub> |  | 0.7 | 0.2 | 1.5 | 15.7 |
| Keon Ellis (BKN) | 98% | 18.5<br><sub>24,18,16,10,23</sub> | 5.1<br><sub>8,9,0,0,0</sub> |  | 2.0<br><sub>4,0,4,1,2</sub> |  | 1.3<br><sub>2,0,1,0,2</sub> |  | 0.7<br><sub>2,1,0,0,0</sub> |  | 0.9 | 0.4 | 0.6 | 8.4 |
| Grant Nelson (BKN) | 97% | 15.2<br><sub>9,15,16,-,21</sub> | 3.4<br><sub>0,6,2,-,6</sub> |  | 3.2<br><sub>3,3,3,-,2</sub> |  | 1.9<br><sub>1,3,5,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.5 | 0.9 | 0.8 | 8.5 |
| Chaney Johnson (BKN) | 63% | 7.6<br><sub>-,-,-,9,1</sub> | 2.4<br><sub>-,-,-,3,0</sub> |  | 1.2<br><sub>-,-,-,1,0</sub> |  | 0.5<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,1,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.1 |
| Josh Minott (BKN) | 52% | 7.2<br><sub>-,5,-,8,-</sub> | 3.5<br><sub>-,0,-,3,-</sub> |  | 1.2<br><sub>-,1,-,0,-</sub> |  | 0.4<br><sub>-,1,-,0,-</sub> |  | 0.4<br><sub>-,0,-,1,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.2 |
| Tyler Bilodeau (BKN) | 58% | 5.8<br><sub>-,5,1,5,-</sub> | 2.8<br><sub>-,3,0,0,-</sub> |  | 1.3<br><sub>-,2,0,2,-</sub> |  | 0.4<br><sub>-,0,0,0,-</sub> |  | 0.2<br><sub>-,1,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.4 |
| Cooper Flagg (DAL) | 99% | 36.9<br><sub>31,40,41,37,38</sub> | 27.9<br><sub>17,28,38,25,35</sub> | 27.5 · –<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>7,8,7,8,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 7.1<br><sub>5,10,8,10,11</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>2,1,2,0,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.9 | 1.1 | 3.2 | 41.8 |
| Kyrie Irving (DAL) | 100% | 33.9<br><sub>29,37,30,35,-</sub> | 21.7<br><sub>15,15,16,18,-</sub> | 19.5 · – | 4.2<br><sub>2,5,4,4,-</sub> | 3.5 | 4.8<br><sub>4,6,8,6,-</sub> | 4.5 | 2.6<br><sub>1,0,2,0,-</sub> | 2.5 | 1.3 | 0.5 | 1.9 | 30.7 |
| Daniel Gafford (DAL) | 99% | 27.9<br><sub>18,33,33,31,29</sub> | 12.5<br><sub>2,5,32,22,16</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 7.6<br><sub>1,8,11,9,11</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>3,0,5,1,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.4<br><sub>0,0,3,2,1</sub> |  | 1.2 | 1.8 | 1.4 | 22.1 |
| Zaccharie Risacher (DAL) | 99% | 25.7<br><sub>25,22,23,15,28</sub> | 9.1<br><sub>3,6,6,3,18</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>2,2,4,1,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.2<br><sub>1,0,2,1,0</sub> |  | 1.0<br><sub>1,0,0,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.8 | 1.1 | 14.7 |
| Caleb Martin (DAL) | 98% | 23.6<br><sub>-,-,-,16,28</sub> | 6.5<br><sub>-,-,-,7,4</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.5<br><sub>-,-,-,3,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>-,-,-,2,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.8<br><sub>-,-,-,1,0</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 1.2 | 0.4 | 0.9 | 12.5 |
| Naji Marshall (DAL) | 98% | 21.0<br><sub>20,19,5,19,19</sub> | 9.7<br><sub>9,4,0,9,3</sub> |  | 2.8<br><sub>1,5,1,1,3</sub> |  | 2.4<br><sub>0,2,0,1,2</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 1.2 | 0.1 | 1.3 | 14.8 |
| Morez Johnson Jr. (DAL) | 99% | 19.4<br><sub>23,15,14,18,22</sub> | 7.2<br><sub>8,10,4,9,2</sub> |  | 3.9<br><sub>4,3,2,2,8</sub> |  | 1.6<br><sub>2,1,1,2,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.2 | 1.1 | 12.8 |
| Santi Aldama (DAL) | 99% | 18.1<br><sub>22,2,32,21,15</sub> | 7.6<br><sub>17,0,5,10,3</sub> |  | 3.9<br><sub>4,0,11,3,1</sub> |  | 1.4<br><sub>0,0,3,1,3</sub> |  | 0.8<br><sub>1,0,1,2,0</sub> |  | 0.6 | 0.4 | 0.9 | 12.8 |
| Walter Clayton Jr. (DAL) | 98% | 16.2<br><sub>18,12,5,4,21</sub> | 6.4<br><sub>2,2,0,8,16</sub> |  | 2.0<br><sub>2,2,0,0,2</sub> |  | 2.3<br><sub>4,1,1,0,1</sub> |  | 0.8<br><sub>0,0,0,2,2</sub> |  | 0.6 | 0.1 | 1.2 | 10.8 |
| Max Christie (DAL) | 99% | 16.1<br><sub>22,16,17,14,12</sub> | 6.0<br><sub>17,7,3,3,6</sub> |  | 1.8<br><sub>4,0,2,1,1</sub> |  | 0.9<br><sub>1,0,0,1,0</sub> |  | 0.9<br><sub>5,1,1,1,2</sub> |  | 0.4 | 0.3 | 0.7 | 8.7 |
| Marcus Sasser (DAL) | 52% | 9.0<br><sub>1,-,-,-,1</sub> | 3.2<br><sub>0,-,-,-,0</sub> |  | 0.8<br><sub>0,-,-,-,0</sub> |  | 1.0<br><sub>0,-,-,-,0</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 5.0 |
| Tobi Lawal (DAL) | 52% | 6.6<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |
| Moussa Cisse (DAL) | 58% | 6.5<br><sub>5,-,-,2,1</sub> | 2.1<br><sub>0,-,-,0,2</sub> |  | 2.2<br><sub>0,-,-,1,0</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.5 | 0.3 | 4.5 |

</details>


### SAS @ TOR
Out: Trayce Jackson-Davis (TOR), Kawhi Leonard (TOR), Malachi Smith (TOR), De'Aaron Fox (SAS), Keldon Johnson (SAS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett 3PM over 1.5 (2+) | SAS @ TOR | draftkings | 2.42 | 2.41 | 1.99 | 50.3% | 38.7% | 41.4% | +0.3% | +21.8% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.7–108.8 | SAS 55% | 1.80 / 2.24 | TOR +2.5 | 219.5 | TOR -1.5 covers 41%; o217.5 54% |
| Expected (weighted by chance each plays) | 111.4–108.7 | SAS 59% | 1.71 / 2.41 | TOR +3.5 | 220.5 | TOR -1.5 covers 39%; o217.5 56% |
| if Collin Murray-Boyles plays | 110.2–109.1 | SAS 53% | 1.88 / 2.13 | TOR +1.5 | 219.5 | TOR -1.5 covers 44%; o217.5 54% |
| if Dylan Harper plays | 111.9–108.6 | SAS 59% | 1.69 / 2.45 | TOR +3.5 | 220.5 | TOR -1.5 covers 38%; o217.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Collin Murray-Boyles (TOR) | Questionable | 55% | 20.8 | 9.2 | 4.8 | 1.6 | 0.4 | 0.9 | 0.8 | 1.2 | 15.6 | full tables below |
| Luke Kornet (SAS) | Day-To-Day | 70% | 14.3 | 3.5 | 3.7 | 1.1 | 0.0 | 0.3 | 0.6 | 0.4 | 8.3 | small |
| Dylan Harper (SAS) | Day-To-Day | 70% | 28.4 | 15.4 | 4.4 | 3.7 | 0.9 | 0.9 | 0.3 | 2.2 | 23.4 | full tables below |

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle | 99% | 35.6<br><sub>34,32,36,40,36</sub> | 20.2<br><sub>14,20,15,17,23</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 5.7<br><sub>9,4,5,6,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 7.6<br><sub>4,4,5,6,14</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>3,2,3,1,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.3 | 3.5 | 33.5 |
| Victor Wembanyama | 99% | 35.3<br><sub>36,35,39,39,31</sub> | 34.5<br><sub>40,35,30,46,39</sub> | 32.5 · –<br><sub>o 47% · u 53%</sub> | 12.7<br><sub>6,14,14,15,12</sub> | 11.5<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>2,1,1,8,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>3,4,2,2,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3 | 2.6 | 3.1 | 51.0 |
| Devin Vassell | 99% | 34.8<br><sub>32,35,32,38,36</sub> | 14.0<br><sub>7,16,13,12,16</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>2,3,6,5,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>2,5,3,1,0</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 2.2<br><sub>1,3,3,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.3 | 0.5 | 1.2 | 21.4 |
| Julian Champagnie | 99% | 32.4<br><sub>21,32,30,30,32</sub> | 10.9<br><sub>6,6,5,2,6</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>2,7,5,4,4</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>2,2,3,0,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>2,2,1,0,1</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.5 | 1.0 | 18.1 |
| Carter Bryant | 98% | 25.6<br><sub>14,17,22,31,26</sub> | 7.2<br><sub>0,0,7,6,5</sub> |  | 4.3<br><sub>0,2,3,6,3</sub> |  | 1.5<br><sub>0,1,0,2,3</sub> |  | 1.1<br><sub>0,0,1,1,1</sub> |  | 0.5 | 0.6 | 0.9 | 13.1 |
| Tobias Harris | 97% | 23.5<br><sub>-,-,-,15,22</sub> | 11.4<br><sub>-,-,-,6,11</sub> |  | 4.9<br><sub>-,-,-,4,6</sub> |  | 1.6<br><sub>-,-,-,1,2</sub> |  | 0.9<br><sub>-,-,-,1,1</sub> |  | 0.9 | 0.5 | 1.2 | 17.9 |
| Harrison Barnes | 88% | 17.7<br><sub>-,11,14,19,13</sub> | 5.8<br><sub>-,0,0,4,4</sub> |  | 2.0<br><sub>-,2,2,2,2</sub> |  | 1.0<br><sub>-,3,0,1,1</sub> |  | 0.7<br><sub>-,0,0,0,1</sub> |  | 0.4 | 0.1 | 0.6 | 8.9 |
| Jordan McLaughlin | 88% | 16.3<br><sub>-,11,6,15,15</sub> | 4.6<br><sub>-,8,0,1,5</sub> |  | 2.0<br><sub>-,1,1,2,1</sub> |  | 2.1<br><sub>-,0,0,3,4</sub> |  | 0.4<br><sub>-,2,0,0,1</sub> |  | 1.0 | 0.1 | 0.7 | 8.7 |
| Ja'Kobi Gillespie | 64% | 13.9<br><sub>-,-,-,24,11</sub> | 3.9<br><sub>-,-,-,17,0</sub> |  | 1.3<br><sub>-,-,-,1,1</sub> |  | 1.4<br><sub>-,-,-,2,2</sub> |  | 0.6<br><sub>-,-,-,5,0</sub> |  | 0.7 | 0.1 | 0.4 | 6.7 |
| Tarris Reed Jr. | 71% | 13.3<br><sub>-,11,9,3,18</sub> | 3.5<br><sub>-,0,0,0,8</sub> |  | 4.5<br><sub>-,6,2,1,4</sub> |  | 0.6<br><sub>-,0,0,0,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.5 | 0.8 | 8.5 |
| Maliq Brown | 47% | 8.1<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 2.1 |
| David Jones Garcia | 38% | 7.2<br><sub>-,1,-,-,-</sub> | 2.5<br><sub>-,0,-,-,-</sub> |  | 1.2<br><sub>-,2,-,-,-</sub> |  | 0.9<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.6 |

</details>

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scottie Barnes | 91% | 36.3<br><sub>-,39,38,35,36</sub> | 25.4<br><sub>-,54,27,24,29</sub> | 26.5 · –<br><sub>o 45% · u 55%</sub> | 7.5<br><sub>-,7,6,14,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 6.8<br><sub>-,7,11,6,6</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 0.9<br><sub>-,1,0,0,0</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 1.5 | 1.1 | 2.8 | 39.7 |
| RJ Barrett | 99% | 33.8<br><sub>-,-,23,29,-</sub> | 20.4<br><sub>-,-,17,16,-</sub> | 14.5 · –<br><sub>o 56% · u 44%</sub> | 6.1<br><sub>-,-,3,2,-</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 4.3<br><sub>-,-,3,5,-</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>-,-,2,2,-</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.7 | 0.3 | 2.1 | 30.8 |
| Immanuel Quickley | 98% | 33.2<br><sub>-,32,35,33,32</sub> | 16.9<br><sub>-,8,16,12,17</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>-,4,7,5,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 7.2<br><sub>-,10,11,11,2</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>-,1,3,1,0</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.1 | 1.5 | 28.2 |
| Ja'Kobe Walter | 99% | 31.5<br><sub>20,30,33,36,30</sub> | 10.5<br><sub>8,5,5,21,2</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 3.8<br><sub>2,4,3,6,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>0,1,3,1,2</sub> |  | 1.7<br><sub>1,1,1,3,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.2 | 0.9 | 16.1 |
| Jakob Poeltl | 98% | 28.5<br><sub>30,34,23,33,29</sub> | 11.5<br><sub>16,18,10,14,10</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 8.3<br><sub>10,10,9,13,1</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>5,2,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.3 | 22.0 |
| Jamison Battle | 99% | 24.0<br><sub>31,25,22,17,30</sub> | 9.8<br><sub>10,14,23,7,15</sub> |  | 4.0<br><sub>7,5,2,4,11</sub> |  | 1.0<br><sub>0,2,0,1,2</sub> |  | 1.7<br><sub>2,3,7,1,2</sub> |  | 0.5 | 0.1 | 0.6 | 14.7 |
| Jamal Shead | 99% | 21.2<br><sub>37,26,21,20,18</sub> | 7.3<br><sub>23,3,10,9,3</sub> |  | 1.6<br><sub>1,3,2,1,0</sub> |  | 4.7<br><sub>9,8,4,3,0</sub> |  | 0.9<br><sub>2,0,1,1,1</sub> |  | 0.7 | 0.2 | 1.3 | 13.7 |
| Allen Graves | 99% | 18.3<br><sub>37,20,16,13,15</sub> | 5.7<br><sub>25,0,2,0,7</sub> |  | 3.5<br><sub>8,4,3,3,2</sub> |  | 0.8<br><sub>3,0,1,0,0</sub> |  | 0.6<br><sub>3,0,0,0,1</sub> |  | 0.7 | 0.2 | 0.5 | 10.0 |
| Alijah Martin | 91% | 13.9<br><sub>32,19,5,17,16</sub> | 4.8<br><sub>12,9,5,5,3</sub> |  | 1.9<br><sub>3,1,1,4,3</sub> |  | 0.8<br><sub>3,1,0,1,1</sub> |  | 0.4<br><sub>0,0,1,1,1</sub> |  | 0.5 | 0.1 | 0.7 | 7.5 |
| Nate Bittle | 64% | 9.2<br><sub>9,-,-,7,11</sub> | 2.8<br><sub>0,-,-,2,3</sub> |  | 1.6<br><sub>0,-,-,1,0</sub> |  | 0.6<br><sub>0,-,-,0,1</sub> |  | 0.2<br><sub>0,-,-,0,1</sub> |  | 0.2 | 0.4 | 0.5 | 5.0 |
| Kyle Anderson | 48% | 7.9<br><sub>10,-,-,-,5</sub> | 2.4<br><sub>2,-,-,-,2</sub> |  | 1.5<br><sub>3,-,-,-,1</sub> |  | 1.4<br><sub>3,-,-,-,1</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 5.3 |

</details>

<details><summary>if Dylan Harper plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle (SAS) | 99% | 34.2<br><sub>34,32,36,40,36</sub> | 18.2<br><sub>14,20,15,17,23</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>9,4,5,6,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 6.4<br><sub>4,4,5,6,14</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>3,2,3,1,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.3 | 3.3 | 30.1 |
| Victor Wembanyama (SAS) | 99% | 34.0<br><sub>36,35,39,39,31</sub> | 31.7<br><sub>40,35,30,46,39</sub> | 32.5 · –<br><sub>o 47% · u 53%</sub> | 12.4<br><sub>6,14,14,15,12</sub> | 11.5<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>2,1,1,8,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>3,4,2,2,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3 | 2.5 | 2.9 | 47.3 |
| Devin Vassell (SAS) | 99% | 33.4<br><sub>32,35,32,38,36</sub> | 12.3<br><sub>7,16,13,12,16</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>2,3,6,5,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>2,5,3,1,0</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 1.9<br><sub>1,3,3,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.3 | 0.5 | 1.1 | 19.1 |
| Julian Champagnie (SAS) | 99% | 29.9<br><sub>21,32,30,30,32</sub> | 9.8<br><sub>6,6,5,2,6</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>2,7,5,4,4</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>2,2,3,0,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>2,2,1,0,1</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.8 | 0.5 | 0.9 | 16.2 |
| Dylan Harper (SAS) | 100% | 28.4<br><sub>36,8,32,-,-</sub> | 15.4<br><sub>31,5,11,-,-</sub> | 18.5 · – | 4.4<br><sub>3,1,4,-,-</sub> | 5.5 | 3.7<br><sub>4,0,7,-,-</sub> | 4.5 | 0.9<br><sub>2,0,0,-,-</sub> | 0.5 | 0.9 | 0.3 | 2.2 | 23.4 |
| Carter Bryant (SAS) | 98% | 21.9<br><sub>14,17,22,31,26</sub> | 5.9<br><sub>0,0,7,6,5</sub> |  | 3.7<br><sub>0,2,3,6,3</sub> |  | 1.2<br><sub>0,1,0,2,3</sub> |  | 0.8<br><sub>0,0,1,1,1</sub> |  | 0.5 | 0.5 | 0.8 | 10.7 |
| Tobias Harris (SAS) | 97% | 21.1<br><sub>-,-,-,15,22</sub> | 9.5<br><sub>-,-,-,6,11</sub> |  | 4.3<br><sub>-,-,-,4,6</sub> |  | 1.3<br><sub>-,-,-,1,2</sub> |  | 0.8<br><sub>-,-,-,1,1</sub> |  | 0.8 | 0.4 | 1.1 | 15.1 |
| Harrison Barnes (SAS) | 88% | 15.0<br><sub>-,11,14,19,13</sub> | 4.7<br><sub>-,0,0,4,4</sub> |  | 1.7<br><sub>-,2,2,2,2</sub> |  | 0.9<br><sub>-,3,0,1,1</sub> |  | 0.5<br><sub>-,0,0,0,1</sub> |  | 0.3 | 0.1 | 0.5 | 7.3 |
| Jordan McLaughlin (SAS) | 88% | 13.5<br><sub>-,11,6,15,15</sub> | 3.9<br><sub>-,8,0,1,5</sub> |  | 1.7<br><sub>-,1,1,2,1</sub> |  | 1.7<br><sub>-,0,0,3,4</sub> |  | 0.3<br><sub>-,2,0,0,1</sub> |  | 0.8 | 0.1 | 0.6 | 7.2 |
| Ja'Kobi Gillespie (SAS) | 64% | 11.4<br><sub>-,-,-,24,11</sub> | 3.5<br><sub>-,-,-,17,0</sub> |  | 1.1<br><sub>-,-,-,1,1</sub> |  | 1.2<br><sub>-,-,-,2,2</sub> |  | 0.5<br><sub>-,-,-,5,0</sub> |  | 0.6 | 0.1 | 0.4 | 5.8 |
| Tarris Reed Jr. (SAS) | 71% | 11.0<br><sub>-,11,9,3,18</sub> | 3.0<br><sub>-,0,0,0,8</sub> |  | 3.8<br><sub>-,6,2,1,4</sub> |  | 0.5<br><sub>-,0,0,0,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.2 | 0.4 | 0.8 | 7.2 |
| Maliq Brown (SAS) | 47% | 6.5<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.4 | 1.8 |
| David Jones Garcia (SAS) | 38% | 5.9<br><sub>-,1,-,-,-</sub> | 2.2<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,2,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.0 |
| Scottie Barnes (TOR) | 91% | 36.3<br><sub>-,39,38,35,36</sub> | 25.2<br><sub>-,54,27,24,29</sub> | 26.5 · –<br><sub>o 45% · u 55%</sub> | 7.5<br><sub>-,7,6,14,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 6.9<br><sub>-,7,11,6,6</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 0.9<br><sub>-,1,0,0,0</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 1.4 | 1.1 | 2.8 | 39.6 |
| RJ Barrett (TOR) | 99% | 33.8<br><sub>-,-,23,29,-</sub> | 20.2<br><sub>-,-,17,16,-</sub> | 14.5 · –<br><sub>o 56% · u 44%</sub> | 6.1<br><sub>-,-,3,2,-</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 4.3<br><sub>-,-,3,5,-</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>-,-,2,2,-</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.7 | 0.3 | 2.1 | 30.5 |
| Immanuel Quickley (TOR) | 98% | 33.2<br><sub>-,32,35,33,32</sub> | 16.8<br><sub>-,8,16,12,17</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>-,4,7,5,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 7.2<br><sub>-,10,11,11,2</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>-,1,3,1,0</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.1 | 1.5 | 28.2 |
| Ja'Kobe Walter (TOR) | 99% | 31.4<br><sub>20,30,33,36,30</sub> | 10.5<br><sub>8,5,5,21,2</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 3.8<br><sub>2,4,3,6,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>0,1,3,1,2</sub> |  | 1.7<br><sub>1,1,1,3,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.2 | 0.9 | 16.1 |
| Jakob Poeltl (TOR) | 98% | 28.5<br><sub>30,34,23,33,29</sub> | 11.4<br><sub>16,18,10,14,10</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 8.3<br><sub>10,10,9,13,1</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>5,2,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.9 | 1.3 | 22.0 |
| Jamison Battle (TOR) | 99% | 24.0<br><sub>31,25,22,17,30</sub> | 9.8<br><sub>10,14,23,7,15</sub> |  | 3.9<br><sub>7,5,2,4,11</sub> |  | 1.0<br><sub>0,2,0,1,2</sub> |  | 1.7<br><sub>2,3,7,1,2</sub> |  | 0.5 | 0.1 | 0.6 | 14.7 |
| Jamal Shead (TOR) | 99% | 21.2<br><sub>37,26,21,20,18</sub> | 7.4<br><sub>23,3,10,9,3</sub> |  | 1.6<br><sub>1,3,2,1,0</sub> |  | 4.7<br><sub>9,8,4,3,0</sub> |  | 0.8<br><sub>2,0,1,1,1</sub> |  | 0.8 | 0.2 | 1.3 | 13.7 |
| Allen Graves (TOR) | 99% | 18.3<br><sub>37,20,16,13,15</sub> | 5.7<br><sub>25,0,2,0,7</sub> |  | 3.5<br><sub>8,4,3,3,2</sub> |  | 0.8<br><sub>3,0,1,0,0</sub> |  | 0.6<br><sub>3,0,0,0,1</sub> |  | 0.7 | 0.2 | 0.5 | 10.0 |
| Alijah Martin (TOR) | 91% | 13.9<br><sub>32,19,5,17,16</sub> | 4.8<br><sub>12,9,5,5,3</sub> |  | 1.9<br><sub>3,1,1,4,3</sub> |  | 0.8<br><sub>3,1,0,1,1</sub> |  | 0.4<br><sub>0,0,1,1,1</sub> |  | 0.5 | 0.1 | 0.7 | 7.6 |
| Nate Bittle (TOR) | 64% | 9.2<br><sub>9,-,-,7,11</sub> | 2.9<br><sub>0,-,-,2,3</sub> |  | 1.6<br><sub>0,-,-,1,0</sub> |  | 0.6<br><sub>0,-,-,0,1</sub> |  | 0.2<br><sub>0,-,-,0,1</sub> |  | 0.3 | 0.4 | 0.5 | 5.0 |
| Kyle Anderson (TOR) | 48% | 7.9<br><sub>10,-,-,-,5</sub> | 2.4<br><sub>2,-,-,-,2</sub> |  | 1.5<br><sub>3,-,-,-,1</sub> |  | 1.3<br><sub>3,-,-,-,1</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 5.2 |

</details>

<details><summary>if Collin Murray-Boyles plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle (SAS) | 99% | 35.5<br><sub>34,32,36,40,36</sub> | 20.1<br><sub>14,20,15,17,23</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 5.6<br><sub>9,4,5,6,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 7.6<br><sub>4,4,5,6,14</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>3,2,3,1,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.3 | 3.5 | 33.3 |
| Victor Wembanyama (SAS) | 99% | 35.3<br><sub>36,35,39,39,31</sub> | 34.2<br><sub>40,35,30,46,39</sub> | 32.5 · –<br><sub>o 47% · u 53%</sub> | 12.7<br><sub>6,14,14,15,12</sub> | 11.5<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>2,1,1,8,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>3,4,2,2,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3 | 2.6 | 3.1 | 50.6 |
| Devin Vassell (SAS) | 99% | 34.8<br><sub>32,35,32,38,36</sub> | 13.9<br><sub>7,16,13,12,16</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>2,3,6,5,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>2,5,3,1,0</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 2.2<br><sub>1,3,3,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.3 | 0.5 | 1.2 | 21.3 |
| Julian Champagnie (SAS) | 99% | 32.5<br><sub>21,32,30,30,32</sub> | 10.9<br><sub>6,6,5,2,6</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>2,7,5,4,4</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>2,2,3,0,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>2,2,1,0,1</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.5 | 1.0 | 18.2 |
| Carter Bryant (SAS) | 98% | 25.6<br><sub>14,17,22,31,26</sub> | 7.2<br><sub>0,0,7,6,5</sub> |  | 4.3<br><sub>0,2,3,6,3</sub> |  | 1.5<br><sub>0,1,0,2,3</sub> |  | 1.1<br><sub>0,0,1,1,1</sub> |  | 0.5 | 0.6 | 0.9 | 13.0 |
| Tobias Harris (SAS) | 97% | 23.6<br><sub>-,-,-,15,22</sub> | 11.3<br><sub>-,-,-,6,11</sub> |  | 4.9<br><sub>-,-,-,4,6</sub> |  | 1.6<br><sub>-,-,-,1,2</sub> |  | 0.9<br><sub>-,-,-,1,1</sub> |  | 0.9 | 0.5 | 1.2 | 17.8 |
| Harrison Barnes (SAS) | 88% | 17.8<br><sub>-,11,14,19,13</sub> | 5.8<br><sub>-,0,0,4,4</sub> |  | 2.0<br><sub>-,2,2,2,2</sub> |  | 1.0<br><sub>-,3,0,1,1</sub> |  | 0.7<br><sub>-,0,0,0,1</sub> |  | 0.4 | 0.1 | 0.6 | 8.9 |
| Jordan McLaughlin (SAS) | 88% | 16.2<br><sub>-,11,6,15,15</sub> | 4.6<br><sub>-,8,0,1,5</sub> |  | 2.0<br><sub>-,1,1,2,1</sub> |  | 2.0<br><sub>-,0,0,3,4</sub> |  | 0.4<br><sub>-,2,0,0,1</sub> |  | 1.0 | 0.1 | 0.7 | 8.7 |
| Ja'Kobi Gillespie (SAS) | 64% | 13.8<br><sub>-,-,-,24,11</sub> | 3.9<br><sub>-,-,-,17,0</sub> |  | 1.3<br><sub>-,-,-,1,1</sub> |  | 1.5<br><sub>-,-,-,2,2</sub> |  | 0.6<br><sub>-,-,-,5,0</sub> |  | 0.7 | 0.1 | 0.4 | 6.7 |
| Tarris Reed Jr. (SAS) | 71% | 13.2<br><sub>-,11,9,3,18</sub> | 3.4<br><sub>-,0,0,0,8</sub> |  | 4.5<br><sub>-,6,2,1,4</sub> |  | 0.6<br><sub>-,0,0,0,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.5 | 0.8 | 8.5 |
| Maliq Brown (SAS) | 47% | 8.1<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 2.0 |
| David Jones Garcia (SAS) | 38% | 7.3<br><sub>-,1,-,-,-</sub> | 2.5<br><sub>-,0,-,-,-</sub> |  | 1.3<br><sub>-,2,-,-,-</sub> |  | 0.9<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.7 |
| Scottie Barnes (TOR) | 91% | 34.1<br><sub>-,39,38,35,36</sub> | 23.2<br><sub>-,54,27,24,29</sub> | 26.5 · –<br><sub>o 45% · u 55%</sub> | 7.1<br><sub>-,7,6,14,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 6.5<br><sub>-,7,11,6,6</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 0.8<br><sub>-,1,0,0,0</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 1.4 | 1.0 | 2.5 | 36.8 |
| RJ Barrett (TOR) | 99% | 31.6<br><sub>-,-,23,29,-</sub> | 18.8<br><sub>-,-,17,16,-</sub> | 14.5 · –<br><sub>o 56% · u 44%</sub> | 5.7<br><sub>-,-,3,2,-</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>-,-,3,5,-</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>-,-,2,2,-</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.7 | 0.3 | 1.9 | 28.6 |
| Immanuel Quickley (TOR) | 98% | 30.9<br><sub>-,32,35,33,32</sub> | 15.5<br><sub>-,8,16,12,17</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>-,4,7,5,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 6.8<br><sub>-,10,11,11,2</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>-,1,3,1,0</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.1 | 1.4 | 26.2 |
| Ja'Kobe Walter (TOR) | 99% | 29.2<br><sub>20,30,33,36,30</sub> | 9.4<br><sub>8,5,5,21,2</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>2,4,3,6,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>0,1,3,1,2</sub> |  | 1.6<br><sub>1,1,1,3,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.1 | 0.2 | 0.8 | 14.7 |
| Jakob Poeltl (TOR) | 98% | 26.1<br><sub>30,34,23,33,29</sub> | 10.7<br><sub>16,18,10,14,10</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 7.5<br><sub>10,10,9,13,1</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>5,2,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.3 | 20.3 |
| Jamison Battle (TOR) | 99% | 20.9<br><sub>31,25,22,17,30</sub> | 8.6<br><sub>10,14,23,7,15</sub> |  | 3.4<br><sub>7,5,2,4,11</sub> |  | 0.8<br><sub>0,2,0,1,2</sub> |  | 1.4<br><sub>2,3,7,1,2</sub> |  | 0.4 | 0.1 | 0.5 | 12.8 |
| Collin Murray-Boyles (TOR) | 100% | 20.8<br><sub>-,14,25,-,-</sub> | 9.2<br><sub>-,6,15,-,-</sub> |  | 4.8<br><sub>-,4,5,-,-</sub> |  | 1.6<br><sub>-,2,1,-,-</sub> |  | 0.4<br><sub>-,1,1,-,-</sub> |  | 0.9 | 0.8 | 1.2 | 15.6 |
| Jamal Shead (TOR) | 99% | 20.1<br><sub>37,26,21,20,18</sub> | 7.0<br><sub>23,3,10,9,3</sub> |  | 1.6<br><sub>1,3,2,1,0</sub> |  | 4.5<br><sub>9,8,4,3,0</sub> |  | 0.8<br><sub>2,0,1,1,1</sub> |  | 0.7 | 0.2 | 1.2 | 13.1 |
| Allen Graves (TOR) | 99% | 16.2<br><sub>37,20,16,13,15</sub> | 5.0<br><sub>25,0,2,0,7</sub> |  | 3.1<br><sub>8,4,3,3,2</sub> |  | 0.7<br><sub>3,0,1,0,0</sub> |  | 0.6<br><sub>3,0,0,0,1</sub> |  | 0.6 | 0.2 | 0.4 | 8.8 |
| Alijah Martin (TOR) | 91% | 12.8<br><sub>32,19,5,17,16</sub> | 4.4<br><sub>12,9,5,5,3</sub> |  | 1.9<br><sub>3,1,1,4,3</sub> |  | 0.8<br><sub>3,1,0,1,1</sub> |  | 0.4<br><sub>0,0,1,1,1</sub> |  | 0.5 | 0.1 | 0.7 | 7.1 |
| Nate Bittle (TOR) | 64% | 7.9<br><sub>9,-,-,7,11</sub> | 2.5<br><sub>0,-,-,2,3</sub> |  | 1.4<br><sub>0,-,-,1,0</sub> |  | 0.5<br><sub>0,-,-,0,1</sub> |  | 0.2<br><sub>0,-,-,0,1</sub> |  | 0.2 | 0.3 | 0.5 | 4.4 |
| Kyle Anderson (TOR) | 48% | 6.7<br><sub>10,-,-,-,5</sub> | 2.1<br><sub>2,-,-,-,2</sub> |  | 1.2<br><sub>3,-,-,-,1</sub> |  | 1.2<br><sub>3,-,-,-,1</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 4.5 |

</details>


### UTA @ CHI
Out: Tobe Awaka (CHI), Jaylin Sellers (CHI), Caleb Wilson (CHI), Josh Green (UTA), Darryn Peterson (UTA)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jusuf Nurkic AST under 5.5 | UTA @ CHI | draftkings | 2.06 | 2.05 | 1.66 | 60.2% | 45.4% | 48.9% | +0.7% | +24.1% | 0.2% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 116.5–122.1 | UTA 35% | 2.88 / 1.53 | CHI -5.5 | 238.5 | CHI -1.5 covers 62%; o235.5 56% |
| Expected (weighted by chance each plays) | 116.3–122.3 | UTA 34% | 2.97 / 1.51 | CHI -6.5 | 238.5 | CHI -1.5 covers 63%; o235.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Leonard Miller (CHI) | Questionable | 55% | 8.0 | 4.0 | 2.1 | 0.6 | 0.3 | 0.2 | 0.3 | 0.4 | 6.8 | small |

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 35.6<br><sub>40,36,36,32,38</sub> | 21.3<br><sub>19,22,26,12,25</sub> | 18.5 · –<br><sub>o 53% · u 47%</sub> | 4.0<br><sub>3,5,4,2,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.9<br><sub>3,7,13,8,8</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>1,1,4,0,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.2 | 0.3 | 3.0 | 32.2 |
| Lauri Markkanen | 98% | 32.2<br><sub>-,-,29,23,35</sub> | 20.5<br><sub>-,-,24,9,19</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 6.5<br><sub>-,-,5,4,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>-,-,0,2,0</sub> |  | 2.6<br><sub>-,-,3,0,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.5 | 1.6 | 28.8 |
| Ace Bailey | 99% | 31.0<br><sub>38,32,36,18,33</sub> | 14.1<br><sub>13,23,14,8,17</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 5.1<br><sub>8,5,2,3,3</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>4,2,1,0,2</sub> |  | 1.8<br><sub>1,2,2,0,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.8 | 1.4 | 21.2 |
| Brice Sensabaugh | 99% | 23.2<br><sub>28,34,24,30,22</sub> | 12.4<br><sub>12,19,13,35,6</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>0,4,3,9,6</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>3,0,3,0,0</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.9<br><sub>2,3,3,6,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.2 | 1.5 | 17.8 |
| Jusuf Nurkic | 96% | 23.1<br><sub>22,19,22,25,21</sub> | 9.3<br><sub>5,6,8,15,2</sub> | 6.5 · –<br><sub>o 57% · u 43%</sub> | 9.5<br><sub>4,8,11,11,9</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 5.1<br><sub>2,7,6,6,6</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 0.5<br><sub>0,0,0,1,0</sub> |  | 1.1 | 0.6 | 2.2 | 23.9 |
| Svi Mykhailiuk | 72% | 21.0<br><sub>-,-,-,18,25</sub> | 7.6<br><sub>-,-,-,9,6</sub> |  | 2.4<br><sub>-,-,-,0,1</sub> |  | 1.7<br><sub>-,-,-,1,2</sub> |  | 1.3<br><sub>-,-,-,3,0</sub> |  | 0.7 | 0.1 | 0.8 | 11.6 |
| Jaxson Hayes | 96% | 21.0<br><sub>25,26,26,19,21</sub> | 8.2<br><sub>16,18,19,5,16</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 5.7<br><sub>10,9,2,9,3</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>3,2,4,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.9 | 1.0 | 15.4 |
| Jaren Jackson Jr. | 98% | 20.9<br><sub>-,-,-,-,17</sub> | 13.1<br><sub>-,-,-,-,13</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>-,-,-,-,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.9 | 0.9 | 1.8 | 18.8 |
| Cam Thomas | 96% | 13.4<br><sub>19,14,18,9,12</sub> | 7.2<br><sub>17,4,8,7,10</sub> |  | 1.5<br><sub>0,2,4,1,2</sub> |  | 1.7<br><sub>2,3,3,1,2</sub> |  | 0.7<br><sub>2,1,0,1,2</sub> |  | 0.4 | 0.1 | 0.9 | 10.4 |
| Isaiah Collier | 52% | 11.9<br><sub>-,18,-,10,-</sub> | 4.8<br><sub>-,11,-,3,-</sub> |  | 1.7<br><sub>-,4,-,1,-</sub> |  | 3.3<br><sub>-,5,-,5,-</sub> |  | 0.2<br><sub>-,2,-,1,-</sub> |  | 0.5 | 0.2 | 1.0 | 9.8 |
| Josh Okogie | 99% | 11.5<br><sub>17,13,6,14,6</sub> | 3.1<br><sub>5,2,0,0,0</sub> |  | 1.7<br><sub>3,0,0,2,1</sub> |  | 0.8<br><sub>1,3,0,3,2</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.7 | 0.2 | 0.5 | 5.6 |
| Kyle Filipowski | 71% | 10.2<br><sub>13,16,8,5,-</sub> | 5.1<br><sub>0,10,2,7,-</sub> |  | 3.4<br><sub>4,7,2,1,-</sub> |  | 1.1<br><sub>0,0,0,1,-</sub> |  | 0.3<br><sub>0,1,0,1,-</sub> |  | 0.4 | 0.2 | 0.7 | 9.6 |
| Mo Bamba | 52% | 9.7<br><sub>-,3,-,5,-</sub> | 3.1<br><sub>-,0,-,2,-</sub> |  | 3.4<br><sub>-,0,-,1,-</sub> |  | 0.5<br><sub>-,0,-,1,-</sub> |  | 0.1<br><sub>-,0,-,0,-</sub> |  | 0.2 | 0.8 | 0.5 | 7.0 |

</details>

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell | 98% | 28.9<br><sub>-,-,26,-,34</sub> | 20.9<br><sub>-,-,14,-,34</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>-,-,1,-,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>-,-,2,-,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>-,-,1,-,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.2 | 1.8 | 26.5 |
| Josh Giddey | 99% | 27.1<br><sub>26,-,32,26,30</sub> | 12.6<br><sub>12,-,18,9,14</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 6.7<br><sub>7,-,8,3,8</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 8.3<br><sub>5,-,4,11,7</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>2,-,3,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.6 | 2.5 | 27.6 |
| Matas Buzelis | 99% | 27.1<br><sub>30,21,26,37,22</sub> | 16.1<br><sub>16,8,10,18,12</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>4,4,2,8,5</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>3,3,5,2,0</sub> |  | 2.1<br><sub>1,2,2,3,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 1.3 | 1.7 | 23.4 |
| Jalen Smith | 99% | 24.8<br><sub>26,18,24,24,29</sub> | 12.8<br><sub>13,2,14,4,4</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 7.7<br><sub>10,5,9,10,7</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>4,1,1,4,3</sub> |  | 1.9<br><sub>2,0,3,0,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.9 | 1.1 | 22.7 |
| Isaac Okoro | 99% | 24.5<br><sub>18,19,34,28,27</sub> | 8.8<br><sub>5,1,9,18,12</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>0,4,3,7,4</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.8<br><sub>3,2,2,2,2</sub> |  | 1.0<br><sub>1,0,1,3,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.5 | 0.7 | 13.8 |
| Nic Claxton | 99% | 19.6<br><sub>17,18,24,24,25</sub> | 8.0<br><sub>4,11,5,15,6</sub> |  | 5.1<br><sub>5,3,6,5,6</sub> |  | 1.7<br><sub>0,0,2,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 0.9 | 14.8 |
| Tre Jones | 99% | 19.4<br><sub>19,24,20,25,18</sub> | 12.0<br><sub>13,10,17,11,13</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>4,5,3,0,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>1,6,1,5,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 0.4<br><sub>0,0,1,0,0</sub> |  | 0.9 | 0.2 | 1.1 | 18.7 |
| Patrick Williams | 98% | 17.7<br><sub>14,18,18,16,22</sub> | 6.3<br><sub>6,5,0,3,10</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>1,1,1,0,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>0,2,3,2,0</sub> |  | 0.9<br><sub>2,1,0,1,2</sub> |  | 0.7 | 0.4 | 0.8 | 10.5 |
| Buddy Hield | 97% | 16.1<br><sub>30,16,22,18,13</sub> | 9.0<br><sub>17,11,10,14,6</sub> |  | 2.5<br><sub>8,1,5,3,2</sub> |  | 1.4<br><sub>1,0,1,1,1</sub> |  | 1.6<br><sub>5,3,1,4,2</sub> |  | 0.7 | 0.2 | 0.8 | 12.9 |
| Noa Essengue | 98% | 13.7<br><sub>25,19,13,15,20</sub> | 6.4<br><sub>9,6,9,4,9</sub> |  | 3.1<br><sub>4,3,2,3,2</sub> |  | 0.8<br><sub>0,1,0,1,2</sub> |  | 0.7<br><sub>1,2,1,0,1</sub> |  | 0.6 | 0.2 | 0.8 | 10.2 |
| Jordan Hawkins | 91% | 13.4<br><sub>21,12,-,28,-</sub> | 6.8<br><sub>0,3,-,19,-</sub> |  | 1.6<br><sub>1,1,-,1,-</sub> |  | 1.0<br><sub>2,3,-,0,-</sub> |  | 0.9<br><sub>0,0,-,3,-</sub> |  | 0.4 | 0.2 | 0.5 | 9.4 |
| Zach Collins | 48% | 8.4<br><sub>3,12,-,-,-</sub> | 3.7<br><sub>5,7,-,-,-</sub> |  | 2.4<br><sub>1,1,-,-,-</sub> |  | 0.9<br><sub>1,0,-,-,-</sub> |  | 0.2<br><sub>1,1,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 7.0 |
| Dailyn Swain | 52% | 6.5<br><sub>3,24,-,-,-</sub> | 2.9<br><sub>0,12,-,-,-</sub> |  | 0.9<br><sub>0,2,-,-,-</sub> |  | 0.9<br><sub>1,3,-,-,-</sub> |  | 0.2<br><sub>0,2,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.7 |
| Orlando Robinson | 25% | 6.3<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.2 |
| Drew Peterson | 47% | 5.3<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.0 |

</details>


### MIA @ MEM
Out: Cameron Boozer (MEM), GG Jackson (MEM), Ty Jerome (MEM)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 116.8–115.5 | MIA 53% | 1.88 / 2.13 | MEM +1.5 | 232.5 | MEM +2.5 covers 53%; o227.5 60% |
| Expected (weighted by chance each plays) | 116.4–116.0 | MIA 50% | 2.00 / 2.00 | MEM +0.5 | 232.5 | MEM +2.5 covers 56%; o227.5 60% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jovic (MIA) | Questionable | 55% | 13.2 | 5.1 | 2.4 | 1.6 | 0.6 | 0.4 | 0.3 | 0.7 | 9.0 | small |
| Lawson Lovering (MEM) | Day-To-Day | 70% | 6.0 | 1.9 | 1.5 | 0.3 | 0.0 | 0.2 | 0.1 | 0.4 | 3.8 | small |

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell | 99% | 36.6<br><sub>37,34,24,38,35</sub> | 15.0<br><sub>16,11,7,15,10</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>2,2,3,1,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 8.6<br><sub>12,8,5,7,14</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>2,1,1,1,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.4 | 2.5 | 26.4 |
| Bam Adebayo | 99% | 35.8<br><sub>35,34,23,31,35</sub> | 19.8<br><sub>23,20,20,11,30</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 9.9<br><sub>13,1,11,14,7</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>9,1,6,2,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>2,1,3,0,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.4 | 0.9 | 1.7 | 33.6 |
| Giannis Antetokounmpo | 88% | 34.9<br><sub>34,-,27,33,33</sub> | 28.3<br><sub>29,-,21,23,28</sub> | 27.5 · –<br><sub>o 48% · u 52%</sub> | 12.9<br><sub>13,-,4,16,13</sub> | 12.5<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>3,-,7,7,10</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 0.5<br><sub>1,-,0,1,0</sub> |  | 1.1 | 1.2 | 3.4 | 47.0 |
| Pelle Larsson | 96% | 27.9<br><sub>17,29,23,-,28</sub> | 11.0<br><sub>0,14,10,-,7</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>1,6,1,-,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.9<br><sub>2,2,1,-,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.0<br><sub>0,0,0,-,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.9 | 0.3 | 1.6 | 17.2 |
| Klay Thompson | 98% | 25.9<br><sub>29,19,23,22,28</sub> | 13.7<br><sub>18,6,12,15,14</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>4,1,4,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.9<br><sub>1,4,5,0,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>3,0,4,3,4</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 0.6 | 0.7 | 1.1 | 17.7 |
| Andrew Wiggins | 99% | 21.5<br><sub>18,21,22,19,18</sub> | 8.1<br><sub>8,10,12,5,6</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>1,5,3,0,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>0,2,3,0,0</sub> |  | 1.0<br><sub>1,2,2,1,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.7 | 0.9 | 12.3 |
| Ryan Conwell | 98% | 21.2<br><sub>27,20,19,28,20</sub> | 8.8<br><sub>13,8,19,17,9</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>2,3,0,4,0</sub> |  | 1.3<br><sub>3,1,1,0,2</sub> |  | 1.3<br><sub>3,2,5,4,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.7 | 0.2 | 0.9 | 12.2 |
| Bobby Portis | 99% | 15.7<br><sub>14,17,21,15,15</sub> | 6.7<br><sub>8,11,10,12,3</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>8,6,5,7,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>1,0,0,0,0</sub> |  | 0.8<br><sub>2,1,2,4,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.4 | 0.3 | 0.6 | 11.9 |
| Dru Smith | 63% | 11.7<br><sub>-,3,23,10,13</sub> | 3.7<br><sub>-,0,6,0,3</sub> |  | 1.6<br><sub>-,0,4,1,2</sub> |  | 1.6<br><sub>-,0,6,0,0</sub> |  | 0.2<br><sub>-,0,0,0,1</sub> |  | 0.8 | 0.2 | 0.6 | 6.9 |
| Myron Gardner | 72% | 11.4<br><sub>15,15,3,27,-</sub> | 3.4<br><sub>10,6,0,0,-</sub> |  | 2.6<br><sub>0,4,0,7,-</sub> |  | 0.8<br><sub>0,0,0,3,-</sub> |  | 0.3<br><sub>2,0,0,0,-</sub> |  | 0.3 | 0.3 | 0.5 | 6.8 |
| Tim Hardaway Jr. | 30% | 9.5<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.2 |
| Simone Fontecchio | 48% | 9.3<br><sub>-,17,8,-,-</sub> | 4.2<br><sub>-,10,6,-,-</sub> |  | 1.6<br><sub>-,3,0,-,-</sub> |  | 0.7<br><sub>-,1,1,-,-</sub> |  | 0.5<br><sub>-,2,2,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.5 |
| Keshad Johnson | 52% | 6.2<br><sub>-,-,6,-,-</sub> | 2.6<br><sub>-,-,0,-,-</sub> |  | 1.4<br><sub>-,-,2,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.3 |
| Nick Richards | 43% | 5.9<br><sub>-,4,7,-,-</sub> | 2.5<br><sub>-,2,8,-,-</sub> |  | 2.1<br><sub>-,2,3,-,-</sub> |  | 0.2<br><sub>-,0,1,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 4.8 |
| Vladislav Goldin | 38% | 5.5<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.4 | 4.1 |
| Tre Donaldson | 38% | 5.3<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.8 | 2.6 |

</details>

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 99% | 31.0<br><sub>32,28,34,30,36</sub> | 19.8<br><sub>12,9,17,25,44</sub> | 21.5 · –<br><sub>o 46% · u 54%</sub> | 8.0<br><sub>10,8,8,11,6</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>3,2,4,7,6</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>2,1,3,6,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.5 | 2.5 | 31.8 |
| Cam Spencer | 99% | 30.2<br><sub>28,32,37,29,35</sub> | 16.5<br><sub>10,24,15,25,12</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>7,5,6,3,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 7.1<br><sub>5,7,6,8,6</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>2,5,1,5,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.2 | 1.9 | 27.0 |
| Jaylen Wells | 99% | 24.9<br><sub>23,26,26,20,23</sub> | 11.2<br><sub>10,9,7,8,6</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>3,6,4,4,0</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>2,1,1,3,2</sub> |  | 1.6<br><sub>2,2,1,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.2 | 0.8 | 15.9 |
| Kris Murray | 98% | 23.1<br><sub>30,27,23,28,26</sub> | 6.1<br><sub>3,9,5,8,4</sub> | 6.5 · –<br><sub>o 44% · u 56%</sub> | 3.9<br><sub>7,7,1,9,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>0,4,1,3,4</sub> |  | 0.6<br><sub>0,1,1,1,0</sub> |  | 0.9 | 0.4 | 0.8 | 11.8 |
| Jerami Grant | 99% | 21.6<br><sub>-,-,-,17,25</sub> | 11.7<br><sub>-,-,-,7,18</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>-,-,-,1,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.5<br><sub>-,-,-,2,2</sub> |  | 1.6<br><sub>-,-,-,1,4</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.5 | 0.5 | 1.2 | 15.3 |
| Zach Edey | 96% | 21.4<br><sub>22,22,19,23,26</sub> | 10.0<br><sub>8,9,5,19,10</sub> | 10.5 · –<br><sub>o 45% · u 55%</sub> | 8.0<br><sub>5,7,11,8,6</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>0,1,1,2,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.4 | 19.0 |
| Taylor Hendricks | 98% | 18.8<br><sub>22,18,28,21,14</sub> | 8.7<br><sub>12,8,10,6,6</sub> |  | 3.8<br><sub>4,5,7,2,2</sub> |  | 1.0<br><sub>0,0,2,0,0</sub> |  | 0.9<br><sub>2,1,0,0,1</sub> |  | 0.7 | 0.4 | 1.0 | 13.4 |
| Isaiah Stewart | 99% | 18.4<br><sub>18,21,20,19,20</sub> | 9.3<br><sub>6,13,8,10,15</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>5,7,6,4,8</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>0,2,0,0,1</sub> |  | 0.6<br><sub>0,0,0,1,2</sub> |  | 0.3 | 1.0 | 1.1 | 14.6 |
| Javon Small | 99% | 17.4<br><sub>16,8,11,19,14</sub> | 9.1<br><sub>4,6,5,17,13</sub> |  | 2.7<br><sub>3,3,3,5,1</sub> |  | 3.8<br><sub>1,1,3,9,7</sub> |  | 1.1<br><sub>1,0,1,3,1</sub> |  | 0.6 | 0.2 | 1.2 | 15.5 |
| Scotty Pippen Jr. | 98% | 15.3<br><sub>-,-,19,14,10</sub> | 8.0<br><sub>-,-,11,6,6</sub> |  | 2.1<br><sub>-,-,1,3,0</sub> |  | 2.6<br><sub>-,-,1,3,1</sub> |  | 0.8<br><sub>-,-,2,0,2</sub> |  | 0.8 | 0.2 | 1.3 | 12.7 |
| Jahmai Mashack | 88% | 13.0<br><sub>16,23,11,11,11</sub> | 3.0<br><sub>5,0,0,0,1</sub> |  | 1.7<br><sub>4,4,2,2,2</sub> |  | 1.5<br><sub>3,0,2,1,0</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.2 | 0.8 | 6.2 |
| Olivier-Maxence Prosper | 67% | 9.2<br><sub>-,6,12,4,-</sub> | 4.5<br><sub>-,0,8,3,-</sub> |  | 1.8<br><sub>-,2,1,0,-</sub> |  | 0.5<br><sub>-,0,0,0,-</sub> |  | 0.4<br><sub>-,0,1,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.8 |
| Quinten Post | 58% | 6.3<br><sub>-,2,1,4,-</sub> | 2.5<br><sub>-,0,0,2,-</sub> |  | 1.6<br><sub>-,1,1,1,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.3 |

</details>


### NYK @ NOP
Out: Bennedict Mathurin (NOP), Karlo Matkovic (NOP), Jaron Pierre Jr. (NOP), Jordan Clarkson (NYK), Mohamed Diawara (NYK), Miles McBride (NYK)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Saddiq Bey REB over 3.5 (4+) | NYK @ NOP | draftkings | 2.24 | 2.21 | 1.77 | 56.4% | 41.8% | 45.3% | +1.4% | +26.4% | 0.3% |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 35.6<br><sub>38,38,37,37,36</sub> | 28.5<br><sub>13,37,22,24,17</sub> | 26.5 · –<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>3,3,1,3,3</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 6.3<br><sub>9,7,5,6,3</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>1,3,1,2,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.2 | 2.7 | 37.8 |
| Mikal Bridges | 99% | 34.0<br><sub>35,31,33,38,41</sub> | 14.6<br><sub>16,11,20,16,30</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>3,2,4,7,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>2,8,2,4,3</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.9<br><sub>4,1,1,4,6</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.7 | 1.3 | 21.9 |
| OG Anunoby | 99% | 33.9<br><sub>37,-,-,26,31</sub> | 17.4<br><sub>20,-,-,21,17</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 5.8<br><sub>12,-,-,8,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>7,-,-,1,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.4<br><sub>3,-,-,7,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.5 | 1.1 | 1.5 | 25.4 |
| Karl-Anthony Towns | 99% | 32.9<br><sub>-,33,38,31,28</sub> | 21.3<br><sub>-,20,33,15,17</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 13.0<br><sub>-,13,10,15,13</sub> | 12.5<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>-,2,6,1,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>-,1,3,0,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.0 | 1.0 | 2.6 | 38.4 |
| Josh Hart | 99% | 31.6<br><sub>35,34,27,32,27</sub> | 9.9<br><sub>17,15,11,2,4</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 6.8<br><sub>5,8,2,5,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>3,4,5,1,9</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.3<br><sub>5,3,1,0,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.3 | 1.4 | 21.4 |
| Landry Shamet | 99% | 30.9<br><sub>28,34,35,26,34</sub> | 11.5<br><sub>11,15,15,3,19</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>3,2,7,2,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>3,2,1,1,2</sub> |  | 2.3<br><sub>2,3,4,1,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.2 | 1.0 | 16.1 |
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
| Michael Porter Jr. | 98% | 35.0<br><sub>-,-,42,34,33</sub> | 18.6<br><sub>-,-,21,28,13</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>-,-,13,7,2</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>-,-,2,1,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 2.8<br><sub>-,-,3,3,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.4 | 1.9 | 27.3 |
| Zion Williamson | 96% | 33.5<br><sub>35,32,39,35,34</sub> | 21.1<br><sub>18,29,31,23,24</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 6.0<br><sub>5,9,5,3,5</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>5,3,6,3,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.6<br><sub>0,2,1,0,2</sub> |  | 1.2 | 0.9 | 2.2 | 30.5 |
| Jeremiah Fears | 99% | 29.6<br><sub>34,25,24,23,30</sub> | 14.7<br><sub>20,14,4,12,14</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>7,4,2,5,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>10,3,2,4,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>0,2,0,2,2</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.1 | 0.6 | 2.4 | 23.3 |
| Jalen Green | 99% | 28.4<br><sub>-,28,31,26,30</sub> | 14.0<br><sub>-,19,12,4,21</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>-,2,4,3,6</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>-,1,4,2,4</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 1.5<br><sub>-,3,2,0,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.3 | 1.9 | 20.4 |
| Saddiq Bey | 99% | 27.4<br><sub>32,27,32,16,23</sub> | 12.3<br><sub>20,7,11,7,5</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>4,3,5,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>3,4,2,2,1</sub> |  | 1.7<br><sub>3,2,3,1,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.2 | 0.8 | 18.4 |
| Derik Queen | 99% | 22.1<br><sub>20,15,24,28,24</sub> | 10.8<br><sub>12,7,14,14,14</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>10,4,5,10,7</sub> | 7.5<br><sub>o 42% · u 58%</sub> | 2.2<br><sub>1,2,1,5,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.1 | 1.9 | 19.7 |
| Herbert Jones | 99% | 21.9<br><sub>-,15,29,24,18</sub> | 5.7<br><sub>-,3,3,8,0</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>-,3,3,3,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>-,1,1,1,1</sub> |  | 0.7<br><sub>-,1,1,1,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.3 | 1.0 | 9.8 |
| Yves Missi | 99% | 17.7<br><sub>17,13,20,19,17</sub> | 4.7<br><sub>2,2,7,8,6</sub> | 4.5 · –<br><sub>o 47% · u 53%</sub> | 5.9<br><sub>9,5,5,10,8</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 1.0<br><sub>1,0,0,2,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.0 | 0.7 | 11.5 |
| Bryce McGowens | 76% | 15.6<br><sub>31,15,-,23,17</sub> | 5.6<br><sub>22,10,-,13,2</sub> |  | 1.7<br><sub>6,1,-,2,1</sub> |  | 0.9<br><sub>3,0,-,3,0</sub> |  | 0.6<br><sub>3,2,-,2,0</sub> |  | 0.6 | 0.2 | 0.4 | 8.1 |
| Trendon Watford | 96% | 14.2<br><sub>18,18,14,11,16</sub> | 4.5<br><sub>2,3,4,5,4</sub> |  | 2.8<br><sub>4,5,0,3,4</sub> |  | 1.2<br><sub>1,2,0,1,2</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 0.4 | 0.4 | 0.8 | 8.4 |
| DeAndre Jordan | 23% | 9.2<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 3.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 6.0 |
| Terance Mann | 38% | 7.6<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.2 |

</details>


### SAC @ OKC
Out: Chet Holmgren (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Jonathan Mogbo (SAC), Ben Simmons (SAC)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.1–118.9 | SAC 18% | 5.49 / 1.22 | OKC -12.5 | 225.5 | OKC -13.5 covers 48%; o224.5 51% |
| Expected (weighted by chance each plays) | 105.8–119.2 | SAC 18% | 5.64 / 1.22 | OKC -13.5 | 224.5 | OKC -13.5 covers 50%; o224.5 51% |
| if Isaiah Hartenstein plays | 105.4–119.6 | SAC 15% | 6.53 / 1.18 | OKC -14.5 | 225.5 | OKC -13.5 covers 52%; o224.5 51% |
| if Keegan Murray plays | 106.6–118.7 | SAC 20% | 5.04 / 1.25 | OKC -11.5 | 225.5 | OKC -13.5 covers 46%; o224.5 52% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Isaiah Hartenstein (OKC) | Questionable | 55% | 25.5 | 9.3 | 10.7 | 3.3 | 0.0 | 1.0 | 0.8 | 1.5 | 23.2 | full tables below |
| Keegan Murray (SAC) | Questionable | 55% | 29.4 | 10.7 | 5.0 | 1.5 | 1.5 | 0.8 | 0.8 | 1.1 | 17.2 | full tables below |

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 36.9<br><sub>40,34,37,41,38</sub> | 22.9<br><sub>32,23,22,29,36</sub> | 24.5 · –<br><sub>o 45% · u 55%</sub> | 3.7<br><sub>2,3,3,8,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 6.4<br><sub>7,4,5,7,5</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>2,4,2,4,7</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.4 | 3.3 | 33.0 |
| De'Andre Hunter | 96% | 34.0<br><sub>36,35,37,37,34</sub> | 15.3<br><sub>7,9,26,25,14</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>1,2,10,4,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>3,2,4,1,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.0<br><sub>0,1,3,3,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.2 | 1.8 | 22.3 |
| Zach LaVine | 91% | 32.1<br><sub>-,-,-,-,32</sub> | 18.5<br><sub>-,-,-,-,20</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>-,-,-,-,8</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.3 | 2.2 | 24.8 |
| Domantas Sabonis | 99% | 28.8<br><sub>16,33,30,29,19</sub> | 13.5<br><sub>6,21,8,5,6</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 11.7<br><sub>7,11,13,13,7</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>2,6,4,1,1</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.3 | 2.5 | 29.4 |
| Precious Achiuwa | 99% | 23.2<br><sub>35,7,30,20,25</sub> | 9.5<br><sub>14,2,9,9,8</sub> |  | 6.2<br><sub>8,2,5,7,6</sub> |  | 1.3<br><sub>4,0,2,1,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.6 | 1.1 | 17.0 |
| Maxime Raynaud | 98% | 21.2<br><sub>-,11,15,19,24</sub> | 9.8<br><sub>-,6,4,11,16</sub> |  | 5.7<br><sub>-,2,2,3,6</sub> |  | 1.5<br><sub>-,2,5,2,5</sub> |  | 0.4<br><sub>-,0,0,0,2</sub> |  | 0.5 | 0.4 | 1.3 | 17.0 |
| Leaky Black | 98% | 17.6<br><sub>9,22,16,15,19</sub> | 4.0<br><sub>2,9,4,2,1</sub> |  | 3.0<br><sub>2,4,1,2,4</sub> |  | 1.2<br><sub>1,2,0,0,4</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.9 | 0.5 | 0.5 | 8.2 |
| Emanuel Sharp | 99% | 15.5<br><sub>12,29,9,11,19</sub> | 5.0<br><sub>6,17,0,9,2</sub> |  | 1.4<br><sub>0,4,1,1,1</sub> |  | 0.8<br><sub>0,1,0,0,1</sub> |  | 0.7<br><sub>2,3,0,1,0</sub> |  | 0.6 | 0.2 | 0.7 | 7.1 |
| Malik Monk | 67% | 14.5<br><sub>-,-,-,12,8</sub> | 7.1<br><sub>-,-,-,4,0</sub> |  | 1.4<br><sub>-,-,-,1,0</sub> |  | 2.2<br><sub>-,-,-,1,0</sub> |  | 0.9<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.2 | 1.1 | 10.8 |
| Gabe Vincent | 91% | 14.5<br><sub>14,14,15,17,15</sub> | 5.0<br><sub>12,6,9,0,0</sub> |  | 1.1<br><sub>1,0,0,0,4</sub> |  | 1.3<br><sub>0,1,5,3,1</sub> |  | 0.7<br><sub>3,2,1,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 7.4 |
| Dylan Cardwell | 84% | 10.2<br><sub>30,6,3,-,5</sub> | 2.5<br><sub>10,0,0,-,2</sub> |  | 3.5<br><sub>10,1,1,-,0</sub> |  | 0.6<br><sub>0,0,0,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.6 | 0.5 | 6.6 |
| Daeqwon Plowden | 64% | 9.4<br><sub>14,19,13,-,2</sub> | 3.3<br><sub>2,2,3,-,5</sub> |  | 1.1<br><sub>1,3,1,-,1</sub> |  | 0.4<br><sub>1,1,0,-,0</sub> |  | 0.3<br><sub>0,0,1,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.8 |
| Alex Karaban | 38% | 7.1<br><sub>-,-,-,-,-</sub> | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.7 |

</details>

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 34.4<br><sub>36,36,38,33,36</sub> | 32.8<br><sub>31,33,23,25,32</sub> | 30.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>6,7,5,9,1</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 6.5<br><sub>6,8,13,2,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>2,2,1,3,0</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3 | 0.8 | 2.2 | 43.6 |
| Ajay Mitchell | 99% | 31.8<br><sub>35,31,36,32,35</sub> | 18.1<br><sub>16,13,17,25,14</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>6,2,2,3,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>7,4,6,4,3</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 1.2<br><sub>1,1,1,1,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.4 | 0.4 | 1.8 | 26.8 |
| Jared McCain | 99% | 29.6<br><sub>25,27,33,34,30</sub> | 16.4<br><sub>20,12,21,20,17</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>3,0,3,1,2</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.9<br><sub>1,1,3,1,3</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>2,2,4,2,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.2 | 1.1 | 21.4 |
| Aday Mara | 67% | 26.2<br><sub>-,21,26,25,33</sub> | 12.5<br><sub>-,12,14,10,17</sub> |  | 9.5<br><sub>-,8,14,12,12</sub> |  | 2.3<br><sub>-,2,1,2,4</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.5 | 1.9 | 1.5 | 24.2 |
| Alex Caruso | 91% | 25.7<br><sub>25,27,30,28,30</sub> | 11.1<br><sub>16,19,9,5,11</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>3,4,2,4,7</sub> | 4.5<br><sub>o 39% · u 61%</sub> | 3.2<br><sub>0,4,5,2,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.6<br><sub>3,2,1,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.5 | 0.6 | 1.2 | 18.0 |
| Kenrich Williams | 99% | 23.6<br><sub>21,23,27,24,25</sub> | 9.3<br><sub>9,10,9,8,6</sub> |  | 4.7<br><sub>6,1,6,5,6</sub> |  | 1.8<br><sub>0,1,1,1,2</sub> |  | 1.4<br><sub>1,3,3,2,1</sub> |  | 0.9 | 0.3 | 0.8 | 15.9 |
| Bennett Stirtz | 99% | 20.5<br><sub>27,20,10,23,24</sub> | 8.8<br><sub>9,6,12,20,11</sub> |  | 2.2<br><sub>2,2,1,3,3</sub> |  | 1.5<br><sub>3,1,0,1,1</sub> |  | 1.5<br><sub>3,0,4,3,3</sub> |  | 0.8 | 0.2 | 0.6 | 12.4 |
| Jaylin Williams | 83% | 16.5<br><sub>-,-,-,-,15</sub> | 4.8<br><sub>-,-,-,-,4</sub> |  | 4.1<br><sub>-,-,-,-,5</sub> |  | 1.7<br><sub>-,-,-,-,1</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.5 | 0.7 | 10.6 |
| Josh Dix | 58% | 12.8<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 6.0 |
| Micah Peavy | 98% | 11.8<br><sub>15,17,10,1,-</sub> | 2.9<br><sub>0,0,0,0,-</sub> |  | 2.4<br><sub>1,5,2,0,-</sub> |  | 0.5<br><sub>1,1,1,0,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.2 | 0.3 | 5.9 |
| Nique Clifford | 80% | 11.2<br><sub>17,11,-,8,3</sub> | 3.7<br><sub>2,2,-,0,0</sub> |  | 1.8<br><sub>6,5,-,1,0</sub> |  | 0.8<br><sub>0,1,-,0,0</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.5 | 0.1 | 0.5 | 6.3 |
| Nikola Topic | 80% | 8.1<br><sub>-,-,-,1,9</sub> | 2.6<br><sub>-,-,-,0,4</sub> |  | 1.0<br><sub>-,-,-,0,1</sub> |  | 1.6<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.7 | 5.2 |
| Brooks Barnhizer | 52% | 7.1<br><sub>6,1,-,1,-</sub> | 2.2<br><sub>0,2,-,0,-</sub> |  | 1.7<br><sub>2,0,-,1,-</sub> |  | 0.5<br><sub>0,0,-,0,-</sub> |  | 0.1<br><sub>0,0,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.3 |

</details>

<details><summary>if Isaiah Hartenstein plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander (OKC) | 99% | 32.2<br><sub>36,36,38,33,36</sub> | 30.3<br><sub>31,33,23,25,32</sub> | 30.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>6,7,5,9,1</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 6.4<br><sub>6,8,13,2,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>2,2,1,3,0</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 0.8 | 2.1 | 40.9 |
| Ajay Mitchell (OKC) | 99% | 28.9<br><sub>35,31,36,32,35</sub> | 16.8<br><sub>16,13,17,25,14</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>6,2,2,3,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>7,4,6,4,3</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 1.1<br><sub>1,1,1,1,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.3 | 0.3 | 1.6 | 24.8 |
| Jared McCain (OKC) | 99% | 27.0<br><sub>25,27,33,34,30</sub> | 15.2<br><sub>20,12,21,20,17</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>3,0,3,1,2</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.8<br><sub>1,1,3,1,3</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>2,2,4,2,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.8 | 0.2 | 1.1 | 19.8 |
| Isaiah Hartenstein (OKC) | 100% | 25.5<br><sub>33,26,30,29,-</sub> | 9.3<br><sub>6,2,8,10,-</sub> | 8.5 · – | 10.7<br><sub>13,11,13,12,-</sub> | 11.5 | 3.3<br><sub>1,3,0,2,-</sub> | 3.5 | 0.0<br><sub>0,0,0,0,-</sub> |  | 1.0 | 0.8 | 1.5 | 23.2 |
| Aday Mara (OKC) | 67% | 23.6<br><sub>-,21,26,25,33</sub> | 12.0<br><sub>-,12,14,10,17</sub> |  | 8.7<br><sub>-,8,14,12,12</sub> |  | 2.2<br><sub>-,2,1,2,4</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.4 | 1.7 | 1.4 | 22.9 |
| Alex Caruso (OKC) | 91% | 23.1<br><sub>25,27,30,28,30</sub> | 10.3<br><sub>16,19,9,5,11</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>3,4,2,4,7</sub> | 4.5<br><sub>o 39% · u 61%</sub> | 3.0<br><sub>0,4,5,2,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.4<br><sub>3,2,1,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.5 | 1.1 | 16.8 |
| Kenrich Williams (OKC) | 99% | 21.5<br><sub>21,23,27,24,25</sub> | 9.1<br><sub>9,10,9,8,6</sub> |  | 4.3<br><sub>6,1,6,5,6</sub> |  | 1.8<br><sub>0,1,1,1,2</sub> |  | 1.3<br><sub>1,3,3,2,1</sub> |  | 0.8 | 0.2 | 0.7 | 15.2 |
| Bennett Stirtz (OKC) | 99% | 19.0<br><sub>27,20,10,23,24</sub> | 8.4<br><sub>9,6,12,20,11</sub> |  | 1.9<br><sub>2,2,1,3,3</sub> |  | 1.6<br><sub>3,1,0,1,1</sub> |  | 1.5<br><sub>3,0,4,3,3</sub> |  | 0.8 | 0.2 | 0.6 | 11.9 |
| Jaylin Williams (OKC) | 83% | 15.5<br><sub>-,-,-,-,15</sub> | 5.2<br><sub>-,-,-,-,4</sub> |  | 3.9<br><sub>-,-,-,-,5</sub> |  | 1.8<br><sub>-,-,-,-,1</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.4 | 0.7 | 10.9 |
| Josh Dix (OKC) | 58% | 9.4<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.8 |
| Nique Clifford (OKC) | 80% | 8.7<br><sub>17,11,-,8,3</sub> | 3.2<br><sub>2,2,-,0,0</sub> |  | 1.4<br><sub>6,5,-,1,0</sub> |  | 0.7<br><sub>0,1,-,0,0</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 5.4 |
| Micah Peavy (OKC) | 98% | 8.2<br><sub>15,17,10,1,-</sub> | 2.2<br><sub>0,0,0,0,-</sub> |  | 1.7<br><sub>1,5,2,0,-</sub> |  | 0.3<br><sub>1,1,1,0,-</sub> |  | 0.1<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.3 |
| Nikola Topic (OKC) | 80% | 6.9<br><sub>-,-,-,1,9</sub> | 2.4<br><sub>-,-,-,0,4</sub> |  | 0.8<br><sub>-,-,-,0,1</sub> |  | 1.4<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.0 | 0.7 | 4.7 |
| Brooks Barnhizer (OKC) | 52% | 6.1<br><sub>6,1,-,1,-</sub> | 2.0<br><sub>0,2,-,0,-</sub> |  | 1.5<br><sub>2,0,-,1,-</sub> |  | 0.5<br><sub>0,0,-,0,-</sub> |  | 0.1<br><sub>0,0,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.0 |
| Darius Acuff Jr. (SAC) | 99% | 36.9<br><sub>40,34,37,41,38</sub> | 22.7<br><sub>32,23,22,29,36</sub> | 24.5 · –<br><sub>o 45% · u 55%</sub> | 3.8<br><sub>2,3,3,8,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 6.4<br><sub>7,4,5,7,5</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>2,4,2,4,7</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.4 | 3.3 | 32.9 |
| De'Andre Hunter (SAC) | 96% | 34.0<br><sub>36,35,37,37,34</sub> | 15.3<br><sub>7,9,26,25,14</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>1,2,10,4,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>3,2,4,1,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.0<br><sub>0,1,3,3,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.2 | 1.8 | 22.3 |
| Zach LaVine (SAC) | 91% | 31.9<br><sub>-,-,-,-,32</sub> | 18.2<br><sub>-,-,-,-,20</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>-,-,-,-,8</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.7 | 0.3 | 2.2 | 24.5 |
| Domantas Sabonis (SAC) | 99% | 28.8<br><sub>16,33,30,29,19</sub> | 13.4<br><sub>6,21,8,5,6</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 11.7<br><sub>7,11,13,13,7</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>2,6,4,1,1</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.3 | 2.5 | 29.2 |
| Precious Achiuwa (SAC) | 99% | 23.0<br><sub>35,7,30,20,25</sub> | 9.5<br><sub>14,2,9,9,8</sub> |  | 6.1<br><sub>8,2,5,7,6</sub> |  | 1.2<br><sub>4,0,2,1,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.6 | 1.1 | 16.8 |
| Maxime Raynaud (SAC) | 98% | 21.2<br><sub>-,11,15,19,24</sub> | 9.9<br><sub>-,6,4,11,16</sub> |  | 5.7<br><sub>-,2,2,3,6</sub> |  | 1.6<br><sub>-,2,5,2,5</sub> |  | 0.4<br><sub>-,0,0,0,2</sub> |  | 0.5 | 0.4 | 1.3 | 17.1 |
| Leaky Black (SAC) | 98% | 17.6<br><sub>9,22,16,15,19</sub> | 4.0<br><sub>2,9,4,2,1</sub> |  | 3.0<br><sub>2,4,1,2,4</sub> |  | 1.2<br><sub>1,2,0,0,4</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.9 | 0.5 | 0.5 | 8.2 |
| Emanuel Sharp (SAC) | 99% | 15.6<br><sub>12,29,9,11,19</sub> | 4.9<br><sub>6,17,0,9,2</sub> |  | 1.4<br><sub>0,4,1,1,1</sub> |  | 0.8<br><sub>0,1,0,0,1</sub> |  | 0.7<br><sub>2,3,0,1,0</sub> |  | 0.7 | 0.2 | 0.7 | 7.1 |
| Gabe Vincent (SAC) | 91% | 14.5<br><sub>14,14,15,17,15</sub> | 5.0<br><sub>12,6,9,0,0</sub> |  | 1.1<br><sub>1,0,0,0,4</sub> |  | 1.3<br><sub>0,1,5,3,1</sub> |  | 0.7<br><sub>3,2,1,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 7.4 |
| Malik Monk (SAC) | 67% | 14.4<br><sub>-,-,-,12,8</sub> | 7.0<br><sub>-,-,-,4,0</sub> |  | 1.4<br><sub>-,-,-,1,0</sub> |  | 2.2<br><sub>-,-,-,1,0</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.2 | 1.1 | 10.6 |
| Dylan Cardwell (SAC) | 84% | 10.2<br><sub>30,6,3,-,5</sub> | 2.5<br><sub>10,0,0,-,2</sub> |  | 3.5<br><sub>10,1,1,-,0</sub> |  | 0.6<br><sub>0,0,0,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.6 | 0.5 | 6.5 |
| Daeqwon Plowden (SAC) | 64% | 9.4<br><sub>14,19,13,-,2</sub> | 3.3<br><sub>2,2,3,-,5</sub> |  | 1.1<br><sub>1,3,1,-,1</sub> |  | 0.4<br><sub>1,1,0,-,0</sub> |  | 0.3<br><sub>0,0,1,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.8 |
| Alex Karaban (SAC) | 38% | 7.2<br><sub>-,-,-,-,-</sub> | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.7 |

</details>

<details><summary>if Keegan Murray plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander (OKC) | 99% | 34.4<br><sub>36,36,38,33,36</sub> | 32.8<br><sub>31,33,23,25,32</sub> | 30.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>6,7,5,9,1</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 6.5<br><sub>6,8,13,2,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>2,2,1,3,0</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3 | 0.8 | 2.2 | 43.7 |
| Ajay Mitchell (OKC) | 99% | 31.8<br><sub>35,31,36,32,35</sub> | 18.0<br><sub>16,13,17,25,14</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>6,2,2,3,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>7,4,6,4,3</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 1.2<br><sub>1,1,1,1,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.4 | 0.4 | 1.7 | 26.7 |
| Jared McCain (OKC) | 99% | 29.6<br><sub>25,27,33,34,30</sub> | 16.3<br><sub>20,12,21,20,17</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>3,0,3,1,2</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.9<br><sub>1,1,3,1,3</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>2,2,4,2,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.2 | 1.2 | 21.3 |
| Aday Mara (OKC) | 67% | 26.2<br><sub>-,21,26,25,33</sub> | 12.6<br><sub>-,12,14,10,17</sub> |  | 9.6<br><sub>-,8,14,12,12</sub> |  | 2.3<br><sub>-,2,1,2,4</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.5 | 1.9 | 1.5 | 24.4 |
| Alex Caruso (OKC) | 91% | 25.7<br><sub>25,27,30,28,30</sub> | 11.0<br><sub>16,19,9,5,11</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>3,4,2,4,7</sub> | 4.5<br><sub>o 39% · u 61%</sub> | 3.2<br><sub>0,4,5,2,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.6<br><sub>3,2,1,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.5 | 0.6 | 1.2 | 18.0 |
| Kenrich Williams (OKC) | 99% | 23.6<br><sub>21,23,27,24,25</sub> | 9.4<br><sub>9,10,9,8,6</sub> |  | 4.7<br><sub>6,1,6,5,6</sub> |  | 1.8<br><sub>0,1,1,1,2</sub> |  | 1.4<br><sub>1,3,3,2,1</sub> |  | 0.8 | 0.2 | 0.8 | 15.9 |
| Bennett Stirtz (OKC) | 99% | 20.5<br><sub>27,20,10,23,24</sub> | 8.7<br><sub>9,6,12,20,11</sub> |  | 2.1<br><sub>2,2,1,3,3</sub> |  | 1.5<br><sub>3,1,0,1,1</sub> |  | 1.5<br><sub>3,0,4,3,3</sub> |  | 0.8 | 0.2 | 0.6 | 12.3 |
| Jaylin Williams (OKC) | 83% | 16.5<br><sub>-,-,-,-,15</sub> | 4.8<br><sub>-,-,-,-,4</sub> |  | 4.1<br><sub>-,-,-,-,5</sub> |  | 1.7<br><sub>-,-,-,-,1</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.5 | 0.6 | 10.6 |
| Josh Dix (OKC) | 58% | 12.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 6.0 |
| Micah Peavy (OKC) | 98% | 11.8<br><sub>15,17,10,1,-</sub> | 3.0<br><sub>0,0,0,0,-</sub> |  | 2.4<br><sub>1,5,2,0,-</sub> |  | 0.5<br><sub>1,1,1,0,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.2 | 0.3 | 5.9 |
| Nique Clifford (OKC) | 80% | 11.2<br><sub>17,11,-,8,3</sub> | 3.7<br><sub>2,2,-,0,0</sub> |  | 1.9<br><sub>6,5,-,1,0</sub> |  | 0.8<br><sub>0,1,-,0,0</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.5 | 0.1 | 0.5 | 6.3 |
| Nikola Topic (OKC) | 80% | 8.1<br><sub>-,-,-,1,9</sub> | 2.6<br><sub>-,-,-,0,4</sub> |  | 1.0<br><sub>-,-,-,0,1</sub> |  | 1.6<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.7 | 5.2 |
| Brooks Barnhizer (OKC) | 52% | 7.1<br><sub>6,1,-,1,-</sub> | 2.2<br><sub>0,2,-,0,-</sub> |  | 1.7<br><sub>2,0,-,1,-</sub> |  | 0.5<br><sub>0,0,-,0,-</sub> |  | 0.1<br><sub>0,0,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.3 |
| Darius Acuff Jr. (SAC) | 99% | 34.6<br><sub>40,34,37,41,38</sub> | 20.8<br><sub>32,23,22,29,36</sub> | 24.5 · –<br><sub>o 45% · u 55%</sub> | 3.5<br><sub>2,3,3,8,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 5.9<br><sub>7,4,5,7,5</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>2,4,2,4,7</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.3 | 3.1 | 30.2 |
| De'Andre Hunter (SAC) | 96% | 31.2<br><sub>36,35,37,37,34</sub> | 13.6<br><sub>7,9,26,25,14</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>1,2,10,4,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>3,2,4,1,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.8<br><sub>0,1,3,3,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.2 | 1.6 | 19.9 |
| Keegan Murray (SAC) | 100% | 29.4<br><sub>34,30,36,38,-</sub> | 10.7<br><sub>14,6,17,15,-</sub> | 12.5 · – | 5.0<br><sub>7,5,6,9,-</sub> | 5.5 | 1.5<br><sub>1,3,2,2,-</sub> | 1.5 | 1.5<br><sub>1,0,5,2,-</sub> | 1.5 | 0.8 | 0.8 | 1.1 | 17.2 |
| Zach LaVine (SAC) | 91% | 28.9<br><sub>-,-,-,-,32</sub> | 15.9<br><sub>-,-,-,-,20</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>-,-,-,-,8</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.7 | 0.3 | 2.1 | 21.4 |
| Domantas Sabonis (SAC) | 99% | 26.3<br><sub>16,33,30,29,19</sub> | 12.2<br><sub>6,21,8,5,6</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 10.8<br><sub>7,11,13,13,7</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>2,6,4,1,1</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.3 | 2.4 | 26.8 |
| Precious Achiuwa (SAC) | 99% | 19.8<br><sub>35,7,30,20,25</sub> | 8.4<br><sub>14,2,9,9,8</sub> |  | 5.3<br><sub>8,2,5,7,6</sub> |  | 1.1<br><sub>4,0,2,1,0</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.5 | 0.9 | 14.8 |
| Maxime Raynaud (SAC) | 98% | 19.7<br><sub>-,11,15,19,24</sub> | 9.6<br><sub>-,6,4,11,16</sub> |  | 5.2<br><sub>-,2,2,3,6</sub> |  | 1.4<br><sub>-,2,5,2,5</sub> |  | 0.3<br><sub>-,0,0,0,2</sub> |  | 0.4 | 0.3 | 1.2 | 16.2 |
| Leaky Black (SAC) | 98% | 14.7<br><sub>9,22,16,15,19</sub> | 3.5<br><sub>2,9,4,2,1</sub> |  | 2.6<br><sub>2,4,1,2,4</sub> |  | 1.1<br><sub>1,2,0,0,4</sub> |  | 0.4<br><sub>0,1,0,0,0</sub> |  | 0.8 | 0.4 | 0.5 | 7.2 |
| Emanuel Sharp (SAC) | 99% | 13.8<br><sub>12,29,9,11,19</sub> | 4.4<br><sub>6,17,0,9,2</sub> |  | 1.3<br><sub>0,4,1,1,1</sub> |  | 0.7<br><sub>0,1,0,0,1</sub> |  | 0.5<br><sub>2,3,0,1,0</sub> |  | 0.6 | 0.2 | 0.7 | 6.4 |
| Malik Monk (SAC) | 67% | 12.8<br><sub>-,-,-,12,8</sub> | 6.4<br><sub>-,-,-,4,0</sub> |  | 1.2<br><sub>-,-,-,1,0</sub> |  | 2.0<br><sub>-,-,-,1,0</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.2 | 1.0 | 9.7 |
| Gabe Vincent (SAC) | 91% | 12.7<br><sub>14,14,15,17,15</sub> | 4.5<br><sub>12,6,9,0,0</sub> |  | 1.0<br><sub>1,0,0,0,4</sub> |  | 1.2<br><sub>0,1,5,3,1</sub> |  | 0.6<br><sub>3,2,1,0,0</sub> |  | 0.4 | 0.1 | 0.7 | 6.7 |
| Dylan Cardwell (SAC) | 84% | 8.6<br><sub>30,6,3,-,5</sub> | 2.3<br><sub>10,0,0,-,2</sub> |  | 2.9<br><sub>10,1,1,-,0</sub> |  | 0.5<br><sub>0,0,0,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.5 | 0.4 | 5.7 |
| Daeqwon Plowden (SAC) | 64% | 7.9<br><sub>14,19,13,-,2</sub> | 3.1<br><sub>2,2,3,-,5</sub> |  | 0.9<br><sub>1,3,1,-,1</sub> |  | 0.4<br><sub>1,1,0,-,0</sub> |  | 0.3<br><sub>0,0,1,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.4 |
| Alex Karaban (SAC) | 38% | 6.6<br><sub>-,-,-,-,-</sub> | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.6 |

</details>


### MIL @ HOU
Out: Kasparas Jakucionis (MIL), Jaime Jaquez Jr. (MIL), Kam Jones (MIL), Myles Turner (MIL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 107.1–118.6 | MIL 20% | 4.90 / 1.26 | HOU -11.5 | 225.5 | HOU -14.5 covers 42%; o228.5 44% |
| Expected (weighted by chance each plays) | 106.4–120.2 | MIL 16% | 6.10 / 1.20 | HOU -13.5 | 226.5 | HOU -14.5 covers 48%; o228.5 46% |
| if Alperen Sengun plays | 105.7–121.1 | MIL 14% | 7.29 / 1.16 | HOU -15.5 | 226.5 | HOU -14.5 covers 53%; o228.5 47% |
| if Nate Ament plays | 108.1–118.6 | MIL 22% | 4.46 / 1.29 | HOU -10.5 | 226.5 | HOU -14.5 covers 39%; o228.5 46% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Alperen Sengun (HOU) | Questionable | 55% | 33.8 | 22.0 | 9.7 | 8.0 | 0.6 | 1.3 | 0.9 | 2.7 | 39.8 | full tables below |
| Nate Ament (MIL) | Questionable | 55% | 23.9 | 8.5 | 3.9 | 1.2 | 0.9 | 0.7 | 0.3 | 1.2 | 13.5 | full tables below |

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 99% | 33.9<br><sub>35,30,38,32,27</sub> | 21.6<br><sub>19,20,25,17,8</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>5,4,5,1,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 5.0<br><sub>7,3,7,4,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>3,4,5,3,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.2 | 2.9 | 30.6 |
| Kel'el Ware | 99% | 29.6<br><sub>30,32,28,27,32</sub> | 13.6<br><sub>18,8,9,13,12</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 9.5<br><sub>13,9,10,9,8</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>2,1,1,0,3</sub> |  | 1.2<br><sub>0,0,3,1,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.0 | 1.2 | 1.6 | 24.9 |
| Ryan Rollins | 99% | 29.4<br><sub>33,29,17,20,32</sub> | 14.9<br><sub>13,12,4,5,24</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>0,5,1,2,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>6,5,2,2,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>3,2,0,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.4 | 2.5 | 23.6 |
| Kyle Kuzma | 92% | 28.6<br><sub>30,16,26,-,-</sub> | 14.2<br><sub>23,4,10,-,-</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>8,0,2,-,-</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>4,0,2,-,-</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>3,0,1,-,-</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.4 | 1.8 | 21.6 |
| Brayden Burries | 99% | 26.4<br><sub>19,22,26,25,25</sub> | 13.2<br><sub>10,7,13,14,21</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 5.4<br><sub>9,3,8,1,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 3.1<br><sub>1,5,2,4,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.3<br><sub>1,1,1,2,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.2 | 1.5 | 21.7 |
| Pete Nance | 98% | 25.6<br><sub>18,13,22,29,26</sub> | 7.5<br><sub>8,5,10,12,3</sub> |  | 3.7<br><sub>5,2,3,3,1</sub> |  | 1.9<br><sub>2,0,1,3,2</sub> |  | 1.1<br><sub>2,1,2,4,1</sub> |  | 0.6 | 0.4 | 0.8 | 13.2 |
| Ousmane Dieng | 88% | 20.2<br><sub>23,26,11,17,16</sub> | 7.5<br><sub>7,9,4,2,4</sub> |  | 3.1<br><sub>3,6,1,1,2</sub> |  | 3.0<br><sub>4,6,1,5,4</sub> |  | 0.9<br><sub>1,1,1,0,0</sub> |  | 0.6 | 0.2 | 1.2 | 13.6 |
| AJ Green | 91% | 19.3<br><sub>20,17,15,15,22</sub> | 7.0<br><sub>12,13,5,6,10</sub> |  | 1.8<br><sub>4,2,1,1,2</sub> |  | 1.3<br><sub>2,1,1,2,1</sub> |  | 1.3<br><sub>4,4,1,2,2</sub> |  | 0.4 | 0.1 | 0.6 | 10.1 |
| Caris LeVert | 67% | 17.7<br><sub>-,4,-,5,25</sub> | 5.4<br><sub>-,0,-,0,3</sub> |  | 2.1<br><sub>-,0,-,0,3</sub> |  | 1.7<br><sub>-,0,-,1,2</sub> |  | 0.6<br><sub>-,0,-,0,1</sub> |  | 0.7 | 0.4 | 0.7 | 9.1 |
| Cormac Ryan | 52% | 15.0<br><sub>-,-,-,5,-</sub> | 6.7<br><sub>-,-,-,6,-</sub> |  | 1.7<br><sub>-,-,-,2,-</sub> |  | 1.1<br><sub>-,-,-,1,-</sub> |  | 0.9<br><sub>-,-,-,2,-</sub> |  | 0.6 | 0.1 | 0.9 | 9.6 |
| Gary Trent Jr. | 38% | 13.7<br><sub>-,-,-,-,-</sub> | 5.4<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 7.1 |
| Jericho Sims | 58% | 12.7<br><sub>-,7,-,12,3</sub> | 2.6<br><sub>-,1,-,2,0</sub> |  | 3.1<br><sub>-,1,-,6,0</sub> |  | 0.9<br><sub>-,0,-,1,0</sub> |  | 0.0<br><sub>-,0,-,0,0</sub> |  | 0.2 | 0.2 | 0.7 | 6.6 |

</details>

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Amen Thompson | 96% | 36.2<br><sub>36,31,27,38,42</sub> | 20.3<br><sub>18,11,12,31,26</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 8.2<br><sub>2,7,8,7,17</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>1,4,1,1,6</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 0.6<br><sub>1,0,0,2,2</sub> |  | 1.5 | 0.7 | 1.9 | 33.4 |
| Kevin Durant | 99% | 35.8<br><sub>39,30,34,38,37</sub> | 26.5<br><sub>23,15,33,26,27</sub> | 22.5 · –<br><sub>o 52% · u 48%</sub> | 5.8<br><sub>6,1,3,3,9</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>9,3,8,6,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>3,0,5,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.8 | 2.6 | 38.0 |
| Jabari Smith Jr. | 99% | 35.0<br><sub>24,36,30,34,38</sub> | 17.9<br><sub>14,20,17,9,17</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 7.4<br><sub>4,6,5,9,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>0,3,1,1,4</sub> |  | 2.5<br><sub>2,1,5,0,1</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.7 | 0.8 | 1.2 | 27.7 |
| Fred VanVleet | 67% | 32.2<br><sub>-,24,29,34,-</sub> | 14.6<br><sub>-,9,8,3,-</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>-,2,3,1,-</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 6.7<br><sub>-,8,6,7,-</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.8<br><sub>-,1,2,1,-</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.4 | 0.5 | 1.3 | 24.5 |
| Tari Eason | 99% | 29.6<br><sub>26,19,23,23,37</sub> | 13.5<br><sub>13,8,11,10,16</sub> |  | 7.4<br><sub>11,6,6,4,7</sub> |  | 2.2<br><sub>3,0,0,1,3</sub> |  | 1.5<br><sub>0,1,3,0,2</sub> |  | 1.4 | 0.9 | 1.4 | 23.2 |
| Marcus Smart | 91% | 27.9<br><sub>28,25,19,23,33</sub> | 9.9<br><sub>11,2,3,10,9</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>2,4,3,3,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>4,2,3,3,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>0,0,0,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.5 | 1.9 | 17.3 |
| Reed Sheppard | 98% | 21.6<br><sub>21,24,18,13,19</sub> | 10.6<br><sub>12,18,14,0,0</sub> |  | 2.1<br><sub>1,2,2,0,1</sub> |  | 2.9<br><sub>1,3,1,2,0</sub> |  | 1.9<br><sub>2,4,4,0,0</sub> |  | 1.2 | 0.4 | 0.9 | 15.6 |
| Steven Adams | 64% | 19.6<br><sub>16,9,15,-,18</sub> | 5.5<br><sub>1,3,6,-,6</sub> |  | 7.7<br><sub>3,2,6,-,13</sub> |  | 1.4<br><sub>1,0,0,-,2</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.7 | 0.5 | 0.8 | 14.7 |
| Bogdan Bogdanovic | 64% | 13.6<br><sub>12,-,10,-,10</sub> | 5.3<br><sub>8,-,2,-,6</sub> |  | 1.5<br><sub>1,-,2,-,0</sub> |  | 1.5<br><sub>0,-,2,-,0</sub> |  | 0.8<br><sub>2,-,0,-,2</sub> |  | 0.5 | 0.1 | 0.6 | 8.3 |
| Clint Capela | 52% | 12.4<br><sub>-,-,1,4,-</sub> | 3.5<br><sub>-,-,0,0,-</sub> |  | 4.5<br><sub>-,-,0,0,-</sub> |  | 1.0<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.5 | 0.7 | 0.5 | 9.1 |
| Oscar Tshiebwe | 58% | 11.9<br><sub>-,-,-,-,-</sub> | 4.6<br><sub>-,-,-,-,-</sub> |  | 5.1<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.3 | 0.5 | 10.6 |
| Isaiah Crawford | 58% | 9.3<br><sub>-,2,1,-,6</sub> | 3.0<br><sub>-,0,0,-,0</sub> |  | 1.9<br><sub>-,0,0,-,0</sub> |  | 0.5<br><sub>-,0,0,-,1</sub> |  | 0.3<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 5.5 |
| Jae'Sean Tate | 48% | 7.9<br><sub>-,2,1,-,-</sub> | 2.5<br><sub>-,0,0,-,-</sub> |  | 1.8<br><sub>-,0,0,-,-</sub> |  | 0.6<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.9 |
| Bruce Thornton | 52% | 7.5<br><sub>-,2,1,-,-</sub> | 3.2<br><sub>-,0,0,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.0 |

</details>

<details><summary>if Alperen Sengun plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant (HOU) | 99% | 34.5<br><sub>39,30,34,38,37</sub> | 23.5<br><sub>23,15,33,26,27</sub> | 22.5 · –<br><sub>o 52% · u 48%</sub> | 5.4<br><sub>6,1,3,3,9</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>9,3,8,6,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>3,0,5,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.9 | 2.4 | 34.0 |
| Amen Thompson (HOU) | 96% | 34.3<br><sub>36,31,27,38,42</sub> | 18.6<br><sub>18,11,12,31,26</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 7.7<br><sub>2,7,8,7,17</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>1,4,1,1,6</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 0.6<br><sub>1,0,0,2,2</sub> |  | 1.5 | 0.7 | 1.7 | 30.5 |
| Alperen Sengun (HOU) | 100% | 33.8<br><sub>39,37,33,33,-</sub> | 22.0<br><sub>19,35,21,18,-</sub> | 20.5 · – | 9.7<br><sub>10,12,10,8,-</sub> | 9.5 | 8.0<br><sub>8,8,11,11,-</sub> | 7.5 | 0.6<br><sub>0,1,0,0,-</sub> |  | 1.3 | 0.9 | 2.7 | 39.8 |
| Jabari Smith Jr. (HOU) | 99% | 32.6<br><sub>24,36,30,34,38</sub> | 15.5<br><sub>14,20,17,9,17</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 6.7<br><sub>4,6,5,9,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>0,3,1,1,4</sub> |  | 2.2<br><sub>2,1,5,0,1</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.7 | 0.8 | 1.0 | 24.2 |
| Fred VanVleet (HOU) | 67% | 29.4<br><sub>-,24,29,34,-</sub> | 12.4<br><sub>-,9,8,3,-</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>-,2,3,1,-</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 6.0<br><sub>-,8,6,7,-</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>-,1,2,1,-</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3 | 0.4 | 1.1 | 21.3 |
| Tari Eason (HOU) | 99% | 24.7<br><sub>26,19,23,23,37</sub> | 10.7<br><sub>13,8,11,10,16</sub> |  | 6.0<br><sub>11,6,6,4,7</sub> |  | 1.7<br><sub>3,0,0,1,3</sub> |  | 1.2<br><sub>0,1,3,0,2</sub> |  | 1.1 | 0.8 | 1.1 | 18.5 |
| Marcus Smart (HOU) | 91% | 23.5<br><sub>28,25,19,23,33</sub> | 8.0<br><sub>11,2,3,10,9</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>2,4,3,3,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>4,2,3,3,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>0,0,0,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.2 | 0.4 | 1.5 | 13.9 |
| Reed Sheppard (HOU) | 98% | 17.8<br><sub>21,24,18,13,19</sub> | 8.4<br><sub>12,18,14,0,0</sub> |  | 1.8<br><sub>1,2,2,0,1</sub> |  | 2.3<br><sub>1,3,1,2,0</sub> |  | 1.5<br><sub>2,4,4,0,0</sub> |  | 1.1 | 0.4 | 0.7 | 12.4 |
| Steven Adams (HOU) | 64% | 14.9<br><sub>16,9,15,-,18</sub> | 4.4<br><sub>1,3,6,-,6</sub> |  | 5.9<br><sub>3,2,6,-,13</sub> |  | 1.1<br><sub>1,0,0,-,2</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.6 | 0.5 | 0.6 | 11.4 |
| Bogdan Bogdanovic (HOU) | 64% | 10.9<br><sub>12,-,10,-,10</sub> | 4.3<br><sub>8,-,2,-,6</sub> |  | 1.2<br><sub>1,-,2,-,0</sub> |  | 1.2<br><sub>0,-,2,-,0</sub> |  | 0.6<br><sub>2,-,0,-,2</sub> |  | 0.4 | 0.1 | 0.5 | 6.7 |
| Clint Capela (HOU) | 52% | 7.7<br><sub>-,-,1,4,-</sub> | 2.4<br><sub>-,-,0,0,-</sub> |  | 2.9<br><sub>-,-,0,0,-</sub> |  | 0.6<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.4 | 0.3 | 5.9 |
| Oscar Tshiebwe (HOU) | 58% | 7.3<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 3.1<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 6.8 |
| Isaiah Crawford (HOU) | 58% | 6.6<br><sub>-,2,1,-,6</sub> | 2.5<br><sub>-,0,0,-,0</sub> |  | 1.4<br><sub>-,0,0,-,0</sub> |  | 0.4<br><sub>-,0,0,-,1</sub> |  | 0.2<br><sub>-,0,0,-,0</sub> |  | 0.2 | 0.2 | 0.2 | 4.2 |
| Jae'Sean Tate (HOU) | 48% | 6.0<br><sub>-,2,1,-,-</sub> | 2.1<br><sub>-,0,0,-,-</sub> |  | 1.4<br><sub>-,0,0,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.9 |
| Bruce Thornton (HOU) | 52% | 5.7<br><sub>-,2,1,-,-</sub> | 2.6<br><sub>-,0,0,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.2 |
| Tyler Herro (MIL) | 99% | 33.8<br><sub>35,30,38,32,27</sub> | 21.5<br><sub>19,20,25,17,8</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>5,4,5,1,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 5.0<br><sub>7,3,7,4,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>3,4,5,3,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.2 | 2.9 | 30.4 |
| Kel'el Ware (MIL) | 99% | 29.6<br><sub>30,32,28,27,32</sub> | 13.5<br><sub>18,8,9,13,12</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 9.5<br><sub>13,9,10,9,8</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>2,1,1,0,3</sub> |  | 1.2<br><sub>0,0,3,1,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.0 | 1.2 | 1.6 | 24.9 |
| Ryan Rollins (MIL) | 99% | 29.4<br><sub>33,29,17,20,32</sub> | 14.7<br><sub>13,12,4,5,24</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>0,5,1,2,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>6,5,2,2,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>3,2,0,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.4 | 2.5 | 23.4 |
| Kyle Kuzma (MIL) | 92% | 28.6<br><sub>30,16,26,-,-</sub> | 14.2<br><sub>23,4,10,-,-</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>8,0,2,-,-</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>4,0,2,-,-</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>3,0,1,-,-</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.4 | 1.8 | 21.5 |
| Brayden Burries (MIL) | 99% | 26.3<br><sub>19,22,26,25,25</sub> | 13.0<br><sub>10,7,13,14,21</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 5.4<br><sub>9,3,8,1,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 3.1<br><sub>1,5,2,4,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.3<br><sub>1,1,1,2,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.2 | 1.5 | 21.6 |
| Pete Nance (MIL) | 98% | 25.5<br><sub>18,13,22,29,26</sub> | 7.4<br><sub>8,5,10,12,3</sub> |  | 3.7<br><sub>5,2,3,3,1</sub> |  | 1.9<br><sub>2,0,1,3,2</sub> |  | 1.1<br><sub>2,1,2,4,1</sub> |  | 0.6 | 0.4 | 0.8 | 13.1 |
| Ousmane Dieng (MIL) | 88% | 20.0<br><sub>23,26,11,17,16</sub> | 7.4<br><sub>7,9,4,2,4</sub> |  | 3.1<br><sub>3,6,1,1,2</sub> |  | 3.0<br><sub>4,6,1,5,4</sub> |  | 0.9<br><sub>1,1,1,0,0</sub> |  | 0.6 | 0.2 | 1.2 | 13.5 |
| AJ Green (MIL) | 91% | 19.2<br><sub>20,17,15,15,22</sub> | 6.9<br><sub>12,13,5,6,10</sub> |  | 1.8<br><sub>4,2,1,1,2</sub> |  | 1.3<br><sub>2,1,1,2,1</sub> |  | 1.3<br><sub>4,4,1,2,2</sub> |  | 0.4 | 0.1 | 0.6 | 10.0 |
| Caris LeVert (MIL) | 67% | 17.6<br><sub>-,4,-,5,25</sub> | 5.2<br><sub>-,0,-,0,3</sub> |  | 2.0<br><sub>-,0,-,0,3</sub> |  | 1.7<br><sub>-,0,-,1,2</sub> |  | 0.6<br><sub>-,0,-,0,1</sub> |  | 0.7 | 0.4 | 0.7 | 9.0 |
| Cormac Ryan (MIL) | 52% | 15.0<br><sub>-,-,-,5,-</sub> | 6.6<br><sub>-,-,-,6,-</sub> |  | 1.8<br><sub>-,-,-,2,-</sub> |  | 1.1<br><sub>-,-,-,1,-</sub> |  | 0.9<br><sub>-,-,-,2,-</sub> |  | 0.6 | 0.1 | 0.9 | 9.5 |
| Gary Trent Jr. (MIL) | 38% | 13.9<br><sub>-,-,-,-,-</sub> | 5.5<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 7.2 |
| Jericho Sims (MIL) | 58% | 12.7<br><sub>-,7,-,12,3</sub> | 2.5<br><sub>-,1,-,2,0</sub> |  | 3.1<br><sub>-,1,-,6,0</sub> |  | 0.9<br><sub>-,0,-,1,0</sub> |  | 0.0<br><sub>-,0,-,0,0</sub> |  | 0.2 | 0.2 | 0.7 | 6.5 |

</details>

<details><summary>if Nate Ament plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Amen Thompson (HOU) | 96% | 36.2<br><sub>36,31,27,38,42</sub> | 20.3<br><sub>18,11,12,31,26</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 8.1<br><sub>2,7,8,7,17</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>1,4,1,1,6</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 0.6<br><sub>1,0,0,2,2</sub> |  | 1.5 | 0.7 | 1.9 | 33.4 |
| Kevin Durant (HOU) | 99% | 35.9<br><sub>39,30,34,38,37</sub> | 26.4<br><sub>23,15,33,26,27</sub> | 22.5 · –<br><sub>o 52% · u 48%</sub> | 5.8<br><sub>6,1,3,3,9</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>9,3,8,6,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>3,0,5,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.8 | 2.7 | 37.9 |
| Jabari Smith Jr. (HOU) | 99% | 35.0<br><sub>24,36,30,34,38</sub> | 18.0<br><sub>14,20,17,9,17</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 7.3<br><sub>4,6,5,9,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>0,3,1,1,4</sub> |  | 2.5<br><sub>2,1,5,0,1</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.7 | 0.8 | 1.2 | 27.7 |
| Fred VanVleet (HOU) | 67% | 32.2<br><sub>-,24,29,34,-</sub> | 14.6<br><sub>-,9,8,3,-</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>-,2,3,1,-</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 6.6<br><sub>-,8,6,7,-</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.8<br><sub>-,1,2,1,-</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.4 | 0.5 | 1.3 | 24.4 |
| Tari Eason (HOU) | 99% | 29.6<br><sub>26,19,23,23,37</sub> | 13.5<br><sub>13,8,11,10,16</sub> |  | 7.4<br><sub>11,6,6,4,7</sub> |  | 2.2<br><sub>3,0,0,1,3</sub> |  | 1.5<br><sub>0,1,3,0,2</sub> |  | 1.4 | 0.9 | 1.4 | 23.2 |
| Marcus Smart (HOU) | 91% | 27.9<br><sub>28,25,19,23,33</sub> | 10.0<br><sub>11,2,3,10,9</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>2,4,3,3,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>4,2,3,3,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>0,0,0,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.4 | 0.5 | 1.9 | 17.4 |
| Reed Sheppard (HOU) | 98% | 21.6<br><sub>21,24,18,13,19</sub> | 10.6<br><sub>12,18,14,0,0</sub> |  | 2.1<br><sub>1,2,2,0,1</sub> |  | 2.9<br><sub>1,3,1,2,0</sub> |  | 1.9<br><sub>2,4,4,0,0</sub> |  | 1.2 | 0.4 | 0.9 | 15.7 |
| Steven Adams (HOU) | 64% | 19.6<br><sub>16,9,15,-,18</sub> | 5.5<br><sub>1,3,6,-,6</sub> |  | 7.7<br><sub>3,2,6,-,13</sub> |  | 1.4<br><sub>1,0,0,-,2</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.7 | 0.5 | 0.8 | 14.7 |
| Bogdan Bogdanovic (HOU) | 64% | 13.6<br><sub>12,-,10,-,10</sub> | 5.3<br><sub>8,-,2,-,6</sub> |  | 1.6<br><sub>1,-,2,-,0</sub> |  | 1.5<br><sub>0,-,2,-,0</sub> |  | 0.8<br><sub>2,-,0,-,2</sub> |  | 0.5 | 0.1 | 0.6 | 8.3 |
| Clint Capela (HOU) | 52% | 12.3<br><sub>-,-,1,4,-</sub> | 3.5<br><sub>-,-,0,0,-</sub> |  | 4.5<br><sub>-,-,0,0,-</sub> |  | 1.0<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.5 | 0.7 | 0.5 | 9.0 |
| Oscar Tshiebwe (HOU) | 58% | 11.8<br><sub>-,-,-,-,-</sub> | 4.6<br><sub>-,-,-,-,-</sub> |  | 5.0<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.3 | 0.5 | 10.5 |
| Isaiah Crawford (HOU) | 58% | 9.2<br><sub>-,2,1,-,6</sub> | 3.0<br><sub>-,0,0,-,0</sub> |  | 1.9<br><sub>-,0,0,-,0</sub> |  | 0.5<br><sub>-,0,0,-,1</sub> |  | 0.3<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 5.4 |
| Jae'Sean Tate (HOU) | 48% | 7.9<br><sub>-,2,1,-,-</sub> | 2.5<br><sub>-,0,0,-,-</sub> |  | 1.8<br><sub>-,0,0,-,-</sub> |  | 0.6<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.9 |
| Bruce Thornton (HOU) | 52% | 7.5<br><sub>-,2,1,-,-</sub> | 3.2<br><sub>-,0,0,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.9 |
| Tyler Herro (MIL) | 99% | 33.4<br><sub>35,30,38,32,27</sub> | 21.4<br><sub>19,20,25,17,8</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>5,4,5,1,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 4.9<br><sub>7,3,7,4,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>3,4,5,3,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.2 | 2.9 | 30.2 |
| Ryan Rollins (MIL) | 99% | 28.4<br><sub>33,29,17,20,32</sub> | 14.4<br><sub>13,12,4,5,24</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>0,5,1,2,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>6,5,2,2,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>3,2,0,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.3 | 2.5 | 22.9 |
| Kel'el Ware (MIL) | 99% | 28.2<br><sub>30,32,28,27,32</sub> | 12.6<br><sub>18,8,9,13,12</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 8.9<br><sub>13,9,10,9,8</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>2,1,1,0,3</sub> |  | 1.1<br><sub>0,0,3,1,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.9 | 1.1 | 1.5 | 23.2 |
| Kyle Kuzma (MIL) | 92% | 27.4<br><sub>30,16,26,-,-</sub> | 13.6<br><sub>23,4,10,-,-</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>8,0,2,-,-</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>4,0,2,-,-</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>3,0,1,-,-</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.7 | 0.4 | 1.7 | 20.7 |
| Brayden Burries (MIL) | 99% | 25.0<br><sub>19,22,26,25,25</sub> | 12.3<br><sub>10,7,13,14,21</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>9,3,8,1,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.9<br><sub>1,5,2,4,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.3<br><sub>1,1,1,2,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.2 | 1.5 | 20.3 |
| Nate Ament (MIL) | 100% | 23.9<br><sub>10,16,25,23,32</sub> | 8.5<br><sub>0,2,19,4,19</sub> | 8.5 · – | 3.9<br><sub>1,0,5,4,4</sub> | 3.5 | 1.2<br><sub>0,1,2,0,0</sub> |  | 0.9<br><sub>0,0,1,0,3</sub> | 0.5 | 0.7 | 0.3 | 1.2 | 13.5 |
| Pete Nance (MIL) | 98% | 23.1<br><sub>18,13,22,29,26</sub> | 6.6<br><sub>8,5,10,12,3</sub> |  | 3.4<br><sub>5,2,3,3,1</sub> |  | 1.7<br><sub>2,0,1,3,2</sub> |  | 1.0<br><sub>2,1,2,4,1</sub> |  | 0.6 | 0.3 | 0.7 | 11.8 |
| AJ Green (MIL) | 91% | 17.5<br><sub>20,17,15,15,22</sub> | 6.2<br><sub>12,13,5,6,10</sub> |  | 1.6<br><sub>4,2,1,1,2</sub> |  | 1.2<br><sub>2,1,1,2,1</sub> |  | 1.1<br><sub>4,4,1,2,2</sub> |  | 0.3 | 0.1 | 0.6 | 9.0 |
| Ousmane Dieng (MIL) | 88% | 17.4<br><sub>23,26,11,17,16</sub> | 6.3<br><sub>7,9,4,2,4</sub> |  | 2.7<br><sub>3,6,1,1,2</sub> |  | 2.8<br><sub>4,6,1,5,4</sub> |  | 0.7<br><sub>1,1,1,0,0</sub> |  | 0.5 | 0.2 | 1.1 | 11.8 |
| Caris LeVert (MIL) | 67% | 15.7<br><sub>-,4,-,5,25</sub> | 4.7<br><sub>-,0,-,0,3</sub> |  | 1.8<br><sub>-,0,-,0,3</sub> |  | 1.5<br><sub>-,0,-,1,2</sub> |  | 0.5<br><sub>-,0,-,0,1</sub> |  | 0.6 | 0.4 | 0.7 | 8.0 |
| Cormac Ryan (MIL) | 52% | 13.3<br><sub>-,-,-,5,-</sub> | 6.1<br><sub>-,-,-,6,-</sub> |  | 1.6<br><sub>-,-,-,2,-</sub> |  | 1.0<br><sub>-,-,-,1,-</sub> |  | 0.8<br><sub>-,-,-,2,-</sub> |  | 0.5 | 0.1 | 0.8 | 8.7 |
| Gary Trent Jr. (MIL) | 38% | 10.3<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.0 | 0.3 | 5.4 |
| Jericho Sims (MIL) | 58% | 9.7<br><sub>-,7,-,12,3</sub> | 2.0<br><sub>-,1,-,2,0</sub> |  | 2.4<br><sub>-,1,-,6,0</sub> |  | 0.7<br><sub>-,0,-,1,0</sub> |  | 0.0<br><sub>-,0,-,0,0</sub> |  | 0.2 | 0.1 | 0.5 | 5.1 |

</details>


### LAL @ MIN
Out: Donte DiVincenzo (MIN), Anthony Edwards (MIN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.6–112.5 | LAL 42% | 2.39 / 1.72 | MIN -3.5 | 221.5 | MIN -3.5 covers 49%; o224.5 45% |
| Expected (weighted by chance each plays) | 110.8–113.4 | LAL 43% | 2.35 / 1.74 | MIN -3.5 | 223.5 | MIN -3.5 covers 49%; o224.5 49% |
| if Terrence Shannon Jr. plays | 109.2–113.2 | LAL 39% | 2.57 / 1.64 | MIN -4.5 | 222.5 | MIN -3.5 covers 52%; o224.5 45% |
| if Luka Doncic plays | 112.2–113.5 | LAL 46% | 2.16 / 1.86 | MIN -1.5 | 225.5 | MIN -3.5 covers 44%; o224.5 52% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Terrence Shannon Jr. (MIN) | Questionable | 55% | 23.6 | 12.3 | 2.5 | 2.4 | 1.3 | 0.6 | 0.1 | 1.5 | 17.3 | full tables below |
| Joan Beringer (MIN) | Questionable | 55% | 15.1 | 4.9 | 5.0 | 0.5 | 0.0 | 0.5 | 1.1 | 0.7 | 10.5 | small |
| Luka Doncic (LAL) | Questionable | 55% | 35.9 | 31.9 | 7.0 | 6.9 | 4.0 | 1.8 | 0.5 | 4.3 | 45.8 | full tables below |
| Jaylen Clark (MIN) | Questionable | 55% | 11.6 | 3.7 | 1.5 | 0.7 | 0.3 | 0.7 | 0.1 | 0.4 | 5.8 | small |

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 37.9<br><sub>40,38,39,35,36</sub> | 27.3<br><sub>18,19,26,34,31</sub> | 25.5 · –<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>0,4,5,3,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.9<br><sub>4,4,6,7,10</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>3,2,2,0,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.5 | 3.7 | 37.8 |
| Quentin Grimes | 99% | 34.0<br><sub>22,32,21,39,40</sub> | 15.6<br><sub>6,14,14,24,19</sub> |  | 3.7<br><sub>1,2,1,2,8</sub> |  | 3.5<br><sub>4,4,2,3,5</sub> |  | 1.9<br><sub>1,2,2,2,5</sub> |  | 1.0 | 0.4 | 2.2 | 22.8 |
| Walker Kessler | 99% | 33.6<br><sub>32,32,33,35,34</sub> | 12.6<br><sub>10,11,6,12,10</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 11.8<br><sub>12,10,11,12,10</sub> | 11.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>1,0,6,4,2</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.0 | 2.3 | 1.8 | 26.7 |
| Jake LaRavia | 99% | 26.7<br><sub>25,19,21,24,29</sub> | 7.5<br><sub>5,2,11,2,15</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>7,4,2,4,8</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>2,2,1,3,3</sub> |  | 0.8<br><sub>1,0,2,0,2</sub> |  | 1.3 | 0.6 | 1.2 | 13.7 |
| Matisse Thybulle | 99% | 25.9<br><sub>22,11,25,26,27</sub> | 7.5<br><sub>14,2,3,10,9</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>4,1,3,5,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>0,0,2,3,0</sub> |  | 1.1<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 2.5 | 0.8 | 1.2 | 11.6 |
| Ziaire Williams | 99% | 21.4<br><sub>17,25,26,21,17</sub> | 8.8<br><sub>7,20,17,5,4</sub> |  | 2.5<br><sub>5,4,3,2,3</sub> |  | 1.2<br><sub>0,1,2,0,3</sub> |  | 1.1<br><sub>1,5,5,1,0</sub> |  | 1.0 | 0.3 | 1.0 | 12.5 |
| Sandro Mamukelashvili | 99% | 20.1<br><sub>28,17,14,17,22</sub> | 9.3<br><sub>17,7,6,10,9</sub> |  | 4.0<br><sub>6,2,6,1,3</sub> |  | 1.2<br><sub>2,1,0,0,1</sub> |  | 1.0<br><sub>5,1,1,2,0</sub> |  | 0.7 | 0.5 | 0.8 | 14.5 |
| Collin Sexton | 99% | 19.7<br><sub>10,12,11,20,18</sub> | 12.6<br><sub>2,9,7,16,9</sub> |  | 2.1<br><sub>2,3,1,3,1</sub> |  | 2.2<br><sub>0,2,0,2,4</sub> |  | 1.1<br><sub>0,0,1,1,3</sub> |  | 0.8 | 0.2 | 1.8 | 17.0 |
| Jarred Vanderbilt | 80% | 10.9<br><sub>8,9,9,-,4</sub> | 2.3<br><sub>0,0,0,-,2</sub> |  | 3.1<br><sub>3,3,0,-,3</sub> |  | 0.7<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.5 | 0.2 | 0.6 | 6.1 |
| Carson Cooper | 38% | 9.9<br><sub>-,-,-,13,-</sub> | 3.1<br><sub>-,-,-,4,-</sub> |  | 3.0<br><sub>-,-,-,4,-</sub> |  | 1.4<br><sub>-,-,-,4,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.6 | 7.5 |
| Adou Thiero | 67% | 9.5<br><sub>-,6,4,9,11</sub> | 2.7<br><sub>-,0,0,2,3</sub> |  | 2.1<br><sub>-,0,1,2,1</sub> |  | 0.6<br><sub>-,0,0,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.4 | 0.6 | 5.3 |
| Cameron Carr | 38% | 8.9<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.3 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 5.9 |
| Kevon Looney | 16% | 7.8<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.8 |
| Jaden Hardy | 16% | 7.3<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.2 |
| Chris Manon | 52% | 6.2<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.1 |

</details>

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 36.4<br><sub>29,34,35,36,36</sub> | 18.6<br><sub>10,10,21,23,18</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>2,2,5,2,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 4.2<br><sub>2,3,2,8,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>0,2,1,4,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.3 | 2.3 | 26.9 |
| Jaden McDaniels | 88% | 36.4<br><sub>37,-,39,30,39</sub> | 17.3<br><sub>11,-,7,11,21</sub> | 17.5 · –<br><sub>o 45% · u 55%</sub> | 6.6<br><sub>12,-,5,4,13</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.6<br><sub>7,-,7,4,7</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>1,-,0,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.5 | 0.8 | 2.3 | 27.5 |
| Rudy Gobert | 91% | 34.0<br><sub>-,32,36,35,36</sub> | 10.8<br><sub>-,9,11,12,9</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 11.5<br><sub>-,7,13,9,12</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>-,2,1,6,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.4 | 24.4 |
| Jonathan Kuminga | 97% | 34.0<br><sub>34,38,28,35,29</sub> | 15.1<br><sub>16,21,9,25,7</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>9,5,4,6,3</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>4,3,2,2,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.5<br><sub>2,1,1,5,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.6 | 2.1 | 23.2 |
| LaMelo Ball | 99% | 32.6<br><sub>-,-,-,-,30</sub> | 19.9<br><sub>-,-,-,-,29</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>-,-,-,-,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 6.6<br><sub>-,-,-,-,7</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.5<br><sub>-,-,-,-,7</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.3 | 3.5 | 31.5 |
| Bones Hyland | 99% | 26.9<br><sub>25,28,25,34,25</sub> | 17.1<br><sub>32,17,21,28,20</sub> |  | 3.3<br><sub>2,5,3,5,8</sub> |  | 4.4<br><sub>3,4,1,6,5</sub> |  | 3.2<br><sub>8,3,6,7,4</sub> |  | 1.1 | 0.4 | 2.1 | 24.8 |
| Trey Lyles | 99% | 24.9<br><sub>20,36,23,29,18</sub> | 8.2<br><sub>5,17,10,2,11</sub> |  | 5.6<br><sub>3,10,7,6,4</sub> |  | 1.1<br><sub>0,0,1,0,0</sub> |  | 1.2<br><sub>1,3,2,0,2</sub> |  | 0.7 | 0.4 | 0.8 | 14.9 |
| Zyon Pullin | 88% | 16.6<br><sub>16,9,17,25,15</sub> | 6.8<br><sub>8,3,12,25,4</sub> |  | 1.9<br><sub>2,1,3,1,1</sub> |  | 2.1<br><sub>3,0,1,4,3</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.1 | 1.0 | 10.7 |
| Johni Broome | 58% | 8.8<br><sub>-,-,12,13,4</sub> | 2.8<br><sub>-,-,2,5,0</sub> |  | 2.2<br><sub>-,-,5,3,0</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.2 | 0.5 | 5.4 |
| Cody Williams | 52% | 7.3<br><sub>9,10,-,2,-</sub> | 0.6<br><sub>0,2,-,0,-</sub> |  | 0.9<br><sub>2,0,-,0,-</sub> |  | 0.3<br><sub>0,1,-,0,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 1.8 |
| Isaiah Evans | 38% | 6.1<br><sub>-,-,-,2,-</sub> | 5.0<br><sub>-,-,-,0,-</sub> |  | 1.2<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 6.5 |

</details>

<details><summary>if Luka Doncic plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic (LAL) | 100% | 35.9<br><sub>37,38,37,-,-</sub> | 31.9<br><sub>26,45,27,-,-</sub> | 32.5 · – | 7.0<br><sub>1,12,10,-,-</sub> | 6.5 | 6.9<br><sub>9,11,8,-,-</sub> | 7.5 | 4.0<br><sub>2,7,3,-,-</sub> | 3.5 | 1.8 | 0.5 | 4.3 | 45.8 |
| Austin Reaves (LAL) | 99% | 35.3<br><sub>40,38,39,35,36</sub> | 21.9<br><sub>18,19,26,34,31</sub> | 25.5 · –<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>0,4,5,3,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>4,4,6,7,10</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>3,2,2,0,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.4 | 3.0 | 30.6 |
| Walker Kessler (LAL) | 99% | 30.5<br><sub>32,32,33,35,34</sub> | 10.3<br><sub>10,11,6,12,10</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 10.7<br><sub>12,10,11,12,10</sub> | 11.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>1,0,6,4,2</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.1 | 1.5 | 22.8 |
| Quentin Grimes (LAL) | 99% | 28.7<br><sub>22,32,21,39,40</sub> | 11.0<br><sub>6,14,14,24,19</sub> |  | 3.1<br><sub>1,2,1,2,8</sub> |  | 2.5<br><sub>4,4,2,3,5</sub> |  | 1.4<br><sub>1,2,2,2,5</sub> |  | 0.8 | 0.3 | 1.6 | 16.6 |
| Jake LaRavia (LAL) | 99% | 23.6<br><sub>25,19,21,24,29</sub> | 6.1<br><sub>5,2,11,2,15</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>7,4,2,4,8</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>2,2,1,3,3</sub> |  | 0.6<br><sub>1,0,2,0,2</sub> |  | 1.1 | 0.5 | 0.9 | 11.6 |
| Matisse Thybulle (LAL) | 99% | 21.0<br><sub>22,11,25,26,27</sub> | 5.4<br><sub>14,2,3,10,9</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>4,1,3,5,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>0,0,2,3,0</sub> |  | 0.7<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.9 | 0.6 | 0.8 | 8.7 |
| Ziaire Williams (LAL) | 99% | 17.6<br><sub>17,25,26,21,17</sub> | 6.2<br><sub>7,20,17,5,4</sub> |  | 2.1<br><sub>5,4,3,2,3</sub> |  | 0.9<br><sub>0,1,2,0,3</sub> |  | 0.8<br><sub>1,5,5,1,0</sub> |  | 0.9 | 0.2 | 0.7 | 9.2 |
| Sandro Mamukelashvili (LAL) | 99% | 17.2<br><sub>28,17,14,17,22</sub> | 6.5<br><sub>17,7,6,10,9</sub> |  | 3.5<br><sub>6,2,6,1,3</sub> |  | 1.0<br><sub>2,1,0,0,1</sub> |  | 0.7<br><sub>5,1,1,2,0</sub> |  | 0.6 | 0.5 | 0.7 | 11.0 |
| Collin Sexton (LAL) | 99% | 15.7<br><sub>10,12,11,20,18</sub> | 8.6<br><sub>2,9,7,16,9</sub> |  | 1.7<br><sub>2,3,1,3,1</sub> |  | 1.6<br><sub>0,2,0,2,4</sub> |  | 0.8<br><sub>0,0,1,1,3</sub> |  | 0.6 | 0.1 | 1.3 | 11.9 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| AK Okereke (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Carson Cooper (LAL) | 38% | 7.0<br><sub>-,-,-,13,-</sub> | 2.1<br><sub>-,-,-,4,-</sub> |  | 2.1<br><sub>-,-,-,4,-</sub> |  | 0.9<br><sub>-,-,-,4,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.1 | 0.2 | 0.4 | 5.1 |
| Adou Thiero (LAL) | 67% | 6.9<br><sub>-,6,4,9,11</sub> | 1.9<br><sub>-,0,0,2,3</sub> |  | 1.6<br><sub>-,0,1,2,1</sub> |  | 0.4<br><sub>-,0,0,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 3.9 |
| Jarred Vanderbilt (LAL) | 80% | 6.9<br><sub>8,9,9,-,4</sub> | 1.4<br><sub>0,0,0,-,2</sub> |  | 1.9<br><sub>3,3,0,-,3</sub> |  | 0.4<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.7 |
| Kevon Looney (LAL) | 16% | 6.6<br><sub>-,-,-,-,-</sub> | 1.3<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.0 |
| Jaden Hardy (LAL) | 16% | 6.2<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.0 | 0.4 | 4.6 |
| Cameron Carr (LAL) | 38% | 6.1<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |
| Chris Manon (LAL) | 52% | 5.4<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 2.8 |
| Ayo Dosunmu (MIN) | 99% | 36.4<br><sub>29,34,35,36,36</sub> | 18.6<br><sub>10,10,21,23,18</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>2,2,5,2,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>2,3,2,8,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>0,2,1,4,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.4 | 2.3 | 26.9 |
| Jaden McDaniels (MIN) | 88% | 36.4<br><sub>37,-,39,30,39</sub> | 17.3<br><sub>11,-,7,11,21</sub> | 17.5 · –<br><sub>o 45% · u 55%</sub> | 6.5<br><sub>12,-,5,4,13</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.7<br><sub>7,-,7,4,7</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>1,-,0,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.5 | 0.8 | 2.3 | 27.6 |
| Rudy Gobert (MIN) | 91% | 34.0<br><sub>-,32,36,35,36</sub> | 10.8<br><sub>-,9,11,12,9</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 11.5<br><sub>-,7,13,9,12</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>-,2,1,6,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.4 | 24.5 |
| Jonathan Kuminga (MIN) | 97% | 33.9<br><sub>34,38,28,35,29</sub> | 15.2<br><sub>16,21,9,25,7</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>9,5,4,6,3</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>4,3,2,2,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.5<br><sub>2,1,1,5,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.5 | 2.2 | 23.2 |
| LaMelo Ball (MIN) | 99% | 32.6<br><sub>-,-,-,-,30</sub> | 19.9<br><sub>-,-,-,-,29</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>-,-,-,-,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 6.6<br><sub>-,-,-,-,7</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.5<br><sub>-,-,-,-,7</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.2 | 3.5 | 31.5 |
| Bones Hyland (MIN) | 99% | 27.0<br><sub>25,28,25,34,25</sub> | 17.2<br><sub>32,17,21,28,20</sub> |  | 3.3<br><sub>2,5,3,5,8</sub> |  | 4.4<br><sub>3,4,1,6,5</sub> |  | 3.2<br><sub>8,3,6,7,4</sub> |  | 1.1 | 0.4 | 2.1 | 24.9 |
| Trey Lyles (MIN) | 99% | 24.9<br><sub>20,36,23,29,18</sub> | 8.2<br><sub>5,17,10,2,11</sub> |  | 5.5<br><sub>3,10,7,6,4</sub> |  | 1.1<br><sub>0,0,1,0,0</sub> |  | 1.2<br><sub>1,3,2,0,2</sub> |  | 0.7 | 0.3 | 0.8 | 14.9 |
| Zyon Pullin (MIN) | 88% | 16.6<br><sub>16,9,17,25,15</sub> | 6.8<br><sub>8,3,12,25,4</sub> |  | 1.8<br><sub>2,1,3,1,1</sub> |  | 2.1<br><sub>3,0,1,4,3</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.1 | 1.0 | 10.8 |
| Johni Broome (MIN) | 58% | 8.9<br><sub>-,-,12,13,4</sub> | 2.9<br><sub>-,-,2,5,0</sub> |  | 2.3<br><sub>-,-,5,3,0</sub> |  | 0.4<br><sub>-,-,0,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.2 | 0.5 | 5.5 |
| Cody Williams (MIN) | 52% | 7.2<br><sub>9,10,-,2,-</sub> | 0.6<br><sub>0,2,-,0,-</sub> |  | 0.9<br><sub>2,0,-,0,-</sub> |  | 0.3<br><sub>0,1,-,0,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 1.8 |
| Isaiah Evans (MIN) | 38% | 6.1<br><sub>-,-,-,2,-</sub> | 5.1<br><sub>-,-,-,0,-</sub> |  | 1.2<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 6.6 |

</details>

<details><summary>if Terrence Shannon Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves (LAL) | 99% | 37.9<br><sub>40,38,39,35,36</sub> | 27.1<br><sub>18,19,26,34,31</sub> | 25.5 · –<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>0,4,5,3,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.9<br><sub>4,4,6,7,10</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>3,2,2,0,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.4 | 3.6 | 37.6 |
| Quentin Grimes (LAL) | 99% | 33.9<br><sub>22,32,21,39,40</sub> | 15.5<br><sub>6,14,14,24,19</sub> |  | 3.8<br><sub>1,2,1,2,8</sub> |  | 3.4<br><sub>4,4,2,3,5</sub> |  | 1.9<br><sub>1,2,2,2,5</sub> |  | 1.0 | 0.4 | 2.1 | 22.7 |
| Walker Kessler (LAL) | 99% | 33.6<br><sub>32,32,33,35,34</sub> | 12.7<br><sub>10,11,6,12,10</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 11.7<br><sub>12,10,11,12,10</sub> | 11.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>1,0,6,4,2</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.0 | 2.3 | 1.8 | 26.8 |
| Jake LaRavia (LAL) | 99% | 26.8<br><sub>25,19,21,24,29</sub> | 7.6<br><sub>5,2,11,2,15</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>7,4,2,4,8</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>2,2,1,3,3</sub> |  | 0.8<br><sub>1,0,2,0,2</sub> |  | 1.3 | 0.6 | 1.2 | 13.8 |
| Matisse Thybulle (LAL) | 99% | 25.8<br><sub>22,11,25,26,27</sub> | 7.4<br><sub>14,2,3,10,9</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>4,1,3,5,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>0,0,2,3,0</sub> |  | 1.1<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 2.5 | 0.8 | 1.2 | 11.5 |
| Ziaire Williams (LAL) | 99% | 21.4<br><sub>17,25,26,21,17</sub> | 8.8<br><sub>7,20,17,5,4</sub> |  | 2.5<br><sub>5,4,3,2,3</sub> |  | 1.2<br><sub>0,1,2,0,3</sub> |  | 1.1<br><sub>1,5,5,1,0</sub> |  | 1.0 | 0.3 | 1.0 | 12.5 |
| Sandro Mamukelashvili (LAL) | 99% | 20.0<br><sub>28,17,14,17,22</sub> | 9.2<br><sub>17,7,6,10,9</sub> |  | 4.0<br><sub>6,2,6,1,3</sub> |  | 1.2<br><sub>2,1,0,0,1</sub> |  | 1.0<br><sub>5,1,1,2,0</sub> |  | 0.7 | 0.5 | 0.8 | 14.4 |
| Collin Sexton (LAL) | 99% | 19.7<br><sub>10,12,11,20,18</sub> | 12.6<br><sub>2,9,7,16,9</sub> |  | 2.1<br><sub>2,3,1,3,1</sub> |  | 2.2<br><sub>0,2,0,2,4</sub> |  | 1.1<br><sub>0,0,1,1,3</sub> |  | 0.7 | 0.2 | 1.8 | 16.9 |
| Jarred Vanderbilt (LAL) | 80% | 11.0<br><sub>8,9,9,-,4</sub> | 2.3<br><sub>0,0,0,-,2</sub> |  | 3.1<br><sub>3,3,0,-,3</sub> |  | 0.7<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.5 | 0.2 | 0.6 | 6.1 |
| Carson Cooper (LAL) | 38% | 10.0<br><sub>-,-,-,13,-</sub> | 3.1<br><sub>-,-,-,4,-</sub> |  | 3.0<br><sub>-,-,-,4,-</sub> |  | 1.4<br><sub>-,-,-,4,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.6 | 7.5 |
| Adou Thiero (LAL) | 67% | 9.5<br><sub>-,6,4,9,11</sub> | 2.7<br><sub>-,0,0,2,3</sub> |  | 2.1<br><sub>-,0,1,2,1</sub> |  | 0.6<br><sub>-,0,0,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.4 | 0.6 | 5.4 |
| Cameron Carr (LAL) | 38% | 8.9<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.3 |
| Arthur Kaluma (LAL) | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| AK Okereke (LAL) | 23% | 8.4<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.8 |
| Kevon Looney (LAL) | 16% | 7.8<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.9 |
| Jaden Hardy (LAL) | 16% | 7.2<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.2 |
| Chris Manon (LAL) | 52% | 6.2<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.1 |
| Ayo Dosunmu (MIN) | 99% | 33.8<br><sub>29,34,35,36,36</sub> | 17.0<br><sub>10,10,21,23,18</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>2,2,5,2,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>2,3,2,8,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>0,2,1,4,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.3 | 2.0 | 24.8 |
| Jaden McDaniels (MIN) | 88% | 33.8<br><sub>37,-,39,30,39</sub> | 16.0<br><sub>11,-,7,11,21</sub> | 17.5 · –<br><sub>o 45% · u 55%</sub> | 6.1<br><sub>12,-,5,4,13</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.5<br><sub>7,-,7,4,7</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>1,-,0,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.8 | 2.1 | 25.6 |
| Jonathan Kuminga (MIN) | 97% | 31.8<br><sub>34,38,28,35,29</sub> | 13.7<br><sub>16,21,9,25,7</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 5.4<br><sub>9,5,4,6,3</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>4,3,2,2,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.4<br><sub>2,1,1,5,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.5 | 2.0 | 21.4 |
| Rudy Gobert (MIN) | 91% | 31.2<br><sub>-,32,36,35,36</sub> | 9.8<br><sub>-,9,11,12,9</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 10.7<br><sub>-,7,13,9,12</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>-,2,1,6,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.4 | 22.5 |
| LaMelo Ball (MIN) | 99% | 29.8<br><sub>-,-,-,-,30</sub> | 18.1<br><sub>-,-,-,-,29</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>-,-,-,-,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>-,-,-,-,7</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>-,-,-,-,7</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.2 | 3.2 | 28.9 |
| Terrence Shannon Jr. (MIN) | 100% | 23.6<br><sub>30,36,24,-,-</sub> | 12.3<br><sub>21,18,13,-,-</sub> | 11.5 · – | 2.5<br><sub>2,2,0,-,-</sub> | 2.5 | 2.4<br><sub>1,5,2,-,-</sub> | 2.5 | 1.3<br><sub>3,2,3,-,-</sub> | 0.5 | 0.6 | 0.1 | 1.5 | 17.3 |
| Bones Hyland (MIN) | 99% | 23.0<br><sub>25,28,25,34,25</sub> | 14.4<br><sub>32,17,21,28,20</sub> |  | 2.9<br><sub>2,5,3,5,8</sub> |  | 3.9<br><sub>3,4,1,6,5</sub> |  | 2.6<br><sub>8,3,6,7,4</sub> |  | 1.0 | 0.3 | 1.8 | 21.2 |
| Trey Lyles (MIN) | 99% | 21.3<br><sub>20,36,23,29,18</sub> | 7.1<br><sub>5,17,10,2,11</sub> |  | 4.8<br><sub>3,10,7,6,4</sub> |  | 1.0<br><sub>0,0,1,0,0</sub> |  | 1.0<br><sub>1,3,2,0,2</sub> |  | 0.6 | 0.3 | 0.7 | 12.9 |
| Zyon Pullin (MIN) | 88% | 13.6<br><sub>16,9,17,25,15</sub> | 5.8<br><sub>8,3,12,25,4</sub> |  | 1.6<br><sub>2,1,3,1,1</sub> |  | 1.8<br><sub>3,0,1,4,3</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 0.5 | 0.1 | 0.8 | 9.2 |
| Johni Broome (MIN) | 58% | 7.3<br><sub>-,-,12,13,4</sub> | 2.5<br><sub>-,-,2,5,0</sub> |  | 1.9<br><sub>-,-,5,3,0</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.2 | 0.2 | 0.5 | 4.7 |
| Cody Williams (MIN) | 52% | 5.6<br><sub>9,10,-,2,-</sub> | 0.5<br><sub>0,2,-,0,-</sub> |  | 0.7<br><sub>2,0,-,0,-</sub> |  | 0.2<br><sub>0,1,-,0,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 1.5 |
| Isaiah Evans (MIN) | 38% | 5.4<br><sub>-,-,-,2,-</sub> | 4.6<br><sub>-,-,-,0,-</sub> |  | 1.1<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 6.0 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-16/`._
