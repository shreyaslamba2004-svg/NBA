# NBA model · Wed 02 Dec 2026 (US date)

Updated **Thu 03 Dec, 11:39 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-02/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| TOR @ SAS | player minutes | Jamal Shead projected 33 min; most in his last 10 games is 26 | minutes 33 vs 23 this season; teammates out: Barnes, Barrett, Leonard, Murray-Boyles (~151 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| NYK to win | NYK @ MIL | draftkings | 1.49 | 1.40 | 1.39 | 71.7% | 71.6% | 71.6% | +6.7% | +6.9% | 2.0% |
| Landry Shamet PTS over 9.5 (10+) | NYK @ MIL | pointsbetau | 2.00 | 1.90 | 1.59 | 62.9% | 49.8% | 52.6% | +5.3% | +25.8% | 1.3% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander PTS over 49.5 (50+) | BKN @ OKC | draftkings | 26.00 | 20.45 | 10.51 | 9.5% | 3.6% | 4.9% | +27.0% | +147.4% | 0.3% |
| Shai Gilgeous-Alexander PR over 54.5 (55+) | BKN @ OKC | draftkings | 23.00 | 19.57 | 11.29 | 8.9% | 4.1% | 5.1% | +17.5% | +103.7% | 0.2% |
| Maxime Raynaud PTS over 19.5 (20+) | SAC @ PHX | draftkings | 26.00 | 22.47 | 13.33 | 7.5% | 3.6% | 4.5% | +15.6% | +95.1% | 0.2% |
| Precious Achiuwa REB over 9.5 (10+) | SAC @ PHX | draftkings | 10.30 | 9.02 | 5.46 | 18.3% | 9.1% | 11.1% | +14.2% | +88.7% | 0.4% |
| TOR to win | TOR @ SAS | tabtouch | 8.00 | 7.07 | 5.53 | 18.1% | 14.1% | 14.1% | +13.1% | +44.8% | 0.5% |
| Precious Achiuwa PRA over 24.5 (25+) | SAC @ PHX | draftkings | 8.20 | 7.28 | 4.51 | 22.1% | 11.4% | 13.7% | +12.7% | +81.6% | 0.4% |
| Shai Gilgeous-Alexander PR over 49.5 (50+) | BKN @ OKC | draftkings | 12.00 | 10.76 | 6.80 | 14.7% | 7.8% | 9.3% | +11.5% | +76.4% | 0.3% |
| Goga Bitadze REB over 11.5 (12+) | ORL @ DAL | draftkings | 11.80 | 10.58 | 6.70 | 14.9% | 7.9% | 9.4% | +11.5% | +76.1% | 0.3% |
| Precious Achiuwa REB over 11.5 (12+) | SAC @ PHX | draftkings | 22.00 | 19.88 | 12.73 | 7.8% | 4.2% | 5.0% | +10.8% | +72.8% | 0.1% |
| Walker Kessler BLK over 4.5 (5+) | LAL @ NOP | draftkings | 13.00 | 11.74 | 7.53 | 13.3% | 7.2% | 8.5% | +10.7% | +72.6% | 0.2% |
| Goga Bitadze PRA over 24.5 (25+) | ORL @ DAL | draftkings | 13.40 | 12.14 | 7.81 | 12.8% | 7.0% | 8.2% | +10.5% | +71.5% | 0.2% |
| Precious Achiuwa PRA over 29.5 (30+) | SAC @ PHX | draftkings | 19.00 | 17.27 | 11.20 | 8.9% | 4.9% | 5.8% | +10.1% | +69.6% | 0.1% |
| Oso Ighodaro AST over 5.5 (6+) | SAC @ PHX | draftkings | 11.60 | 10.58 | 6.92 | 14.4% | 8.1% | 9.4% | +9.6% | +67.6% | 0.2% |
| Walker Kessler BLK over 3.5 (4+) | LAL @ NOP | draftkings | 6.28 | 5.74 | 3.76 | 26.6% | 14.9% | 17.4% | +9.5% | +66.9% | 0.4% |
| Victor Wembanyama PTS over 49.5 (50+) | TOR @ SAS | draftkings | 26.00 | 23.81 | 15.70 | 6.4% | 3.6% | 4.2% | +9.2% | +65.6% | 0.1% |
| Victor Wembanyama PA over 49.5 (50+) | TOR @ SAS | draftkings | 15.80 | 14.51 | 9.64 | 10.4% | 5.9% | 6.9% | +8.8% | +63.8% | 0.1% |
| Goga Bitadze REB over 13.5 (14+) | ORL @ DAL | draftkings | 23.00 | 21.19 | 14.15 | 7.1% | 4.1% | 4.7% | +8.5% | +62.5% | 0.1% |
| Jalen Brunson PA over 54.5 (55+) | NYK @ MIL | draftkings | 24.00 | 22.12 | 14.83 | 6.7% | 3.9% | 4.5% | +8.4% | +61.9% | 0.1% |
| Victor Wembanyama PA over 54.5 (55+) | TOR @ SAS | draftkings | 27.00 | 25.00 | 16.91 | 5.9% | 3.5% | 4.0% | +7.9% | +59.7% | 0.1% |
| Kenrich Williams REB over 7.5 (8+) | BKN @ OKC | draftkings | 9.90 | 9.22 | 6.28 | 15.9% | 9.4% | 10.8% | +7.4% | +57.6% | 0.2% |
| Goga Bitadze REB over 9.5 (10+) | ORL @ DAL | draftkings | 5.37 | 5.04 | 3.50 | 28.5% | 17.4% | 19.8% | +6.5% | +53.3% | 0.4% |
| Jalen Brunson PA over 49.5 (50+) | NYK @ MIL | draftkings | 12.80 | 12.03 | 8.37 | 11.9% | 7.3% | 8.3% | +6.4% | +53.0% | 0.1% |
| Egor Demin AST over 5.5 (6+) | BKN @ OKC | draftkings | 12.20 | 11.53 | 8.14 | 12.3% | 7.7% | 8.7% | +5.7% | +49.8% | 0.1% |
| Goga Bitadze PRA over 19.5 (20+) | ORL @ DAL | draftkings | 4.92 | 4.66 | 3.29 | 30.4% | 19.0% | 21.5% | +5.7% | +49.6% | 0.4% |
| Precious Achiuwa PA over 19.5 (20+) | SAC @ PHX | draftkings | 12.60 | 11.92 | 8.43 | 11.9% | 7.4% | 8.4% | +5.7% | +49.5% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Collin Gillespie PRA under 22.5 | SAC @ PHX | draftkings | 1.94 | Jalen Green | 71.2% | 80.8% | +5.6% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Precious Achiuwa PRA over 19.5 (20+) | SAC @ PHX | draftkings | 3.62 | 3.34 | 2.24 | 44.6% | 25.8% | 29.9% | +8.3% | +61.4% | 0.8% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| CHA @ BOS | Thu 03 Dec 11:30 | 100.3–110.4 | CHA 23% | 4.26 / 1.31 | BOS -10.5 | 210.5 | BOS -11.5 covers 46%; o204.5 63% |
| ORL @ DAL | Thu 03 Dec 12:00 | 114.6–113.3 | ORL 53% | 1.87 / 2.15 | DAL +1.5 | 227.5 | DAL -1.5 covers 44%; o219.5 67% |
| NYK @ MIL | Thu 03 Dec 12:00 | 115.9–107.6 | NYK 72% | 1.39 / 3.57 | MIL +8.5 | 223.5 | MIL +5.5 covers 42%; o220.5 56% |
| LAL @ NOP | Thu 03 Dec 12:00 | 120.3–111.2 | LAL 74% | 1.35 / 3.84 | NOP +9.5 | 231.5 | NOP +8.5 covers 48%; o230.5 52% |
| BKN @ OKC | Thu 03 Dec 12:00 | 103.4–117.9 | BKN 15% | 6.53 / 1.18 | OKC -14.5 | 221.5 | OKC -12.5 covers 55%; o223.5 45% |
| SAC @ PHX | Thu 03 Dec 13:00 | 105.9–115.0 | SAC 25% | 3.93 / 1.34 | PHX -9.5 | 220.5 | PHX -9.5 covers 49%; o221.5 48% |
| MIN @ LAC | Thu 03 Dec 14:30 | 111.7–110.2 | MIN 54% | 1.85 / 2.17 | LAC +1.5 | 221.5 | LAC +4.5 covers 58%; o216.5 61% |
| IND @ ATL | Thu 03 Dec 12:00 | 109.7–119.1 | IND 25% | 3.98 / 1.34 | ATL -9.5 | 228.5 | ATL -6.5 covers 59%; o227.5 52% |
| TOR @ SAS | Thu 03 Dec 12:00 | 103.9–116.8 | TOR 18% | 5.53 / 1.22 | SAS -12.5 | 220.5 | SAS -16.5 covers 40%; o212.5 66% |

### CHA @ BOS
Out: Devin Carter (BOS), PJ Hall (CHA), Kon Knueppel (CHA), Dennis Schroder (CHA)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Coby White PTS under 16.5 | CHA @ BOS | sportsbet | 1.96 | 1.93 | 1.64 | 61.1% | 49.1% | 51.7% | +1.5% | +19.9% | 0.4% |
| Moussa Diabate PTS over 6.5 (7+) | CHA @ BOS | draftkings | 1.91 | 1.90 | 1.62 | 61.8% | 50.1% | 52.6% | +0.5% | +17.9% | 0.1% |

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 31.7<br><sub>39,38,35,38,29</sub> | 16.3<br><sub>12,24,18,27,16</sub> | 15.5 · 15.5<br><sub>o 49% · u 51%</sub> | 7.1<br><sub>10,6,8,4,10</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>3,3,2,2,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>2,3,2,1,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.8 | 0.6 | 2.0 | 25.9 |
| Brandon Miller | 99% | 30.7<br><sub>33,35,34,33,32</sub> | 17.9<br><sub>19,20,35,4,24</sub> | 17.5 · 18.5<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>8,3,3,1,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.8<br><sub>3,5,1,3,6</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>5,4,4,0,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.5 | 2.3 | 24.9 |
| Moussa Diabate | 84% | 28.7<br><sub>30,35,38,-,30</sub> | 8.2<br><sub>21,10,14,-,7</sub> | 6.5 · 6.5<br><sub>o 53% · u 47%</sub> | 9.3<br><sub>15,10,14,-,7</sub> | 8.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>2,3,2,-,6</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.8 | 0.7 | 1.4 | 19.8 |
| Grayson Allen | 98% | 25.3<br><sub>-,-,-,26,26</sub> | 12.0<br><sub>-,-,-,16,11</sub> | 10.5 · 10.5<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>-,-,-,1,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>-,-,-,2,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>-,-,-,2,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.3 | 1.5 | 17.4 |
| Coby White | 98% | 25.1<br><sub>26,28,25,31,31</sub> | 15.4<br><sub>11,21,11,37,32</sub> | 16.5 · 16.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>4,3,5,3,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.6<br><sub>9,2,6,4,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>0,5,0,5,7</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.6 | 0.2 | 2.3 | 22.0 |
| Sion James | 99% | 22.0<br><sub>32,28,26,23,17</sub> | 5.2<br><sub>9,5,5,2,1</sub> |  | 3.2<br><sub>1,4,5,2,2</sub> |  | 2.1<br><sub>2,4,2,4,0</sub> |  | 0.7<br><sub>1,1,1,0,0</sub> |  | 0.6 | 0.1 | 0.7 | 10.5 |
| Grant Williams | 91% | 19.7<br><sub>-,-,15,22,23</sub> | 6.9<br><sub>-,-,0,7,9</sub> | 6.5 · 6.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>-,-,1,4,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>-,-,0,1,0</sub> |  | 1.0<br><sub>-,-,0,2,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.5 | 0.4 | 0.8 | 11.5 |
| Christian Anderson | 96% | 18.7<br><sub>21,25,28,17,23</sub> | 6.9<br><sub>4,25,15,5,7</sub> | 6.5 · 6.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>1,2,1,2,3</sub> |  | 2.8<br><sub>2,3,4,8,6</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.0<br><sub>0,6,3,1,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.5 | 0.2 | 1.4 | 11.6 |
| Ryan Kalkbrenner | 99% | 17.2<br><sub>17,9,-,26,18</sub> | 4.6<br><sub>6,0,-,8,6</sub> |  | 4.2<br><sub>6,2,-,6,5</sub> |  | 0.9<br><sub>0,0,-,1,3</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.8 | 0.7 | 9.8 |
| Royce O'Neale | 76% | 14.0<br><sub>21,13,23,7,-</sub> | 4.0<br><sub>9,0,0,0,-</sub> |  | 2.3<br><sub>1,1,6,2,-</sub> |  | 0.8<br><sub>0,1,2,0,-</sub> |  | 0.6<br><sub>3,0,0,0,-</sub> |  | 0.4 | 0.2 | 0.5 | 7.1 |
| Tidjane Salaun | 83% | 11.3<br><sub>13,17,8,-,11</sub> | 3.9<br><sub>4,0,4,-,2</sub> |  | 2.7<br><sub>2,5,1,-,6</sub> |  | 0.4<br><sub>1,1,0,-,0</sub> |  | 0.4<br><sub>0,0,1,-,0</sub> |  | 0.3 | 0.2 | 0.5 | 7.0 |
| Hannes Steinbach | 58% | 8.5<br><sub>-,4,8,17,-</sub> | 2.9<br><sub>-,3,3,10,-</sub> |  | 2.6<br><sub>-,1,3,10,-</sub> |  | 0.4<br><sub>-,0,1,2,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Liam McNeeley | 48% | 7.0<br><sub>7,9,-,-,-</sub> | 2.7<br><sub>2,3,-,-,-</sub> |  | 1.3<br><sub>1,2,-,-,-</sub> |  | 0.5<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,1,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.4 |

</details>

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 33.5<br><sub>38,37,38,31,33</sub> | 25.7<br><sub>27,41,20,23,22</sub> | 25.5 · 25.5<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>10,6,9,7,7</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 6.3<br><sub>6,8,5,7,10</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>4,6,1,1,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.5 | 2.8 | 39.3 |
| Derrick White | 91% | 29.5<br><sub>32,30,31,27,28</sub> | 13.0<br><sub>14,6,13,14,12</sub> | 12.5 · 12.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>3,7,3,5,2</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 4.4<br><sub>5,5,0,5,8</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>2,2,2,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.7 | 1.2 | 20.8 |
| Paul George | 76% | 28.9<br><sub>-,33,29,26,-</sub> | 16.7<br><sub>-,28,8,12,-</sub> | 16.5 · 16.5<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>-,4,3,3,-</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>-,9,1,4,-</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>-,6,2,1,-</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.6 | 0.4 | 2.0 | 24.4 |
| Payton Pritchard | 99% | 27.8<br><sub>28,28,35,27,27</sub> | 13.5<br><sub>5,14,10,9,17</sub> | 13.5 · 13.5<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>1,4,3,2,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 4.0<br><sub>4,2,4,9,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>1,4,2,3,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.6 | 0.1 | 1.1 | 20.7 |
| Neemias Queta | 99% | 23.8<br><sub>30,25,33,21,21</sub> | 10.6<br><sub>6,21,11,12,12</sub> | 8.5 · 8.5<br><sub>o 52% · u 48%</sub> | 7.3<br><sub>10,5,22,6,5</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>4,2,3,0,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.3 | 19.9 |
| Sam Hauser | 99% | 20.0<br><sub>22,22,25,27,14</sub> | 7.2<br><sub>3,4,8,8,6</sub> | 5.5 · –<br><sub>o 54% · u 46%</sub> | 2.8<br><sub>1,3,2,5,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>2,1,0,1,2</sub> |  | 1.3<br><sub>1,1,2,2,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.4 | 0.2 | 0.3 | 11.1 |
| Baylor Scheierman | 99% | 17.4<br><sub>15,19,12,18,21</sub> | 6.1<br><sub>3,8,3,10,19</sub> | 4.5 · 5.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>4,4,3,2,6</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.3<br><sub>1,1,0,1,3</sub> |  | 0.9<br><sub>1,2,1,2,3</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.1 | 0.6 | 10.6 |
| Hugo Gonzalez | 98% | 16.9<br><sub>22,9,16,17,30</sub> | 4.8<br><sub>6,0,9,0,6</sub> | 4.5 · 4.5<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>2,5,3,0,7</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.8<br><sub>0,0,1,1,4</sub> |  | 0.5<br><sub>2,0,1,0,1</sub> | 0.5<br><sub>o 51% · u 49%</sub> | 0.6 | 0.4 | 0.6 | 8.9 |
| Mitchell Robinson | 99% | 16.7<br><sub>-,-,-,-,20</sub> | 4.8<br><sub>-,-,-,-,5</sub> |  | 5.4<br><sub>-,-,-,-,8</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.9 | 0.6 | 10.9 |
| Luka Garza | 99% | 12.4<br><sub>17,18,15,15,7</sub> | 5.3<br><sub>10,7,4,6,2</sub> |  | 2.5<br><sub>5,4,2,0,1</sub> |  | 0.9<br><sub>0,0,0,0,0</sub> |  | 0.5<br><sub>0,1,0,2,0</sub> |  | 0.3 | 0.3 | 0.5 | 8.7 |
| Jordan Walsh | 67% | 11.7<br><sub>9,5,-,-,17</sub> | 3.7<br><sub>2,0,-,-,17</sub> |  | 2.3<br><sub>0,2,-,-,3</sub> |  | 0.6<br><sub>0,1,-,-,0</sub> |  | 0.3<br><sub>0,0,-,-,2</sub> |  | 0.5 | 0.2 | 0.3 | 6.5 |
| Mike Conley | 58% | 11.5<br><sub>16,-,-,7,11</sub> | 4.0<br><sub>6,-,-,6,5</sub> |  | 1.3<br><sub>2,-,-,1,0</sub> |  | 1.8<br><sub>4,-,-,0,5</sub> |  | 0.5<br><sub>2,-,-,2,1</sub> |  | 0.6 | 0.1 | 0.4 | 7.1 |
| Ron Harper Jr. | 86% | 9.2<br><sub>6,8,6,12,11</sub> | 3.6<br><sub>5,2,0,5,2</sub> |  | 1.1<br><sub>1,0,1,1,0</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>1,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.3 | 5.3 |
| Chris Cenac Jr. | 58% | 7.1<br><sub>5,6,-,12,-</sub> | 2.3<br><sub>0,0,-,0,-</sub> |  | 1.9<br><sub>2,2,-,5,-</sub> |  | 0.4<br><sub>0,1,-,2,-</sub> |  | 0.1<br><sub>0,0,-,0,-</sub> |  | 0.2 | 0.1 | 0.5 | 4.6 |
| Amari Williams | 23% | 5.1<br><sub>-,-,-,-,-</sub> | 1.3<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.3 | 3.1 |

</details>


### ORL @ DAL
Out: Sergio de Larrea (DAL), Dereck Lively II (DAL), Caleb Martin (DAL), Marcus Sasser (DAL), Paolo Banchero (ORL), Colin Castleton (ORL), Jonathan Isaac (ORL), Noah Penda (ORL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tristan da Silva PTS under 11.5 | ORL @ DAL | pointsbetau | 2.05 | 1.98 | 1.74 | 57.5% | 48.5% | 50.4% | +3.4% | +17.8% | 0.8% |
| Daniel Gafford PTS over 7.5 (8+) | ORL @ DAL | sportsbet | 1.96 | 1.92 | 1.66 | 60.3% | 49.8% | 52.1% | +2.2% | +18.3% | 0.6% |
| Franz Wagner PTS under 23.5 | ORL @ DAL | betright | 1.98 | 1.95 | 1.78 | 56.0% | 50.0% | 51.3% | +1.6% | +11.0% | 0.4% |
| Jalen Suggs PTS under 11.5 | ORL @ DAL | pointsbetau | 2.00 | 1.97 | 1.80 | 55.6% | 49.4% | 50.7% | +1.5% | +11.2% | 0.4% |

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Franz Wagner | 100% | 33.1<br><sub>36,32,38,30,37</sub> | 23.4<br><sub>35,16,20,23,31</sub> | 23.5 · 23.5<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>5,8,9,4,6</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 6.5<br><sub>7,6,6,6,7</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 1.3<br><sub>2,0,0,1,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.4 | 2.7 | 36.0 |
| Desmond Bane | 100% | 32.1<br><sub>31,33,34,29,34</sub> | 18.7<br><sub>21,17,21,7,27</sub> | 18.5 · 18.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>2,1,1,3,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 3.4<br><sub>3,5,5,5,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.8<br><sub>7,3,4,1,4</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.4 | 1.9 | 26.0 |
| Wendell Carter Jr. | 100% | 30.5<br><sub>35,26,38,27,38</sub> | 11.7<br><sub>8,9,9,17,11</sub> | 11.5 · 11.5<br><sub>o 49% · u 51%</sub> | 8.0<br><sub>8,6,13,7,10</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>2,3,2,4,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8<br><sub>0,1,1,2,0</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.8 | 1.4 | 21.8 |
| Jalen Suggs | 100% | 27.7<br><sub>30,22,33,28,33</sub> | 11.5<br><sub>8,9,4,11,11</sub> | 11.5 · 11.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>6,4,3,8,8</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.9<br><sub>2,2,5,11,6</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>2,0,0,2,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.6 | 0.5 | 2.4 | 20.6 |
| Anthony Black | 99% | 27.6<br><sub>37,35,28,-,19</sub> | 12.8<br><sub>13,14,5,-,7</sub> | 11.5 · 11.5<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>7,5,4,-,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>6,2,2,-,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>2,2,0,-,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.5 | 0.6 | 2.1 | 20.5 |
| Tristan da Silva | 93% | 25.5<br><sub>24,27,33,27,29</sub> | 11.2<br><sub>6,18,16,22,9</sub> | 12.5 · 11.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>1,3,3,4,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>2,0,1,2,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>2,4,4,6,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.7 | 0.2 | 1.0 | 16.4 |
| Goga Bitadze | 100% | 22.1<br><sub>15,15,13,33,25</sub> | 7.2<br><sub>4,1,2,4,4</sub> | 5.5 · 5.5<br><sub>o 52% · u 48%</sub> | 7.7<br><sub>4,4,8,11,9</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>1,1,1,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.6 | 1.1 | 16.6 |
| Kevin Porter Jr. | 48% | 20.6<br><sub>-,-,-,-,-</sub> | 10.6<br><sub>-,-,-,-,-</sub> |  | 3.5<br><sub>-,-,-,-,-</sub> |  | 4.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 1.3 | 0.3 | 1.8 | 18.8 |
| Nikola Vucevic | 71% | 14.7<br><sub>23,17,-,26,19</sub> | 5.9<br><sub>15,5,-,15,3</sub> |  | 4.3<br><sub>8,3,-,9,5</sub> |  | 1.6<br><sub>1,3,-,2,1</sub> |  | 0.6<br><sub>3,1,-,1,1</sub> |  | 0.3 | 0.4 | 0.6 | 11.8 |
| Jevon Carter | 96% | 11.1<br><sub>10,14,19,26,6</sub> | 4.3<br><sub>3,3,9,17,5</sub> |  | 1.2<br><sub>0,2,0,5,1</sub> |  | 1.3<br><sub>0,2,0,3,2</sub> |  | 0.6<br><sub>1,1,3,5,1</sub> |  | 0.5 | 0.1 | 0.4 | 6.7 |
| Jase Richardson | 58% | 7.0<br><sub>-,6,1,4,-</sub> | 2.6<br><sub>-,2,0,0,-</sub> |  | 0.8<br><sub>-,1,0,0,-</sub> |  | 0.8<br><sub>-,1,0,0,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Jamal Cain | 66% | 6.9<br><sub>-,9,1,6,-</sub> | 2.6<br><sub>-,2,0,0,-</sub> |  | 1.4<br><sub>-,1,0,1,-</sub> |  | 0.3<br><sub>-,0,0,0,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.3 |
| Alex Morales | 58% | 6.2<br><sub>-,5,1,4,-</sub> | 1.7<br><sub>-,0,0,0,-</sub> |  | 1.1<br><sub>-,1,0,0,-</sub> |  | 0.5<br><sub>-,2,0,0,-</sub> |  | 0.1<br><sub>-,0,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.4 |

</details>

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 100% | 35.4<br><sub>36,31,31,42,31</sub> | 24.8<br><sub>22,28,24,34,17</sub> | 24.5 · 24.5<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>6,3,6,7,7</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 6.2<br><sub>8,4,12,8,5</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>3,3,1,1,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.7 | 1.1 | 2.9 | 37.7 |
| Kyrie Irving | 100% | 33.8<br><sub>35,27,34,-,29</sub> | 21.2<br><sub>25,16,11,-,15</sub> | 21.5 · 21.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>6,1,5,-,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>4,8,6,-,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>3,4,1,-,1</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.5 | 1.9 | 29.9 |
| P.J. Washington | 99% | 29.1<br><sub>-,-,25,25,21</sub> | 11.9<br><sub>-,-,14,7,11</sub> | 10.5 · 10.5<br><sub>o 52% · u 48%</sub> | 6.1<br><sub>-,-,6,6,7</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 1.4<br><sub>-,-,0,1,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.6<br><sub>-,-,1,1,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.9 | 1.3 | 19.5 |
| Zaccharie Risacher | 100% | 26.6<br><sub>29,28,21,31,25</sub> | 9.2<br><sub>11,15,12,10,3</sub> | 8.5 · 8.5<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>7,8,6,6,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>1,2,1,1,1</sub> |  | 1.1<br><sub>1,0,1,1,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.0 | 0.8 | 1.1 | 15.5 |
| Naji Marshall | 98% | 25.1<br><sub>14,25,22,31,20</sub> | 11.2<br><sub>4,6,14,14,9</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>3,0,1,2,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>1,4,2,5,0</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.9<br><sub>0,1,1,2,0</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 1.2 | 0.1 | 1.4 | 17.3 |
| Daniel Gafford | 100% | 24.3<br><sub>31,28,27,21,18</sub> | 9.4<br><sub>10,10,13,8,2</sub> | 7.5 · 7.5<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>10,4,6,8,1</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>3,4,3,1,3</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.6 | 1.1 | 17.7 |
| Max Christie | 100% | 21.4<br><sub>24,16,4,20,22</sub> | 8.0<br><sub>13,3,2,16,17</sub> | 6.5 · 6.5<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>4,2,1,3,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>0,0,0,2,1</sub> |  | 1.3<br><sub>3,1,0,2,5</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.3 | 0.9 | 11.8 |
| Morez Johnson Jr. | 99% | 20.0<br><sub>17,20,19,26,23</sub> | 6.9<br><sub>9,7,9,4,8</sub> |  | 4.0<br><sub>7,6,10,4,4</sub> |  | 1.7<br><sub>2,2,1,4,2</sub> |  | 0.4<br><sub>1,1,1,0,0</sub> |  | 0.6 | 0.2 | 1.2 | 12.7 |
| Walter Clayton Jr. | 98% | 17.9<br><sub>25,21,14,18,18</sub> | 6.1<br><sub>16,9,5,9,2</sub> |  | 2.4<br><sub>5,0,2,0,2</sub> |  | 2.7<br><sub>1,3,2,3,4</sub> |  | 0.8<br><sub>2,2,1,1,0</sub> |  | 0.6 | 0.1 | 1.3 | 11.2 |
| Santi Aldama | 98% | 16.6<br><sub>9,16,10,12,22</sub> | 7.3<br><sub>0,9,3,6,17</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>1,4,1,3,4</sub> |  | 1.1<br><sub>0,1,0,2,0</sub> |  | 0.8<br><sub>0,1,1,0,1</sub> |  | 0.5 | 0.4 | 0.8 | 12.1 |
| Moussa Cisse | 58% | 6.8<br><sub>-,-,2,-,5</sub> | 2.0<br><sub>-,-,0,-,0</sub> |  | 2.5<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.0<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.5 | 0.4 | 4.7 |
| Jett Howard | 52% | 6.2<br><sub>-,-,-,-,5</sub> | 2.7<br><sub>-,-,-,-,0</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.1 | 0.1 | 0.3 | 3.7 |

</details>


### NYK @ MIL
Out: Kasparas Jakucionis (MIL), Myles Turner (MIL), Jordan Clarkson (NYK), Andre Drummond (NYK), Karl-Anthony Towns (NYK)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Landry Shamet PTS over 9.5 (10+) | NYK @ MIL | pointsbetau | 2.00 | 1.90 | 1.59 | 62.9% | 49.8% | 52.6% | +5.3% | +25.8% | 1.3% |
| Josh Hart PTS under 9.5 | NYK @ MIL | pointsbetau | 2.05 | 1.98 | 1.81 | 55.1% | 49.3% | 50.6% | +3.6% | +13.0% | 0.9% |
| Tyler Herro PTS under 20.5 | NYK @ MIL | betright | 1.92 | 1.88 | 1.62 | 61.7% | 50.7% | 53.1% | +1.8% | +18.3% | 0.5% |
| Kel'el Ware PTS under 13.5 | NYK @ MIL | pointsbetau | 1.90 | 1.88 | 1.55 | 64.4% | 50.1% | 53.2% | +1.2% | +22.4% | 0.3% |
| Ryan Rollins PTS under 14.5 | NYK @ MIL | neds | 1.85 | 1.83 | 1.58 | 63.2% | 52.1% | 54.5% | +0.7% | +16.8% | 0.2% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 115.9–107.6 | NYK 72% | 1.39 / 3.57 | MIL +8.5 | 223.5 | MIL +5.5 covers 42%; o220.5 56% |
| Expected (weighted by chance each plays) | 115.9–107.6 | NYK 72% | 1.39 / 3.54 | MIL +8.5 | 223.5 | MIL +5.5 covers 42%; o220.5 57% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cormac Ryan (MIL) | Day-To-Day | 70% | 15.3 | 6.8 | 1.7 | 1.1 | 1.0 | 0.6 | 0.2 | 0.9 | 9.6 | small |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 100% | 34.3<br><sub>32,36,40,31,35</sub> | 28.9<br><sub>22,19,27,20,27</sub> | 27.5 · 27.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>3,3,3,2,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>7,5,8,3,6</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>1,2,2,1,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.2 | 2.3 | 38.6 |
| OG Anunoby | 100% | 34.0<br><sub>-,-,-,32,35</sub> | 18.9<br><sub>-,-,-,10,17</sub> | 17.5 · 17.5<br><sub>o 50% · u 50%</sub> | 5.5<br><sub>-,-,-,5,1</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>-,-,-,1,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.2<br><sub>-,-,-,0,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.6 | 0.9 | 1.5 | 26.6 |
| Mikal Bridges | 100% | 31.1<br><sub>31,37,34,29,37</sub> | 13.1<br><sub>8,19,16,6,22</sub> | 11.5 · 12.5<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>3,8,6,2,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 3.2<br><sub>1,2,2,5,7</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.5<br><sub>2,1,2,0,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.5 | 1.1 | 20.3 |
| Josh Hart | 100% | 31.1<br><sub>39,36,32,-,-</sub> | 9.6<br><sub>10,15,6,-,-</sub> | 9.5 · 9.5<br><sub>o 49% · u 51%</sub> | 8.0<br><sub>11,7,9,-,-</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 5.1<br><sub>10,11,8,-,-</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.3<br><sub>0,1,1,-,-</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.5 | 0.3 | 1.4 | 22.7 |
| Landry Shamet | 99% | 29.7<br><sub>32,30,38,28,28</sub> | 11.9<br><sub>17,11,13,9,7</sub> | 9.5 · 9.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>2,2,7,0,5</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>3,0,3,0,5</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>3,3,1,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.2 | 0.8 | 16.5 |
| James Wiseman | 100% | 23.0<br><sub>-,6,14,15,13</sub> | 8.7<br><sub>-,6,11,5,2</sub> | 8.5 · 8.5<br><sub>o 50% · u 50%</sub> | 8.0<br><sub>-,7,1,9,3</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>-,0,0,0,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.5 | 1.1 | 1.4 | 17.8 |
| Miles McBride | 88% | 17.4<br><sub>-,-,-,18,16</sub> | 7.3<br><sub>-,-,-,13,3</sub> |  | 1.8<br><sub>-,-,-,3,2</sub> |  | 1.5<br><sub>-,-,-,1,0</sub> |  | 1.3<br><sub>-,-,-,3,1</sub> |  | 0.6 | 0.2 | 0.4 | 10.5 |
| Jose Alvarado | 91% | 15.0<br><sub>22,19,15,15,12</sub> | 6.5<br><sub>11,21,7,3,7</sub> |  | 1.9<br><sub>1,1,2,2,2</sub> |  | 2.6<br><sub>3,3,2,3,1</sub> |  | 0.9<br><sub>3,5,1,1,1</sub> |  | 0.7 | 0.1 | 0.8 | 11.0 |
| Tyler Kolek | 98% | 12.8<br><sub>11,7,8,9,10</sub> | 4.4<br><sub>8,0,2,2,2</sub> |  | 1.8<br><sub>3,1,0,1,0</sub> |  | 3.5<br><sub>0,2,0,3,3</sub> |  | 0.5<br><sub>1,0,0,0,0</sub> |  | 0.4 | 0.1 | 0.7 | 9.7 |
| Pacome Dadiet | 80% | 12.3<br><sub>17,14,21,19,5</sub> | 5.2<br><sub>5,7,4,8,0</sub> |  | 1.9<br><sub>2,1,3,1,1</sub> |  | 1.0<br><sub>0,2,1,3,0</sub> |  | 0.6<br><sub>1,1,0,2,0</sub> |  | 0.4 | 0.1 | 0.4 | 8.1 |
| Mohamed Diawara | 71% | 12.3<br><sub>8,4,3,4,18</sub> | 4.4<br><sub>0,3,0,0,7</sub> |  | 2.3<br><sub>2,1,1,0,3</sub> |  | 1.4<br><sub>0,1,1,0,2</sub> |  | 0.5<br><sub>0,1,0,0,1</sub> |  | 0.3 | 0.2 | 0.5 | 8.1 |
| Jaden Akins | 30% | 7.2<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 0.9 |
| Dalton Knecht | 48% | 7.0<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.7 |
| Tyler Nickel | 52% | 6.2<br><sub>-,9,1,-,-</sub> | 2.2<br><sub>-,5,0,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.2<br><sub>-,1,0,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 2.8 |

</details>

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 100% | 31.9<br><sub>37,37,35,-,32</sub> | 19.4<br><sub>32,28,20,-,19</sub> | 20.5 · 20.5<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>6,2,3,-,3</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 4.7<br><sub>8,5,4,-,6</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>4,3,2,-,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.8 | 0.3 | 2.4 | 28.2 |
| Ryan Rollins | 100% | 28.4<br><sub>22,19,30,38,34</sub> | 13.5<br><sub>6,2,12,28,21</sub> | 14.5 · 14.5<br><sub>o 45% · u 55%</sub> | 4.2<br><sub>1,3,4,4,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.8<br><sub>3,3,6,6,8</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>0,0,2,7,5</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.4 | 2.3 | 22.5 |
| Jaime Jaquez Jr. | 100% | 28.1<br><sub>25,35,35,-,-</sub> | 13.3<br><sub>3,21,16,-,-</sub> | 12.5 · 12.5<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>4,5,11,-,-</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>2,4,3,-,-</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>1,1,1,-,-</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.7 | 0.2 | 1.7 | 21.4 |
| Kyle Kuzma | 100% | 27.7<br><sub>32,31,30,-,26</sub> | 12.5<br><sub>18,13,11,-,18</sub> | 12.5 · 12.5<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>5,3,3,-,9</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>3,2,3,-,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,3,3,-,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.6 | 0.5 | 1.5 | 19.4 |
| Kel'el Ware | 100% | 27.2<br><sub>23,22,20,31,29</sub> | 12.3<br><sub>9,13,7,30,20</sub> | 13.5 · 13.5<br><sub>o 47% · u 53%</sub> | 8.7<br><sub>3,14,7,13,11</sub> | 9.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>0,2,2,1,5</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>1,1,1,2,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 1.4 | 1.4 | 22.6 |
| Brayden Burries | 99% | 23.1<br><sub>29,22,28,37,15</sub> | 10.3<br><sub>14,3,23,20,7</sub> | 11.5 · 10.5<br><sub>o 44% · u 56%</sub> | 4.8<br><sub>10,3,6,7,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>4,3,1,5,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1<br><sub>1,0,2,1,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.7 | 0.2 | 1.4 | 17.7 |
| Ousmane Dieng | 63% | 18.0<br><sub>-,-,-,28,31</sub> | 6.5<br><sub>-,-,-,13,17</sub> |  | 2.9<br><sub>-,-,-,9,7</sub> |  | 2.3<br><sub>-,-,-,9,7</sub> |  | 0.9<br><sub>-,-,-,3,3</sub> |  | 0.4 | 0.3 | 0.8 | 11.7 |
| Pete Nance | 98% | 17.3<br><sub>-,-,9,28,19</sub> | 5.0<br><sub>-,-,0,9,7</sub> |  | 2.7<br><sub>-,-,0,4,5</sub> |  | 1.2<br><sub>-,-,0,3,3</sub> |  | 0.7<br><sub>-,-,0,1,1</sub> |  | 0.4 | 0.3 | 0.5 | 8.9 |
| AJ Green | 88% | 16.7<br><sub>-,5,5,24,23</sub> | 5.8<br><sub>-,0,0,5,17</sub> |  | 1.5<br><sub>-,0,1,2,3</sub> |  | 1.1<br><sub>-,0,0,3,2</sub> |  | 1.0<br><sub>-,0,0,1,5</sub> |  | 0.2 | 0.1 | 0.5 | 8.4 |
| Nate Ament | 98% | 16.0<br><sub>25,21,13,20,16</sub> | 5.3<br><sub>7,8,0,2,0</sub> |  | 2.7<br><sub>4,3,4,7,2</sub> |  | 0.7<br><sub>1,0,1,1,1</sub> |  | 0.6<br><sub>0,2,0,0,0</sub> |  | 0.4 | 0.2 | 0.8 | 8.7 |
| Caris LeVert | 66% | 12.5<br><sub>8,12,6,-,16</sub> | 4.2<br><sub>0,2,2,-,6</sub> |  | 1.5<br><sub>0,1,1,-,1</sub> |  | 1.3<br><sub>0,2,0,-,1</sub> |  | 0.3<br><sub>0,0,0,-,0</sub> |  | 0.5 | 0.3 | 0.6 | 7.0 |
| Gary Trent Jr. | 52% | 10.9<br><sub>5,-,-,20,-</sub> | 4.3<br><sub>0,-,-,4,-</sub> |  | 0.8<br><sub>0,-,-,2,-</sub> |  | 0.6<br><sub>0,-,-,1,-</sub> |  | 0.6<br><sub>0,-,-,0,-</sub> |  | 0.3 | 0.0 | 0.3 | 5.6 |
| Kam Jones | 43% | 9.5<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.2 |
| Jericho Sims | 38% | 8.9<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.4 | 4.6 |
| Bogoljub Markovic | 38% | 5.8<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 3.9 |

</details>


### LAL @ NOP
Out: Herbert Jones (NOP), Bennedict Mathurin (NOP), Dejounte Murray (NOP), Jaron Pierre Jr. (NOP)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson PTS under 21.5 | LAL @ NOP | pointsbetau | 2.00 | 1.98 | 1.73 | 57.9% | 48.3% | 50.4% | +0.8% | +15.8% | 0.2% |
| Walker Kessler PTS under 12.5 | LAL @ NOP | sportsbet | 1.96 | 1.95 | 1.72 | 58.1% | 49.3% | 51.2% | +0.5% | +14.0% | 0.1% |

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 100% | 35.3<br><sub>36,33,39,36,37</sub> | 34.0<br><sub>25,28,31,38,26</sub> | 33.5 · 33.5<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>4,4,6,7,1</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 7.8<br><sub>8,8,8,6,9</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>2,3,1,6,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.9 | 0.6 | 4.0 | 48.0 |
| Austin Reaves | 100% | 34.3<br><sub>-,-,36,37,40</sub> | 22.2<br><sub>-,-,21,27,18</sub> | 22.5 · 22.5<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>-,-,8,8,0</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.8<br><sub>-,-,1,6,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>-,-,5,3,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.1 | 0.5 | 2.9 | 30.9 |
| Walker Kessler | 100% | 29.5<br><sub>30,36,35,35,32</sub> | 12.1<br><sub>15,10,10,11,10</sub> | 12.5 · 12.5<br><sub>o 49% · u 51%</sub> | 11.7<br><sub>7,12,13,16,12</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>2,0,4,2,1</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.8 | 2.6 | 1.5 | 25.5 |
| Jake LaRavia | 100% | 25.4<br><sub>24,37,34,26,25</sub> | 7.2<br><sub>6,15,10,5,5</sub> | 5.5 · 5.5<br><sub>o 55% · u 45%</sub> | 4.7<br><sub>3,10,3,6,7</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>0,1,0,2,2</sub> |  | 0.7<br><sub>1,1,2,1,1</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.6 | 1.0 | 13.7 |
| Quentin Grimes | 99% | 24.2<br><sub>35,30,26,24,22</sub> | 9.6<br><sub>13,9,9,7,6</sub> | 8.5 · 8.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>5,3,0,1,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>7,8,1,0,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.3<br><sub>1,1,2,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.3 | 1.2 | 14.6 |
| Matisse Thybulle | 100% | 21.6<br><sub>27,27,21,23,22</sub> | 6.7<br><sub>14,14,0,3,14</sub> | 5.5 · 5.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>1,4,2,2,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9<br><sub>1,0,2,0,0</sub> |  | 1.0<br><sub>4,2,0,1,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 2.0 | 0.8 | 0.8 | 10.0 |
| Sandro Mamukelashvili | 99% | 18.6<br><sub>20,13,13,16,28</sub> | 7.8<br><sub>9,2,3,1,17</sub> | 8.5 · 8.5<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>9,4,4,2,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>2,2,0,2,2</sub> |  | 0.9<br><sub>0,0,1,0,5</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.7 | 0.5 | 0.7 | 13.4 |
| Ziaire Williams | 98% | 17.1<br><sub>28,19,16,20,17</sub> | 6.0<br><sub>5,9,0,5,7</sub> |  | 2.2<br><sub>0,4,2,4,5</sub> |  | 1.0<br><sub>1,0,3,0,0</sub> |  | 0.8<br><sub>1,2,0,1,1</sub> |  | 0.9 | 0.2 | 0.6 | 9.1 |
| Collin Sexton | 99% | 14.3<br><sub>18,23,15,15,10</sub> | 8.5<br><sub>10,12,12,6,2</sub> |  | 1.5<br><sub>1,2,4,2,2</sub> |  | 1.7<br><sub>4,4,0,1,0</sub> |  | 0.8<br><sub>0,2,1,0,0</sub> |  | 0.6 | 0.2 | 1.1 | 11.7 |
| Arthur Kaluma | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Jarred Vanderbilt | 96% | 8.6<br><sub>10,12,6,9,8</sub> | 1.8<br><sub>4,1,0,0,0</sub> |  | 2.6<br><sub>4,2,1,1,3</sub> |  | 0.7<br><sub>2,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.4 | 5.1 |
| AK Okereke | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Kevon Looney | 24% | 7.0<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.2 | 4.9 |
| Carson Cooper | 38% | 6.3<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.3 |
| Jaden Hardy | 30% | 6.1<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.6 |
| Cameron Carr | 52% | 6.0<br><sub>12,10,-,-,-</sub> | 2.6<br><sub>5,9,-,-,-</sub> |  | 0.8<br><sub>1,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>1,1,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.8 |
| Adou Thiero | 38% | 6.0<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Chris Manon | 52% | 5.4<br><sub>-,-,-,-,-</sub> | 1.3<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 2.8 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 100% | 33.7<br><sub>-,40,31,-,38</sub> | 20.8<br><sub>-,25,25,-,34</sub> | 21.5 · 21.5<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>-,4,7,-,12</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>-,0,5,-,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.3<br><sub>-,0,0,-,2</sub> |  | 1.5 | 0.6 | 2.6 | 30.4 |
| Trey Murphy III | 100% | 33.7<br><sub>-,35,34,35,-</sub> | 17.9<br><sub>-,9,25,30,-</sub> | 16.5 · 16.5<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>-,9,2,5,-</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>-,2,0,3,-</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.7<br><sub>-,1,3,4,-</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.5 | 0.4 | 1.6 | 25.8 |
| Jeremiah Fears | 100% | 33.6<br><sub>34,40,28,37,37</sub> | 16.8<br><sub>29,7,11,11,21</sub> | 16.5 · 15.5<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>5,7,1,2,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 5.8<br><sub>4,11,4,5,6</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>2,0,0,1,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.6 | 0.5 | 3.4 | 27.0 |
| Saddiq Bey | 99% | 31.6<br><sub>32,40,25,31,29</sub> | 15.4<br><sub>2,21,8,6,12</sub> | 14.5 · 14.5<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>5,4,6,7,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>2,3,3,5,0</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>0,2,0,0,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.1 | 1.1 | 22.6 |
| Jordan Poole | 93% | 21.8<br><sub>31,27,23,24,19</sub> | 11.7<br><sub>25,28,16,23,10</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>3,0,5,1,2</sub> |  | 2.8<br><sub>2,3,2,0,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>3,6,3,3,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.7 | 0.2 | 1.8 | 16.4 |
| Derik Queen | 99% | 21.7<br><sub>35,21,16,31,19</sub> | 10.5<br><sub>15,11,11,22,7</sub> | 9.5 · 9.5<br><sub>o 47% · u 53%</sub> | 6.4<br><sub>15,9,8,12,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>0,2,2,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.5<br><sub>0,0,0,2,1</sub> |  | 1.0 | 0.7 | 2.2 | 19.0 |
| Bryce McGowens | 100% | 21.3<br><sub>-,6,-,11,34</sub> | 7.5<br><sub>-,2,-,3,18</sub> |  | 2.3<br><sub>-,1,-,3,2</sub> |  | 1.2<br><sub>-,1,-,1,2</sub> |  | 0.8<br><sub>-,0,-,0,4</sub> |  | 0.9 | 0.3 | 0.7 | 10.9 |
| Yves Missi | 100% | 21.0<br><sub>35,22,31,12,-</sub> | 5.7<br><sub>9,4,2,2,-</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 6.8<br><sub>13,8,12,5,-</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 1.2<br><sub>1,0,4,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.5 | 1.2 | 0.9 | 13.7 |
| Trendon Watford | 88% | 17.9<br><sub>-,-,18,24,22</sub> | 6.0<br><sub>-,-,0,10,7</sub> |  | 3.5<br><sub>-,-,6,3,6</sub> |  | 1.5<br><sub>-,-,3,1,2</sub> |  | 0.2<br><sub>-,-,0,0,1</sub> |  | 0.7 | 0.4 | 1.2 | 11.0 |
| DeAndre Jordan | 47% | 15.7<br><sub>-,-,-,-,26</sub> | 3.7<br><sub>-,-,-,-,3</sub> |  | 5.9<br><sub>-,-,-,-,11</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.5 | 0.8 | 10.5 |
| Karlo Matkovic | 88% | 12.7<br><sub>15,13,-,4,10</sub> | 4.2<br><sub>3,5,-,0,1</sub> |  | 2.8<br><sub>3,4,-,0,3</sub> |  | 0.6<br><sub>0,1,-,0,0</sub> |  | 0.4<br><sub>1,1,-,0,0</sub> |  | 0.4 | 0.5 | 0.6 | 7.6 |
| AJ Johnson | 38% | 6.3<br><sub>8,-,-,-,-</sub> | 1.9<br><sub>0,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.0 |

</details>


### BKN @ OKC
Out: Chet Holmgren (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Jaylin Williams (OKC), Drake Powell (BKN), Ben Saraf (BKN), Nolan Traore (BKN), Moritz Wagner (BKN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kenrich Williams PTS over 7.5 (8+) | BKN @ OKC | pointsbetau | 1.83 | 1.81 | 1.51 | 66.1% | 52.2% | 55.2% | +1.2% | +21.2% | 0.4% |
| Bennett Stirtz PTS over 7.5 (8+) | BKN @ OKC | ladbrokes_au | 1.83 | 1.81 | 1.52 | 65.8% | 52.2% | 55.1% | +1.1% | +20.7% | 0.3% |
| Ajay Mitchell PTS under 17.5 | BKN @ OKC | betright | 1.92 | 1.90 | 1.64 | 60.8% | 50.4% | 52.7% | +1.0% | +16.6% | 0.3% |

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. | 100% | 33.7<br><sub>31,34,31,37,38</sub> | 19.6<br><sub>11,12,17,23,24</sub> | 19.5 · 18.5<br><sub>o 48% · u 52%</sub> | 7.1<br><sub>6,11,2,7,8</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>2,4,0,3,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.9<br><sub>0,2,3,4,6</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.4 | 2.6 | 29.4 |
| Julius Randle | 100% | 33.5<br><sub>35,39,31,35,35</sub> | 19.5<br><sub>29,28,21,28,20</sub> | 18.5 · 18.5<br><sub>o 51% · u 49%</sub> | 6.6<br><sub>4,9,5,6,6</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>4,3,5,3,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>2,2,0,3,4</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.2 | 3.8 | 30.8 |
| Mikel Brown Jr. | 100% | 28.0<br><sub>29,23,25,26,31</sub> | 13.3<br><sub>17,6,21,9,9</sub> | 13.5 · 13.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>5,2,2,0,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 4.4<br><sub>7,2,2,5,6</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 2.1<br><sub>4,0,4,1,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.7 | 0.1 | 2.5 | 20.0 |
| Day'Ron Sharpe | 100% | 25.5<br><sub>26,31,20,29,28</sub> | 10.6<br><sub>6,11,7,19,15</sub> | 9.5 · 9.5<br><sub>o 52% · u 48%</sub> | 8.3<br><sub>5,14,4,12,6</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>7,5,2,5,0</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 0.3<br><sub>0,1,0,1,0</sub> |  | 1.1 | 0.8 | 2.0 | 22.6 |
| Danny Wolf | 100% | 23.8<br><sub>25,19,22,24,25</sub> | 9.0<br><sub>11,5,5,3,3</sub> | 7.5 · 7.5<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>5,0,2,2,6</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>4,1,3,1,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.4<br><sub>3,1,1,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.5 | 0.6 | 1.6 | 16.8 |
| Egor Demin | 98% | 23.5<br><sub>25,25,17,22,20</sub> | 10.3<br><sub>10,15,7,16,9</sub> | 10.5 · 10.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>3,3,1,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>4,4,1,3,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>2,0,1,4,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.3 | 2.0 | 16.1 |
| Noah Clowney | 99% | 21.9<br><sub>26,27,21,24,21</sub> | 8.5<br><sub>13,17,6,8,15</sub> | 8.5 · 7.5<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>2,5,3,4,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>1,1,3,2,2</sub> |  | 1.3<br><sub>3,3,1,2,4</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.5 | 0.6 | 1.2 | 13.6 |
| Keon Ellis | 96% | 20.6<br><sub>16,23,17,24,21</sub> | 5.4<br><sub>6,7,0,6,4</sub> | 4.5 · –<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>0,2,1,4,1</sub> |  | 1.5<br><sub>0,3,1,4,1</sub> |  | 0.8<br><sub>2,1,0,1,1</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.5 | 0.7 | 9.1 |
| Grant Nelson | 93% | 16.4<br><sub>8,13,21,20,21</sub> | 3.8<br><sub>2,1,0,6,2</sub> |  | 3.6<br><sub>1,6,5,2,4</sub> |  | 1.7<br><sub>2,0,4,1,2</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 1.0 | 9.0 |
| Terance Mann | 52% | 10.8<br><sub>3,2,7,-,-</sub> | 2.9<br><sub>0,0,2,-,-</sub> |  | 1.3<br><sub>0,0,0,-,-</sub> |  | 1.0<br><sub>0,0,0,-,-</sub> |  | 0.2<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.2 |
| Chaney Johnson | 58% | 10.0<br><sub>-,-,12,-,-</sub> | 3.2<br><sub>-,-,7,-,-</sub> |  | 1.7<br><sub>-,-,2,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,1,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 5.5 |
| Josh Minott | 52% | 8.7<br><sub>2,-,9,-,-</sub> | 4.3<br><sub>0,-,3,-,-</sub> |  | 1.6<br><sub>0,-,1,-,-</sub> |  | 0.5<br><sub>0,-,0,-,-</sub> |  | 0.5<br><sub>0,-,1,-,-</sub> |  | 0.4 | 0.3 | 0.5 | 6.4 |
| Tyler Bilodeau | 3% | 8.5 | 3.5 |  | 1.4 |  | 0.7 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 5.7 |

</details>

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 100% | 33.1<br><sub>-,38,37,35,36</sub> | 32.2<br><sub>-,38,32,31,31</sub> | 30.5 · 30.5<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>-,5,3,1,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 6.2<br><sub>-,7,5,8,6</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>-,4,1,4,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.5 | 0.8 | 2.5 | 42.3 |
| Ajay Mitchell | 100% | 29.1<br><sub>22,35,31,33,35</sub> | 16.5<br><sub>17,12,25,24,16</sub> | 17.5 · 17.5<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>3,4,3,4,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>3,3,3,6,7</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.1<br><sub>2,2,2,2,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.4 | 0.4 | 1.8 | 24.7 |
| Isaiah Hartenstein | 100% | 26.8<br><sub>23,30,31,32,33</sub> | 8.9<br><sub>2,18,8,2,6</sub> | 8.5 · 8.5<br><sub>o 50% · u 50%</sub> | 10.6<br><sub>8,9,16,12,13</sub> | 10.5<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>4,3,6,4,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 0.8 | 1.7 | 23.4 |
| Jared McCain | 99% | 26.7<br><sub>29,36,28,31,25</sub> | 14.4<br><sub>20,13,9,9,20</sub> | 13.5 · 14.5<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>2,5,1,4,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>3,0,1,1,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>2,1,1,1,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.8 | 0.2 | 1.4 | 19.2 |
| Bennett Stirtz | 100% | 25.0<br><sub>32,19,24,17,27</sub> | 10.1<br><sub>21,5,6,6,9</sub> | 7.5 · 7.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>3,9,1,1,2</sub> |  | 2.1<br><sub>5,3,2,0,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>5,1,1,2,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.3 | 0.8 | 14.6 |
| Kenrich Williams | 100% | 24.4<br><sub>26,26,25,22,21</sub> | 10.2<br><sub>12,20,13,8,9</sub> | 8.5 · 7.5<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>4,9,5,4,6</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>2,2,1,1,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>2,4,3,2,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 0.8 | 17.1 |
| Alex Caruso | 80% | 21.4<br><sub>-,-,26,24,25</sub> | 9.5<br><sub>-,-,11,13,16</sub> | 7.5 · 7.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>-,-,2,3,3</sub> |  | 2.7<br><sub>-,-,2,4,0</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>-,-,3,3,3</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.5 | 0.6 | 1.0 | 15.3 |
| Aday Mara | 48% | 20.2<br><sub>-,-,-,-,-</sub> | 9.5<br><sub>-,-,-,-,-</sub> | 9.5 · 9.5<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>-,-,-,-,-</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 1.5 | 1.4 | 17.9 |
| Micah Peavy | 96% | 16.9<br><sub>31,24,25,24,15</sub> | 4.1<br><sub>9,7,2,6,0</sub> |  | 3.5<br><sub>6,3,7,9,1</sub> |  | 0.7<br><sub>1,2,0,1,1</sub> |  | 0.4<br><sub>1,1,0,2,0</sub> |  | 0.6 | 0.2 | 0.6 | 8.3 |
| Nique Clifford | 88% | 14.9<br><sub>26,6,12,16,17</sub> | 5.1<br><sub>11,0,0,9,2</sub> |  | 2.4<br><sub>3,0,2,2,6</sub> |  | 1.1<br><sub>0,0,0,1,0</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 0.6 | 0.2 | 0.7 | 8.6 |
| Josh Dix | 58% | 11.3<br><sub>32,16,-,5,-</sub> | 3.3<br><sub>13,0,-,3,-</sub> |  | 1.4<br><sub>5,1,-,1,-</sub> |  | 0.8<br><sub>4,1,-,0,-</sub> |  | 0.3<br><sub>3,0,-,1,-</sub> |  | 0.4 | 0.1 | 0.3 | 5.4 |
| Brooks Barnhizer | 52% | 8.3<br><sub>19,9,-,-,6</sub> | 2.5<br><sub>8,7,-,-,0</sub> |  | 1.9<br><sub>4,4,-,-,2</sub> |  | 0.6<br><sub>2,0,-,-,0</sub> |  | 0.1<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 5.1 |
| Nikola Topic | 88% | 7.1<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.0 | 0.8 | 4.8 |

</details>


### SAC @ PHX
Out: Mark Williams (PHX), Alex Karaban (SAC), Zach LaVine (SAC), Jonathan Mogbo (SAC), Ben Simmons (SAC)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 105.9–115.0 | SAC 25% | 3.93 / 1.34 | PHX -9.5 | 220.5 | PHX -9.5 covers 49%; o221.5 48% |
| Expected (weighted by chance each plays) | 105.8–115.6 | SAC 24% | 4.11 / 1.32 | PHX -9.5 | 221.5 | PHX -9.5 covers 51%; o221.5 49% |
| if Jalen Green plays | 105.9–116.1 | SAC 23% | 4.32 / 1.30 | PHX -10.5 | 221.5 | PHX -9.5 covers 52%; o221.5 51% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Green (PHX) | Questionable | 55% | 27.1 | 15.6 | 3.7 | 3.1 | 1.8 | 0.9 | 0.3 | 2.0 | 22.4 | full tables below |

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 38.3<br><sub>40,33,37,38,40</sub> | 26.1<br><sub>21,12,22,31,32</sub> | 25.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>6,1,4,6,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.4<br><sub>8,4,9,5,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>2,0,3,2,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.3 | 4.0 | 37.4 |
| De'Andre Hunter | 91% | 35.3<br><sub>41,38,39,30,36</sub> | 14.7<br><sub>20,15,15,4,7</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>6,7,7,3,1</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>2,8,3,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.8<br><sub>2,1,3,0,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.3 | 1.8 | 21.9 |
| Keegan Murray | 98% | 33.7<br><sub>40,39,42,18,34</sub> | 12.8<br><sub>15,14,18,2,14</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>12,2,4,2,7</sub> |  | 1.7<br><sub>0,1,2,0,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>0,2,2,0,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.9 | 1.3 | 19.7 |
| Domantas Sabonis | 99% | 30.7<br><sub>32,30,37,31,16</sub> | 14.1<br><sub>15,20,27,14,6</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 12.0<br><sub>17,12,10,19,7</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>4,8,6,3,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.8 | 0.3 | 2.6 | 31.1 |
| Precious Achiuwa | 99% | 25.7<br><sub>22,10,17,20,35</sub> | 11.0<br><sub>5,9,11,18,14</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 6.7<br><sub>7,3,4,4,8</sub> | 4.5<br><sub>o 60% · u 40%</sub> | 1.5<br><sub>1,0,2,1,4</sub> |  | 0.3<br><sub>0,0,1,1,0</sub> |  | 1.0 | 0.8 | 1.3 | 19.2 |
| Maxime Raynaud | 3% | 21.2 | 10.9 | 6.5 · –<br><sub>o 58% · u 42%</sub> | 5.7 | 4.5<br><sub>o 50% · u 50%</sub> | 1.2 |  | 0.5 |  | 0.6 | 0.6 | 1.4 | 17.9 |
| Malik Monk | 76% | 19.6<br><sub>10,16,13,27,-</sub> | 10.6<br><sub>3,15,5,15,-</sub> |  | 1.9<br><sub>0,3,0,3,-</sub> |  | 3.3<br><sub>1,4,4,1,-</sub> |  | 1.4<br><sub>0,4,0,3,-</sub> |  | 0.6 | 0.3 | 1.6 | 15.7 |
| Dylan Cardwell | 98% | 19.3<br><sub>6,11,9,16,30</sub> | 5.4<br><sub>0,0,0,2,10</sub> |  | 6.7<br><sub>1,7,3,4,10</sub> |  | 1.3<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.1 | 13.4 |
| Emanuel Sharp | 99% | 17.6<br><sub>16,13,25,28,12</sub> | 5.7<br><sub>3,0,9,9,6</sub> |  | 1.4<br><sub>0,1,2,2,0</sub> |  | 1.0<br><sub>0,2,3,2,0</sub> |  | 0.9<br><sub>1,0,3,2,2</sub> |  | 0.8 | 0.2 | 0.8 | 8.0 |
| Leaky Black | 96% | 15.8<br><sub>4,13,20,19,9</sub> | 3.6<br><sub>2,3,3,0,2</sub> |  | 2.6<br><sub>0,3,4,5,2</sub> |  | 1.1<br><sub>0,3,2,1,1</sub> |  | 0.4<br><sub>0,1,1,0,0</sub> |  | 0.8 | 0.3 | 0.5 | 7.2 |
| Gabe Vincent | 80% | 13.6<br><sub>-,3,-,13,14</sub> | 5.3<br><sub>-,0,-,3,12</sub> |  | 1.0<br><sub>-,0,-,1,1</sub> |  | 1.1<br><sub>-,0,-,0,0</sub> |  | 0.7<br><sub>-,0,-,1,3</sub> |  | 0.5 | 0.1 | 0.5 | 7.3 |
| Daeqwon Plowden | 58% | 13.1<br><sub>-,1,-,-,14</sub> | 5.1<br><sub>-,1,-,-,2</sub> |  | 1.5<br><sub>-,0,-,-,1</sub> |  | 0.6<br><sub>-,0,-,-,1</sub> |  | 0.7<br><sub>-,0,-,-,0</sub> |  | 0.4 | 0.1 | 0.5 | 7.2 |
| Mason Plumlee | 26% | 7.0<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 4.9 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 36.2<br><sub>42,36,38,35,36</sub> | 29.0<br><sub>22,25,31,23,13</sub> | 27.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>5,0,5,4,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 6.2<br><sub>8,5,5,2,6</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,2,5,2,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.3 | 2.9 | 38.6 |
| Miles Bridges | 99% | 31.1<br><sub>35,25,30,31,32</sub> | 15.8<br><sub>14,2,13,14,18</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>11,8,5,7,6</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>5,4,0,1,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>2,0,1,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.5 | 1.2 | 25.7 |
| Dillon Brooks | 99% | 30.7<br><sub>34,31,28,28,31</sub> | 18.4<br><sub>16,12,12,13,25</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>5,6,3,2,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>7,4,3,1,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.3<br><sub>2,0,0,2,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.8 | 0.2 | 1.4 | 24.6 |
| Oso Ighodaro | 99% | 27.2<br><sub>30,20,33,27,26</sub> | 7.6<br><sub>7,13,5,10,6</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>4,2,5,6,7</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.4<br><sub>1,2,7,5,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.3 | 17.2 |
| Collin Gillespie | 99% | 26.6<br><sub>30,22,30,28,18</sub> | 11.8<br><sub>18,5,14,10,5</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 3.5<br><sub>3,4,9,6,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>3,2,3,5,0</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>3,0,2,2,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.2 | 1.3 | 19.1 |
| Jordan Goodwin | 99% | 22.8<br><sub>18,17,25,22,17</sub> | 9.2<br><sub>6,11,8,13,0</sub> |  | 4.6<br><sub>2,5,4,4,2</sub> |  | 2.5<br><sub>2,0,5,3,1</sub> |  | 1.5<br><sub>2,2,2,3,0</sub> |  | 1.4 | 0.2 | 0.8 | 16.4 |
| Luke Kennard | 99% | 21.1<br><sub>14,19,11,14,24</sub> | 8.6<br><sub>4,8,6,0,9</sub> |  | 2.3<br><sub>1,1,2,0,5</sub> |  | 2.0<br><sub>2,2,1,1,1</sub> |  | 1.3<br><sub>0,1,2,0,1</sub> |  | 0.7 | 0.1 | 0.7 | 12.9 |
| Khaman Maluach | 99% | 17.9<br><sub>16,25,15,21,13</sub> | 7.5<br><sub>8,12,6,7,5</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>6,6,4,7,9</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.1 | 1.0 | 13.8 |
| Ryan Dunn | 99% | 14.8<br><sub>9,10,12,11,13</sub> | 4.3<br><sub>3,0,9,0,0</sub> |  | 3.2<br><sub>2,2,5,2,2</sub> |  | 1.2<br><sub>0,1,2,2,2</sub> |  | 0.4<br><sub>1,0,2,0,0</sub> |  | 0.6 | 0.3 | 0.5 | 8.7 |
| Rasheer Fleming | 26% | 9.2<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.4 | 5.2 |
| Pat Spencer | 38% | 8.9<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 6.1 |
| Jamaree Bouyea | 26% | 8.4<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.8 |
| Drew Timme | 3% | 7.7 | 3.1 |  | 1.4 |  | 0.7 |  | 0.2 |  | 0.2 | 0.1 | 0.4 | 5.2 |
| Duop Reath | 38% | 7.5<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.9 |
| Koa Peat | 38% | 7.0<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.0 |

</details>

<details><summary>if Jalen Green plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker (PHX) | 99% | 34.1<br><sub>42,36,38,35,36</sub> | 25.6<br><sub>22,25,31,23,13</sub> | 27.5 · –<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>5,0,5,4,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 6.1<br><sub>8,5,5,2,6</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>2,2,5,2,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.3 | 2.7 | 35.0 |
| Dillon Brooks (PHX) | 99% | 28.9<br><sub>34,31,28,28,31</sub> | 16.9<br><sub>16,12,12,13,25</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>5,6,3,2,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>7,4,3,1,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.1<br><sub>2,0,0,2,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.8 | 0.2 | 1.3 | 22.8 |
| Miles Bridges (PHX) | 99% | 28.8<br><sub>35,25,30,31,32</sub> | 14.4<br><sub>14,2,13,14,18</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>11,8,5,7,6</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>5,4,0,1,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.6<br><sub>2,0,1,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.5 | 1.1 | 23.7 |
| Jalen Green (PHX) | 100% | 27.1<br><sub>37,35,19,24,30</sub> | 15.6<br><sub>25,16,5,15,13</sub> |  | 3.7<br><sub>3,4,1,4,5</sub> |  | 3.1<br><sub>0,5,0,2,5</sub> |  | 1.8<br><sub>3,0,1,2,0</sub> |  | 0.9 | 0.3 | 2.0 | 22.4 |
| Oso Ighodaro (PHX) | 99% | 25.1<br><sub>30,20,33,27,26</sub> | 6.9<br><sub>7,13,5,10,6</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 5.9<br><sub>4,2,5,6,7</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>1,2,7,5,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.8 | 1.2 | 16.1 |
| Collin Gillespie (PHX) | 99% | 23.4<br><sub>30,22,30,28,18</sub> | 10.2<br><sub>18,5,14,10,5</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>3,4,9,6,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.4<br><sub>3,2,3,5,0</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>3,0,2,2,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.2 | 1.1 | 16.8 |
| Jordan Goodwin (PHX) | 99% | 19.5<br><sub>18,17,25,22,17</sub> | 7.8<br><sub>6,11,8,13,0</sub> |  | 4.1<br><sub>2,5,4,4,2</sub> |  | 2.2<br><sub>2,0,5,3,1</sub> |  | 1.3<br><sub>2,2,2,3,0</sub> |  | 1.2 | 0.2 | 0.7 | 14.1 |
| Luke Kennard (PHX) | 99% | 17.1<br><sub>14,19,11,14,24</sub> | 6.9<br><sub>4,8,6,0,9</sub> |  | 1.9<br><sub>1,1,2,0,5</sub> |  | 1.6<br><sub>2,2,1,1,1</sub> |  | 1.0<br><sub>0,1,2,0,1</sub> |  | 0.5 | 0.1 | 0.6 | 10.4 |
| Khaman Maluach (PHX) | 99% | 15.6<br><sub>16,25,15,21,13</sub> | 6.6<br><sub>8,12,6,7,5</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>6,6,4,7,9</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.9 | 0.9 | 12.1 |
| Ryan Dunn (PHX) | 99% | 13.5<br><sub>9,10,12,11,13</sub> | 3.9<br><sub>3,0,9,0,0</sub> |  | 3.0<br><sub>2,2,5,2,2</sub> |  | 1.1<br><sub>0,1,2,2,2</sub> |  | 0.4<br><sub>1,0,2,0,0</sub> |  | 0.5 | 0.3 | 0.5 | 8.1 |
| Rasheer Fleming (PHX) | 26% | 7.3<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.5 |
| Pat Spencer (PHX) | 38% | 7.2<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.2 |
| Jamaree Bouyea (PHX) | 26% | 6.7<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.0 |
| Duop Reath (PHX) | 38% | 6.2<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.4 |
| Koa Peat (PHX) | 38% | 6.0<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.6 |
| Drew Timme (PHX) | 3% | 6.0 | 2.5 |  | 1.1 |  | 0.7 |  | 0.1 |  | 0.2 | 0.1 | 0.4 | 4.4 |
| Darius Acuff Jr. (SAC) | 99% | 38.3<br><sub>40,33,37,38,40</sub> | 26.2<br><sub>21,12,22,31,32</sub> | 25.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>6,1,4,6,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.4<br><sub>8,4,9,5,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>2,0,3,2,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.3 | 4.0 | 37.5 |
| De'Andre Hunter (SAC) | 91% | 35.3<br><sub>41,38,39,30,36</sub> | 14.6<br><sub>20,15,15,4,7</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>6,7,7,3,1</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>2,8,3,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.8<br><sub>2,1,3,0,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.2 | 1.8 | 21.8 |
| Keegan Murray (SAC) | 98% | 33.6<br><sub>40,39,42,18,34</sub> | 12.8<br><sub>15,14,18,2,14</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>12,2,4,2,7</sub> |  | 1.7<br><sub>0,1,2,0,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>0,2,2,0,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.9 | 1.3 | 19.7 |
| Domantas Sabonis (SAC) | 99% | 30.7<br><sub>32,30,37,31,16</sub> | 14.2<br><sub>15,20,27,14,6</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 12.0<br><sub>17,12,10,19,7</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>4,8,6,3,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.8 | 0.3 | 2.6 | 31.2 |
| Precious Achiuwa (SAC) | 99% | 25.8<br><sub>22,10,17,20,35</sub> | 11.0<br><sub>5,9,11,18,14</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 6.7<br><sub>7,3,4,4,8</sub> | 4.5<br><sub>o 60% · u 40%</sub> | 1.5<br><sub>1,0,2,1,4</sub> |  | 0.3<br><sub>0,0,1,1,0</sub> |  | 1.0 | 0.8 | 1.3 | 19.2 |
| Maxime Raynaud (SAC) | 3% | 20.1 | 10.3 | 6.5 · –<br><sub>o 58% · u 42%</sub> | 5.4 | 4.5<br><sub>o 50% · u 50%</sub> | 1.2 |  | 0.5 |  | 0.6 | 0.5 | 1.3 | 16.9 |
| Malik Monk (SAC) | 76% | 19.6<br><sub>10,16,13,27,-</sub> | 10.6<br><sub>3,15,5,15,-</sub> |  | 1.9<br><sub>0,3,0,3,-</sub> |  | 3.3<br><sub>1,4,4,1,-</sub> |  | 1.4<br><sub>0,4,0,3,-</sub> |  | 0.6 | 0.3 | 1.6 | 15.8 |
| Dylan Cardwell (SAC) | 98% | 19.3<br><sub>6,11,9,16,30</sub> | 5.4<br><sub>0,0,0,2,10</sub> |  | 6.7<br><sub>1,7,3,4,10</sub> |  | 1.3<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.1 | 13.4 |
| Emanuel Sharp (SAC) | 99% | 17.6<br><sub>16,13,25,28,12</sub> | 5.7<br><sub>3,0,9,9,6</sub> |  | 1.4<br><sub>0,1,2,2,0</sub> |  | 1.0<br><sub>0,2,3,2,0</sub> |  | 0.9<br><sub>1,0,3,2,2</sub> |  | 0.8 | 0.2 | 0.8 | 8.0 |
| Leaky Black (SAC) | 96% | 15.8<br><sub>4,13,20,19,9</sub> | 3.6<br><sub>2,3,3,0,2</sub> |  | 2.6<br><sub>0,3,4,5,2</sub> |  | 1.1<br><sub>0,3,2,1,1</sub> |  | 0.4<br><sub>0,1,1,0,0</sub> |  | 0.8 | 0.3 | 0.5 | 7.2 |
| Gabe Vincent (SAC) | 80% | 13.7<br><sub>-,3,-,13,14</sub> | 5.3<br><sub>-,0,-,3,12</sub> |  | 1.0<br><sub>-,0,-,1,1</sub> |  | 1.1<br><sub>-,0,-,0,0</sub> |  | 0.8<br><sub>-,0,-,1,3</sub> |  | 0.5 | 0.1 | 0.6 | 7.3 |
| Daeqwon Plowden (SAC) | 58% | 13.0<br><sub>-,1,-,-,14</sub> | 5.0<br><sub>-,1,-,-,2</sub> |  | 1.5<br><sub>-,0,-,-,1</sub> |  | 0.6<br><sub>-,0,-,-,1</sub> |  | 0.7<br><sub>-,0,-,-,0</sub> |  | 0.4 | 0.1 | 0.5 | 7.1 |
| Mason Plumlee (SAC) | 26% | 7.1<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 4.9 |

</details>


### MIN @ LAC
Out: Bradley Beal (LAC), Brandon Ingram (LAC), Yanic Konan Niederhauser (LAC), LaMelo Ball (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.7–110.2 | MIN 54% | 1.85 / 2.17 | LAC +1.5 | 221.5 | LAC +4.5 covers 58%; o216.5 61% |
| Expected (weighted by chance each plays) | 112.2–110.4 | MIN 54% | 1.86 / 2.17 | LAC +1.5 | 222.5 | LAC +4.5 covers 58%; o216.5 62% |
| if Rudy Gobert plays | 112.7–109.5 | MIN 58% | 1.71 / 2.41 | LAC +3.5 | 221.5 | LAC +4.5 covers 53%; o216.5 62% |
| if Rui Hachimura plays | 111.3–111.4 | MIN 50% | 2.02 / 1.98 | LAC +0.5 | 222.5 | LAC +4.5 covers 62%; o216.5 62% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rudy Gobert (MIN) | Questionable | 55% | 31.3 | 10.7 | 10.9 | 2.2 | 0.0 | 0.8 | 1.1 | 1.4 | 23.8 | full tables below |
| Rui Hachimura (LAC) | Questionable | 55% | 32.6 | 15.6 | 5.3 | 1.8 | 2.0 | 0.8 | 0.4 | 1.4 | 22.6 | full tables below |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 36.1<br><sub>30,35,37,38,37</sub> | 20.8<br><sub>23,16,27,34,6</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>3,3,4,6,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>5,4,8,6,0</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>4,4,4,4,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4 | 0.3 | 2.8 | 30.0 |
| Jaden McDaniels | 99% | 35.0<br><sub>34,37,29,29,30</sub> | 19.8<br><sub>34,32,13,6,17</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>10,10,8,3,7</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>6,5,2,2,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>4,4,1,0,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.8 | 2.3 | 29.5 |
| Jonathan Kuminga | 91% | 34.7<br><sub>26,32,40,32,35</sub> | 17.3<br><sub>15,7,19,14,20</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 6.3<br><sub>5,5,6,5,7</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>4,1,1,3,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>1,0,1,2,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.6 | 2.4 | 26.7 |
| Terrence Shannon Jr. | 99% | 31.2<br><sub>24,20,30,30,29</sub> | 17.4<br><sub>17,8,14,12,17</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>1,2,6,4,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>5,3,4,4,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>2,0,0,1,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.1 | 2.0 | 25.0 |
| Bones Hyland | 99% | 27.0<br><sub>16,17,28,24,22</sub> | 16.0<br><sub>14,9,16,15,16</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>2,1,4,4,5</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 4.9<br><sub>6,2,4,4,8</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>4,1,4,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.4 | 1.9 | 23.8 |
| Trey Lyles | 99% | 25.6<br><sub>24,23,23,21,24</sub> | 8.3<br><sub>9,9,5,9,11</sub> |  | 5.9<br><sub>3,10,3,6,9</sub> |  | 1.6<br><sub>2,1,2,2,3</sub> |  | 1.2<br><sub>0,3,1,1,3</sub> |  | 0.7 | 0.3 | 0.8 | 15.8 |
| Joan Beringer | 98% | 20.5<br><sub>19,16,13,22,18</sub> | 6.3<br><sub>0,4,2,4,8</sub> |  | 6.9<br><sub>4,5,4,6,7</sub> |  | 0.7<br><sub>0,1,0,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.7 | 0.8 | 13.9 |
| Zyon Pullin | 67% | 16.3<br><sub>2,-,5,19,13</sub> | 5.8<br><sub>4,-,0,7,5</sub> |  | 2.1<br><sub>2,-,0,4,1</sub> |  | 2.3<br><sub>1,-,0,3,2</sub> |  | 0.3<br><sub>0,-,0,0,1</sub> |  | 0.6 | 0.1 | 0.8 | 10.1 |
| Cody Williams | 52% | 10.0<br><sub>2,-,-,-,4</sub> | 0.2<br><sub>0,-,-,-,0</sub> |  | 1.4<br><sub>0,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,0</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 2.0 |
| Isaiah Evans | 35% | 9.0<br><sub>2,-,-,-,-</sub> | 3.8<br><sub>2,-,-,-,-</sub> |  | 1.9<br><sub>0,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.3 |
| Rocco Zikarsky | 35% | 9.0<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.8 | 0.5 | 6.2 |
| Johni Broome | 30% | 8.2<br><sub>2,-,-,-,-</sub> | 2.8<br><sub>0,-,-,-,-</sub> |  | 1.9<br><sub>1,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.3 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland | 99% | 34.2<br><sub>34,29,32,34,33</sub> | 24.2<br><sub>26,12,19,10,28</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>1,3,3,1,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 6.9<br><sub>8,4,9,8,7</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>4,2,3,1,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.3 | 3.6 | 33.9 |
| Derrick Jones Jr. | 99% | 30.3<br><sub>23,23,29,26,28</sub> | 11.9<br><sub>7,4,12,16,11</sub> | 8.5 · –<br><sub>o 55% · u 45%</sub> | 4.4<br><sub>4,2,3,7,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>3,1,0,2,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.2<br><sub>1,0,1,1,0</sub> |  | 1.1 | 0.9 | 1.2 | 17.6 |
| Max Strus | 98% | 29.6<br><sub>26,21,23,25,30</sub> | 11.4<br><sub>8,0,9,12,3</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>0,6,6,3,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 3.2<br><sub>2,0,3,4,4</sub> |  | 1.8<br><sub>1,0,3,4,1</sub> | 2.5<br><sub>o 35% · u 65%</sub> | 0.8 | 0.2 | 1.2 | 19.2 |
| Kris Dunn | 99% | 26.7<br><sub>23,22,22,21,24</sub> | 7.5<br><sub>9,12,2,9,2</sub> |  | 4.2<br><sub>5,6,7,2,7</sub> |  | 3.6<br><sub>4,4,4,3,1</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 1.7 | 0.4 | 1.4 | 15.3 |
| Brook Lopez | 99% | 26.5<br><sub>21,18,28,28,15</sub> | 13.6<br><sub>3,6,17,14,6</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>4,3,6,6,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>1,1,1,3,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>1,1,2,1,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.7 | 1.2 | 1.3 | 20.6 |
| Keaton Wagler | 99% | 21.9<br><sub>17,21,14,19,15</sub> | 10.8<br><sub>2,12,5,4,9</sub> |  | 3.2<br><sub>1,2,4,2,2</sub> |  | 2.4<br><sub>2,0,0,4,1</sub> |  | 1.1<br><sub>0,0,0,0,1</sub> |  | 0.7 | 0.2 | 1.6 | 16.4 |
| Isaiah Jackson | 99% | 21.5<br><sub>18,7,10,17,17</sub> | 9.3<br><sub>6,4,9,11,10</sub> |  | 6.2<br><sub>6,1,5,4,6</sub> |  | 1.6<br><sub>2,0,1,2,0</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 1.0 | 1.2 | 1.4 | 17.1 |
| Kobe Sanders | 76% | 18.5<br><sub>12,5,3,6,-</sub> | 7.0<br><sub>6,0,0,0,-</sub> |  | 2.3<br><sub>0,0,0,2,-</sub> |  | 1.6<br><sub>0,0,0,0,-</sub> |  | 0.9<br><sub>2,0,0,0,-</sub> |  | 0.7 | 0.2 | 0.9 | 10.8 |
| Gradey Dick | 52% | 16.5<br><sub>-,5,-,-,-</sub> | 6.9<br><sub>-,2,-,-,-</sub> |  | 2.6<br><sub>-,2,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.6 | 0.1 | 0.8 | 10.3 |
| Baba Miller | 66% | 13.9<br><sub>1,5,-,-,12</sub> | 6.4<br><sub>0,9,-,-,0</sub> |  | 2.2<br><sub>0,1,-,-,2</sub> |  | 1.4<br><sub>0,1,-,-,1</sub> |  | 0.3<br><sub>0,0,-,-,0</sub> |  | 0.5 | 0.3 | 0.8 | 10.0 |
| Nick Martinelli | 52% | 12.2<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.7 | 7.6 |
| Cam Christie | 71% | 11.2<br><sub>-,5,-,-,-</sub> | 4.1<br><sub>-,0,-,-,-</sub> |  | 1.7<br><sub>-,1,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 6.4 |
| Jalen Pickett | 38% | 9.9<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.2 |
| Blake Wesley | 52% | 9.9<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.8 | 6.4 |

</details>

<details><summary>if Rui Hachimura plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland (LAC) | 99% | 33.7<br><sub>34,29,32,34,33</sub> | 22.9<br><sub>26,12,19,10,28</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>1,3,3,1,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 6.8<br><sub>8,4,9,8,7</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>4,2,3,1,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.3 | 3.2 | 32.4 |
| Rui Hachimura (LAC) | 100% | 32.6<br><sub>29,37,38,33,32</sub> | 15.6<br><sub>19,14,14,19,17</sub> | 14.5 · – | 5.3<br><sub>3,12,7,7,2</sub> | 5.5 | 1.8<br><sub>3,5,4,2,1</sub> | 1.5 | 2.0<br><sub>2,1,4,3,3</sub> | 1.5 | 0.8 | 0.4 | 1.4 | 22.6 |
| Derrick Jones Jr. (LAC) | 99% | 28.6<br><sub>23,23,29,26,28</sub> | 10.6<br><sub>7,4,12,16,11</sub> | 8.5 · –<br><sub>o 55% · u 45%</sub> | 4.2<br><sub>4,2,3,7,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.3<br><sub>3,1,0,2,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.1<br><sub>1,0,1,1,0</sub> |  | 1.0 | 0.9 | 1.0 | 16.0 |
| Max Strus (LAC) | 98% | 27.1<br><sub>26,21,23,25,30</sub> | 9.8<br><sub>8,0,9,12,3</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>0,6,6,3,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.8<br><sub>2,0,3,4,4</sub> |  | 1.6<br><sub>1,0,3,4,1</sub> | 2.5<br><sub>o 35% · u 65%</sub> | 0.7 | 0.2 | 1.1 | 17.0 |
| Brook Lopez (LAC) | 99% | 25.1<br><sub>21,18,28,28,15</sub> | 12.2<br><sub>3,6,17,14,6</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>4,3,6,6,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>1,1,1,3,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>1,1,2,1,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.6 | 1.2 | 1.2 | 18.8 |
| Kris Dunn (LAC) | 99% | 24.6<br><sub>23,22,22,21,24</sub> | 6.8<br><sub>9,12,2,9,2</sub> |  | 3.8<br><sub>5,6,7,2,7</sub> |  | 3.3<br><sub>4,4,4,3,1</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 1.6 | 0.3 | 1.2 | 13.9 |
| Keaton Wagler (LAC) | 99% | 19.1<br><sub>17,21,14,19,15</sub> | 9.1<br><sub>2,12,5,4,9</sub> |  | 2.8<br><sub>1,2,4,2,2</sub> |  | 2.2<br><sub>2,0,0,4,1</sub> |  | 0.9<br><sub>0,0,0,0,1</sub> |  | 0.6 | 0.2 | 1.5 | 14.1 |
| Isaiah Jackson (LAC) | 99% | 18.2<br><sub>18,7,10,17,17</sub> | 8.1<br><sub>6,4,9,11,10</sub> |  | 5.3<br><sub>6,1,5,4,6</sub> |  | 1.4<br><sub>2,0,1,2,0</sub> |  | 0.1<br><sub>0,0,0,1,0</sub> |  | 0.8 | 1.1 | 1.3 | 14.8 |
| Kobe Sanders (LAC) | 76% | 14.5<br><sub>12,5,3,6,-</sub> | 5.4<br><sub>6,0,0,0,-</sub> |  | 1.7<br><sub>0,0,0,2,-</sub> |  | 1.3<br><sub>0,0,0,0,-</sub> |  | 0.6<br><sub>2,0,0,0,-</sub> |  | 0.5 | 0.1 | 0.8 | 8.4 |
| Gradey Dick (LAC) | 52% | 14.2<br><sub>-,5,-,-,-</sub> | 5.8<br><sub>-,2,-,-,-</sub> |  | 2.2<br><sub>-,2,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.5 | 0.1 | 0.7 | 8.8 |
| Baba Miller (LAC) | 66% | 11.7<br><sub>1,5,-,-,12</sub> | 5.5<br><sub>0,9,-,-,0</sub> |  | 1.9<br><sub>0,1,-,-,2</sub> |  | 1.2<br><sub>0,1,-,-,1</sub> |  | 0.2<br><sub>0,0,-,-,0</sub> |  | 0.4 | 0.3 | 0.7 | 8.6 |
| Cam Christie (LAC) | 71% | 8.1<br><sub>-,5,-,-,-</sub> | 2.9<br><sub>-,0,-,-,-</sub> |  | 1.2<br><sub>-,1,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.6 |
| Nick Martinelli (LAC) | 52% | 7.9<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.3 |
| Jalen Pickett (LAC) | 38% | 7.7<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.7 |
| Blake Wesley (LAC) | 52% | 7.6<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 4.9 |
| Ayo Dosunmu (MIN) | 99% | 36.2<br><sub>30,35,37,38,37</sub> | 20.8<br><sub>23,16,27,34,6</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>3,3,4,6,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>5,4,8,6,0</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>4,4,4,4,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4 | 0.3 | 2.7 | 29.9 |
| Jaden McDaniels (MIN) | 99% | 35.0<br><sub>34,37,29,29,30</sub> | 19.6<br><sub>34,32,13,6,17</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>10,10,8,3,7</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.7<br><sub>6,5,2,2,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>4,4,1,0,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.8 | 2.3 | 29.4 |
| Jonathan Kuminga (MIN) | 91% | 34.7<br><sub>26,32,40,32,35</sub> | 17.3<br><sub>15,7,19,14,20</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 6.3<br><sub>5,5,6,5,7</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>4,1,1,3,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>1,0,1,2,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.6 | 2.4 | 26.7 |
| Terrence Shannon Jr. (MIN) | 99% | 31.3<br><sub>24,20,30,30,29</sub> | 17.4<br><sub>17,8,14,12,17</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>1,2,6,4,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>5,3,4,4,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>2,0,0,1,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.1 | 2.0 | 25.0 |
| Bones Hyland (MIN) | 99% | 26.9<br><sub>16,17,28,24,22</sub> | 16.0<br><sub>14,9,16,15,16</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>2,1,4,4,5</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 4.9<br><sub>6,2,4,4,8</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>4,1,4,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.4 | 1.9 | 23.7 |
| Trey Lyles (MIN) | 99% | 25.5<br><sub>24,23,23,21,24</sub> | 8.2<br><sub>9,9,5,9,11</sub> |  | 5.9<br><sub>3,10,3,6,9</sub> |  | 1.6<br><sub>2,1,2,2,3</sub> |  | 1.2<br><sub>0,3,1,1,3</sub> |  | 0.7 | 0.3 | 0.8 | 15.7 |
| Joan Beringer (MIN) | 98% | 20.5<br><sub>19,16,13,22,18</sub> | 6.4<br><sub>0,4,2,4,8</sub> |  | 6.9<br><sub>4,5,4,6,7</sub> |  | 0.7<br><sub>0,1,0,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.7 | 0.8 | 14.0 |
| Zyon Pullin (MIN) | 67% | 16.3<br><sub>2,-,5,19,13</sub> | 5.7<br><sub>4,-,0,7,5</sub> |  | 2.1<br><sub>2,-,0,4,1</sub> |  | 2.2<br><sub>1,-,0,3,2</sub> |  | 0.3<br><sub>0,-,0,0,1</sub> |  | 0.6 | 0.1 | 0.8 | 10.1 |
| Cody Williams (MIN) | 52% | 10.1<br><sub>2,-,-,-,4</sub> | 0.2<br><sub>0,-,-,-,0</sub> |  | 1.4<br><sub>0,-,-,-,0</sub> |  | 0.4<br><sub>0,-,-,-,0</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 2.0 |
| Rocco Zikarsky (MIN) | 35% | 9.1<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.8 | 0.5 | 6.2 |
| Isaiah Evans (MIN) | 35% | 8.9<br><sub>2,-,-,-,-</sub> | 3.7<br><sub>2,-,-,-,-</sub> |  | 1.8<br><sub>0,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.2 |
| Johni Broome (MIN) | 30% | 8.2<br><sub>2,-,-,-,-</sub> | 2.8<br><sub>0,-,-,-,-</sub> |  | 1.9<br><sub>1,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.3 | 5.4 |

</details>

<details><summary>if Rudy Gobert plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland (LAC) | 99% | 34.1<br><sub>34,29,32,34,33</sub> | 24.1<br><sub>26,12,19,10,28</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>1,3,3,1,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 6.9<br><sub>8,4,9,8,7</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>4,2,3,1,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.3 | 3.6 | 33.8 |
| Derrick Jones Jr. (LAC) | 99% | 30.3<br><sub>23,23,29,26,28</sub> | 11.8<br><sub>7,4,12,16,11</sub> | 8.5 · –<br><sub>o 55% · u 45%</sub> | 4.4<br><sub>4,2,3,7,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>3,1,0,2,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.2<br><sub>1,0,1,1,0</sub> |  | 1.1 | 0.9 | 1.2 | 17.6 |
| Max Strus (LAC) | 98% | 29.6<br><sub>26,21,23,25,30</sub> | 11.2<br><sub>8,0,9,12,3</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>0,6,6,3,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>2,0,3,4,4</sub> |  | 1.8<br><sub>1,0,3,4,1</sub> | 2.5<br><sub>o 35% · u 65%</sub> | 0.8 | 0.2 | 1.2 | 19.0 |
| Kris Dunn (LAC) | 99% | 26.8<br><sub>23,22,22,21,24</sub> | 7.6<br><sub>9,12,2,9,2</sub> |  | 4.2<br><sub>5,6,7,2,7</sub> |  | 3.6<br><sub>4,4,4,3,1</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 1.7 | 0.4 | 1.4 | 15.3 |
| Brook Lopez (LAC) | 99% | 26.6<br><sub>21,18,28,28,15</sub> | 13.6<br><sub>3,6,17,14,6</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>4,3,6,6,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>1,1,1,3,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>1,1,2,1,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.7 | 1.2 | 1.3 | 20.6 |
| Keaton Wagler (LAC) | 99% | 21.9<br><sub>17,21,14,19,15</sub> | 10.8<br><sub>2,12,5,4,9</sub> |  | 3.2<br><sub>1,2,4,2,2</sub> |  | 2.4<br><sub>2,0,0,4,1</sub> |  | 1.1<br><sub>0,0,0,0,1</sub> |  | 0.7 | 0.2 | 1.6 | 16.4 |
| Isaiah Jackson (LAC) | 99% | 21.5<br><sub>18,7,10,17,17</sub> | 9.2<br><sub>6,4,9,11,10</sub> |  | 6.2<br><sub>6,1,5,4,6</sub> |  | 1.6<br><sub>2,0,1,2,0</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 1.0 | 1.2 | 1.4 | 17.1 |
| Kobe Sanders (LAC) | 76% | 18.4<br><sub>12,5,3,6,-</sub> | 6.9<br><sub>6,0,0,0,-</sub> |  | 2.3<br><sub>0,0,0,2,-</sub> |  | 1.6<br><sub>0,0,0,0,-</sub> |  | 0.9<br><sub>2,0,0,0,-</sub> |  | 0.7 | 0.2 | 0.9 | 10.8 |
| Gradey Dick (LAC) | 52% | 16.5<br><sub>-,5,-,-,-</sub> | 6.8<br><sub>-,2,-,-,-</sub> |  | 2.6<br><sub>-,2,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.6 | 0.1 | 0.8 | 10.3 |
| Baba Miller (LAC) | 66% | 13.8<br><sub>1,5,-,-,12</sub> | 6.4<br><sub>0,9,-,-,0</sub> |  | 2.2<br><sub>0,1,-,-,2</sub> |  | 1.4<br><sub>0,1,-,-,1</sub> |  | 0.3<br><sub>0,0,-,-,0</sub> |  | 0.5 | 0.3 | 0.8 | 9.9 |
| Nick Martinelli (LAC) | 52% | 12.2<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.7 | 7.5 |
| Cam Christie (LAC) | 71% | 11.3<br><sub>-,5,-,-,-</sub> | 4.1<br><sub>-,0,-,-,-</sub> |  | 1.7<br><sub>-,1,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 6.5 |
| Jalen Pickett (LAC) | 38% | 9.9<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.2 |
| Blake Wesley (LAC) | 52% | 9.9<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.7 | 6.3 |
| Ayo Dosunmu (MIN) | 99% | 35.8<br><sub>30,35,37,38,37</sub> | 20.1<br><sub>23,16,27,34,6</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>3,3,4,6,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>5,4,8,6,0</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>4,4,4,4,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.3 | 2.6 | 29.0 |
| Jaden McDaniels (MIN) | 99% | 34.3<br><sub>34,37,29,29,30</sub> | 18.2<br><sub>34,32,13,6,17</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 5.7<br><sub>10,10,8,3,7</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.5<br><sub>6,5,2,2,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>4,4,1,0,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.8 | 2.1 | 27.4 |
| Jonathan Kuminga (MIN) | 91% | 33.5<br><sub>26,32,40,32,35</sub> | 16.4<br><sub>15,7,19,14,20</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>5,5,6,5,7</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>4,1,1,3,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>1,0,1,2,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.6 | 2.2 | 25.0 |
| Rudy Gobert (MIN) | 100% | 31.3<br><sub>27,32,35,26,29</sub> | 10.7<br><sub>7,9,13,15,13</sub> | 9.5 · – | 10.9<br><sub>6,7,5,11,12</sub> | 10.5 | 2.2<br><sub>3,0,6,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.1 | 1.4 | 23.8 |
| Terrence Shannon Jr. (MIN) | 99% | 29.1<br><sub>24,20,30,30,29</sub> | 15.8<br><sub>17,8,14,12,17</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>1,2,6,4,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>5,3,4,4,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>2,0,0,1,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.1 | 1.8 | 22.8 |
| Bones Hyland (MIN) | 99% | 23.4<br><sub>16,17,28,24,22</sub> | 14.1<br><sub>14,9,16,15,16</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>2,1,4,4,5</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 4.4<br><sub>6,2,4,4,8</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>4,1,4,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.3 | 1.7 | 20.8 |
| Trey Lyles (MIN) | 99% | 22.5<br><sub>24,23,23,21,24</sub> | 7.5<br><sub>9,9,5,9,11</sub> |  | 5.0<br><sub>3,10,3,6,9</sub> |  | 1.4<br><sub>2,1,2,2,3</sub> |  | 1.0<br><sub>0,3,1,1,3</sub> |  | 0.6 | 0.3 | 0.7 | 13.9 |
| Joan Beringer (MIN) | 98% | 17.8<br><sub>19,16,13,22,18</sub> | 5.8<br><sub>0,4,2,4,8</sub> |  | 5.8<br><sub>4,5,4,6,7</sub> |  | 0.6<br><sub>0,1,0,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.4 | 0.7 | 12.2 |
| Zyon Pullin (MIN) | 67% | 14.7<br><sub>2,-,5,19,13</sub> | 5.2<br><sub>4,-,0,7,5</sub> |  | 1.8<br><sub>2,-,0,4,1</sub> |  | 2.1<br><sub>1,-,0,3,2</sub> |  | 0.3<br><sub>0,-,0,0,1</sub> |  | 0.5 | 0.1 | 0.8 | 9.1 |
| Cody Williams (MIN) | 52% | 8.1<br><sub>2,-,-,-,4</sub> | 0.2<br><sub>0,-,-,-,0</sub> |  | 1.1<br><sub>0,-,-,-,0</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 1.5 |
| Rocco Zikarsky (MIN) | 35% | 6.9<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.5 | 0.5 | 4.9 |
| Isaiah Evans (MIN) | 35% | 6.2<br><sub>2,-,-,-,-</sub> | 2.5<br><sub>2,-,-,-,-</sub> |  | 1.3<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.2 |
| Johni Broome (MIN) | 30% | 5.7<br><sub>2,-,-,-,-</sub> | 2.1<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>1,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.0 |

</details>


### IND @ ATL
Out: Mouhamed Gueye (ATL), CJ McCollum (ATL), Asa Newell (ATL), Jalen Wilson (ATL), Johnny Furphy (IND), Tyrese Haliburton (IND), T.J. McConnell (IND), Ben Sheppard (IND)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luguentz Dort PTS over 9.5 (10+) | IND @ ATL | draftkings | 2.02 | 1.99 | 1.83 | 54.5% | 49.0% | 50.2% | +1.5% | +10.1% | 0.4% |
| Ivica Zubac PTS under 12.5 | IND @ ATL | draftkings | 1.96 | 1.95 | 1.62 | 61.6% | 48.2% | 51.2% | +0.4% | +20.8% | 0.1% |
| Obi Toppin PTS under 10.5 | IND @ ATL | sportsbet | 1.96 | 1.96 | 1.77 | 56.5% | 49.6% | 51.1% | +0.2% | +10.8% | 0.1% |

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Pascal Siakam | 100% | 30.7<br><sub>33,35,25,30,33</sub> | 21.1<br><sub>25,20,11,14,38</sub> | 22.5 · 22.5<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>6,8,2,5,2</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 4.0<br><sub>1,5,2,4,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>3,2,0,1,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.3 | 2.4 | 30.6 |
| Andrew Nembhard | 100% | 30.6<br><sub>32,38,26,38,27</sub> | 14.3<br><sub>16,15,14,9,5</sub> | 14.5 · 14.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>2,2,4,1,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 7.9<br><sub>8,6,3,9,5</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>2,2,2,0,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.2 | 2.8 | 24.8 |
| Aaron Nesmith | 100% | 28.6<br><sub>32,-,24,35,34</sub> | 11.8<br><sub>9,-,6,19,6</sub> | 11.5 · 12.5<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>2,-,4,6,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>2,-,0,4,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.6<br><sub>0,-,0,3,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.5 | 1.6 | 17.8 |
| Kelly Oubre Jr. | 96% | 26.7<br><sub>27,28,17,37,31</sub> | 12.2<br><sub>15,20,8,19,17</sub> | 12.5 · 12.5<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>5,4,3,4,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.3<br><sub>0,2,0,0,2</sub> |  | 1.3<br><sub>0,4,0,2,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.6 | 1.2 | 17.5 |
| Ivica Zubac | 100% | 26.6<br><sub>31,26,24,34,30</sub> | 11.6<br><sub>10,14,5,14,5</sub> | 12.5 · 13.5<br><sub>o 48% · u 52%</sub> | 10.3<br><sub>14,15,16,16,11</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>1,1,2,4,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 1.9 | 24.1 |
| Quenton Jackson | 99% | 20.2<br><sub>17,20,23,-,17</sub> | 8.7<br><sub>2,9,9,-,8</sub> | 7.5 · 7.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>1,3,4,-,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>3,0,1,-,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.8<br><sub>0,1,1,-,0</sub> |  | 1.2 | 0.2 | 1.5 | 14.4 |
| Obi Toppin | 96% | 19.3<br><sub>22,24,15,22,18</sub> | 10.5<br><sub>9,17,2,15,8</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>5,6,3,2,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.7<br><sub>1,4,1,0,0</sub> |  | 1.2<br><sub>0,2,0,3,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.2 | 1.1 | 16.0 |
| Braden Smith | 100% | 18.8<br><sub>18,24,21,-,-</sub> | 5.7<br><sub>6,6,2,-,-</sub> |  | 1.8<br><sub>1,2,1,-,-</sub> |  | 3.7<br><sub>4,6,1,-,-</sub> |  | 0.5<br><sub>0,1,0,-,-</sub> |  | 0.9 | 0.3 | 1.4 | 11.2 |
| Larry Nance Jr. | 98% | 12.3<br><sub>11,4,8,10,15</sub> | 4.4<br><sub>5,0,2,4,11</sub> |  | 2.7<br><sub>3,0,2,5,6</sub> |  | 0.8<br><sub>0,0,2,0,0</sub> |  | 0.5<br><sub>1,0,0,0,1</sub> |  | 0.5 | 0.2 | 0.6 | 7.9 |
| Jalen Slawson | 96% | 12.3<br><sub>14,20,21,13,-</sub> | 4.0<br><sub>7,16,4,2,-</sub> |  | 2.9<br><sub>3,10,6,2,-</sub> |  | 1.3<br><sub>0,2,4,1,-</sub> |  | 0.3<br><sub>0,3,0,0,-</sub> |  | 0.7 | 0.6 | 0.7 | 8.2 |
| Jarace Walker | 72% | 11.9<br><sub>1,14,15,10,-</sub> | 4.6<br><sub>0,4,6,3,-</sub> |  | 2.8<br><sub>0,8,5,0,-</sub> |  | 1.4<br><sub>0,3,3,1,-</sub> |  | 0.5<br><sub>0,0,0,1,-</sub> |  | 0.5 | 0.2 | 0.8 | 8.7 |
| Jay Huff | 52% | 10.1<br><sub>1,-,22,-,-</sub> | 4.5<br><sub>2,-,18,-,-</sub> |  | 1.9<br><sub>0,-,1,-,-</sub> |  | 0.8<br><sub>0,-,0,-,-</sub> |  | 0.5<br><sub>0,-,2,-,-</sub> |  | 0.2 | 0.6 | 0.6 | 7.2 |
| Kobe Brown | 88% | 9.1<br><sub>-,7,-,-,-</sub> | 3.3<br><sub>-,4,-,-,-</sub> |  | 1.6<br><sub>-,0,-,-,-</sub> |  | 0.9<br><sub>-,1,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.7 |

</details>

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Johnson | 100% | 34.0<br><sub>36,30,36,29,37</sub> | 22.4<br><sub>26,12,24,26,29</sub> | 21.5 · 21.5<br><sub>o 50% · u 50%</sub> | 9.6<br><sub>6,11,12,12,9</sub> | 9.5<br><sub>o 51% · u 49%</sub> | 6.8<br><sub>6,0,3,7,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>3,0,2,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.5 | 2.9 | 38.9 |
| Dyson Daniels | 100% | 32.6<br><sub>35,39,37,29,35</sub> | 10.6<br><sub>11,5,5,17,0</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 7.7<br><sub>8,14,6,9,10</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 6.1<br><sub>10,8,5,6,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 0.6<br><sub>1,0,1,4,0</sub> |  | 2.4 | 0.5 | 1.5 | 24.4 |
| Nickeil Alexander-Walker | 100% | 31.7<br><sub>32,28,32,27,31</sub> | 20.9<br><sub>17,27,20,19,17</sub> | 20.5 · 20.5<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>4,2,4,2,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.2<br><sub>3,1,3,2,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>2,6,2,3,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.4 | 1.9 | 27.4 |
| Onyeka Okongwu | 100% | 31.6<br><sub>34,29,33,27,34</sub> | 14.9<br><sub>16,6,4,11,15</sub> | 14.5 · 14.5<br><sub>o 51% · u 49%</sub> | 8.4<br><sub>7,9,9,8,10</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>1,2,2,5,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>2,1,0,2,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.9 | 1.4 | 26.1 |
| Luguentz Dort | 99% | 27.2<br><sub>23,31,29,28,32</sub> | 10.8<br><sub>2,16,14,16,17</sub> | 9.5 · 9.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>1,7,2,6,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>0,1,1,1,1</sub> |  | 1.6<br><sub>0,2,2,3,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.3 | 0.9 | 15.8 |
| Kingston Flemings | 100% | 24.4<br><sub>-,27,25,30,21</sub> | 8.0<br><sub>-,10,2,4,2</sub> | 8.5 · 8.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>-,5,3,2,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 4.1<br><sub>-,6,2,7,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 0.7<br><sub>-,1,0,0,0</sub> |  | 0.8 | 0.3 | 2.0 | 15.1 |
| Aaron Wiggins | 98% | 23.3<br><sub>34,19,21,22,21</sub> | 12.4<br><sub>19,9,11,15,11</sub> | 11.5 · 11.5<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>2,6,0,1,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>3,1,2,4,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>4,1,3,3,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.3 | 1.2 | 17.2 |
| Corey Kispert | 88% | 14.8<br><sub>16,19,12,19,14</sub> | 8.2<br><sub>7,18,4,12,3</sub> |  | 2.1<br><sub>3,4,0,10,0</sub> |  | 1.2<br><sub>0,3,1,3,1</sub> |  | 1.1<br><sub>1,4,0,2,1</sub> |  | 0.3 | 0.1 | 0.7 | 11.5 |
| Zuby Ejiofor | 91% | 14.5<br><sub>14,19,15,21,14</sub> | 5.2<br><sub>5,4,3,10,6</sub> |  | 3.4<br><sub>2,4,1,5,5</sub> |  | 1.1<br><sub>2,1,2,1,1</sub> |  | 0.5<br><sub>0,0,1,1,0</sub> |  | 0.5 | 0.3 | 0.6 | 9.7 |
| Jock Landale | 48% | 12.0<br><sub>-,-,-,-,-</sub> | 5.6<br><sub>-,-,-,-,-</sub> |  | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.6 | 10.0 |
| RayJ Dennis | 52% | 6.9<br><sub>13,-,-,4,-</sub> | 3.1<br><sub>8,-,-,0,-</sub> |  | 1.1<br><sub>4,-,-,0,-</sub> |  | 1.3<br><sub>2,-,-,0,-</sub> |  | 0.2<br><sub>0,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.4 |
| Dorian Finney-Smith | 48% | 6.2<br><sub>3,-,-,4,-</sub> | 1.6<br><sub>0,-,-,2,-</sub> |  | 1.0<br><sub>0,-,-,1,-</sub> |  | 0.4<br><sub>1,-,-,0,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.0 |

</details>


### TOR @ SAS
Out: Stephon Castle (SAS), Tobias Harris (SAS), Scottie Barnes (TOR), RJ Barrett (TOR), Kawhi Leonard (TOR), Collin Murray-Boyles (TOR), Immanuel Quickley (TOR)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Vassell PTS over 11.5 (12+) | TOR @ SAS | sportsbet | 2.02 | 1.97 | 1.78 | 56.2% | 49.3% | 50.8% | +2.6% | +13.4% | 0.6% |
| Jakob Poeltl PTS over 11.5 (12+) | TOR @ SAS | pointsbetau | 1.87 | 1.86 | 1.57 | 63.5% | 51.0% | 53.8% | +0.5% | +18.8% | 0.1% |
| De'Aaron Fox PTS under 13.5 | TOR @ SAS | pointsbetau | 2.00 | 2.00 | 1.79 | 55.9% | 48.5% | 50.1% | +0.1% | +11.7% | 0.0% |
| Jamison Battle PTS over 13.5 (14+) | TOR @ SAS | sportsbet | 2.05 | 2.05 | 1.83 | 54.6% | 47.2% | 48.8% | +0.0% | +11.8% | 0.0% |

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ja'Kobe Walter | 100% | 34.2<br><sub>33,36,24,36,34</sub> | 15.7<br><sub>8,15,3,15,12</sub> | 15.5 · 15.5<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>3,6,3,4,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>3,2,3,2,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>2,2,0,3,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.2 | 1.6 | 22.9 |
| Jamal Shead | 100% | 32.7<br><sub>15,26,18,20,19</sub> | 13.7<br><sub>0,11,4,4,10</sub> | 12.5 · 12.5<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>1,2,2,3,0</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 8.4<br><sub>4,6,7,6,3</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>0,3,0,0,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.3 | 0.3 | 2.7 | 24.9 |
| Allen Graves | 100% | 32.3<br><sub>33,31,33,23,29</sub> | 12.2<br><sub>20,7,9,7,12</sub> | 11.5 · 11.5<br><sub>o 52% · u 48%</sub> | 6.0<br><sub>10,2,9,3,7</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>1,0,1,1,0</sub> |  | 1.4<br><sub>2,2,3,1,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.4 | 1.2 | 20.2 |
| Jamison Battle | 99% | 32.1<br><sub>20,13,23,21,24</sub> | 15.1<br><sub>10,13,9,2,6</sub> | 13.5 · 13.5<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>5,2,3,4,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>0,0,0,1,0</sub> |  | 2.4<br><sub>2,3,1,0,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.2 | 1.2 | 21.1 |
| Jakob Poeltl | 100% | 29.8<br><sub>32,28,35,27,28</sub> | 14.4<br><sub>10,15,17,6,11</sub> | 12.5 · 11.5<br><sub>o 54% · u 46%</sub> | 8.7<br><sub>9,10,9,7,8</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>3,3,2,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 0.8 | 1.9 | 26.2 |
| Jaden Bradley | 100% | 25.8<br><sub>-,-,-,-,-</sub> | 9.1<br><sub>-,-,-,-,-</sub> |  | 4.2<br><sub>-,-,-,-,-</sub> |  | 3.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.9 | 0.5 | 1.7 | 17.1 |
| Alijah Martin | 76% | 25.1<br><sub>16,8,7,5,-</sub> | 9.9<br><sub>0,0,5,0,-</sub> |  | 3.6<br><sub>2,2,0,0,-</sub> |  | 1.9<br><sub>1,0,0,0,-</sub> |  | 1.0<br><sub>0,0,1,0,-</sub> |  | 0.9 | 0.3 | 1.6 | 15.4 |
| Trayce Jackson-Davis | 67% | 23.0<br><sub>16,5,-,11,10</sub> | 9.1<br><sub>8,0,-,7,3</sub> |  | 6.9<br><sub>2,2,-,3,3</sub> |  | 1.8<br><sub>1,0,-,1,1</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.9 | 0.9 | 1.1 | 17.9 |
| Kyle Anderson | 36% | 22.3<br><sub>-,-,-,-,-</sub> | 6.8<br><sub>-,-,-,-,-</sub> |  | 4.2<br><sub>-,-,-,-,-</sub> |  | 4.0<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 1.0 | 0.6 | 1.3 | 15.1 |
| Malachi Smith | 58% | 18.9<br><sub>5,-,-,-,-</sub> | 6.3<br><sub>2,-,-,-,-</sub> |  | 3.0<br><sub>0,-,-,-,-</sub> |  | 2.7<br><sub>1,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.7 | 0.2 | 0.8 | 12.0 |
| Kevin McCullar Jr. | 16% | 18.6<br><sub>-,-,-,-,-</sub> | 6.2<br><sub>-,-,-,-,-</sub> |  | 3.3<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.9 | 0.2 | 1.0 | 11.7 |
| Nate Bittle | 3% | 8.7 | 3.9 |  | 1.5 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 6.2 |

</details>

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama | 100% | 32.3<br><sub>-,35,35,31,-</sub> | 30.1<br><sub>-,44,25,40,-</sub> | 29.5 · 29.5<br><sub>o 49% · u 51%</sub> | 12.2<br><sub>-,16,16,10,-</sub> | 10.5<br><sub>o 56% · u 44%</sub> | 3.6<br><sub>-,3,2,3,-</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.1<br><sub>-,3,2,1,-</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 3.5 | 3.0 | 45.9 |
| Devin Vassell | 100% | 31.9<br><sub>34,38,35,23,36</sub> | 13.2<br><sub>16,18,5,8,17</sub> | 11.5 · 11.5<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>6,3,5,2,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 3.1<br><sub>2,1,3,3,9</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>4,3,1,2,5</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.5 | 1.0 | 20.1 |
| Julian Champagnie | 100% | 31.0<br><sub>30,37,31,30,35</sub> | 12.6<br><sub>22,11,7,14,27</sub> | 10.5 · 10.5<br><sub>o 53% · u 47%</sub> | 5.2<br><sub>7,4,4,10,5</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>3,1,3,0,4</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>6,1,1,2,7</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.5 | 1.0 | 19.6 |
| Dylan Harper | 100% | 31.0<br><sub>-,-,24,27,-</sub> | 17.6<br><sub>-,-,14,21,-</sub> | 16.5 · 16.5<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>-,-,4,5,-</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>-,-,3,6,-</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>-,-,0,3,-</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.0 | 0.3 | 2.3 | 27.2 |
| De'Aaron Fox | 100% | 30.5<br><sub>-,-,30,26,34</sub> | 13.4<br><sub>-,-,12,2,17</sub> | 13.5 · 13.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>-,-,5,0,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>-,-,2,3,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.1<br><sub>-,-,0,0,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.1 | 0.3 | 2.5 | 22.6 |
| Keldon Johnson | 99% | 22.6<br><sub>26,33,19,21,21</sub> | 9.1<br><sub>12,3,3,9,16</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>4,12,4,2,4</sub> |  | 1.8<br><sub>5,2,0,1,2</sub> |  | 0.8<br><sub>0,0,1,1,2</sub> |  | 0.6 | 0.2 | 1.1 | 15.5 |
| Luke Kornet | 99% | 16.4<br><sub>29,13,13,11,23</sub> | 4.3<br><sub>18,4,4,0,5</sub> |  | 4.3<br><sub>11,5,2,1,3</sub> |  | 1.5<br><sub>3,3,1,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 0.5 | 10.2 |
| Carter Bryant | 98% | 15.8<br><sub>12,14,14,25,23</sub> | 5.7<br><sub>0,2,3,9,12</sub> |  | 2.9<br><sub>3,6,3,8,5</sub> |  | 1.0<br><sub>2,1,0,3,1</sub> |  | 0.8<br><sub>0,0,1,3,3</sub> |  | 0.3 | 0.4 | 0.7 | 9.6 |
| Harrison Barnes | 98% | 12.4<br><sub>26,15,3,5,12</sub> | 4.5<br><sub>9,5,0,6,4</sub> |  | 1.5<br><sub>2,0,0,0,3</sub> |  | 0.8<br><sub>2,1,0,1,1</sub> |  | 0.5<br><sub>1,1,0,2,1</sub> |  | 0.2 | 0.1 | 0.4 | 6.7 |
| Jordan McLaughlin | 80% | 11.3<br><sub>14,15,-,5,8</sub> | 3.1<br><sub>6,4,-,0,0</sub> |  | 1.5<br><sub>2,2,-,1,1</sub> |  | 1.6<br><sub>0,0,-,2,0</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.7 | 0.1 | 0.6 | 6.2 |
| Tarris Reed Jr. | 63% | 8.4<br><sub>15,-,-,6,9</sub> | 2.4<br><sub>7,-,-,0,0</sub> |  | 3.2<br><sub>7,-,-,1,3</sub> |  | 0.4<br><sub>1,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.4 | 0.6 | 5.9 |
| Ja'Kobi Gillespie | 72% | 7.0<br><sub>15,7,-,-,3</sub> | 2.4<br><sub>3,0,-,-,0</sub> |  | 0.8<br><sub>2,1,-,-,0</sub> |  | 0.8<br><sub>4,0,-,-,0</sub> |  | 0.2<br><sub>1,0,-,-,0</sub> |  | 0.2 | 0.1 | 0.2 | 3.9 |
| Maliq Brown | 58% | 6.3<br><sub>1,-,-,-,-</sub> | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 1.3<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.4 | 1.9 |
| David Jones Garcia | 52% | 5.6<br><sub>2,-,-,-,-</sub> | 2.2<br><sub>2,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.0 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-02/`._
