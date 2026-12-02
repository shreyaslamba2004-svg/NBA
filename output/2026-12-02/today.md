# NBA model · Wed 02 Dec 2026 (US date)

Updated **Wed 02 Dec, 10:51 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-02/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| MEM @ DET | player points | Duncan Robinson projected 16.8 pts vs DraftKings line 11.5 | minutes 31 vs 30 this season; scoring 0.54/min vs 0.55 this season, 0.44 last season; teammates out: Duren (~19 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scottie Barnes AST over 9.5 (10+) | TOR @ SAS | draftkings | 16.00 | 12.94 | 6.88 | 14.5% | 5.8% | 7.7% | +23.8% | +132.4% | 0.4% |
| Oso Ighodaro AST over 5.5 (6+) | SAC @ PHX | draftkings | 12.60 | 10.72 | 6.18 | 16.2% | 7.4% | 9.3% | +17.5% | +103.9% | 0.4% |
| Jalen Johnson PRA over 59.5 (60+) | IND @ ATL | draftkings | 26.00 | 22.62 | 13.54 | 7.4% | 3.6% | 4.4% | +14.9% | +92.0% | 0.1% |
| Nikola Jokic AST over 15.5 (16+) | DEN @ PHI | draftkings | 22.00 | 19.23 | 11.64 | 8.6% | 4.2% | 5.2% | +14.3% | +89.1% | 0.2% |
| Maxime Raynaud PTS over 19.5 (20+) | SAC @ PHX | draftkings | 26.00 | 23.04 | 14.22 | 7.0% | 3.6% | 4.3% | +12.9% | +82.8% | 0.1% |
| Nikola Jokic AST over 13.5 (14+) | DEN @ PHI | draftkings | 10.00 | 8.86 | 5.48 | 18.2% | 9.3% | 11.3% | +12.9% | +82.5% | 0.4% |
| Jalen Johnson AST over 11.5 (12+) | IND @ ATL | draftkings | 19.00 | 17.01 | 10.70 | 9.3% | 4.9% | 5.9% | +11.8% | +77.6% | 0.2% |
| Victor Wembanyama PRA over 69.5 (70+) | TOR @ SAS | draftkings | 23.00 | 20.96 | 13.73 | 7.3% | 4.1% | 4.8% | +9.6% | +67.5% | 0.1% |
| Nikola Jokic PA over 49.5 (50+) | DEN @ PHI | draftkings | 13.00 | 11.92 | 7.86 | 12.7% | 7.2% | 8.4% | +9.1% | +65.4% | 0.2% |
| Nickeil Alexander-Walker AST over 5.5 (6+) | IND @ ATL | draftkings | 10.60 | 9.72 | 6.41 | 15.6% | 8.8% | 10.3% | +9.1% | +65.3% | 0.2% |
| Jalen Johnson AST over 9.5 (10+) | IND @ ATL | draftkings | 7.40 | 6.80 | 4.52 | 22.1% | 12.6% | 14.7% | +8.8% | +63.7% | 0.3% |
| Nikola Jokic PA over 54.5 (55+) | DEN @ PHI | draftkings | 24.00 | 22.12 | 14.79 | 6.8% | 3.9% | 4.5% | +8.5% | +62.3% | 0.1% |
| Keon Ellis AST over 3.5 (4+) | BKN @ OKC | draftkings | 17.60 | 16.31 | 11.05 | 9.0% | 5.3% | 6.1% | +7.8% | +59.3% | 0.1% |
| Brook Lopez PTS over 19.5 (20+) | MIN @ LAC | draftkings | 14.20 | 13.19 | 8.94 | 11.2% | 6.6% | 7.6% | +7.7% | +58.8% | 0.1% |
| Jamal Murray PA over 44.5 (45+) | DEN @ PHI | draftkings | 14.20 | 13.35 | 9.30 | 10.8% | 6.6% | 7.5% | +6.4% | +52.8% | 0.1% |
| Devin Vassell AST over 5.5 (6+) | TOR @ SAS | draftkings | 12.20 | 11.49 | 8.04 | 12.4% | 7.7% | 8.7% | +6.2% | +51.8% | 0.1% |
| Egor Demin AST over 5.5 (6+) | BKN @ OKC | draftkings | 12.00 | 11.31 | 7.92 | 12.6% | 7.8% | 8.8% | +6.1% | +51.6% | 0.1% |
| Jalen Green 3PM over 2.5 (3+) | SAC @ PHX | draftkings | 4.94 | 4.68 | 3.32 | 30.1% | 18.9% | 21.4% | +5.5% | +48.7% | 0.4% |
| Jaden McDaniels PA over 34.5 (35+) | MIN @ LAC | draftkings | 14.80 | 14.03 | 9.96 | 10.0% | 6.3% | 7.1% | +5.5% | +48.5% | 0.1% |
| Victor Wembanyama AST over 7.5 (8+) | TOR @ SAS | draftkings | 30.00 | 28.49 | 20.21 | 5.0% | 3.1% | 3.5% | +5.5% | +48.4% | 0.1% |
| Nikola Jokic AST over 11.5 (12+) | DEN @ PHI | draftkings | 4.42 | 4.20 | 3.00 | 33.3% | 21.1% | 23.8% | +5.2% | +47.3% | 0.4% |
| Jalen Green 3PM over 3.5 (4+) | SAC @ PHX | draftkings | 11.60 | 11.04 | 7.91 | 12.7% | 8.1% | 9.1% | +5.1% | +46.7% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Cade Cunningham PR over 24.5 (25+) | MEM @ DET | draftkings | 3.45 | Cade Cunningham | void | 64.6% | +14.6% |
| Kel'el Ware REB under 9.5 | NYK @ MIL | draftkings | 2.00 | Jaime Jaquez Jr. | 70.9% | 77.7% | +5.6% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Adem Bona REB over 3.5 (4+) | DEN @ PHI | draftkings | 3.81 | 3.23 | 1.85 | 53.9% | 24.5% | 30.9% | +17.9% | +105.5% | 1.6% |
| Oso Ighodaro AST over 3.5 (4+) | SAC @ PHX | draftkings | 3.39 | 3.20 | 2.25 | 44.4% | 27.6% | 31.2% | +5.9% | +50.4% | 0.6% |
| Tristan da Silva 3PM under 2.5 | ORL @ DAL | draftkings | 1.98 | 1.88 | 1.35 | 74.1% | 47.2% | 53.1% | +5.1% | +46.8% | 1.3% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| MEM @ DET | Thu 03 Dec 11:00 | 108.8–110.2 | MEM 46% | 2.18 / 1.85 | DET -1.5 | 218.5 | DET -7.5 covers 33%; o216.5 55% |
| DEN @ PHI | Thu 03 Dec 11:00 | 114.8–114.3 | DEN 52% | 1.94 / 2.07 | PHI +1.5 | 228.5 | PHI +6.5 covers 66%; o226.5 55% |
| CHA @ BOS | Thu 03 Dec 11:30 | 100.3–110.4 | CHA 23% | 4.26 / 1.31 | BOS -10.5 | 210.5 | BOS -11.5 covers 46%; o206.5 59% |
| ORL @ DAL | Thu 03 Dec 12:00 | 114.6–113.3 | ORL 53% | 1.87 / 2.15 | DAL +1.5 | 227.5 | DAL -1.5 covers 43%; o218.5 69% |
| NYK @ MIL | Thu 03 Dec 12:00 | 116.9–105.6 | NYK 79% | 1.27 / 4.71 | MIL +11.5 | 222.5 | MIL +8.5 covers 42%; o220.5 54% |
| LAL @ NOP | Thu 03 Dec 12:00 | 120.6–110.5 | LAL 76% | 1.31 / 4.18 | NOP +10.5 | 231.5 | NOP +8.5 covers 45%; o229.5 53% |
| BKN @ OKC | Thu 03 Dec 12:00 | 103.4–117.9 | BKN 15% | 6.53 / 1.18 | OKC -14.5 | 221.5 | OKC -11.5 covers 58%; o221.5 50% |
| SAC @ PHX | Thu 03 Dec 13:00 | 104.9–118.2 | SAC 17% | 5.82 / 1.21 | PHX -13.5 | 222.5 | PHX -10.5 covers 58%; o223.5 49% |
| MIN @ LAC | Thu 03 Dec 14:30 | 113.9–110.6 | MIN 59% | 1.70 / 2.44 | LAC +3.5 | 224.5 | LAC +5.5 covers 56%; o216.5 66% |
| IND @ ATL | Thu 03 Dec 12:00 | 110.5–118.5 | IND 28% | 3.52 / 1.40 | ATL -7.5 | 228.5 | ATL -6.5 covers 55%; o229.5 49% |
| TOR @ SAS | Thu 03 Dec 12:00 | 108.5–113.4 | TOR 37% | 2.72 / 1.58 | SAS -5.5 | 221.5 | SAS -13.5 covers 27%; o215.5 63% |

### MEM @ DET
Out: Jalen Duren (DET), Taurean Prince (DET), Cameron Boozer (MEM), Zach Edey (MEM), Jerami Grant (MEM), GG Jackson (MEM), Scotty Pippen Jr. (MEM)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.8–110.2 | MEM 46% | 2.18 / 1.85 | DET -1.5 | 218.5 | DET -7.5 covers 33%; o216.5 55% |
| Expected (weighted by chance each plays) | 107.4–113.4 | MEM 32% | 3.09 / 1.48 | DET -6.5 | 220.5 | DET -7.5 covers 46%; o216.5 58% |
| if Paul Reed plays | 107.2–111.4 | MEM 38% | 2.61 / 1.62 | DET -4.5 | 218.5 | DET -7.5 covers 41%; o216.5 54% |
| if Cade Cunningham plays | 108.6–113.3 | MEM 37% | 2.71 / 1.58 | DET -4.5 | 221.5 | DET -7.5 covers 43%; o216.5 61% |
| if Kevin Huerter plays | 107.7–110.9 | MEM 41% | 2.45 / 1.69 | DET -3.5 | 218.5 | DET -7.5 covers 38%; o216.5 54% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Paul Reed (DET) | Questionable | 55% | 26.1 | 13.5 | 7.6 | 2.6 | 0.3 | 1.4 | 1.4 | 1.8 | 23.7 | full tables below |
| Cade Cunningham (DET) | Questionable | 55% | 33.8 | 24.4 | 4.9 | 8.9 | 2.0 | 1.3 | 0.8 | 3.7 | 38.2 | full tables below |
| Isaac Jones (DET) | Questionable | 55% | 7.4 | 8.4 | 1.6 | 0.4 | 0.2 | 0.2 | 0.5 | 0.4 | 10.4 | small |
| Kevin Huerter (DET) | Questionable | 55% | 28.7 | 12.6 | 3.6 | 3.9 | 1.6 | 1.1 | 0.7 | 1.7 | 20.1 | full tables below |

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 99% | 30.3<br><sub>30,30,26,28,31</sub> | 16.7<br><sub>23,16,14,22,16</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 7.7<br><sub>7,9,10,3,13</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>2,3,1,3,4</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>4,0,0,2,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.6 | 2.1 | 27.4 |
| Ty Jerome | 99% | 28.7<br><sub>27,29,25,27,27</sub> | 20.8<br><sub>18,29,17,18,11</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>4,4,5,1,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 4.7<br><sub>6,3,7,3,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>3,7,1,2,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.2 | 2.7 | 28.7 |
| Jaylen Wells | 99% | 27.7<br><sub>25,20,27,25,27</sub> | 12.1<br><sub>8,8,19,10,13</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 3.5<br><sub>1,2,6,3,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>0,0,1,2,1</sub> |  | 1.7<br><sub>0,2,3,1,3</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.2 | 0.9 | 16.9 |
| Kris Murray | 96% | 26.9<br><sub>12,32,32,29,33</sub> | 6.7<br><sub>7,9,8,6,15</sub> | 7.5 · –<br><sub>o 44% · u 56%</sub> | 3.7<br><sub>0,3,4,6,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>0,1,3,2,3</sub> |  | 0.6<br><sub>1,1,0,0,1</sub> |  | 1.1 | 0.6 | 0.8 | 11.8 |
| Cam Spencer | 99% | 26.1<br><sub>30,21,24,28,26</sub> | 11.5<br><sub>9,24,16,16,6</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>5,1,0,6,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 5.5<br><sub>5,5,4,4,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>0,3,2,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.2 | 1.8 | 19.9 |
| Taylor Hendricks | 96% | 23.4<br><sub>27,24,25,20,23</sub> | 9.5<br><sub>5,3,5,7,14</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>7,4,0,3,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.0<br><sub>2,1,1,0,0</sub> |  | 1.1<br><sub>0,1,0,1,3</sub> |  | 0.9 | 0.6 | 1.2 | 15.1 |
| Javon Small | 98% | 19.9<br><sub>-,19,17,17,15</sub> | 8.4<br><sub>-,3,8,19,2</sub> |  | 2.8<br><sub>-,3,2,1,1</sub> |  | 3.4<br><sub>-,5,1,2,2</sub> |  | 1.1<br><sub>-,0,2,3,0</sub> |  | 0.7 | 0.2 | 1.4 | 14.6 |
| Isaiah Stewart | 99% | 19.1<br><sub>21,21,14,-,19</sub> | 9.0<br><sub>10,11,10,-,14</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>2,4,3,-,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.8<br><sub>1,0,1,-,0</sub> |  | 0.7<br><sub>0,1,2,-,2</sub> |  | 0.3 | 1.1 | 1.2 | 13.9 |
| Olivier-Maxence Prosper | 91% | 17.3<br><sub>23,19,19,18,7</sub> | 8.0<br><sub>7,6,9,5,0</sub> |  | 3.4<br><sub>6,3,4,3,2</sub> |  | 0.7<br><sub>0,0,2,0,0</sub> |  | 0.7<br><sub>0,0,1,1,0</sub> |  | 0.7 | 0.2 | 0.8 | 12.1 |
| Jahmai Mashack | 64% | 14.8<br><sub>22,-,4,-,19</sub> | 3.5<br><sub>0,-,0,-,3</sub> |  | 1.8<br><sub>2,-,0,-,2</sub> |  | 1.6<br><sub>1,-,0,-,2</sub> |  | 0.2<br><sub>0,-,0,-,0</sub> |  | 0.7 | 0.3 | 0.9 | 6.9 |
| Lawson Lovering | 63% | 12.6<br><sub>-,-,-,20,13</sub> | 3.2<br><sub>-,-,-,2,1</sub> |  | 2.9<br><sub>-,-,-,3,2</sub> |  | 0.6<br><sub>-,-,-,1,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.3 | 0.8 | 6.6 |
| Quinten Post | 67% | 11.1<br><sub>-,3,14,14,-</sub> | 4.3<br><sub>-,0,0,4,-</sub> |  | 2.4<br><sub>-,0,4,5,-</sub> |  | 0.4<br><sub>-,0,0,2,-</sub> |  | 0.4<br><sub>-,0,0,1,-</sub> |  | 0.3 | 0.2 | 0.5 | 7.2 |
| Karim Lopez | 52% | 7.3<br><sub>-,-,4,-,-</sub> | 2.5<br><sub>-,-,2,-,-</sub> |  | 1.4<br><sub>-,-,2,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.2 | 4.4 |

</details>

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 35.4<br><sub>38,35,28,34,33</sub> | 17.4<br><sub>11,15,13,9,4</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>5,4,2,4,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 6.5<br><sub>3,10,3,4,2</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>1,1,3,1,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.3 | 0.3 | 2.9 | 28.4 |
| Ausar Thompson | 99% | 32.3<br><sub>38,31,26,36,29</sub> | 13.1<br><sub>18,6,12,11,10</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 8.4<br><sub>11,10,6,7,3</sub> | 8.5<br><sub>o 43% · u 57%</sub> | 6.5<br><sub>5,7,4,7,6</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 2.0 | 1.4 | 2.5 | 28.1 |
| Duncan Robinson | 98% | 30.8<br><sub>-,-,-,-,21</sub> | 16.8<br><sub>-,-,-,-,6</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>-,-,-,-,2</sub> |  | 2.7<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 3.0<br><sub>-,-,-,-,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.3 | 1.5 | 22.0 |
| John Collins | 99% | 29.5<br><sub>22,26,25,24,30</sub> | 15.2<br><sub>18,12,12,5,33</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 6.5<br><sub>6,4,8,3,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>0,0,1,1,1</sub> |  | 1.5<br><sub>4,2,1,0,6</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 1.1 | 2.1 | 23.0 |
| Isaiah Joe | 98% | 29.2<br><sub>26,30,27,33,31</sub> | 17.6<br><sub>19,21,22,23,18</sub> |  | 3.4<br><sub>2,4,1,2,8</sub> |  | 3.1<br><sub>3,0,3,4,10</sub> |  | 3.3<br><sub>3,5,5,4,4</sub> |  | 1.1 | 0.3 | 1.3 | 24.1 |
| Javonte Green | 98% | 27.0<br><sub>18,27,28,18,20</sub> | 11.4<br><sub>6,6,10,9,14</sub> |  | 4.2<br><sub>3,2,11,1,3</sub> |  | 1.0<br><sub>1,1,0,0,1</sub> |  | 1.8<br><sub>2,2,1,1,2</sub> |  | 1.6 | 0.5 | 0.8 | 16.6 |
| Ronald Holland II | 98% | 25.1<br><sub>10,17,20,20,22</sub> | 10.1<br><sub>2,13,7,16,3</sub> |  | 5.4<br><sub>4,3,7,3,2</sub> |  | 2.4<br><sub>0,1,1,0,6</sub> |  | 1.1<br><sub>0,2,1,2,0</sub> |  | 1.1 | 0.7 | 1.6 | 17.9 |
| Chaz Lanier | 66% | 19.6<br><sub>-,7,13,-,20</sub> | 7.0<br><sub>-,2,3,-,11</sub> |  | 1.6<br><sub>-,2,1,-,0</sub> |  | 1.1<br><sub>-,0,1,-,1</sub> |  | 1.2<br><sub>-,0,1,-,3</sub> |  | 0.5 | 0.1 | 0.2 | 9.7 |
| Elijah Harkless | 71% | 19.3<br><sub>-,14,27,12,16</sub> | 7.1<br><sub>-,7,14,0,3</sub> |  | 2.7<br><sub>-,1,4,2,3</sub> |  | 4.7<br><sub>-,2,8,5,6</sub> |  | 0.6<br><sub>-,2,2,0,1</sub> |  | 0.8 | 0.2 | 0.9 | 14.5 |
| Tolu Smith | 52% | 16.1<br><sub>-,-,-,7,18</sub> | 6.0<br><sub>-,-,-,0,10</sub> |  | 5.7<br><sub>-,-,-,3,8</sub> |  | 1.0<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.9 | 0.9 | 12.7 |

</details>

<details><summary>if Kevin Huerter plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins (DET) | 99% | 33.1<br><sub>38,35,28,34,33</sub> | 16.2<br><sub>11,15,13,9,4</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>5,4,2,4,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 5.8<br><sub>3,10,3,4,2</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>1,1,3,1,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.3 | 2.4 | 26.1 |
| Ausar Thompson (DET) | 99% | 31.1<br><sub>38,31,26,36,29</sub> | 12.6<br><sub>18,6,12,11,10</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 8.1<br><sub>11,10,6,7,3</sub> | 8.5<br><sub>o 43% · u 57%</sub> | 6.1<br><sub>5,7,4,7,6</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.9 | 1.3 | 2.3 | 26.8 |
| Duncan Robinson (DET) | 98% | 29.1<br><sub>-,-,-,-,21</sub> | 15.0<br><sub>-,-,-,-,6</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>-,-,-,-,2</sub> |  | 2.6<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 2.7<br><sub>-,-,-,-,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.2 | 1.3 | 19.9 |
| Kevin Huerter (DET) | 100% | 28.7<br><sub>30,32,24,27,-</sub> | 12.6<br><sub>2,13,6,12,-</sub> |  | 3.6<br><sub>3,6,2,2,-</sub> |  | 3.9<br><sub>1,5,5,3,-</sub> |  | 1.6<br><sub>0,1,0,2,-</sub> |  | 1.1 | 0.7 | 1.7 | 20.1 |
| John Collins (DET) | 99% | 27.7<br><sub>22,26,25,24,30</sub> | 13.4<br><sub>18,12,12,5,33</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 6.0<br><sub>6,4,8,3,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>0,0,1,1,1</sub> |  | 1.4<br><sub>4,2,1,0,6</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 1.0 | 1.7 | 20.6 |
| Isaiah Joe (DET) | 98% | 26.2<br><sub>26,30,27,33,31</sub> | 15.2<br><sub>19,21,22,23,18</sub> |  | 3.0<br><sub>2,4,1,2,8</sub> |  | 2.8<br><sub>3,0,3,4,10</sub> |  | 2.8<br><sub>3,5,5,4,4</sub> |  | 1.0 | 0.3 | 1.2 | 20.9 |
| Javonte Green (DET) | 98% | 23.1<br><sub>18,27,28,18,20</sub> | 9.2<br><sub>6,6,10,9,14</sub> |  | 3.7<br><sub>3,2,11,1,3</sub> |  | 0.9<br><sub>1,1,0,0,1</sub> |  | 1.4<br><sub>2,2,1,1,2</sub> |  | 1.4 | 0.4 | 0.7 | 13.8 |
| Ronald Holland II (DET) | 98% | 21.4<br><sub>10,17,20,20,22</sub> | 8.7<br><sub>2,13,7,16,3</sub> |  | 4.6<br><sub>4,3,7,3,2</sub> |  | 1.9<br><sub>0,1,1,0,6</sub> |  | 0.9<br><sub>0,2,1,2,0</sub> |  | 1.0 | 0.6 | 1.3 | 15.2 |
| Elijah Harkless (DET) | 71% | 16.6<br><sub>-,14,27,12,16</sub> | 6.2<br><sub>-,7,14,0,3</sub> |  | 2.3<br><sub>-,1,4,2,3</sub> |  | 4.1<br><sub>-,2,8,5,6</sub> |  | 0.5<br><sub>-,2,2,0,1</sub> |  | 0.7 | 0.2 | 0.9 | 12.6 |
| Chaz Lanier (DET) | 66% | 16.3<br><sub>-,7,13,-,20</sub> | 5.8<br><sub>-,2,3,-,11</sub> |  | 1.4<br><sub>-,2,1,-,0</sub> |  | 0.9<br><sub>-,0,1,-,1</sub> |  | 0.9<br><sub>-,0,1,-,3</sub> |  | 0.4 | 0.1 | 0.2 | 8.1 |
| Tolu Smith (DET) | 52% | 13.7<br><sub>-,-,-,7,18</sub> | 5.5<br><sub>-,-,-,0,10</sub> |  | 5.0<br><sub>-,-,-,3,8</sub> |  | 0.8<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.8 | 0.9 | 11.3 |
| Cedric Coward (MEM) | 99% | 30.4<br><sub>30,30,26,28,31</sub> | 16.5<br><sub>23,16,14,22,16</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 7.8<br><sub>7,9,10,3,13</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>2,3,1,3,4</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>4,0,0,2,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.6 | 2.2 | 27.3 |
| Ty Jerome (MEM) | 99% | 28.7<br><sub>27,29,25,27,27</sub> | 20.7<br><sub>18,29,17,18,11</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>4,4,5,1,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 4.6<br><sub>6,3,7,3,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>3,7,1,2,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.2 | 2.7 | 28.6 |
| Jaylen Wells (MEM) | 99% | 27.6<br><sub>25,20,27,25,27</sub> | 12.0<br><sub>8,8,19,10,13</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 3.5<br><sub>1,2,6,3,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.3<br><sub>0,0,1,2,1</sub> |  | 1.7<br><sub>0,2,3,1,3</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.2 | 0.9 | 16.8 |
| Kris Murray (MEM) | 96% | 27.0<br><sub>12,32,32,29,33</sub> | 6.7<br><sub>7,9,8,6,15</sub> | 7.5 · –<br><sub>o 44% · u 56%</sub> | 3.7<br><sub>0,3,4,6,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>0,1,3,2,3</sub> |  | 0.6<br><sub>1,1,0,0,1</sub> |  | 1.2 | 0.6 | 0.8 | 11.9 |
| Cam Spencer (MEM) | 99% | 26.0<br><sub>30,21,24,28,26</sub> | 11.4<br><sub>9,24,16,16,6</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>5,1,0,6,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 5.4<br><sub>5,5,4,4,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>0,3,2,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.2 | 1.8 | 19.7 |
| Taylor Hendricks (MEM) | 96% | 23.3<br><sub>27,24,25,20,23</sub> | 9.4<br><sub>5,3,5,7,14</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>7,4,0,3,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.0<br><sub>2,1,1,0,0</sub> |  | 1.1<br><sub>0,1,0,1,3</sub> |  | 0.9 | 0.6 | 1.2 | 14.9 |
| Javon Small (MEM) | 98% | 19.9<br><sub>-,19,17,17,15</sub> | 8.4<br><sub>-,3,8,19,2</sub> |  | 2.8<br><sub>-,3,2,1,1</sub> |  | 3.4<br><sub>-,5,1,2,2</sub> |  | 1.1<br><sub>-,0,2,3,0</sub> |  | 0.7 | 0.2 | 1.4 | 14.5 |
| Isaiah Stewart (MEM) | 99% | 19.0<br><sub>21,21,14,-,19</sub> | 8.9<br><sub>10,11,10,-,14</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>2,4,3,-,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.8<br><sub>1,0,1,-,0</sub> |  | 0.7<br><sub>0,1,2,-,2</sub> |  | 0.3 | 1.1 | 1.2 | 13.8 |
| Olivier-Maxence Prosper (MEM) | 91% | 17.4<br><sub>23,19,19,18,7</sub> | 7.9<br><sub>7,6,9,5,0</sub> |  | 3.4<br><sub>6,3,4,3,2</sub> |  | 0.7<br><sub>0,0,2,0,0</sub> |  | 0.7<br><sub>0,0,1,1,0</sub> |  | 0.7 | 0.2 | 0.8 | 12.1 |
| Jahmai Mashack (MEM) | 64% | 14.7<br><sub>22,-,4,-,19</sub> | 3.5<br><sub>0,-,0,-,3</sub> |  | 1.8<br><sub>2,-,0,-,2</sub> |  | 1.6<br><sub>1,-,0,-,2</sub> |  | 0.2<br><sub>0,-,0,-,0</sub> |  | 0.7 | 0.3 | 0.9 | 6.9 |
| Lawson Lovering (MEM) | 63% | 12.5<br><sub>-,-,-,20,13</sub> | 3.2<br><sub>-,-,-,2,1</sub> |  | 2.9<br><sub>-,-,-,3,2</sub> |  | 0.6<br><sub>-,-,-,1,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.3 | 0.8 | 6.7 |
| Quinten Post (MEM) | 67% | 11.0<br><sub>-,3,14,14,-</sub> | 4.2<br><sub>-,0,0,4,-</sub> |  | 2.4<br><sub>-,0,4,5,-</sub> |  | 0.4<br><sub>-,0,0,2,-</sub> |  | 0.4<br><sub>-,0,0,1,-</sub> |  | 0.3 | 0.2 | 0.5 | 7.1 |
| Karim Lopez (MEM) | 52% | 7.4<br><sub>-,-,4,-,-</sub> | 2.6<br><sub>-,-,2,-,-</sub> |  | 1.4<br><sub>-,-,2,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.2 | 4.4 |

</details>

<details><summary>if Paul Reed plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins (DET) | 99% | 33.7<br><sub>38,35,28,34,33</sub> | 16.4<br><sub>11,15,13,9,4</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>5,4,2,4,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 6.1<br><sub>3,10,3,4,2</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>1,1,3,1,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.2 | 2.5 | 26.6 |
| Ausar Thompson (DET) | 99% | 31.5<br><sub>38,31,26,36,29</sub> | 12.7<br><sub>18,6,12,11,10</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 8.0<br><sub>11,10,6,7,3</sub> | 8.5<br><sub>o 43% · u 57%</sub> | 6.3<br><sub>5,7,4,7,6</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 2.0 | 1.3 | 2.3 | 27.0 |
| Duncan Robinson (DET) | 98% | 29.2<br><sub>-,-,-,-,21</sub> | 14.9<br><sub>-,-,-,-,6</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>-,-,-,-,2</sub> |  | 2.6<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 2.7<br><sub>-,-,-,-,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.3 | 1.4 | 19.9 |
| John Collins (DET) | 99% | 27.5<br><sub>22,26,25,24,30</sub> | 13.2<br><sub>18,12,12,5,33</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 5.8<br><sub>6,4,8,3,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>0,0,1,1,1</sub> |  | 1.3<br><sub>4,2,1,0,6</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.8 | 1.0 | 1.8 | 20.2 |
| Isaiah Joe (DET) | 98% | 26.5<br><sub>26,30,27,33,31</sub> | 15.1<br><sub>19,21,22,23,18</sub> |  | 3.0<br><sub>2,4,1,2,8</sub> |  | 2.8<br><sub>3,0,3,4,10</sub> |  | 2.8<br><sub>3,5,5,4,4</sub> |  | 1.0 | 0.3 | 1.2 | 20.9 |
| Paul Reed (DET) | 100% | 26.1<br><sub>26,22,23,28,-</sub> | 13.5<br><sub>16,9,14,16,-</sub> |  | 7.6<br><sub>5,6,7,4,-</sub> |  | 2.6<br><sub>2,1,1,3,-</sub> |  | 0.3<br><sub>0,0,2,1,-</sub> |  | 1.4 | 1.4 | 1.8 | 23.7 |
| Javonte Green (DET) | 98% | 23.9<br><sub>18,27,28,18,20</sub> | 9.5<br><sub>6,6,10,9,14</sub> |  | 3.7<br><sub>3,2,11,1,3</sub> |  | 0.9<br><sub>1,1,0,0,1</sub> |  | 1.4<br><sub>2,2,1,1,2</sub> |  | 1.4 | 0.4 | 0.7 | 14.1 |
| Ronald Holland II (DET) | 98% | 20.3<br><sub>10,17,20,20,22</sub> | 8.1<br><sub>2,13,7,16,3</sub> |  | 4.2<br><sub>4,3,7,3,2</sub> |  | 1.8<br><sub>0,1,1,0,6</sub> |  | 0.8<br><sub>0,2,1,2,0</sub> |  | 0.9 | 0.6 | 1.2 | 14.2 |
| Elijah Harkless (DET) | 71% | 17.1<br><sub>-,14,27,12,16</sub> | 6.3<br><sub>-,7,14,0,3</sub> |  | 2.3<br><sub>-,1,4,2,3</sub> |  | 4.3<br><sub>-,2,8,5,6</sub> |  | 0.5<br><sub>-,2,2,0,1</sub> |  | 0.7 | 0.2 | 0.9 | 12.9 |
| Chaz Lanier (DET) | 66% | 16.7<br><sub>-,7,13,-,20</sub> | 5.9<br><sub>-,2,3,-,11</sub> |  | 1.4<br><sub>-,2,1,-,0</sub> |  | 1.0<br><sub>-,0,1,-,1</sub> |  | 1.0<br><sub>-,0,1,-,3</sub> |  | 0.4 | 0.1 | 0.2 | 8.2 |
| Tolu Smith (DET) | 52% | 12.5<br><sub>-,-,-,7,18</sub> | 5.1<br><sub>-,-,-,0,10</sub> |  | 4.5<br><sub>-,-,-,3,8</sub> |  | 0.7<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.8 | 0.8 | 10.4 |
| Cedric Coward (MEM) | 99% | 30.3<br><sub>30,30,26,28,31</sub> | 16.5<br><sub>23,16,14,22,16</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 7.7<br><sub>7,9,10,3,13</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>2,3,1,3,4</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>4,0,0,2,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.6 | 2.2 | 27.2 |
| Ty Jerome (MEM) | 99% | 28.7<br><sub>27,29,25,27,27</sub> | 20.5<br><sub>18,29,17,18,11</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>4,4,5,1,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 4.6<br><sub>6,3,7,3,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>3,7,1,2,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.2 | 2.7 | 28.4 |
| Jaylen Wells (MEM) | 99% | 27.6<br><sub>25,20,27,25,27</sub> | 12.0<br><sub>8,8,19,10,13</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 3.5<br><sub>1,2,6,3,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>0,0,1,2,1</sub> |  | 1.7<br><sub>0,2,3,1,3</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.2 | 0.9 | 16.8 |
| Kris Murray (MEM) | 96% | 26.9<br><sub>12,32,32,29,33</sub> | 6.7<br><sub>7,9,8,6,15</sub> | 7.5 · –<br><sub>o 44% · u 56%</sub> | 3.7<br><sub>0,3,4,6,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>0,1,3,2,3</sub> |  | 0.6<br><sub>1,1,0,0,1</sub> |  | 1.2 | 0.6 | 0.8 | 11.8 |
| Cam Spencer (MEM) | 99% | 26.0<br><sub>30,21,24,28,26</sub> | 11.3<br><sub>9,24,16,16,6</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>5,1,0,6,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 5.5<br><sub>5,5,4,4,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>0,3,2,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.2 | 1.8 | 19.7 |
| Taylor Hendricks (MEM) | 96% | 23.3<br><sub>27,24,25,20,23</sub> | 9.3<br><sub>5,3,5,7,14</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>7,4,0,3,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 0.9<br><sub>2,1,1,0,0</sub> |  | 1.1<br><sub>0,1,0,1,3</sub> |  | 0.9 | 0.6 | 1.2 | 14.9 |
| Javon Small (MEM) | 98% | 19.9<br><sub>-,19,17,17,15</sub> | 8.3<br><sub>-,3,8,19,2</sub> |  | 2.8<br><sub>-,3,2,1,1</sub> |  | 3.4<br><sub>-,5,1,2,2</sub> |  | 1.1<br><sub>-,0,2,3,0</sub> |  | 0.7 | 0.2 | 1.4 | 14.5 |
| Isaiah Stewart (MEM) | 99% | 19.1<br><sub>21,21,14,-,19</sub> | 8.9<br><sub>10,11,10,-,14</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>2,4,3,-,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.8<br><sub>1,0,1,-,0</sub> |  | 0.6<br><sub>0,1,2,-,2</sub> |  | 0.3 | 1.1 | 1.2 | 13.7 |
| Olivier-Maxence Prosper (MEM) | 91% | 17.4<br><sub>23,19,19,18,7</sub> | 7.9<br><sub>7,6,9,5,0</sub> |  | 3.4<br><sub>6,3,4,3,2</sub> |  | 0.7<br><sub>0,0,2,0,0</sub> |  | 0.7<br><sub>0,0,1,1,0</sub> |  | 0.7 | 0.2 | 0.8 | 12.1 |
| Jahmai Mashack (MEM) | 64% | 14.9<br><sub>22,-,4,-,19</sub> | 3.5<br><sub>0,-,0,-,3</sub> |  | 1.9<br><sub>2,-,0,-,2</sub> |  | 1.6<br><sub>1,-,0,-,2</sub> |  | 0.2<br><sub>0,-,0,-,0</sub> |  | 0.7 | 0.3 | 1.0 | 7.0 |
| Lawson Lovering (MEM) | 63% | 12.4<br><sub>-,-,-,20,13</sub> | 3.2<br><sub>-,-,-,2,1</sub> |  | 2.9<br><sub>-,-,-,3,2</sub> |  | 0.6<br><sub>-,-,-,1,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.3 | 0.8 | 6.6 |
| Quinten Post (MEM) | 67% | 11.1<br><sub>-,3,14,14,-</sub> | 4.3<br><sub>-,0,0,4,-</sub> |  | 2.4<br><sub>-,0,4,5,-</sub> |  | 0.4<br><sub>-,0,0,2,-</sub> |  | 0.4<br><sub>-,0,0,1,-</sub> |  | 0.3 | 0.2 | 0.5 | 7.2 |
| Karim Lopez (MEM) | 52% | 7.4<br><sub>-,-,4,-,-</sub> | 2.5<br><sub>-,-,2,-,-</sub> |  | 1.4<br><sub>-,-,2,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.2 | 4.4 |

</details>

<details><summary>if Cade Cunningham plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cade Cunningham (DET) | 100% | 33.8<br><sub>33,-,-,-,-</sub> | 24.4<br><sub>5,-,-,-,-</sub> | 15.5 · – | 4.9<br><sub>4,-,-,-,-</sub> | 3.5 | 8.9<br><sub>15,-,-,-,-</sub> | 6.5 | 2.0<br><sub>1,-,-,-,-</sub> | 1.5 | 1.3 | 0.8 | 3.7 | 38.2 |
| Daniss Jenkins (DET) | 99% | 33.1<br><sub>38,35,28,34,33</sub> | 14.3<br><sub>11,15,13,9,4</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>5,4,2,4,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 5.1<br><sub>3,10,3,4,2</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>1,1,3,1,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.3 | 2.1 | 23.4 |
| Ausar Thompson (DET) | 99% | 31.1<br><sub>38,31,26,36,29</sub> | 11.5<br><sub>18,6,12,11,10</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 7.9<br><sub>11,10,6,7,3</sub> | 8.5<br><sub>o 43% · u 57%</sub> | 5.4<br><sub>5,7,4,7,6</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.9 | 1.4 | 2.0 | 24.7 |
| Duncan Robinson (DET) | 98% | 28.9<br><sub>-,-,-,-,21</sub> | 14.0<br><sub>-,-,-,-,6</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>-,-,-,-,2</sub> |  | 2.3<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 2.6<br><sub>-,-,-,-,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.2 | 1.1 | 18.5 |
| John Collins (DET) | 99% | 27.7<br><sub>22,26,25,24,30</sub> | 12.8<br><sub>18,12,12,5,33</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 6.0<br><sub>6,4,8,3,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>0,0,1,1,1</sub> |  | 1.4<br><sub>4,2,1,0,6</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.8 | 1.0 | 1.6 | 19.9 |
| Isaiah Joe (DET) | 98% | 25.3<br><sub>26,30,27,33,31</sub> | 13.7<br><sub>19,21,22,23,18</sub> |  | 2.9<br><sub>2,4,1,2,8</sub> |  | 2.3<br><sub>3,0,3,4,10</sub> |  | 2.6<br><sub>3,5,5,4,4</sub> |  | 1.0 | 0.3 | 1.0 | 18.8 |
| Javonte Green (DET) | 98% | 22.6<br><sub>18,27,28,18,20</sub> | 8.5<br><sub>6,6,10,9,14</sub> |  | 3.6<br><sub>3,2,11,1,3</sub> |  | 0.8<br><sub>1,1,0,0,1</sub> |  | 1.3<br><sub>2,2,1,1,2</sub> |  | 1.4 | 0.4 | 0.6 | 12.9 |
| Ronald Holland II (DET) | 98% | 20.6<br><sub>10,17,20,20,22</sub> | 7.7<br><sub>2,13,7,16,3</sub> |  | 4.4<br><sub>4,3,7,3,2</sub> |  | 1.6<br><sub>0,1,1,0,6</sub> |  | 0.8<br><sub>0,2,1,2,0</sub> |  | 0.9 | 0.6 | 1.1 | 13.8 |
| Elijah Harkless (DET) | 71% | 16.0<br><sub>-,14,27,12,16</sub> | 5.6<br><sub>-,7,14,0,3</sub> |  | 2.2<br><sub>-,1,4,2,3</sub> |  | 3.9<br><sub>-,2,8,5,6</sub> |  | 0.5<br><sub>-,2,2,0,1</sub> |  | 0.7 | 0.2 | 0.8 | 11.6 |
| Chaz Lanier (DET) | 66% | 15.0<br><sub>-,7,13,-,20</sub> | 5.2<br><sub>-,2,3,-,11</sub> |  | 1.2<br><sub>-,2,1,-,0</sub> |  | 0.8<br><sub>-,0,1,-,1</sub> |  | 0.8<br><sub>-,0,1,-,3</sub> |  | 0.3 | 0.1 | 0.1 | 7.3 |
| Tolu Smith (DET) | 52% | 13.1<br><sub>-,-,-,7,18</sub> | 5.3<br><sub>-,-,-,0,10</sub> |  | 4.6<br><sub>-,-,-,3,8</sub> |  | 0.8<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.8 | 0.7 | 10.6 |
| Cedric Coward (MEM) | 99% | 30.3<br><sub>30,30,26,28,31</sub> | 16.6<br><sub>23,16,14,22,16</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 7.7<br><sub>7,9,10,3,13</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>2,3,1,3,4</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>4,0,0,2,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.6 | 2.2 | 27.3 |
| Ty Jerome (MEM) | 99% | 28.7<br><sub>27,29,25,27,27</sub> | 20.8<br><sub>18,29,17,18,11</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>4,4,5,1,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 4.6<br><sub>6,3,7,3,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>3,7,1,2,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.2 | 2.7 | 28.7 |
| Jaylen Wells (MEM) | 99% | 27.6<br><sub>25,20,27,25,27</sub> | 12.0<br><sub>8,8,19,10,13</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 3.5<br><sub>1,2,6,3,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>0,0,1,2,1</sub> |  | 1.7<br><sub>0,2,3,1,3</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.2 | 0.9 | 16.8 |
| Kris Murray (MEM) | 96% | 26.9<br><sub>12,32,32,29,33</sub> | 6.7<br><sub>7,9,8,6,15</sub> | 7.5 · –<br><sub>o 44% · u 56%</sub> | 3.7<br><sub>0,3,4,6,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>0,1,3,2,3</sub> |  | 0.6<br><sub>1,1,0,0,1</sub> |  | 1.1 | 0.6 | 0.8 | 11.8 |
| Cam Spencer (MEM) | 99% | 26.0<br><sub>30,21,24,28,26</sub> | 11.4<br><sub>9,24,16,16,6</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>5,1,0,6,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 5.5<br><sub>5,5,4,4,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>0,3,2,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.2 | 1.8 | 19.8 |
| Taylor Hendricks (MEM) | 96% | 23.4<br><sub>27,24,25,20,23</sub> | 9.4<br><sub>5,3,5,7,14</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>7,4,0,3,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.0<br><sub>2,1,1,0,0</sub> |  | 1.1<br><sub>0,1,0,1,3</sub> |  | 0.9 | 0.6 | 1.2 | 15.0 |
| Javon Small (MEM) | 98% | 19.9<br><sub>-,19,17,17,15</sub> | 8.4<br><sub>-,3,8,19,2</sub> |  | 2.8<br><sub>-,3,2,1,1</sub> |  | 3.4<br><sub>-,5,1,2,2</sub> |  | 1.1<br><sub>-,0,2,3,0</sub> |  | 0.7 | 0.2 | 1.4 | 14.6 |
| Isaiah Stewart (MEM) | 99% | 19.1<br><sub>21,21,14,-,19</sub> | 9.0<br><sub>10,11,10,-,14</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>2,4,3,-,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.8<br><sub>1,0,1,-,0</sub> |  | 0.6<br><sub>0,1,2,-,2</sub> |  | 0.3 | 1.1 | 1.2 | 13.9 |
| Olivier-Maxence Prosper (MEM) | 91% | 17.4<br><sub>23,19,19,18,7</sub> | 8.0<br><sub>7,6,9,5,0</sub> |  | 3.4<br><sub>6,3,4,3,2</sub> |  | 0.7<br><sub>0,0,2,0,0</sub> |  | 0.7<br><sub>0,0,1,1,0</sub> |  | 0.7 | 0.2 | 0.8 | 12.2 |
| Jahmai Mashack (MEM) | 64% | 14.8<br><sub>22,-,4,-,19</sub> | 3.5<br><sub>0,-,0,-,3</sub> |  | 1.8<br><sub>2,-,0,-,2</sub> |  | 1.6<br><sub>1,-,0,-,2</sub> |  | 0.2<br><sub>0,-,0,-,0</sub> |  | 0.7 | 0.3 | 0.9 | 7.0 |
| Lawson Lovering (MEM) | 63% | 12.4<br><sub>-,-,-,20,13</sub> | 3.2<br><sub>-,-,-,2,1</sub> |  | 2.9<br><sub>-,-,-,3,2</sub> |  | 0.6<br><sub>-,-,-,1,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.3 | 0.8 | 6.6 |
| Quinten Post (MEM) | 67% | 11.0<br><sub>-,3,14,14,-</sub> | 4.3<br><sub>-,0,0,4,-</sub> |  | 2.4<br><sub>-,0,4,5,-</sub> |  | 0.4<br><sub>-,0,0,2,-</sub> |  | 0.4<br><sub>-,0,0,1,-</sub> |  | 0.3 | 0.2 | 0.5 | 7.1 |
| Karim Lopez (MEM) | 52% | 7.3<br><sub>-,-,4,-,-</sub> | 2.5<br><sub>-,-,2,-,-</sub> |  | 1.4<br><sub>-,-,2,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.2 | 4.3 |

</details>


### DEN @ PHI
Out: Jaylen Brown (PHI), Ariel Hukporti (PHI), Dean Wade (PHI), Bryce Hopkins (DEN), Spencer Jones (DEN), Cam Whitmore (DEN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 114.8–114.3 | DEN 52% | 1.94 / 2.07 | PHI +1.5 | 228.5 | PHI +6.5 covers 66%; o226.5 55% |
| Expected (weighted by chance each plays) | 114.8–114.2 | DEN 52% | 1.93 / 2.08 | PHI +1.5 | 228.5 | PHI +6.5 covers 66%; o226.5 55% |
| if Christian Braun plays | 115.0–114.3 | DEN 52% | 1.92 / 2.09 | PHI +1.5 | 229.5 | PHI +6.5 covers 66%; o226.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Christian Braun (DEN) | Questionable | 55% | 32.6 | 12.5 | 4.8 | 2.5 | 1.4 | 1.1 | 0.4 | 1.0 | 19.8 | full tables below |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 38.6<br><sub>45,36,35,34,-</sub> | 26.1<br><sub>45,20,36,18,-</sub> | 23.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>5,2,5,3,-</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.9<br><sub>7,3,1,4,-</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 3.0<br><sub>6,2,3,0,-</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.7 | 2.5 | 36.8 |
| Nikola Jokic | 99% | 38.5<br><sub>42,33,36,39,36</sub> | 26.5<br><sub>37,18,17,24,28</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 12.6<br><sub>18,11,9,8,18</sub> | 11.5<br><sub>o 52% · u 48%</sub> | 10.2<br><sub>11,5,15,4,5</sub> | 8.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>1,1,2,1,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.8 | 3.4 | 49.2 |
| Cameron Johnson | 99% | 34.1<br><sub>36,34,28,27,36</sub> | 14.4<br><sub>16,17,14,10,18</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>2,5,2,3,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>5,3,3,3,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.2<br><sub>4,4,2,2,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.3 | 1.1 | 21.2 |
| Aaron Gordon | 99% | 32.0<br><sub>33,24,28,31,-</sub> | 13.6<br><sub>18,1,8,13,-</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>8,3,6,5,-</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>5,3,4,0,-</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>1,0,0,1,-</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.6 | 0.5 | 1.2 | 21.9 |
| Julian Strawther | 67% | 23.9<br><sub>-,-,15,17,28</sub> | 10.3<br><sub>-,-,5,12,16</sub> |  | 2.8<br><sub>-,-,3,1,1</sub> |  | 1.7<br><sub>-,-,2,2,4</sub> |  | 1.6<br><sub>-,-,1,1,4</sub> |  | 0.6 | 0.2 | 1.0 | 14.9 |
| DeMar DeRozan | 96% | 23.6<br><sub>18,17,22,21,-</sub> | 11.0<br><sub>4,9,10,6,-</sub> |  | 2.5<br><sub>0,5,2,2,-</sub> |  | 2.6<br><sub>1,1,0,2,-</sub> |  | 0.3<br><sub>0,0,0,0,-</sub> |  | 0.7 | 0.3 | 1.1 | 16.1 |
| Trevon Brazile | 99% | 21.3<br><sub>15,12,4,8,28</sub> | 5.7<br><sub>8,0,0,2,7</sub> |  | 5.3<br><sub>0,3,0,4,11</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>2,0,0,0,1</sub> |  | 0.5 | 0.7 | 0.7 | 11.7 |
| Marvin Bagley III | 99% | 20.4<br><sub>11,12,12,9,27</sub> | 8.4<br><sub>2,9,6,7,5</sub> |  | 6.2<br><sub>2,3,5,3,7</sub> |  | 1.0<br><sub>0,0,1,1,1</sub> |  | 0.4<br><sub>0,1,0,1,0</sub> |  | 0.5 | 0.7 | 0.9 | 15.6 |
| Ryan Nembhard | 64% | 20.0<br><sub>-,-,10,11,35</sub> | 6.7<br><sub>-,-,2,2,9</sub> |  | 2.4<br><sub>-,-,0,1,3</sub> |  | 3.8<br><sub>-,-,3,2,8</sub> |  | 0.4<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.3 | 1.4 | 12.9 |
| Tyus Jones | 67% | 13.3<br><sub>8,12,-,-,11</sub> | 3.1<br><sub>0,2,-,-,2</sub> |  | 1.2<br><sub>0,2,-,-,0</sub> |  | 2.1<br><sub>1,1,-,-,3</sub> |  | 0.3<br><sub>0,0,-,-,0</sub> |  | 0.5 | 0.1 | 0.6 | 6.4 |
| Alpha Diallo | 48% | 9.7<br><sub>-,3,-,-,9</sub> | 3.0<br><sub>-,2,-,-,2</sub> |  | 1.3<br><sub>-,1,-,-,0</sub> |  | 0.5<br><sub>-,1,-,-,0</sub> |  | 0.2<br><sub>-,0,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.8 |
| Zeke Nnaji | 48% | 9.3<br><sub>-,3,-,-,3</sub> | 2.8<br><sub>-,1,-,-,0</sub> |  | 1.9<br><sub>-,1,-,-,0</sub> |  | 0.5<br><sub>-,0,-,-,1</sub> |  | 0.1<br><sub>-,0,-,-,0</sub> |  | 0.4 | 0.5 | 0.4 | 5.2 |

</details>

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 91% | 37.1<br><sub>36,35,37,29,26</sub> | 23.4<br><sub>17,22,30,14,17</sub> | 27.5 · –<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>4,2,4,1,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 6.2<br><sub>4,5,6,6,7</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>0,2,3,0,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.3 | 0.5 | 2.2 | 33.2 |
| VJ Edgecombe | 98% | 36.1<br><sub>38,35,36,32,31</sub> | 14.6<br><sub>16,12,18,9,14</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>3,7,6,5,4</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 4.8<br><sub>6,7,5,7,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>1,1,2,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.4 | 0.5 | 1.4 | 25.4 |
| LeBron James | 99% | 33.8<br><sub>35,30,35,27,-</sub> | 18.6<br><sub>21,23,25,21,-</sub> |  | 6.8<br><sub>6,6,10,7,-</sub> |  | 6.9<br><sub>6,3,12,6,-</sub> |  | 1.5<br><sub>0,4,4,3,-</sub> |  | 1.1 | 0.6 | 2.5 | 32.3 |
| Joel Embiid | 99% | 33.3<br><sub>34,-,-,28,-</sub> | 23.4<br><sub>26,-,-,14,-</sub> |  | 9.1<br><sub>17,-,-,11,-</sub> |  | 4.7<br><sub>9,-,-,3,-</sub> |  | 0.9<br><sub>0,-,-,1,-</sub> |  | 0.8 | 1.0 | 2.7 | 37.2 |
| Kentavious Caldwell-Pope | 99% | 25.5<br><sub>35,17,28,21,25</sub> | 6.3<br><sub>11,2,5,8,14</sub> |  | 2.6<br><sub>1,3,1,0,2</sub> |  | 2.0<br><sub>2,1,3,1,4</sub> |  | 0.9<br><sub>3,0,1,2,2</sub> |  | 0.9 | 0.3 | 0.6 | 10.9 |
| Anfernee Simons | 99% | 22.9<br><sub>26,18,15,25,18</sub> | 10.2<br><sub>18,3,6,19,9</sub> |  | 1.9<br><sub>0,0,1,2,1</sub> |  | 1.6<br><sub>1,0,1,3,0</sub> |  | 1.9<br><sub>4,0,2,5,3</sub> |  | 0.5 | 0.1 | 0.8 | 13.7 |
| Jabari Walker | 96% | 19.5<br><sub>20,20,17,23,23</sub> | 7.9<br><sub>9,10,7,4,6</sub> |  | 5.1<br><sub>7,5,2,4,5</sub> |  | 1.1<br><sub>4,2,1,1,0</sub> |  | 0.7<br><sub>0,0,1,1,0</sub> |  | 0.6 | 0.2 | 0.6 | 14.1 |
| Adem Bona | 98% | 15.6<br><sub>-,5,13,14,27</sub> | 3.7<br><sub>-,4,0,0,8</sub> |  | 4.2<br><sub>-,2,6,3,7</sub> |  | 0.6<br><sub>-,0,0,0,2</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.8 | 8.5 |
| Dominick Barlow | 67% | 15.5<br><sub>11,16,16,18,-</sub> | 5.7<br><sub>12,6,9,12,-</sub> |  | 3.7<br><sub>4,2,8,8,-</sub> |  | 0.7<br><sub>1,0,0,1,-</sub> |  | 0.1<br><sub>1,0,0,0,-</sub> |  | 0.6 | 0.6 | 0.5 | 10.1 |
| Rayan Rupert | 48% | 14.2<br><sub>-,-,-,-,27</sub> | 5.2<br><sub>-,-,-,-,10</sub> |  | 2.9<br><sub>-,-,-,-,7</sub> |  | 1.0<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,1</sub> |  | 0.8 | 0.1 | 0.7 | 9.0 |
| Labaron Philon Jr. | 72% | 12.2<br><sub>6,3,-,11,21</sub> | 4.7<br><sub>2,2,-,3,8</sub> |  | 1.4<br><sub>0,1,-,0,2</sub> |  | 1.2<br><sub>0,1,-,2,2</sub> |  | 0.5<br><sub>0,0,-,1,0</sub> |  | 0.3 | 0.1 | 0.5 | 7.3 |
| Justin Edwards | 63% | 9.8<br><sub>-,3,-,7,12</sub> | 3.9<br><sub>-,5,-,3,3</sub> |  | 1.3<br><sub>-,1,-,1,2</sub> |  | 0.6<br><sub>-,0,-,0,0</sub> |  | 0.4<br><sub>-,1,-,1,0</sub> |  | 0.4 | 0.1 | 0.3 | 5.8 |
| Tacko Fall | 58% | 8.8<br><sub>-,-,-,4,14</sub> | 2.5<br><sub>-,-,-,4,2</sub> |  | 2.4<br><sub>-,-,-,1,2</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.2 | 0.6 | 0.4 | 5.3 |
| Caleb Love | 52% | 8.7<br><sub>-,-,-,-,16</sub> | 3.3<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.2 |

</details>

<details><summary>if Christian Braun plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic (DEN) | 99% | 37.6<br><sub>42,33,36,39,36</sub> | 25.7<br><sub>37,18,17,24,28</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 12.4<br><sub>18,11,9,8,18</sub> | 11.5<br><sub>o 52% · u 48%</sub> | 10.1<br><sub>11,5,15,4,5</sub> | 8.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>1,1,2,1,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.8 | 3.3 | 48.2 |
| Jamal Murray (DEN) | 99% | 37.3<br><sub>45,36,35,34,-</sub> | 24.7<br><sub>45,20,36,18,-</sub> | 23.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>5,2,5,3,-</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.7<br><sub>7,3,1,4,-</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>6,2,3,0,-</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.6 | 2.4 | 35.1 |
| Christian Braun (DEN) | 100% | 32.6<br><sub>38,29,32,31,-</sub> | 12.5<br><sub>21,15,20,11,-</sub> | 11.5 · – | 4.8<br><sub>8,2,8,5,-</sub> | 4.5 | 2.5<br><sub>3,4,3,4,-</sub> | 2.5 | 1.4<br><sub>3,3,2,1,-</sub> | 1.5 | 1.1 | 0.4 | 1.0 | 19.8 |
| Cameron Johnson (DEN) | 99% | 31.6<br><sub>36,34,28,27,36</sub> | 13.3<br><sub>16,17,14,10,18</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>2,5,2,3,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>5,3,3,3,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>4,4,2,2,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.9 | 0.3 | 1.0 | 19.7 |
| Aaron Gordon (DEN) | 99% | 29.7<br><sub>33,24,28,31,-</sub> | 12.6<br><sub>18,1,8,13,-</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>8,3,6,5,-</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>5,3,4,0,-</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1<br><sub>1,0,0,1,-</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.6 | 0.4 | 1.1 | 20.4 |
| DeMar DeRozan (DEN) | 96% | 19.9<br><sub>18,17,22,21,-</sub> | 9.3<br><sub>4,9,10,6,-</sub> |  | 2.0<br><sub>0,5,2,2,-</sub> |  | 2.2<br><sub>1,1,0,2,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.2 | 1.0 | 13.5 |
| Julian Strawther (DEN) | 67% | 18.8<br><sub>-,-,15,17,28</sub> | 8.2<br><sub>-,-,5,12,16</sub> |  | 2.2<br><sub>-,-,3,1,1</sub> |  | 1.4<br><sub>-,-,2,2,4</sub> |  | 1.1<br><sub>-,-,1,1,4</sub> |  | 0.5 | 0.2 | 0.8 | 11.8 |
| Marvin Bagley III (DEN) | 99% | 16.5<br><sub>11,12,12,9,27</sub> | 7.3<br><sub>2,9,6,7,5</sub> |  | 5.1<br><sub>2,3,5,3,7</sub> |  | 0.8<br><sub>0,0,1,1,1</sub> |  | 0.3<br><sub>0,1,0,1,0</sub> |  | 0.4 | 0.6 | 0.8 | 13.2 |
| Trevon Brazile (DEN) | 99% | 16.4<br><sub>15,12,4,8,28</sub> | 4.5<br><sub>8,0,0,2,7</sub> |  | 4.2<br><sub>0,3,0,4,11</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>2,0,0,0,1</sub> |  | 0.4 | 0.6 | 0.5 | 9.2 |
| Ryan Nembhard (DEN) | 64% | 13.7<br><sub>-,-,10,11,35</sub> | 4.6<br><sub>-,-,2,2,9</sub> |  | 1.7<br><sub>-,-,0,1,3</sub> |  | 2.6<br><sub>-,-,3,2,8</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.2 | 1.0 | 8.9 |
| Tyus Jones (DEN) | 67% | 9.1<br><sub>8,12,-,-,11</sub> | 2.2<br><sub>0,2,-,-,2</sub> |  | 0.8<br><sub>0,2,-,-,0</sub> |  | 1.6<br><sub>1,1,-,-,3</sub> |  | 0.1<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.5 |
| Alpha Diallo (DEN) | 48% | 7.0<br><sub>-,3,-,-,9</sub> | 2.4<br><sub>-,2,-,-,2</sub> |  | 1.0<br><sub>-,1,-,-,0</sub> |  | 0.5<br><sub>-,1,-,-,0</sub> |  | 0.1<br><sub>-,0,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 3.8 |
| Zeke Nnaji (DEN) | 48% | 6.9<br><sub>-,3,-,-,3</sub> | 2.2<br><sub>-,1,-,-,0</sub> |  | 1.5<br><sub>-,1,-,-,0</sub> |  | 0.4<br><sub>-,0,-,-,1</sub> |  | 0.1<br><sub>-,0,-,-,0</sub> |  | 0.2 | 0.3 | 0.3 | 4.1 |
| Tyrese Maxey (PHI) | 91% | 37.2<br><sub>36,35,37,29,26</sub> | 23.4<br><sub>17,22,30,14,17</sub> | 27.5 · –<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>4,2,4,1,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 6.3<br><sub>4,5,6,6,7</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>0,2,3,0,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.3 | 0.5 | 2.1 | 33.2 |
| VJ Edgecombe (PHI) | 98% | 36.1<br><sub>38,35,36,32,31</sub> | 14.6<br><sub>16,12,18,9,14</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>3,7,6,5,4</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 4.8<br><sub>6,7,5,7,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>1,1,2,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.4 | 0.4 | 1.4 | 25.4 |
| LeBron James (PHI) | 99% | 33.8<br><sub>35,30,35,27,-</sub> | 18.6<br><sub>21,23,25,21,-</sub> |  | 6.9<br><sub>6,6,10,7,-</sub> |  | 6.9<br><sub>6,3,12,6,-</sub> |  | 1.5<br><sub>0,4,4,3,-</sub> |  | 1.1 | 0.5 | 2.5 | 32.4 |
| Joel Embiid (PHI) | 99% | 33.3<br><sub>34,-,-,28,-</sub> | 23.2<br><sub>26,-,-,14,-</sub> |  | 9.1<br><sub>17,-,-,11,-</sub> |  | 4.7<br><sub>9,-,-,3,-</sub> |  | 0.9<br><sub>0,-,-,1,-</sub> |  | 0.8 | 1.0 | 2.7 | 37.1 |
| Kentavious Caldwell-Pope (PHI) | 99% | 25.4<br><sub>35,17,28,21,25</sub> | 6.4<br><sub>11,2,5,8,14</sub> |  | 2.5<br><sub>1,3,1,0,2</sub> |  | 2.0<br><sub>2,1,3,1,4</sub> |  | 0.9<br><sub>3,0,1,2,2</sub> |  | 0.9 | 0.3 | 0.6 | 10.9 |
| Anfernee Simons (PHI) | 99% | 22.8<br><sub>26,18,15,25,18</sub> | 10.1<br><sub>18,3,6,19,9</sub> |  | 1.9<br><sub>0,0,1,2,1</sub> |  | 1.6<br><sub>1,0,1,3,0</sub> |  | 1.9<br><sub>4,0,2,5,3</sub> |  | 0.5 | 0.1 | 0.8 | 13.7 |
| Jabari Walker (PHI) | 96% | 19.5<br><sub>20,20,17,23,23</sub> | 7.9<br><sub>9,10,7,4,6</sub> |  | 5.1<br><sub>7,5,2,4,5</sub> |  | 1.1<br><sub>4,2,1,1,0</sub> |  | 0.7<br><sub>0,0,1,1,0</sub> |  | 0.6 | 0.2 | 0.6 | 14.2 |
| Dominick Barlow (PHI) | 67% | 15.5<br><sub>11,16,16,18,-</sub> | 5.6<br><sub>12,6,9,12,-</sub> |  | 3.7<br><sub>4,2,8,8,-</sub> |  | 0.8<br><sub>1,0,0,1,-</sub> |  | 0.1<br><sub>1,0,0,0,-</sub> |  | 0.6 | 0.6 | 0.5 | 10.1 |
| Adem Bona (PHI) | 98% | 15.5<br><sub>-,5,13,14,27</sub> | 3.8<br><sub>-,4,0,0,8</sub> |  | 4.1<br><sub>-,2,6,3,7</sub> |  | 0.6<br><sub>-,0,0,0,2</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.8 | 8.5 |
| Rayan Rupert (PHI) | 48% | 14.2<br><sub>-,-,-,-,27</sub> | 5.1<br><sub>-,-,-,-,10</sub> |  | 2.8<br><sub>-,-,-,-,7</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,1</sub> |  | 0.8 | 0.1 | 0.7 | 8.8 |
| Labaron Philon Jr. (PHI) | 72% | 12.3<br><sub>6,3,-,11,21</sub> | 4.8<br><sub>2,2,-,3,8</sub> |  | 1.4<br><sub>0,1,-,0,2</sub> |  | 1.3<br><sub>0,1,-,2,2</sub> |  | 0.5<br><sub>0,0,-,1,0</sub> |  | 0.3 | 0.1 | 0.6 | 7.4 |
| Justin Edwards (PHI) | 63% | 9.8<br><sub>-,3,-,7,12</sub> | 3.9<br><sub>-,5,-,3,3</sub> |  | 1.4<br><sub>-,1,-,1,2</sub> |  | 0.6<br><sub>-,0,-,0,0</sub> |  | 0.4<br><sub>-,1,-,1,0</sub> |  | 0.4 | 0.1 | 0.3 | 5.8 |
| Tacko Fall (PHI) | 58% | 8.9<br><sub>-,-,-,4,14</sub> | 2.6<br><sub>-,-,-,4,2</sub> |  | 2.4<br><sub>-,-,-,1,2</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.2 | 0.6 | 0.4 | 5.3 |
| Caleb Love (PHI) | 52% | 8.6<br><sub>-,-,-,-,16</sub> | 3.3<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.1 |

</details>


### CHA @ BOS
Out: Devin Carter (BOS), PJ Hall (CHA), Kon Knueppel (CHA), Dennis Schroder (CHA)

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 31.7<br><sub>39,38,35,38,29</sub> | 16.2<br><sub>12,24,18,27,16</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 7.1<br><sub>10,6,8,4,10</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>3,3,2,2,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.0<br><sub>2,3,2,1,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.6 | 2.0 | 25.9 |
| Brandon Miller | 99% | 30.7<br><sub>33,35,34,33,32</sub> | 17.8<br><sub>19,20,35,4,24</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>8,3,3,1,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.9<br><sub>3,5,1,3,6</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>5,4,4,0,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.5 | 2.3 | 24.9 |
| Moussa Diabate | 84% | 28.7<br><sub>30,35,38,-,30</sub> | 8.2<br><sub>21,10,14,-,7</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 9.3<br><sub>15,10,14,-,7</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>2,3,2,-,6</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.9 | 0.8 | 1.4 | 19.8 |
| Grayson Allen | 98% | 25.3<br><sub>-,-,-,26,26</sub> | 11.9<br><sub>-,-,-,16,11</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>-,-,-,1,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.8<br><sub>-,-,-,2,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>-,-,-,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.8 | 0.3 | 1.5 | 17.4 |
| Coby White | 98% | 25.1<br><sub>26,28,25,31,31</sub> | 15.5<br><sub>11,21,11,37,32</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>4,3,5,3,2</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 3.6<br><sub>9,2,6,4,2</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 1.9<br><sub>0,5,0,5,7</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.6 | 0.2 | 2.3 | 22.1 |
| Sion James | 99% | 22.0<br><sub>32,28,26,23,17</sub> | 5.2<br><sub>9,5,5,2,1</sub> |  | 3.2<br><sub>1,4,5,2,2</sub> |  | 2.1<br><sub>2,4,2,4,0</sub> |  | 0.7<br><sub>1,1,1,0,0</sub> |  | 0.6 | 0.1 | 0.7 | 10.5 |
| Grant Williams | 91% | 19.8<br><sub>-,-,15,22,23</sub> | 7.0<br><sub>-,-,0,7,9</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>-,-,1,4,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.2<br><sub>-,-,0,1,0</sub> |  | 1.0<br><sub>-,-,0,2,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.5 | 0.4 | 0.8 | 11.5 |
| Christian Anderson | 96% | 18.7<br><sub>21,25,28,17,23</sub> | 6.9<br><sub>4,25,15,5,7</sub> |  | 1.9<br><sub>1,2,1,2,3</sub> |  | 2.8<br><sub>2,3,4,8,6</sub> |  | 1.0<br><sub>0,6,3,1,1</sub> |  | 0.5 | 0.2 | 1.4 | 11.7 |
| Ryan Kalkbrenner | 99% | 17.2<br><sub>17,9,-,26,18</sub> | 4.6<br><sub>6,0,-,8,6</sub> |  | 4.2<br><sub>6,2,-,6,5</sub> |  | 0.9<br><sub>0,0,-,1,3</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.8 | 0.7 | 9.8 |
| Royce O'Neale | 76% | 14.0<br><sub>21,13,23,7,-</sub> | 4.0<br><sub>9,0,0,0,-</sub> |  | 2.3<br><sub>1,1,6,2,-</sub> |  | 0.8<br><sub>0,1,2,0,-</sub> |  | 0.6<br><sub>3,0,0,0,-</sub> |  | 0.4 | 0.2 | 0.5 | 7.0 |
| Tidjane Salaun | 83% | 11.2<br><sub>13,17,8,-,11</sub> | 3.9<br><sub>4,0,4,-,2</sub> |  | 2.7<br><sub>2,5,1,-,6</sub> |  | 0.4<br><sub>1,1,0,-,0</sub> |  | 0.4<br><sub>0,0,1,-,0</sub> |  | 0.3 | 0.2 | 0.5 | 7.0 |
| Hannes Steinbach | 58% | 8.5<br><sub>-,4,8,17,-</sub> | 2.9<br><sub>-,3,3,10,-</sub> |  | 2.6<br><sub>-,1,3,10,-</sub> |  | 0.4<br><sub>-,0,1,2,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Liam McNeeley | 48% | 7.1<br><sub>7,9,-,-,-</sub> | 2.8<br><sub>2,3,-,-,-</sub> |  | 1.3<br><sub>1,2,-,-,-</sub> |  | 0.5<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,1,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.5 |

</details>

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 33.5<br><sub>38,37,38,31,33</sub> | 25.7<br><sub>27,41,20,23,22</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>10,6,9,7,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 6.2<br><sub>6,8,5,7,10</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>4,6,1,1,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.5 | 2.8 | 39.2 |
| Derrick White | 91% | 29.5<br><sub>32,30,31,27,28</sub> | 13.0<br><sub>14,6,13,14,12</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>3,7,3,5,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 4.4<br><sub>5,5,0,5,8</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>2,2,2,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.7 | 1.2 | 20.8 |
| Paul George | 76% | 28.9<br><sub>-,33,29,26,-</sub> | 16.7<br><sub>-,28,8,12,-</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>-,4,3,3,-</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>-,9,1,4,-</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>-,6,2,1,-</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.6 | 0.4 | 2.0 | 24.4 |
| Payton Pritchard | 99% | 27.8<br><sub>28,28,35,27,27</sub> | 13.5<br><sub>5,14,10,9,17</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>1,4,3,2,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 4.0<br><sub>4,2,4,9,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>1,4,2,3,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.6 | 0.1 | 1.1 | 20.7 |
| Neemias Queta | 99% | 23.8<br><sub>30,25,33,21,21</sub> | 10.6<br><sub>6,21,11,12,12</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 7.3<br><sub>10,5,22,6,5</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>4,2,3,0,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.3 | 19.8 |
| Sam Hauser | 99% | 20.0<br><sub>22,22,25,27,14</sub> | 7.2<br><sub>3,4,8,8,6</sub> |  | 2.8<br><sub>1,3,2,5,3</sub> |  | 1.1<br><sub>2,1,0,1,2</sub> |  | 1.3<br><sub>1,1,2,2,2</sub> |  | 0.4 | 0.2 | 0.3 | 11.0 |
| Baylor Scheierman | 99% | 17.4<br><sub>15,19,12,18,21</sub> | 6.1<br><sub>3,8,3,10,19</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>4,4,3,2,6</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.3<br><sub>1,1,0,1,3</sub> |  | 0.9<br><sub>1,2,1,2,3</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.7 | 0.1 | 0.6 | 10.6 |
| Hugo Gonzalez | 98% | 16.9<br><sub>22,9,16,17,30</sub> | 4.8<br><sub>6,0,9,0,6</sub> |  | 3.3<br><sub>2,5,3,0,7</sub> |  | 0.8<br><sub>0,0,1,1,4</sub> |  | 0.5<br><sub>2,0,1,0,1</sub> |  | 0.6 | 0.4 | 0.6 | 8.9 |
| Mitchell Robinson | 99% | 16.7<br><sub>-,-,-,-,20</sub> | 4.8<br><sub>-,-,-,-,5</sub> |  | 5.4<br><sub>-,-,-,-,8</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.9 | 0.6 | 10.9 |
| Luka Garza | 99% | 12.4<br><sub>17,18,15,15,7</sub> | 5.3<br><sub>10,7,4,6,2</sub> |  | 2.5<br><sub>5,4,2,0,1</sub> |  | 0.9<br><sub>0,0,0,0,0</sub> |  | 0.5<br><sub>0,1,0,2,0</sub> |  | 0.3 | 0.3 | 0.5 | 8.8 |
| Jordan Walsh | 67% | 11.7<br><sub>9,5,-,-,17</sub> | 3.7<br><sub>2,0,-,-,17</sub> |  | 2.2<br><sub>0,2,-,-,3</sub> |  | 0.5<br><sub>0,1,-,-,0</sub> |  | 0.4<br><sub>0,0,-,-,2</sub> |  | 0.5 | 0.2 | 0.3 | 6.5 |
| Mike Conley | 58% | 11.5<br><sub>16,-,-,7,11</sub> | 4.0<br><sub>6,-,-,6,5</sub> |  | 1.3<br><sub>2,-,-,1,0</sub> |  | 1.8<br><sub>4,-,-,0,5</sub> |  | 0.5<br><sub>2,-,-,2,1</sub> |  | 0.6 | 0.1 | 0.4 | 7.1 |
| Ron Harper Jr. | 86% | 9.2<br><sub>6,8,6,12,11</sub> | 3.7<br><sub>5,2,0,5,2</sub> |  | 1.1<br><sub>1,0,1,1,0</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>1,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.3 | 5.3 |
| Chris Cenac Jr. | 58% | 7.1<br><sub>5,6,-,12,-</sub> | 2.3<br><sub>0,0,-,0,-</sub> |  | 1.9<br><sub>2,2,-,5,-</sub> |  | 0.4<br><sub>0,1,-,2,-</sub> |  | 0.1<br><sub>0,0,-,0,-</sub> |  | 0.2 | 0.1 | 0.5 | 4.6 |
| Amari Williams | 23% | 5.1<br><sub>-,-,-,-,-</sub> | 1.3<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 3.0 |

</details>


### ORL @ DAL
Out: Sergio de Larrea (DAL), Dereck Lively II (DAL), Marcus Sasser (DAL), Paolo Banchero (ORL), Colin Castleton (ORL), Jonathan Isaac (ORL), Noah Penda (ORL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 114.6–113.3 | ORL 53% | 1.87 / 2.15 | DAL +1.5 | 227.5 | DAL -1.5 covers 43%; o218.5 69% |
| Expected (weighted by chance each plays) | 114.5–113.5 | ORL 53% | 1.90 / 2.12 | DAL +1.5 | 227.5 | DAL -1.5 covers 44%; o218.5 69% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Caleb Martin (DAL) | Doubtful | 20% | 17.8 | 4.9 | 2.8 | 1.8 | 0.6 | 0.9 | 0.3 | 0.7 | 9.4 | small |

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Franz Wagner | 99% | 33.6<br><sub>36,32,38,30,37</sub> | 23.9<br><sub>35,16,20,23,31</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 6.2<br><sub>5,8,9,4,6</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 6.6<br><sub>7,6,6,6,7</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 1.3<br><sub>2,0,0,1,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.2 | 0.4 | 2.8 | 36.7 |
| Desmond Bane | 99% | 32.1<br><sub>31,33,34,29,34</sub> | 18.7<br><sub>21,17,21,7,27</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>2,1,1,3,6</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 3.4<br><sub>3,5,5,5,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>7,3,4,1,4</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.4 | 1.9 | 26.1 |
| Wendell Carter Jr. | 99% | 30.4<br><sub>35,26,38,27,38</sub> | 11.7<br><sub>8,9,9,17,11</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 8.0<br><sub>8,6,13,7,10</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>2,3,2,4,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8<br><sub>0,1,1,2,0</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.8 | 1.4 | 21.8 |
| Anthony Black | 99% | 28.1<br><sub>37,35,28,-,19</sub> | 13.0<br><sub>13,14,5,-,7</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>7,5,4,-,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>6,2,2,-,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>2,2,0,-,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.5 | 0.6 | 2.1 | 20.9 |
| Jalen Suggs | 98% | 27.8<br><sub>30,22,33,28,33</sub> | 11.6<br><sub>8,9,4,11,11</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>6,4,3,8,8</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.8<br><sub>2,2,5,11,6</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>2,0,0,2,3</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.6 | 0.5 | 2.5 | 20.7 |
| Tristan da Silva | 93% | 25.8<br><sub>24,27,33,27,29</sub> | 11.3<br><sub>6,18,16,22,9</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>1,3,3,4,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>2,0,1,2,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>2,4,4,6,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.2 | 1.0 | 16.5 |
| Kevin Porter Jr. | 48% | 20.8<br><sub>-,-,-,-,-</sub> | 10.9<br><sub>-,-,-,-,-</sub> |  | 3.6<br><sub>-,-,-,-,-</sub> |  | 4.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 1.3 | 0.3 | 1.9 | 19.2 |
| Goga Bitadze | 96% | 17.0<br><sub>15,15,13,33,25</sub> | 5.7<br><sub>4,1,2,4,4</sub> | 6.5 · –<br><sub>o 43% · u 57%</sub> | 5.9<br><sub>4,4,8,11,9</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 1.3<br><sub>1,1,1,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.2 | 0.8 | 12.8 |
| Nikola Vucevic | 71% | 14.9<br><sub>23,17,-,26,19</sub> | 6.0<br><sub>15,5,-,15,3</sub> |  | 4.4<br><sub>8,3,-,9,5</sub> |  | 1.6<br><sub>1,3,-,2,1</sub> |  | 0.6<br><sub>3,1,-,1,1</sub> |  | 0.3 | 0.4 | 0.6 | 12.0 |
| Jevon Carter | 96% | 11.0<br><sub>10,14,19,26,6</sub> | 4.3<br><sub>3,3,9,17,5</sub> |  | 1.2<br><sub>0,2,0,5,1</sub> |  | 1.3<br><sub>0,2,0,3,2</sub> |  | 0.6<br><sub>1,1,3,5,1</sub> |  | 0.5 | 0.1 | 0.4 | 6.7 |
| Jase Richardson | 58% | 7.2<br><sub>-,6,1,4,-</sub> | 2.7<br><sub>-,2,0,0,-</sub> |  | 0.8<br><sub>-,1,0,0,-</sub> |  | 0.8<br><sub>-,1,0,0,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |
| Jamal Cain | 66% | 7.1<br><sub>-,9,1,6,-</sub> | 2.8<br><sub>-,2,0,0,-</sub> |  | 1.4<br><sub>-,1,0,1,-</sub> |  | 0.3<br><sub>-,0,0,0,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.5 |
| Alex Morales | 58% | 6.2<br><sub>-,5,1,4,-</sub> | 1.8<br><sub>-,0,0,0,-</sub> |  | 1.1<br><sub>-,1,0,0,-</sub> |  | 0.5<br><sub>-,2,0,0,-</sub> |  | 0.1<br><sub>-,0,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.4 |

</details>

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 35.7<br><sub>36,31,31,42,31</sub> | 25.3<br><sub>22,28,24,34,17</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>6,3,6,7,7</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>8,4,12,8,5</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>3,3,1,1,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.7 | 1.1 | 2.9 | 38.3 |
| Kyrie Irving | 99% | 33.9<br><sub>35,27,34,-,29</sub> | 21.6<br><sub>25,16,11,-,15</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>6,1,5,-,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>4,8,6,-,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>3,4,1,-,1</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.5 | 1.9 | 30.2 |
| P.J. Washington | 99% | 29.1<br><sub>-,-,25,25,21</sub> | 12.2<br><sub>-,-,14,7,11</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 6.1<br><sub>-,-,6,6,7</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>-,-,0,1,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.6<br><sub>-,-,1,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.9 | 1.3 | 19.8 |
| Naji Marshall | 98% | 25.5<br><sub>14,25,22,31,20</sub> | 11.5<br><sub>4,6,14,14,9</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>3,0,1,2,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>1,4,2,5,0</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.9<br><sub>0,1,1,2,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.2 | 0.1 | 1.4 | 17.6 |
| Zaccharie Risacher | 98% | 25.0<br><sub>29,28,21,31,25</sub> | 8.7<br><sub>11,15,12,10,3</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>7,8,6,6,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>1,2,1,1,1</sub> |  | 1.0<br><sub>1,0,1,1,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.9 | 0.8 | 1.0 | 14.7 |
| Daniel Gafford | 99% | 23.4<br><sub>31,28,27,21,18</sub> | 9.1<br><sub>10,10,13,8,2</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 6.2<br><sub>10,4,6,8,1</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>3,4,3,1,3</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.5 | 1.1 | 17.0 |
| Morez Johnson Jr. | 99% | 20.1<br><sub>17,20,19,26,23</sub> | 7.0<br><sub>9,7,9,4,8</sub> |  | 4.1<br><sub>7,6,10,4,4</sub> |  | 1.7<br><sub>2,2,1,4,2</sub> |  | 0.4<br><sub>1,1,1,0,0</sub> |  | 0.6 | 0.2 | 1.1 | 12.8 |
| Walter Clayton Jr. | 98% | 17.9<br><sub>25,21,14,18,18</sub> | 6.1<br><sub>16,9,5,9,2</sub> |  | 2.4<br><sub>5,0,2,0,2</sub> |  | 2.7<br><sub>1,3,2,3,4</sub> |  | 0.8<br><sub>2,2,1,1,0</sub> |  | 0.6 | 0.1 | 1.3 | 11.2 |
| Max Christie | 99% | 17.7<br><sub>24,16,4,20,22</sub> | 6.7<br><sub>13,3,2,16,17</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>4,2,1,3,4</sub> |  | 0.9<br><sub>0,0,0,2,1</sub> |  | 1.0<br><sub>3,1,0,2,5</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.5 | 0.3 | 0.7 | 9.8 |
| Santi Aldama | 98% | 16.9<br><sub>9,16,10,12,22</sub> | 7.6<br><sub>0,9,3,6,17</sub> |  | 3.7<br><sub>1,4,1,3,4</sub> |  | 1.1<br><sub>0,1,0,2,0</sub> |  | 0.9<br><sub>0,1,1,0,1</sub> |  | 0.5 | 0.4 | 0.8 | 12.4 |
| Moussa Cisse | 58% | 6.8<br><sub>-,-,2,-,5</sub> | 2.0<br><sub>-,-,0,-,0</sub> |  | 2.5<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.0<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.5 | 0.4 | 4.7 |
| Jett Howard | 52% | 6.3<br><sub>-,-,-,-,5</sub> | 2.8<br><sub>-,-,-,-,0</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.1 | 0.1 | 0.3 | 3.9 |

</details>


### NYK @ MIL
Out: Kasparas Jakucionis (MIL), Myles Turner (MIL), Jordan Clarkson (NYK), Andre Drummond (NYK), Josh Hart (NYK)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 116.9–105.6 | NYK 79% | 1.27 / 4.71 | MIL +11.5 | 222.5 | MIL +8.5 covers 42%; o220.5 54% |
| Expected (weighted by chance each plays) | 117.1–106.1 | NYK 78% | 1.27 / 4.64 | MIL +11.5 | 223.5 | MIL +8.5 covers 43%; o220.5 56% |
| if Jaime Jaquez Jr. plays | 117.2–106.5 | NYK 77% | 1.29 / 4.44 | MIL +10.5 | 223.5 | MIL +8.5 covers 44%; o220.5 57% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaime Jaquez Jr. (MIL) | Questionable | 55% | 25.8 | 12.2 | 4.3 | 3.1 | 1.2 | 0.6 | 0.2 | 1.6 | 19.7 | full tables below |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 35.8<br><sub>36,32,36,40,31</sub> | 27.8<br><sub>30,22,19,27,20</sub> | 26.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>7,3,3,3,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 6.7<br><sub>5,7,5,8,3</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>6,1,2,2,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.2 | 2.3 | 38.0 |
| OG Anunoby | 99% | 34.7<br><sub>-,-,-,-,32</sub> | 17.6<br><sub>-,-,-,-,10</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>-,-,-,-,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>-,-,-,-,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.2<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.7 | 0.9 | 1.5 | 25.6 |
| Karl-Anthony Towns | 99% | 33.5<br><sub>-,29,33,34,33</sub> | 21.2<br><sub>-,30,12,19,27</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 13.7<br><sub>-,13,10,10,11</sub> | 12.5<br><sub>o 55% · u 45%</sub> | 4.5<br><sub>-,5,7,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>-,4,1,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.9 | 2.4 | 39.4 |
| Mikal Bridges | 99% | 31.4<br><sub>28,31,37,34,29</sub> | 12.1<br><sub>12,8,19,16,6</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>2,3,8,6,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>3,1,2,2,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>2,2,1,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.6 | 1.1 | 19.2 |
| Landry Shamet | 99% | 31.0<br><sub>36,32,30,38,28</sub> | 11.9<br><sub>20,17,11,13,9</sub> |  | 2.4<br><sub>1,2,2,7,0</sub> |  | 2.0<br><sub>3,3,0,3,0</sub> |  | 2.2<br><sub>6,3,3,1,2</sub> |  | 0.8 | 0.2 | 0.8 | 16.3 |
| Miles McBride | 84% | 19.2<br><sub>14,-,-,-,18</sub> | 7.6<br><sub>3,-,-,-,13</sub> |  | 1.8<br><sub>0,-,-,-,3</sub> |  | 1.7<br><sub>1,-,-,-,1</sub> |  | 1.4<br><sub>1,-,-,-,3</sub> |  | 0.7 | 0.2 | 0.4 | 11.2 |
| Jose Alvarado | 91% | 17.8<br><sub>15,22,19,15,15</sub> | 7.1<br><sub>8,11,21,7,3</sub> |  | 2.2<br><sub>2,1,1,2,2</sub> |  | 3.4<br><sub>2,3,3,2,3</sub> |  | 1.1<br><sub>2,3,5,1,1</sub> |  | 0.8 | 0.2 | 0.9 | 12.6 |
| Pacome Dadiet | 71% | 15.5<br><sub>11,17,14,21,19</sub> | 6.2<br><sub>5,5,7,4,8</sub> |  | 2.4<br><sub>0,2,1,3,1</sub> |  | 1.4<br><sub>2,0,2,1,3</sub> |  | 0.7<br><sub>1,1,1,0,2</sub> |  | 0.5 | 0.1 | 0.5 | 9.9 |
| Tyler Kolek | 98% | 14.2<br><sub>13,11,7,8,9</sub> | 4.7<br><sub>7,8,0,2,2</sub> |  | 2.0<br><sub>3,3,1,0,1</sub> |  | 4.0<br><sub>0,0,2,0,3</sub> |  | 0.6<br><sub>0,1,0,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 10.8 |
| James Wiseman | 64% | 13.4<br><sub>25,-,6,14,15</sub> | 5.0<br><sub>5,-,6,11,5</sub> |  | 4.5<br><sub>6,-,7,1,9</sub> |  | 0.7<br><sub>2,-,0,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.3 | 0.6 | 0.8 | 10.2 |
| Mohamed Diawara | 67% | 9.2<br><sub>-,8,4,3,4</sub> | 3.1<br><sub>-,0,3,0,0</sub> |  | 1.7<br><sub>-,2,1,1,0</sub> |  | 1.1<br><sub>-,0,1,1,0</sub> |  | 0.3<br><sub>-,0,1,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 6.0 |
| Jaden Akins | 30% | 7.4<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 1.0 |
| Dalton Knecht | 52% | 7.4<br><sub>3,-,-,-,-</sub> | 2.9<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.7 |
| Tyler Nickel | 52% | 6.6<br><sub>-,-,9,1,-</sub> | 2.3<br><sub>-,-,5,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.4<br><sub>-,-,0,0,-</sub> |  | 0.2<br><sub>-,-,1,0,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.0 |

</details>

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 99% | 33.6<br><sub>37,37,35,-,32</sub> | 21.2<br><sub>32,28,20,-,19</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>6,2,3,-,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.9<br><sub>8,5,4,-,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>4,3,2,-,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.3 | 2.6 | 30.5 |
| Ryan Rollins | 99% | 29.3<br><sub>22,19,30,38,34</sub> | 14.4<br><sub>6,2,12,28,21</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>1,3,4,4,7</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.0<br><sub>3,3,6,6,8</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>0,0,2,7,5</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.2 | 0.4 | 2.4 | 23.7 |
| Kyle Kuzma | 99% | 29.1<br><sub>32,31,30,-,26</sub> | 13.5<br><sub>18,13,11,-,18</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>5,3,3,-,9</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>3,2,3,-,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>2,3,3,-,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.6 | 0.5 | 1.6 | 20.7 |
| Brayden Burries | 99% | 24.7<br><sub>29,22,28,37,15</sub> | 11.2<br><sub>14,3,23,20,7</sub> |  | 5.2<br><sub>10,3,6,7,5</sub> |  | 2.8<br><sub>4,3,1,5,3</sub> |  | 1.2<br><sub>1,0,2,1,0</sub> |  | 0.8 | 0.2 | 1.5 | 19.2 |
| Kel'el Ware | 98% | 24.5<br><sub>23,22,20,31,29</sub> | 11.3<br><sub>9,13,7,30,20</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 7.8<br><sub>3,14,7,13,11</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>0,2,2,1,5</sub> |  | 1.0<br><sub>1,1,1,2,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.7 | 1.2 | 1.3 | 20.6 |
| Ousmane Dieng | 63% | 20.2<br><sub>-,-,-,28,31</sub> | 7.4<br><sub>-,-,-,13,17</sub> |  | 3.2<br><sub>-,-,-,9,7</sub> |  | 2.5<br><sub>-,-,-,9,7</sub> |  | 1.0<br><sub>-,-,-,3,3</sub> |  | 0.5 | 0.3 | 1.0 | 13.2 |
| Pete Nance | 98% | 18.7<br><sub>-,-,9,28,19</sub> | 5.5<br><sub>-,-,0,9,7</sub> |  | 2.9<br><sub>-,-,0,4,5</sub> |  | 1.3<br><sub>-,-,0,3,3</sub> |  | 0.7<br><sub>-,-,0,1,1</sub> |  | 0.4 | 0.3 | 0.6 | 9.7 |
| Nate Ament | 98% | 16.9<br><sub>25,21,13,20,16</sub> | 5.6<br><sub>7,8,0,2,0</sub> |  | 2.9<br><sub>4,3,4,7,2</sub> |  | 0.8<br><sub>1,0,1,1,1</sub> |  | 0.6<br><sub>0,2,0,0,0</sub> |  | 0.4 | 0.3 | 0.8 | 9.2 |
| AJ Green | 88% | 16.4<br><sub>-,5,5,24,23</sub> | 6.0<br><sub>-,0,0,5,17</sub> |  | 1.5<br><sub>-,0,1,2,3</sub> |  | 1.1<br><sub>-,0,0,3,2</sub> |  | 1.0<br><sub>-,0,0,1,5</sub> |  | 0.3 | 0.1 | 0.5 | 8.6 |
| Cormac Ryan | 48% | 15.4<br><sub>-,-,-,-,-</sub> | 7.2<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.9 | 10.0 |
| Caris LeVert | 66% | 12.3<br><sub>8,12,6,-,16</sub> | 4.2<br><sub>0,2,2,-,6</sub> |  | 1.5<br><sub>0,1,1,-,1</sub> |  | 1.2<br><sub>0,2,0,-,1</sub> |  | 0.3<br><sub>0,0,0,-,0</sub> |  | 0.4 | 0.3 | 0.6 | 6.8 |
| Gary Trent Jr. | 52% | 11.4<br><sub>5,-,-,20,-</sub> | 4.7<br><sub>0,-,-,4,-</sub> |  | 0.8<br><sub>0,-,-,2,-</sub> |  | 0.6<br><sub>0,-,-,1,-</sub> |  | 0.7<br><sub>0,-,-,0,-</sub> |  | 0.4 | 0.0 | 0.4 | 6.1 |
| Kam Jones | 43% | 9.9<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.5 |
| Jericho Sims | 38% | 9.9<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 5.1 |
| Bogoljub Markovic | 38% | 6.2<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.2 |

</details>

<details><summary>if Jaime Jaquez Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro (MIL) | 99% | 31.7<br><sub>37,37,35,-,32</sub> | 19.7<br><sub>32,28,20,-,19</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>6,2,3,-,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.5<br><sub>8,5,4,-,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>4,3,2,-,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.3 | 2.3 | 28.2 |
| Ryan Rollins (MIL) | 99% | 26.4<br><sub>22,19,30,38,34</sub> | 12.6<br><sub>6,2,12,28,21</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>1,3,4,4,7</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.3<br><sub>3,3,6,6,8</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>0,0,2,7,5</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.4 | 2.1 | 20.9 |
| Kyle Kuzma (MIL) | 99% | 26.2<br><sub>32,31,30,-,26</sub> | 11.6<br><sub>18,13,11,-,18</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>5,3,3,-,9</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>3,2,3,-,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>2,3,3,-,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.6 | 0.4 | 1.4 | 18.1 |
| Jaime Jaquez Jr. (MIL) | 100% | 25.8<br><sub>25,35,35,-,-</sub> | 12.2<br><sub>3,21,16,-,-</sub> | 12.5 · – | 4.3<br><sub>4,5,11,-,-</sub> | 4.5 | 3.1<br><sub>2,4,3,-,-</sub> | 2.5 | 1.2<br><sub>1,1,1,-,-</sub> | 1.5 | 0.6 | 0.2 | 1.6 | 19.7 |
| Kel'el Ware (MIL) | 98% | 22.4<br><sub>23,22,20,31,29</sub> | 10.6<br><sub>9,13,7,30,20</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>3,14,7,13,11</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>0,2,2,1,5</sub> |  | 0.9<br><sub>1,1,1,2,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.6 | 1.2 | 1.2 | 19.0 |
| Brayden Burries (MIL) | 99% | 22.0<br><sub>29,22,28,37,15</sub> | 10.2<br><sub>14,3,23,20,7</sub> |  | 4.5<br><sub>10,3,6,7,5</sub> |  | 2.4<br><sub>4,3,1,5,3</sub> |  | 1.0<br><sub>1,0,2,1,0</sub> |  | 0.7 | 0.2 | 1.3 | 17.1 |
| Ousmane Dieng (MIL) | 63% | 16.9<br><sub>-,-,-,28,31</sub> | 6.3<br><sub>-,-,-,13,17</sub> |  | 2.7<br><sub>-,-,-,9,7</sub> |  | 2.2<br><sub>-,-,-,9,7</sub> |  | 0.8<br><sub>-,-,-,3,3</sub> |  | 0.5 | 0.2 | 0.9 | 11.2 |
| Pete Nance (MIL) | 98% | 16.2<br><sub>-,-,9,28,19</sub> | 4.7<br><sub>-,-,0,9,7</sub> |  | 2.5<br><sub>-,-,0,4,5</sub> |  | 1.2<br><sub>-,-,0,3,3</sub> |  | 0.6<br><sub>-,-,0,1,1</sub> |  | 0.4 | 0.3 | 0.5 | 8.4 |
| Cormac Ryan (MIL) | 48% | 15.2<br><sub>-,-,-,-,-</sub> | 7.3<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.9 | 10.0 |
| Nate Ament (MIL) | 98% | 14.9<br><sub>25,21,13,20,16</sub> | 5.0<br><sub>7,8,0,2,0</sub> |  | 2.5<br><sub>4,3,4,7,2</sub> |  | 0.6<br><sub>1,0,1,1,1</sub> |  | 0.5<br><sub>0,2,0,0,0</sub> |  | 0.4 | 0.2 | 0.7 | 8.2 |
| AJ Green (MIL) | 88% | 14.9<br><sub>-,5,5,24,23</sub> | 5.3<br><sub>-,0,0,5,17</sub> |  | 1.3<br><sub>-,0,1,2,3</sub> |  | 1.0<br><sub>-,0,0,3,2</sub> |  | 0.8<br><sub>-,0,0,1,5</sub> |  | 0.2 | 0.1 | 0.4 | 7.5 |
| Caris LeVert (MIL) | 66% | 11.0<br><sub>8,12,6,-,16</sub> | 3.8<br><sub>0,2,2,-,6</sub> |  | 1.4<br><sub>0,1,1,-,1</sub> |  | 1.1<br><sub>0,2,0,-,1</sub> |  | 0.3<br><sub>0,0,0,-,0</sub> |  | 0.4 | 0.3 | 0.6 | 6.3 |
| Gary Trent Jr. (MIL) | 52% | 8.7<br><sub>5,-,-,20,-</sub> | 3.5<br><sub>0,-,-,4,-</sub> |  | 0.6<br><sub>0,-,-,2,-</sub> |  | 0.5<br><sub>0,-,-,1,-</sub> |  | 0.4<br><sub>0,-,-,0,-</sub> |  | 0.3 | 0.0 | 0.3 | 4.6 |
| Jericho Sims (MIL) | 38% | 8.4<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.4 | 4.5 |
| Kam Jones (MIL) | 43% | 8.3<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.8 |
| Bogoljub Markovic (MIL) | 38% | 5.7<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.2 | 3.9 |
| Jalen Brunson (NYK) | 99% | 35.7<br><sub>36,32,36,40,31</sub> | 27.9<br><sub>30,22,19,27,20</sub> | 26.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>7,3,3,3,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 6.7<br><sub>5,7,5,8,3</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>6,1,2,2,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.2 | 2.3 | 38.1 |
| OG Anunoby (NYK) | 99% | 34.8<br><sub>-,-,-,-,32</sub> | 17.6<br><sub>-,-,-,-,10</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>-,-,-,-,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>-,-,-,-,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.2<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.6 | 0.9 | 1.4 | 25.6 |
| Karl-Anthony Towns (NYK) | 99% | 33.5<br><sub>-,29,33,34,33</sub> | 21.3<br><sub>-,30,12,19,27</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 13.7<br><sub>-,13,10,10,11</sub> | 12.5<br><sub>o 55% · u 45%</sub> | 4.5<br><sub>-,5,7,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>-,4,1,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.9 | 2.5 | 39.4 |
| Mikal Bridges (NYK) | 99% | 31.4<br><sub>28,31,37,34,29</sub> | 12.0<br><sub>12,8,19,16,6</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>2,3,8,6,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>3,1,2,2,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>2,2,1,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.6 | 1.0 | 19.2 |
| Landry Shamet (NYK) | 99% | 31.0<br><sub>36,32,30,38,28</sub> | 11.9<br><sub>20,17,11,13,9</sub> |  | 2.4<br><sub>1,2,2,7,0</sub> |  | 2.0<br><sub>3,3,0,3,0</sub> |  | 2.2<br><sub>6,3,3,1,2</sub> |  | 0.8 | 0.2 | 0.8 | 16.4 |
| Miles McBride (NYK) | 84% | 19.2<br><sub>14,-,-,-,18</sub> | 7.6<br><sub>3,-,-,-,13</sub> |  | 1.8<br><sub>0,-,-,-,3</sub> |  | 1.7<br><sub>1,-,-,-,1</sub> |  | 1.4<br><sub>1,-,-,-,3</sub> |  | 0.7 | 0.2 | 0.4 | 11.1 |
| Jose Alvarado (NYK) | 91% | 17.7<br><sub>15,22,19,15,15</sub> | 7.0<br><sub>8,11,21,7,3</sub> |  | 2.2<br><sub>2,1,1,2,2</sub> |  | 3.4<br><sub>2,3,3,2,3</sub> |  | 1.1<br><sub>2,3,5,1,1</sub> |  | 0.8 | 0.2 | 0.9 | 12.5 |
| Pacome Dadiet (NYK) | 71% | 15.5<br><sub>11,17,14,21,19</sub> | 6.2<br><sub>5,5,7,4,8</sub> |  | 2.3<br><sub>0,2,1,3,1</sub> |  | 1.4<br><sub>2,0,2,1,3</sub> |  | 0.7<br><sub>1,1,1,0,2</sub> |  | 0.5 | 0.2 | 0.5 | 9.9 |
| Tyler Kolek (NYK) | 98% | 14.0<br><sub>13,11,7,8,9</sub> | 4.7<br><sub>7,8,0,2,2</sub> |  | 2.0<br><sub>3,3,1,0,1</sub> |  | 4.0<br><sub>0,0,2,0,3</sub> |  | 0.6<br><sub>0,1,0,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 10.6 |
| James Wiseman (NYK) | 64% | 13.3<br><sub>25,-,6,14,15</sub> | 5.0<br><sub>5,-,6,11,5</sub> |  | 4.5<br><sub>6,-,7,1,9</sub> |  | 0.7<br><sub>2,-,0,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.3 | 0.6 | 0.8 | 10.2 |
| Mohamed Diawara (NYK) | 67% | 9.2<br><sub>-,8,4,3,4</sub> | 3.1<br><sub>-,0,3,0,0</sub> |  | 1.7<br><sub>-,2,1,1,0</sub> |  | 1.1<br><sub>-,0,1,1,0</sub> |  | 0.3<br><sub>-,0,1,0,0</sub> |  | 0.2 | 0.1 | 0.4 | 5.9 |
| Jaden Akins (NYK) | 30% | 7.5<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 0.9 |
| Dalton Knecht (NYK) | 52% | 7.4<br><sub>3,-,-,-,-</sub> | 2.9<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.8 |
| Tyler Nickel (NYK) | 52% | 6.7<br><sub>-,-,9,1,-</sub> | 2.3<br><sub>-,-,5,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.5<br><sub>-,-,0,0,-</sub> |  | 0.2<br><sub>-,-,1,0,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.0 |

</details>


### LAL @ NOP
Out: Dejounte Murray (NOP)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 120.6–110.5 | LAL 76% | 1.31 / 4.18 | NOP +10.5 | 231.5 | NOP +8.5 covers 45%; o229.5 53% |
| Expected (weighted by chance each plays) | 120.5–111.4 | LAL 73% | 1.36 / 3.77 | NOP +9.5 | 232.5 | NOP +8.5 covers 47%; o229.5 56% |
| if Matisse Thybulle plays | 120.8–110.8 | LAL 76% | 1.32 / 4.10 | NOP +9.5 | 231.5 | NOP +8.5 covers 46%; o229.5 54% |
| if Herbert Jones plays | 120.4–110.8 | LAL 75% | 1.34 / 3.98 | NOP +9.5 | 231.5 | NOP +8.5 covers 47%; o229.5 53% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matisse Thybulle (LAL) | Questionable | 55% | 20.2 | 6.3 | 2.2 | 0.9 | 0.9 | 1.9 | 0.8 | 0.7 | 9.4 | full tables below |
| Herbert Jones (NOP) | Questionable | 55% | 27.0 | 7.9 | 3.1 | 2.3 | 1.1 | 1.4 | 0.4 | 1.4 | 13.4 | full tables below |
| Yves Missi (NOP) | Questionable | 55% | 19.2 | 5.3 | 6.2 | 1.1 | 0.0 | 0.4 | 1.1 | 0.8 | 12.6 | small |
| Bennedict Mathurin (NOP) | Questionable | 55% | 14.3 | 6.0 | 2.3 | 1.0 | 0.4 | 0.5 | 0.1 | 1.0 | 9.3 | small |

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 99% | 37.0<br><sub>36,33,39,36,37</sub> | 36.2<br><sub>25,28,31,38,26</sub> | 33.5 · –<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>4,4,6,7,1</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 7.8<br><sub>8,8,8,6,9</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>2,3,1,6,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.9 | 0.6 | 4.1 | 50.5 |
| Austin Reaves | 99% | 36.1<br><sub>-,-,36,37,40</sub> | 23.4<br><sub>-,-,21,27,18</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>-,-,8,8,0</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 4.8<br><sub>-,-,1,6,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>-,-,5,3,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.1 | 0.5 | 3.0 | 32.4 |
| Walker Kessler | 99% | 32.1<br><sub>30,36,35,35,32</sub> | 12.6<br><sub>15,10,10,11,10</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 12.6<br><sub>7,12,13,16,12</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>2,0,4,2,1</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.9 | 2.6 | 1.5 | 27.0 |
| Quentin Grimes | 99% | 27.4<br><sub>35,30,26,24,22</sub> | 10.4<br><sub>13,9,9,7,6</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>5,3,0,1,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>7,8,1,0,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>1,1,2,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.3 | 1.3 | 15.8 |
| Jake LaRavia | 98% | 27.0<br><sub>24,37,34,26,25</sub> | 7.4<br><sub>6,15,10,5,5</sub> | 5.5 · –<br><sub>o 54% · u 46%</sub> | 4.9<br><sub>3,10,3,6,7</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>0,1,0,2,2</sub> |  | 0.8<br><sub>1,1,2,1,1</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 1.3 | 0.6 | 1.0 | 14.2 |
| Sandro Mamukelashvili | 99% | 20.4<br><sub>20,13,13,16,28</sub> | 8.2<br><sub>9,2,3,1,17</sub> |  | 4.6<br><sub>9,4,4,2,6</sub> |  | 1.5<br><sub>2,2,0,2,2</sub> |  | 1.0<br><sub>0,0,1,0,5</sub> |  | 0.7 | 0.5 | 0.8 | 14.3 |
| Ziaire Williams | 98% | 18.6<br><sub>28,19,16,20,17</sub> | 6.3<br><sub>5,9,0,5,7</sub> |  | 2.4<br><sub>0,4,2,4,5</sub> |  | 1.0<br><sub>1,0,3,0,0</sub> |  | 0.8<br><sub>1,2,0,1,1</sub> |  | 0.9 | 0.2 | 0.7 | 9.7 |
| Collin Sexton | 99% | 16.0<br><sub>18,23,15,15,10</sub> | 9.1<br><sub>10,12,12,6,2</sub> |  | 1.6<br><sub>1,2,4,2,2</sub> |  | 1.8<br><sub>4,4,0,1,0</sub> |  | 0.8<br><sub>0,2,1,0,0</sub> |  | 0.7 | 0.2 | 1.2 | 12.5 |
| Jarred Vanderbilt | 96% | 10.2<br><sub>10,12,6,9,8</sub> | 2.1<br><sub>4,1,0,0,0</sub> |  | 2.9<br><sub>4,2,1,1,3</sub> |  | 0.8<br><sub>2,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.4 | 5.8 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Arthur Kaluma | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 5.9 |
| Kevon Looney | 24% | 7.8<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 3.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.3 |
| Cameron Carr | 52% | 7.1<br><sub>12,10,-,-,-</sub> | 2.9<br><sub>5,9,-,-,-</sub> |  | 0.9<br><sub>1,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.3<br><sub>1,1,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Carson Cooper | 38% | 7.0<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.5 |
| Adou Thiero | 38% | 6.7<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.3 |
| Jaden Hardy | 30% | 6.6<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.5 |
| Chris Manon | 52% | 5.6<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 2.9 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jeremiah Fears | 99% | 35.4<br><sub>34,40,28,37,37</sub> | 18.6<br><sub>29,7,11,11,21</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>5,7,1,2,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 6.0<br><sub>4,11,4,5,6</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>2,0,0,1,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.7 | 0.5 | 3.5 | 29.2 |
| Trey Murphy III | 92% | 35.4<br><sub>-,35,34,35,-</sub> | 19.0<br><sub>-,9,25,30,-</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>-,9,2,5,-</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>-,2,0,3,-</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>-,1,3,4,-</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.5 | 0.4 | 1.6 | 27.3 |
| Zion Williamson | 88% | 35.2<br><sub>-,40,31,-,38</sub> | 22.4<br><sub>-,25,25,-,34</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 6.6<br><sub>-,4,7,-,12</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.3<br><sub>-,0,5,-,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.3<br><sub>-,0,0,-,2</sub> |  | 1.5 | 0.6 | 2.6 | 32.3 |
| Saddiq Bey | 99% | 33.4<br><sub>32,40,25,31,29</sub> | 16.4<br><sub>2,21,8,6,12</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>5,4,6,7,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>2,3,3,5,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>0,2,0,0,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.2 | 1.2 | 24.1 |
| Jordan Poole | 93% | 24.6<br><sub>31,27,23,24,19</sub> | 13.1<br><sub>25,28,16,23,10</sub> |  | 2.1<br><sub>3,0,5,1,2</sub> |  | 3.0<br><sub>2,3,2,0,3</sub> |  | 2.1<br><sub>3,6,3,3,2</sub> |  | 0.8 | 0.3 | 1.9 | 18.3 |
| Derik Queen | 99% | 24.5<br><sub>35,21,16,31,19</sub> | 11.9<br><sub>15,11,11,22,7</sub> |  | 7.2<br><sub>15,9,8,12,4</sub> |  | 2.4<br><sub>0,2,2,1,3</sub> |  | 0.5<br><sub>0,0,0,2,1</sub> |  | 1.1 | 0.8 | 2.2 | 21.6 |
| Trendon Watford | 88% | 20.5<br><sub>-,-,18,24,22</sub> | 6.6<br><sub>-,-,0,10,7</sub> |  | 4.0<br><sub>-,-,6,3,6</sub> |  | 1.7<br><sub>-,-,3,1,2</sub> |  | 0.2<br><sub>-,-,0,0,1</sub> |  | 0.7 | 0.4 | 1.3 | 12.3 |
| DeAndre Jordan | 47% | 18.8<br><sub>-,-,-,-,26</sub> | 4.7<br><sub>-,-,-,-,3</sub> |  | 6.8<br><sub>-,-,-,-,11</sub> |  | 1.0<br><sub>-,-,-,-,1</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.7 | 0.9 | 12.5 |
| Bryce McGowens | 72% | 18.6<br><sub>-,6,-,11,34</sub> | 6.4<br><sub>-,2,-,3,18</sub> |  | 2.0<br><sub>-,1,-,3,2</sub> |  | 1.1<br><sub>-,1,-,1,2</sub> |  | 0.6<br><sub>-,0,-,0,4</sub> |  | 0.8 | 0.2 | 0.7 | 9.4 |
| Karlo Matkovic | 88% | 14.7<br><sub>15,13,-,4,10</sub> | 4.8<br><sub>3,5,-,0,1</sub> |  | 3.3<br><sub>3,4,-,0,3</sub> |  | 0.7<br><sub>0,1,-,0,0</sub> |  | 0.5<br><sub>1,1,-,0,0</sub> |  | 0.5 | 0.6 | 0.6 | 8.8 |
| Jaron Pierre Jr. | 32% | 13.2<br><sub>25,-,-,-,-</sub> | 5.3<br><sub>6,-,-,-,-</sub> |  | 1.9<br><sub>5,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.7<br><sub>2,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.8 | 8.1 |
| AJ Johnson | 38% | 8.5<br><sub>8,-,-,-,-</sub> | 2.3<br><sub>0,-,-,-,-</sub> |  | 1.0<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.9 |
| Malik Dia | 10% | 6.9<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.3 | 4.0 |
| Julian Reese | 10% | 6.8<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.3 | 3.7 |

</details>

<details><summary>if Matisse Thybulle plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic (LAL) | 99% | 35.2<br><sub>36,33,39,36,37</sub> | 34.3<br><sub>25,28,31,38,26</sub> | 33.5 · –<br><sub>o 50% · u 50%</sub> | 6.1<br><sub>4,4,6,7,1</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 7.8<br><sub>8,8,8,6,9</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>2,3,1,6,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.9 | 0.6 | 4.0 | 48.2 |
| Austin Reaves (LAL) | 99% | 34.1<br><sub>-,-,36,37,40</sub> | 22.3<br><sub>-,-,21,27,18</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>-,-,8,8,0</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 4.8<br><sub>-,-,1,6,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>-,-,5,3,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.0 | 0.5 | 2.9 | 31.0 |
| Walker Kessler (LAL) | 99% | 29.5<br><sub>30,36,35,35,32</sub> | 12.1<br><sub>15,10,10,11,10</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 11.5<br><sub>7,12,13,16,12</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>2,0,4,2,1</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.8 | 2.6 | 1.4 | 25.3 |
| Quentin Grimes (LAL) | 99% | 24.4<br><sub>35,30,26,24,22</sub> | 9.7<br><sub>13,9,9,7,6</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>5,3,0,1,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>7,8,1,0,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>1,1,2,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.3 | 1.3 | 14.7 |
| Jake LaRavia (LAL) | 98% | 24.3<br><sub>24,37,34,26,25</sub> | 6.9<br><sub>6,15,10,5,5</sub> | 5.5 · –<br><sub>o 54% · u 46%</sub> | 4.4<br><sub>3,10,3,6,7</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>0,1,0,2,2</sub> |  | 0.7<br><sub>1,1,2,1,1</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.5 | 1.0 | 13.1 |
| Matisse Thybulle (LAL) | 100% | 20.2<br><sub>27,27,21,23,22</sub> | 6.3<br><sub>14,14,0,3,14</sub> | 5.5 · – | 2.2<br><sub>1,4,2,2,4</sub> | 2.5 | 0.9<br><sub>1,0,2,0,0</sub> |  | 0.9<br><sub>4,2,0,1,2</sub> | 1.5 | 1.9 | 0.8 | 0.7 | 9.4 |
| Sandro Mamukelashvili (LAL) | 99% | 18.7<br><sub>20,13,13,16,28</sub> | 7.9<br><sub>9,2,3,1,17</sub> |  | 4.3<br><sub>9,4,4,2,6</sub> |  | 1.4<br><sub>2,2,0,2,2</sub> |  | 0.9<br><sub>0,0,1,0,5</sub> |  | 0.7 | 0.5 | 0.7 | 13.6 |
| Ziaire Williams (LAL) | 98% | 17.0<br><sub>28,19,16,20,17</sub> | 6.1<br><sub>5,9,0,5,7</sub> |  | 2.1<br><sub>0,4,2,4,5</sub> |  | 1.0<br><sub>1,0,3,0,0</sub> |  | 0.8<br><sub>1,2,0,1,1</sub> |  | 0.9 | 0.2 | 0.6 | 9.2 |
| Collin Sexton (LAL) | 99% | 14.4<br><sub>18,23,15,15,10</sub> | 8.6<br><sub>10,12,12,6,2</sub> |  | 1.5<br><sub>1,2,4,2,2</sub> |  | 1.7<br><sub>4,4,0,1,0</sub> |  | 0.8<br><sub>0,2,1,0,0</sub> |  | 0.6 | 0.2 | 1.1 | 11.8 |
| Jarred Vanderbilt (LAL) | 96% | 8.8<br><sub>10,12,6,9,8</sub> | 1.9<br><sub>4,1,0,0,0</sub> |  | 2.6<br><sub>4,2,1,1,3</sub> |  | 0.7<br><sub>2,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.2 |
| Arthur Kaluma (LAL) | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| AK Okereke (LAL) | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Kevon Looney (LAL) | 24% | 7.0<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.2 | 4.9 |
| Carson Cooper (LAL) | 38% | 6.3<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.3 |
| Cameron Carr (LAL) | 52% | 6.2<br><sub>12,10,-,-,-</sub> | 2.7<br><sub>5,9,-,-,-</sub> |  | 0.8<br><sub>1,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.3<br><sub>1,1,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.9 |
| Jaden Hardy (LAL) | 30% | 6.1<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.5 |
| Adou Thiero (LAL) | 38% | 6.0<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.1 |
| Chris Manon (LAL) | 52% | 5.3<br><sub>-,-,-,-,-</sub> | 1.3<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 2.7 |
| Trey Murphy III (NOP) | 92% | 35.5<br><sub>-,35,34,35,-</sub> | 18.9<br><sub>-,9,25,30,-</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>-,9,2,5,-</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>-,2,0,3,-</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>-,1,3,4,-</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.6 | 0.4 | 1.6 | 27.2 |
| Jeremiah Fears (NOP) | 99% | 35.4<br><sub>34,40,28,37,37</sub> | 18.5<br><sub>29,7,11,11,21</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>5,7,1,2,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 6.0<br><sub>4,11,4,5,6</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>2,0,0,1,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.6 | 0.5 | 3.5 | 29.1 |
| Zion Williamson (NOP) | 88% | 35.2<br><sub>-,40,31,-,38</sub> | 22.3<br><sub>-,25,25,-,34</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 6.6<br><sub>-,4,7,-,12</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.3<br><sub>-,0,5,-,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.3<br><sub>-,0,0,-,2</sub> |  | 1.5 | 0.6 | 2.6 | 32.2 |
| Saddiq Bey (NOP) | 99% | 33.4<br><sub>32,40,25,31,29</sub> | 16.4<br><sub>2,21,8,6,12</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>5,4,6,7,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>2,3,3,5,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>0,2,0,0,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.2 | 1.2 | 24.1 |
| Jordan Poole (NOP) | 93% | 24.6<br><sub>31,27,23,24,19</sub> | 13.2<br><sub>25,28,16,23,10</sub> |  | 2.1<br><sub>3,0,5,1,2</sub> |  | 3.1<br><sub>2,3,2,0,3</sub> |  | 2.1<br><sub>3,6,3,3,2</sub> |  | 0.8 | 0.3 | 1.9 | 18.4 |
| Derik Queen (NOP) | 99% | 24.4<br><sub>35,21,16,31,19</sub> | 11.8<br><sub>15,11,11,22,7</sub> |  | 7.2<br><sub>15,9,8,12,4</sub> |  | 2.4<br><sub>0,2,2,1,3</sub> |  | 0.5<br><sub>0,0,0,2,1</sub> |  | 1.1 | 0.8 | 2.2 | 21.4 |
| Trendon Watford (NOP) | 88% | 20.7<br><sub>-,-,18,24,22</sub> | 6.7<br><sub>-,-,0,10,7</sub> |  | 4.0<br><sub>-,-,6,3,6</sub> |  | 1.7<br><sub>-,-,3,1,2</sub> |  | 0.2<br><sub>-,-,0,0,1</sub> |  | 0.7 | 0.4 | 1.2 | 12.4 |
| DeAndre Jordan (NOP) | 47% | 18.7<br><sub>-,-,-,-,26</sub> | 4.6<br><sub>-,-,-,-,3</sub> |  | 6.8<br><sub>-,-,-,-,11</sub> |  | 1.0<br><sub>-,-,-,-,1</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.7 | 0.9 | 12.5 |
| Bryce McGowens (NOP) | 72% | 18.7<br><sub>-,6,-,11,34</sub> | 6.4<br><sub>-,2,-,3,18</sub> |  | 2.0<br><sub>-,1,-,3,2</sub> |  | 1.1<br><sub>-,1,-,1,2</sub> |  | 0.6<br><sub>-,0,-,0,4</sub> |  | 0.9 | 0.2 | 0.6 | 9.4 |
| Karlo Matkovic (NOP) | 88% | 14.7<br><sub>15,13,-,4,10</sub> | 4.8<br><sub>3,5,-,0,1</sub> |  | 3.3<br><sub>3,4,-,0,3</sub> |  | 0.7<br><sub>0,1,-,0,0</sub> |  | 0.5<br><sub>1,1,-,0,0</sub> |  | 0.5 | 0.6 | 0.7 | 8.8 |
| Jaron Pierre Jr. (NOP) | 32% | 13.1<br><sub>25,-,-,-,-</sub> | 5.3<br><sub>6,-,-,-,-</sub> |  | 1.9<br><sub>5,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.7<br><sub>2,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.8 | 8.0 |
| AJ Johnson (NOP) | 38% | 8.4<br><sub>8,-,-,-,-</sub> | 2.3<br><sub>0,-,-,-,-</sub> |  | 1.0<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.9 |
| Julian Reese (NOP) | 10% | 7.1<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 3.7 |
| Malik Dia (NOP) | 10% | 6.9<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.1 |

</details>

<details><summary>if Herbert Jones plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic (LAL) | 99% | 37.1<br><sub>36,33,39,36,37</sub> | 36.2<br><sub>25,28,31,38,26</sub> | 33.5 · –<br><sub>o 50% · u 50%</sub> | 6.4<br><sub>4,4,6,7,1</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 7.9<br><sub>8,8,8,6,9</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>2,3,1,6,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.9 | 0.6 | 4.1 | 50.5 |
| Austin Reaves (LAL) | 99% | 36.2<br><sub>-,-,36,37,40</sub> | 23.3<br><sub>-,-,21,27,18</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>-,-,8,8,0</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 4.8<br><sub>-,-,1,6,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>-,-,5,3,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.1 | 0.5 | 3.0 | 32.3 |
| Walker Kessler (LAL) | 99% | 32.1<br><sub>30,36,35,35,32</sub> | 12.5<br><sub>15,10,10,11,10</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 12.6<br><sub>7,12,13,16,12</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>2,0,4,2,1</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.9 | 2.6 | 1.5 | 26.9 |
| Quentin Grimes (LAL) | 99% | 27.4<br><sub>35,30,26,24,22</sub> | 10.4<br><sub>13,9,9,7,6</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>5,3,0,1,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>7,8,1,0,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>1,1,2,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.3 | 1.3 | 15.9 |
| Jake LaRavia (LAL) | 98% | 27.0<br><sub>24,37,34,26,25</sub> | 7.4<br><sub>6,15,10,5,5</sub> | 5.5 · –<br><sub>o 54% · u 46%</sub> | 4.9<br><sub>3,10,3,6,7</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>0,1,0,2,2</sub> |  | 0.7<br><sub>1,1,2,1,1</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 1.3 | 0.6 | 1.0 | 14.2 |
| Sandro Mamukelashvili (LAL) | 99% | 20.3<br><sub>20,13,13,16,28</sub> | 8.1<br><sub>9,2,3,1,17</sub> |  | 4.5<br><sub>9,4,4,2,6</sub> |  | 1.5<br><sub>2,2,0,2,2</sub> |  | 1.0<br><sub>0,0,1,0,5</sub> |  | 0.7 | 0.5 | 0.8 | 14.1 |
| Ziaire Williams (LAL) | 98% | 18.7<br><sub>28,19,16,20,17</sub> | 6.3<br><sub>5,9,0,5,7</sub> |  | 2.4<br><sub>0,4,2,4,5</sub> |  | 1.0<br><sub>1,0,3,0,0</sub> |  | 0.8<br><sub>1,2,0,1,1</sub> |  | 0.9 | 0.2 | 0.7 | 9.7 |
| Collin Sexton (LAL) | 99% | 15.9<br><sub>18,23,15,15,10</sub> | 9.1<br><sub>10,12,12,6,2</sub> |  | 1.6<br><sub>1,2,4,2,2</sub> |  | 1.8<br><sub>4,4,0,1,0</sub> |  | 0.8<br><sub>0,2,1,0,0</sub> |  | 0.6 | 0.2 | 1.2 | 12.5 |
| Jarred Vanderbilt (LAL) | 96% | 10.2<br><sub>10,12,6,9,8</sub> | 2.1<br><sub>4,1,0,0,0</sub> |  | 2.9<br><sub>4,2,1,1,3</sub> |  | 0.8<br><sub>2,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.4 | 5.8 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| AK Okereke (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Kevon Looney (LAL) | 24% | 7.7<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.2 |
| Cameron Carr (LAL) | 52% | 7.1<br><sub>12,10,-,-,-</sub> | 2.9<br><sub>5,9,-,-,-</sub> |  | 0.8<br><sub>1,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.3<br><sub>1,1,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Carson Cooper (LAL) | 38% | 7.0<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.5 |
| Adou Thiero (LAL) | 38% | 6.7<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.3 |
| Jaden Hardy (LAL) | 30% | 6.5<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.4 |
| Chris Manon (LAL) | 52% | 5.6<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 2.8 |
| Jeremiah Fears (NOP) | 99% | 33.5<br><sub>34,40,28,37,37</sub> | 17.2<br><sub>29,7,11,11,21</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>5,7,1,2,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.8<br><sub>4,11,4,5,6</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>2,0,0,1,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.5 | 0.5 | 3.3 | 27.4 |
| Trey Murphy III (NOP) | 92% | 33.5<br><sub>-,35,34,35,-</sub> | 18.0<br><sub>-,9,25,30,-</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>-,9,2,5,-</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>-,2,0,3,-</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.7<br><sub>-,1,3,4,-</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.5 | 0.4 | 1.5 | 26.1 |
| Zion Williamson (NOP) | 88% | 33.3<br><sub>-,40,31,-,38</sub> | 21.1<br><sub>-,25,25,-,34</sub> | 22.5 · –<br><sub>o 46% · u 54%</sub> | 6.3<br><sub>-,4,7,-,12</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.4<br><sub>-,0,5,-,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.3<br><sub>-,0,0,-,2</sub> |  | 1.4 | 0.6 | 2.6 | 30.8 |
| Saddiq Bey (NOP) | 99% | 31.6<br><sub>32,40,25,31,29</sub> | 15.6<br><sub>2,21,8,6,12</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>5,4,6,7,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>2,3,3,5,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>0,2,0,0,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.2 | 1.1 | 23.0 |
| Herbert Jones (NOP) | 100% | 27.0<br><sub>25,21,34,32,-</sub> | 7.9<br><sub>2,7,7,2,-</sub> | 7.5 · – | 3.1<br><sub>4,3,6,5,-</sub> | 3.5 | 2.3<br><sub>2,4,3,2,-</sub> | 2.5 | 1.1<br><sub>0,1,1,0,-</sub> | 1.5 | 1.4 | 0.4 | 1.4 | 13.4 |
| Derik Queen (NOP) | 99% | 21.7<br><sub>35,21,16,31,19</sub> | 10.7<br><sub>15,11,11,22,7</sub> |  | 6.6<br><sub>15,9,8,12,4</sub> |  | 2.2<br><sub>0,2,2,1,3</sub> |  | 0.5<br><sub>0,0,0,2,1</sub> |  | 1.0 | 0.7 | 2.2 | 19.6 |
| Jordan Poole (NOP) | 93% | 21.5<br><sub>31,27,23,24,19</sub> | 11.8<br><sub>25,28,16,23,10</sub> |  | 1.9<br><sub>3,0,5,1,2</sub> |  | 2.7<br><sub>2,3,2,0,3</sub> |  | 1.8<br><sub>3,6,3,3,2</sub> |  | 0.7 | 0.3 | 1.8 | 16.4 |
| Trendon Watford (NOP) | 88% | 18.0<br><sub>-,-,18,24,22</sub> | 6.1<br><sub>-,-,0,10,7</sub> |  | 3.6<br><sub>-,-,6,3,6</sub> |  | 1.5<br><sub>-,-,3,1,2</sub> |  | 0.2<br><sub>-,-,0,0,1</sub> |  | 0.7 | 0.4 | 1.2 | 11.3 |
| DeAndre Jordan (NOP) | 47% | 16.0<br><sub>-,-,-,-,26</sub> | 3.9<br><sub>-,-,-,-,3</sub> |  | 6.0<br><sub>-,-,-,-,11</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.6 | 0.8 | 10.8 |
| Bryce McGowens (NOP) | 72% | 15.4<br><sub>-,6,-,11,34</sub> | 5.6<br><sub>-,2,-,3,18</sub> |  | 1.7<br><sub>-,1,-,3,2</sub> |  | 0.8<br><sub>-,1,-,1,2</sub> |  | 0.5<br><sub>-,0,-,0,4</sub> |  | 0.7 | 0.2 | 0.5 | 8.1 |
| Karlo Matkovic (NOP) | 88% | 12.8<br><sub>15,13,-,4,10</sub> | 4.3<br><sub>3,5,-,0,1</sub> |  | 2.9<br><sub>3,4,-,0,3</sub> |  | 0.6<br><sub>0,1,-,0,0</sub> |  | 0.4<br><sub>1,1,-,0,0</sub> |  | 0.4 | 0.5 | 0.6 | 7.8 |
| Jaron Pierre Jr. (NOP) | 32% | 8.6<br><sub>25,-,-,-,-</sub> | 3.6<br><sub>6,-,-,-,-</sub> |  | 1.3<br><sub>5,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>2,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.4 |
| AJ Johnson (NOP) | 38% | 6.2<br><sub>8,-,-,-,-</sub> | 1.9<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.1 |
| Malik Dia (NOP) | 10% | 5.6<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 3.8 |
| Julian Reese (NOP) | 10% | 5.6<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 3.2 |

</details>


### BKN @ OKC
Out: Chet Holmgren (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Jaylin Williams (OKC), Drake Powell (BKN), Ben Saraf (BKN), Nolan Traore (BKN), Moritz Wagner (BKN)

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. | 93% | 33.9<br><sub>31,34,31,37,38</sub> | 19.8<br><sub>11,12,17,23,24</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 7.1<br><sub>6,11,2,7,8</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>2,4,0,3,5</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 3.0<br><sub>0,2,3,4,6</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.4 | 2.5 | 29.5 |
| Julius Randle | 99% | 33.8<br><sub>35,39,31,35,35</sub> | 19.8<br><sub>29,28,21,28,20</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 6.6<br><sub>4,9,5,6,6</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>4,3,5,3,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>2,2,0,3,4</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.2 | 3.7 | 31.2 |
| Mikel Brown Jr. | 98% | 27.6<br><sub>29,23,25,26,31</sub> | 13.2<br><sub>17,6,21,9,9</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>5,2,2,0,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 4.4<br><sub>7,2,2,5,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.1<br><sub>4,0,4,1,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.7 | 0.1 | 2.4 | 19.9 |
| Day'Ron Sharpe | 99% | 26.0<br><sub>26,31,20,29,28</sub> | 10.8<br><sub>6,11,7,19,15</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 8.5<br><sub>5,14,4,12,6</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>7,5,2,5,0</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 0.4<br><sub>0,1,0,1,0</sub> |  | 1.1 | 0.8 | 2.1 | 22.9 |
| Egor Demin | 98% | 23.8<br><sub>25,25,17,22,20</sub> | 10.7<br><sub>10,15,7,16,9</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>3,3,1,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>4,4,1,3,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>2,0,1,4,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.7 | 0.3 | 2.1 | 16.5 |
| Danny Wolf | 96% | 22.6<br><sub>25,19,22,24,25</sub> | 8.8<br><sub>11,5,5,3,3</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 5.1<br><sub>5,0,2,2,6</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>4,1,3,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.3<br><sub>3,1,1,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.5 | 0.5 | 1.5 | 16.2 |
| Noah Clowney | 99% | 22.5<br><sub>26,27,21,24,21</sub> | 9.0<br><sub>13,17,6,8,15</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 3.7<br><sub>2,5,3,4,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>1,1,3,2,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.3<br><sub>3,3,1,2,4</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.5 | 0.6 | 1.2 | 14.1 |
| Keon Ellis | 96% | 20.9<br><sub>16,23,17,24,21</sub> | 5.7<br><sub>6,7,0,6,4</sub> | 4.5 · –<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>0,2,1,4,1</sub> |  | 1.6<br><sub>0,3,1,4,1</sub> |  | 0.9<br><sub>2,1,0,1,1</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.5 | 0.8 | 9.4 |
| Grant Nelson | 93% | 16.7<br><sub>8,13,21,20,21</sub> | 3.9<br><sub>2,1,0,6,2</sub> |  | 3.7<br><sub>1,6,5,2,4</sub> |  | 1.7<br><sub>2,0,4,1,2</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 1.0 | 9.3 |
| Terance Mann | 52% | 11.2<br><sub>3,2,7,-,-</sub> | 3.0<br><sub>0,0,2,-,-</sub> |  | 1.4<br><sub>0,0,0,-,-</sub> |  | 1.1<br><sub>0,0,0,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.5 |
| Chaney Johnson | 58% | 11.2<br><sub>-,-,12,-,-</sub> | 3.6<br><sub>-,-,7,-,-</sub> |  | 1.9<br><sub>-,-,2,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,1,-,-</sub> |  | 0.4 | 0.3 | 0.6 | 6.2 |
| Josh Minott | 52% | 9.1<br><sub>2,-,9,-,-</sub> | 4.5<br><sub>0,-,3,-,-</sub> |  | 1.7<br><sub>0,-,1,-,-</sub> |  | 0.5<br><sub>0,-,0,-,-</sub> |  | 0.5<br><sub>0,-,1,-,-</sub> |  | 0.4 | 0.3 | 0.6 | 6.8 |
| Tyler Bilodeau | 3% | 8.5 | 3.5 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.5 | 5.9 |

</details>

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 33.3<br><sub>-,38,37,35,36</sub> | 33.0<br><sub>-,38,32,31,31</sub> | 31.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>-,5,3,1,6</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 6.3<br><sub>-,7,5,8,6</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>-,4,1,4,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.5 | 0.8 | 2.5 | 43.2 |
| Ajay Mitchell | 99% | 29.4<br><sub>22,35,31,33,35</sub> | 16.9<br><sub>17,12,25,24,16</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>3,4,3,4,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.5<br><sub>3,3,3,6,7</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>2,2,2,2,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.4 | 1.8 | 25.2 |
| Isaiah Hartenstein | 99% | 27.1<br><sub>23,30,31,32,33</sub> | 9.0<br><sub>2,18,8,2,6</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 10.7<br><sub>8,9,16,12,13</sub> | 10.5<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>4,3,6,4,1</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 0.8 | 1.7 | 23.6 |
| Jared McCain | 99% | 26.9<br><sub>29,36,28,31,25</sub> | 14.7<br><sub>20,13,9,9,20</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>2,5,1,4,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>3,0,1,1,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>2,1,1,1,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.2 | 1.4 | 19.6 |
| Alex Caruso | 80% | 21.6<br><sub>-,-,26,24,25</sub> | 9.7<br><sub>-,-,11,13,16</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>-,-,2,3,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.6<br><sub>-,-,2,4,0</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>-,-,3,3,3</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.5 | 0.6 | 1.0 | 15.4 |
| Kenrich Williams | 99% | 21.1<br><sub>26,26,25,22,21</sub> | 8.9<br><sub>12,20,13,8,9</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 4.2<br><sub>4,9,5,4,6</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>2,2,1,1,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1<br><sub>2,4,3,2,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.9 | 0.2 | 0.7 | 14.9 |
| Bennett Stirtz | 99% | 21.1<br><sub>32,19,24,17,27</sub> | 8.6<br><sub>21,5,6,6,9</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>3,9,1,1,2</sub> |  | 1.8<br><sub>5,3,2,0,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.4<br><sub>5,1,1,2,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.2 | 0.7 | 12.5 |
| Aday Mara | 48% | 20.5<br><sub>-,-,-,-,-</sub> | 9.8<br><sub>-,-,-,-,-</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>-,-,-,-,-</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 1.5 | 1.4 | 18.3 |
| Micah Peavy | 96% | 16.9<br><sub>31,24,25,24,15</sub> | 4.2<br><sub>9,7,2,6,0</sub> |  | 3.4<br><sub>6,3,7,9,1</sub> |  | 0.7<br><sub>1,2,0,1,1</sub> |  | 0.4<br><sub>1,1,0,2,0</sub> |  | 0.6 | 0.2 | 0.6 | 8.4 |
| Nique Clifford | 88% | 15.0<br><sub>26,6,12,16,17</sub> | 5.3<br><sub>11,0,0,9,2</sub> |  | 2.4<br><sub>3,0,2,2,6</sub> |  | 1.1<br><sub>0,0,0,1,0</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 0.6 | 0.2 | 0.7 | 8.7 |
| Josh Dix | 58% | 11.4<br><sub>32,16,-,5,-</sub> | 3.4<br><sub>13,0,-,3,-</sub> |  | 1.3<br><sub>5,1,-,1,-</sub> |  | 0.8<br><sub>4,1,-,0,-</sub> |  | 0.3<br><sub>3,0,-,1,-</sub> |  | 0.4 | 0.1 | 0.2 | 5.5 |
| Brooks Barnhizer | 52% | 8.7<br><sub>19,9,-,-,6</sub> | 2.7<br><sub>8,7,-,-,0</sub> |  | 2.0<br><sub>4,4,-,-,2</sub> |  | 0.7<br><sub>2,0,-,-,0</sub> |  | 0.1<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 5.4 |
| Nikola Topic | 88% | 7.1<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.0 | 0.8 | 4.8 |

</details>


### SAC @ PHX
Out: Mark Williams (PHX), Alex Karaban (SAC), Zach LaVine (SAC), Jonathan Mogbo (SAC), Ben Simmons (SAC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Green 3PM over 1.5 (2+) | SAC @ PHX | draftkings | 2.23 | 2.21 | 1.76 | 56.9% | 42.1% | 45.3% | +1.1% | +26.9% | 0.2% |

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 38.3<br><sub>40,33,37,38,40</sub> | 26.1<br><sub>21,12,22,31,32</sub> | 25.5 · –<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>6,1,4,6,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 7.3<br><sub>8,4,9,5,7</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>2,0,3,2,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.3 | 4.0 | 37.2 |
| De'Andre Hunter | 91% | 35.3<br><sub>41,38,39,30,36</sub> | 14.6<br><sub>20,15,15,4,7</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>6,7,7,3,1</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>2,8,3,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.8<br><sub>2,1,3,0,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.2 | 1.8 | 21.8 |
| Keegan Murray | 98% | 33.6<br><sub>40,39,42,18,34</sub> | 12.6<br><sub>15,14,18,2,14</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>12,2,4,2,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>0,1,2,0,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>0,2,2,0,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.9 | 1.3 | 19.5 |
| Domantas Sabonis | 99% | 30.7<br><sub>32,30,37,31,16</sub> | 14.0<br><sub>15,20,27,14,6</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 12.1<br><sub>17,12,10,19,7</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>4,8,6,3,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.7 | 0.3 | 2.6 | 31.0 |
| Precious Achiuwa | 99% | 25.7<br><sub>22,10,17,20,35</sub> | 11.0<br><sub>5,9,11,18,14</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 6.7<br><sub>7,3,4,4,8</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>1,0,2,1,4</sub> |  | 0.3<br><sub>0,0,1,1,0</sub> |  | 1.0 | 0.7 | 1.3 | 19.2 |
| Maxime Raynaud | 3% | 20.5 | 10.2 | 6.5 · –<br><sub>o 57% · u 43%</sub> | 5.7 | 4.5<br><sub>o 52% · u 48%</sub> | 1.3 |  | 0.5 |  | 0.5 | 0.5 | 1.3 | 17.2 |
| Malik Monk | 76% | 19.6<br><sub>10,16,13,27,-</sub> | 10.4<br><sub>3,15,5,15,-</sub> |  | 1.8<br><sub>0,3,0,3,-</sub> |  | 3.3<br><sub>1,4,4,1,-</sub> |  | 1.4<br><sub>0,4,0,3,-</sub> |  | 0.6 | 0.3 | 1.6 | 15.6 |
| Dylan Cardwell | 98% | 19.3<br><sub>6,11,9,16,30</sub> | 5.4<br><sub>0,0,0,2,10</sub> |  | 6.7<br><sub>1,7,3,4,10</sub> |  | 1.3<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.1 | 13.4 |
| Emanuel Sharp | 99% | 17.7<br><sub>16,13,25,28,12</sub> | 5.6<br><sub>3,0,9,9,6</sub> |  | 1.4<br><sub>0,1,2,2,0</sub> |  | 1.0<br><sub>0,2,3,2,0</sub> |  | 0.9<br><sub>1,0,3,2,2</sub> |  | 0.8 | 0.2 | 0.8 | 8.0 |
| Leaky Black | 96% | 15.6<br><sub>4,13,20,19,9</sub> | 3.5<br><sub>2,3,3,0,2</sub> |  | 2.5<br><sub>0,3,4,5,2</sub> |  | 1.1<br><sub>0,3,2,1,1</sub> |  | 0.4<br><sub>0,1,1,0,0</sub> |  | 0.8 | 0.3 | 0.4 | 7.1 |
| Gabe Vincent | 80% | 13.6<br><sub>-,3,-,13,14</sub> | 5.3<br><sub>-,0,-,3,12</sub> |  | 1.0<br><sub>-,0,-,1,1</sub> |  | 1.0<br><sub>-,0,-,0,0</sub> |  | 0.7<br><sub>-,0,-,1,3</sub> |  | 0.5 | 0.1 | 0.6 | 7.3 |
| Daeqwon Plowden | 58% | 12.9<br><sub>-,1,-,-,14</sub> | 5.0<br><sub>-,1,-,-,2</sub> |  | 1.5<br><sub>-,0,-,-,1</sub> |  | 0.6<br><sub>-,0,-,-,1</sub> |  | 0.7<br><sub>-,0,-,-,0</sub> |  | 0.4 | 0.1 | 0.5 | 7.1 |
| Mason Plumlee | 26% | 7.0<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 4.8 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 34.4<br><sub>38,42,36,38,35</sub> | 26.7<br><sub>23,22,25,31,23</sub> | 26.5 · –<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>2,5,0,5,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 6.1<br><sub>3,8,5,5,2</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>1,2,2,5,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.9 | 0.3 | 2.7 | 36.1 |
| Dillon Brooks | 99% | 28.4<br><sub>25,34,31,28,28</sub> | 16.1<br><sub>18,16,12,12,13</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>3,5,6,3,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>3,7,4,3,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.0<br><sub>2,2,0,0,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.2 | 1.3 | 22.1 |
| Miles Bridges | 99% | 28.1<br><sub>25,35,25,30,31</sub> | 13.9<br><sub>18,14,2,13,14</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>9,11,8,5,7</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>4,5,4,0,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>1,2,0,1,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.5 | 1.1 | 23.2 |
| Jalen Green | 99% | 26.3<br><sub>25,37,35,19,24</sub> | 15.5<br><sub>14,25,16,5,15</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>4,3,4,1,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>3,0,5,0,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.9<br><sub>1,3,0,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.3 | 1.9 | 22.1 |
| Oso Ighodaro | 99% | 25.0<br><sub>27,30,20,33,27</sub> | 7.0<br><sub>3,7,13,5,10</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>7,4,2,5,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>3,1,2,7,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.3 | 16.1 |
| Collin Gillespie | 99% | 25.0<br><sub>27,30,22,30,28</sub> | 11.1<br><sub>16,18,5,14,10</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>4,3,4,9,6</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.9<br><sub>5,3,2,3,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>3,3,0,2,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.2 | 1.2 | 18.6 |
| Jordan Goodwin | 99% | 20.2<br><sub>28,18,17,25,22</sub> | 8.5<br><sub>5,6,11,8,13</sub> |  | 4.3<br><sub>9,2,5,4,4</sub> |  | 2.4<br><sub>4,2,0,5,3</sub> |  | 1.4<br><sub>1,2,2,2,3</sub> |  | 1.2 | 0.2 | 0.7 | 15.2 |
| Khaman Maluach | 99% | 17.7<br><sub>18,16,25,15,21</sub> | 7.3<br><sub>9,8,12,6,7</sub> |  | 5.6<br><sub>6,6,6,4,7</sub> |  | 0.6<br><sub>1,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.1 | 1.0 | 13.5 |
| Luke Kennard | 99% | 15.4<br><sub>15,14,19,11,14</sub> | 6.3<br><sub>5,4,8,6,0</sub> |  | 1.6<br><sub>0,1,1,2,0</sub> |  | 1.6<br><sub>0,2,2,1,1</sub> |  | 0.9<br><sub>1,0,1,2,0</sub> |  | 0.4 | 0.1 | 0.5 | 9.5 |
| Ryan Dunn | 99% | 13.0<br><sub>9,9,10,12,11</sub> | 3.9<br><sub>0,3,0,9,0</sub> |  | 3.0<br><sub>5,2,2,5,2</sub> |  | 1.0<br><sub>0,0,1,2,2</sub> |  | 0.4<br><sub>0,1,0,2,0</sub> |  | 0.5 | 0.3 | 0.5 | 8.0 |
| Pat Spencer | 38% | 7.2<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.0 |
| Rasheer Fleming | 30% | 7.1<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.4 |
| Jamaree Bouyea | 30% | 6.6<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.0 |
| Duop Reath | 38% | 6.2<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.3 |
| Koa Peat | 48% | 6.1<br><sub>3,-,-,-,-</sub> | 3.2<br><sub>0,-,-,-,-</sub> |  | 1.3<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.7 |
| Drew Timme | 3% | 5.9 | 2.5 |  | 1.1 |  | 0.7 |  | 0.1 |  | 0.2 | 0.1 | 0.3 | 4.3 |

</details>


### MIN @ LAC
Out: Bradley Beal (LAC), Yanic Konan Niederhauser (LAC), LaMelo Ball (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN)

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 36.1<br><sub>34,30,35,37,38</sub> | 21.5<br><sub>19,23,16,27,34</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>2,3,3,4,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.1<br><sub>2,5,4,8,6</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>1,4,4,4,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.3 | 3.0 | 31.1 |
| Jaden McDaniels | 99% | 35.2<br><sub>36,34,37,29,29</sub> | 19.4<br><sub>25,34,32,13,6</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 5.9<br><sub>5,10,10,8,3</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>4,6,5,2,2</sub> | 2.5<br><sub>o 62% · u 38%</sub> | 1.6<br><sub>1,4,4,1,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.3 | 0.9 | 2.2 | 29.1 |
| Jonathan Kuminga | 91% | 33.5<br><sub>37,26,32,40,32</sub> | 16.2<br><sub>16,15,7,19,14</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 5.9<br><sub>4,5,5,6,5</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>2,4,1,1,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>2,1,0,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.6 | 2.2 | 24.9 |
| Rudy Gobert | 99% | 31.6<br><sub>32,27,32,35,26</sub> | 10.7<br><sub>7,7,9,13,15</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 11.4<br><sub>11,6,7,5,11</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>2,3,0,6,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.5 | 24.4 |
| Terrence Shannon Jr. | 99% | 29.5<br><sub>26,24,20,30,30</sub> | 15.8<br><sub>15,17,8,14,12</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>5,1,2,6,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>2,5,3,4,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>3,2,0,0,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.1 | 1.8 | 23.4 |
| Bones Hyland | 99% | 23.8<br><sub>16,16,17,28,24</sub> | 14.0<br><sub>7,14,9,16,15</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>0,2,1,4,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>4,6,2,4,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>1,4,1,4,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.3 | 1.7 | 20.8 |
| Trey Lyles | 99% | 21.9<br><sub>12,24,23,23,21</sub> | 7.1<br><sub>3,9,9,5,9</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>3,3,10,3,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>1,2,1,2,2</sub> |  | 0.9<br><sub>1,0,3,1,1</sub> |  | 0.6 | 0.3 | 0.7 | 13.4 |
| Joan Beringer | 98% | 17.9<br><sub>16,19,16,13,22</sub> | 5.5<br><sub>0,0,4,2,4</sub> |  | 6.1<br><sub>4,4,5,4,6</sub> |  | 0.6<br><sub>0,0,1,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.4 | 0.8 | 12.3 |
| Zyon Pullin | 63% | 14.8<br><sub>-,2,-,5,19</sub> | 5.2<br><sub>-,4,-,0,7</sub> |  | 2.1<br><sub>-,2,-,0,4</sub> |  | 2.0<br><sub>-,1,-,0,3</sub> |  | 0.2<br><sub>-,0,-,0,0</sub> |  | 0.6 | 0.1 | 0.8 | 9.3 |
| Cody Williams | 38% | 7.5<br><sub>-,2,-,-,-</sub> | 0.1<br><sub>-,0,-,-,-</sub> |  | 1.0<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 1.4 |
| Rocco Zikarsky | 35% | 7.4<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.6 | 0.5 | 5.2 |
| Isaiah Evans | 38% | 6.3<br><sub>-,2,-,-,-</sub> | 2.6<br><sub>-,2,-,-,-</sub> |  | 1.3<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.3 |
| Johni Broome | 36% | 5.8<br><sub>-,2,-,-,-</sub> | 2.2<br><sub>-,0,-,-,-</sub> |  | 1.4<br><sub>-,1,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.0 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland | 99% | 32.3<br><sub>32,34,29,32,34</sub> | 20.2<br><sub>16,26,12,19,10</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>1,1,3,3,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>2,8,4,9,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>2,4,2,3,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.2 | 3.0 | 29.4 |
| Rui Hachimura | 99% | 30.5<br><sub>29,29,37,38,33</sub> | 13.3<br><sub>19,19,14,14,19</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 5.2<br><sub>8,3,12,7,7</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>1,3,5,4,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>4,2,1,4,3</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.8 | 0.4 | 1.2 | 20.3 |
| Brandon Ingram | 98% | 29.6<br><sub>-,27,26,32,30</sub> | 17.1<br><sub>-,16,18,15,8</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>-,7,5,5,7</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 3.1<br><sub>-,4,4,3,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.2<br><sub>-,0,2,0,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.6 | 2.5 | 25.3 |
| Derrick Jones Jr. | 99% | 25.7<br><sub>26,23,23,29,26</sub> | 8.8<br><sub>4,7,4,12,16</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>7,4,2,3,7</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>1,3,1,0,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.9<br><sub>1,1,0,1,1</sub> |  | 0.9 | 0.8 | 0.9 | 13.7 |
| Brook Lopez | 99% | 24.8<br><sub>25,21,18,28,28</sub> | 12.0<br><sub>21,3,6,17,14</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>6,4,3,6,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>0,1,1,1,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>1,1,1,2,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.6 | 1.1 | 1.1 | 18.6 |
| Max Strus | 98% | 22.9<br><sub>29,26,21,23,25</sub> | 8.1<br><sub>5,8,0,9,12</sub> |  | 3.7<br><sub>6,0,6,6,3</sub> |  | 2.3<br><sub>3,2,0,3,4</sub> |  | 1.2<br><sub>1,1,0,3,4</sub> |  | 0.7 | 0.2 | 1.0 | 14.1 |
| Kris Dunn | 99% | 21.8<br><sub>19,23,22,22,21</sub> | 6.0<br><sub>3,9,12,2,9</sub> |  | 3.3<br><sub>4,5,6,7,2</sub> |  | 3.1<br><sub>5,4,4,4,3</sub> |  | 0.5<br><sub>1,0,0,0,1</sub> |  | 1.5 | 0.3 | 1.0 | 12.4 |
| Keaton Wagler | 99% | 18.4<br><sub>19,17,21,14,19</sub> | 8.8<br><sub>7,2,12,5,4</sub> |  | 2.7<br><sub>7,1,2,4,2</sub> |  | 2.1<br><sub>3,2,0,0,4</sub> |  | 0.8<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.1 | 1.5 | 13.6 |
| Isaiah Jackson | 99% | 13.9<br><sub>4,18,7,10,17</sub> | 6.0<br><sub>0,6,4,9,11</sub> |  | 4.1<br><sub>0,6,1,5,4</sub> |  | 1.1<br><sub>0,2,0,1,2</sub> |  | 0.1<br><sub>0,0,0,0,1</sub> |  | 0.7 | 0.9 | 0.9 | 11.3 |
| Kobe Sanders | 99% | 11.0<br><sub>19,12,5,3,6</sub> | 3.8<br><sub>9,6,0,0,0</sub> |  | 1.3<br><sub>3,0,0,0,2</sub> |  | 1.0<br><sub>1,0,0,0,0</sub> |  | 0.4<br><sub>3,2,0,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 6.1 |
| Gradey Dick | 58% | 8.9<br><sub>16,-,5,-,-</sub> | 3.5<br><sub>6,-,2,-,-</sub> |  | 1.4<br><sub>5,-,2,-,-</sub> |  | 0.5<br><sub>2,-,0,-,-</sub> |  | 0.2<br><sub>0,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.3 |
| Baba Miller | 63% | 7.4<br><sub>3,1,5,-,-</sub> | 3.8<br><sub>1,0,9,-,-</sub> |  | 1.2<br><sub>0,0,1,-,-</sub> |  | 0.9<br><sub>1,0,1,-,-</sub> |  | 0.1<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.9 |
| Cam Christie | 71% | 6.1<br><sub>3,-,5,-,-</sub> | 2.3<br><sub>3,-,0,-,-</sub> |  | 0.9<br><sub>0,-,1,-,-</sub> |  | 0.4<br><sub>1,-,0,-,-</sub> |  | 0.1<br><sub>1,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.6 |
| Nick Martinelli | 52% | 6.1<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.4 | 4.6 |
| Jalen Pickett | 48% | 6.0<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 3.8 |
| Blake Wesley | 52% | 5.9<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 3.9 |

</details>


### IND @ ATL
Out: Mouhamed Gueye (ATL), Jock Landale (ATL), CJ McCollum (ATL), Asa Newell (ATL), Johnny Furphy (IND), Tyrese Haliburton (IND), Ben Sheppard (IND)

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 96% | 32.5<br><sub>26,32,38,26,38</sub> | 15.4<br><sub>12,16,15,14,9</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>3,2,2,4,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 7.7<br><sub>8,8,6,3,9</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>3,2,2,2,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.2 | 2.8 | 25.8 |
| Pascal Siakam | 97% | 32.1<br><sub>30,33,35,25,30</sub> | 22.4<br><sub>21,25,20,11,14</sub> | 23.5 · –<br><sub>o 46% · u 54%</sub> | 6.1<br><sub>7,6,8,2,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>2,1,5,2,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>2,3,2,0,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.4 | 2.3 | 32.2 |
| Aaron Nesmith | 86% | 28.3<br><sub>29,32,-,24,35</sub> | 11.6<br><sub>2,9,-,6,19</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>10,2,-,4,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>7,2,-,0,4</sub> |  | 1.6<br><sub>0,0,-,0,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.5 | 1.4 | 17.2 |
| Ivica Zubac | 91% | 26.8<br><sub>27,31,26,24,34</sub> | 11.9<br><sub>21,10,14,5,14</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 10.3<br><sub>10,14,15,16,16</sub> | 11.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>2,1,1,2,4</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 1.8 | 24.3 |
| Kelly Oubre Jr. | 96% | 26.2<br><sub>23,27,28,17,37</sub> | 11.8<br><sub>17,15,20,8,19</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>6,5,4,3,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>0,0,2,0,0</sub> |  | 1.1<br><sub>3,0,4,0,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.6 | 1.2 | 16.9 |
| Obi Toppin | 93% | 19.4<br><sub>26,22,24,15,22</sub> | 10.6<br><sub>17,9,17,2,15</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>3,5,6,3,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>2,1,4,1,0</sub> |  | 1.2<br><sub>2,0,2,0,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.6 | 0.2 | 1.1 | 16.2 |
| Quenton Jackson | 99% | 18.6<br><sub>18,17,20,23,-</sub> | 7.8<br><sub>3,2,9,9,-</sub> |  | 2.6<br><sub>2,1,3,4,-</sub> |  | 2.4<br><sub>2,3,0,1,-</sub> |  | 0.8<br><sub>1,0,1,1,-</sub> |  | 1.0 | 0.2 | 1.3 | 12.8 |
| Jalen Slawson | 96% | 13.3<br><sub>14,14,20,21,13</sub> | 4.4<br><sub>4,7,16,4,2</sub> |  | 3.1<br><sub>2,3,10,6,2</sub> |  | 1.3<br><sub>2,0,2,4,1</sub> |  | 0.3<br><sub>0,0,3,0,0</sub> |  | 0.8 | 0.8 | 0.7 | 8.8 |
| T.J. McConnell | 80% | 13.1<br><sub>11,-,-,-,12</sub> | 6.5<br><sub>2,-,-,-,8</sub> |  | 1.8<br><sub>1,-,-,-,1</sub> |  | 3.9<br><sub>2,-,-,-,2</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.8 | 0.2 | 1.1 | 12.2 |
| Jarace Walker | 91% | 12.7<br><sub>11,1,14,15,10</sub> | 5.0<br><sub>8,0,4,6,3</sub> |  | 2.9<br><sub>1,0,8,5,0</sub> |  | 1.3<br><sub>3,0,3,3,1</sub> |  | 0.5<br><sub>1,0,0,0,1</sub> |  | 0.5 | 0.2 | 0.8 | 9.2 |
| Braden Smith | 67% | 12.1<br><sub>11,18,24,21,-</sub> | 3.5<br><sub>5,6,6,2,-</sub> |  | 1.2<br><sub>3,1,2,1,-</sub> |  | 2.1<br><sub>5,4,6,1,-</sub> |  | 0.2<br><sub>1,0,1,0,-</sub> |  | 0.6 | 0.2 | 0.8 | 6.8 |
| Jay Huff | 64% | 9.7<br><sub>1,1,-,22,-</sub> | 4.5<br><sub>0,2,-,18,-</sub> |  | 1.9<br><sub>0,0,-,1,-</sub> |  | 0.7<br><sub>0,0,-,0,-</sub> |  | 0.4<br><sub>0,0,-,2,-</sub> |  | 0.2 | 0.6 | 0.5 | 7.1 |
| Larry Nance Jr. | 98% | 9.3<br><sub>11,11,4,8,10</sub> | 3.1<br><sub>7,5,0,2,4</sub> |  | 2.0<br><sub>2,3,0,2,5</sub> |  | 0.6<br><sub>0,0,0,2,0</sub> |  | 0.3<br><sub>1,1,0,0,0</sub> |  | 0.5 | 0.2 | 0.4 | 5.7 |
| Kobe Brown | 88% | 7.7<br><sub>-,-,7,-,-</sub> | 2.8<br><sub>-,-,4,-,-</sub> |  | 1.4<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.8 |

</details>

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Johnson | 99% | 35.2<br><sub>34,36,30,36,29</sub> | 23.8<br><sub>16,26,12,24,26</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 10.3<br><sub>12,6,11,12,12</sub> | 9.5<br><sub>o 51% · u 49%</sub> | 7.2<br><sub>11,6,0,3,7</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>1,3,0,2,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.3 | 0.6 | 3.1 | 41.3 |
| Dyson Daniels | 99% | 34.0<br><sub>37,35,39,37,29</sub> | 11.6<br><sub>10,11,5,5,17</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 8.3<br><sub>10,8,14,6,9</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 6.3<br><sub>4,10,8,5,6</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 0.6<br><sub>0,1,0,1,4</sub> |  | 2.7 | 0.5 | 1.7 | 26.3 |
| Nickeil Alexander-Walker | 99% | 32.9<br><sub>32,32,28,32,27</sub> | 22.1<br><sub>19,17,27,20,19</sub> | 20.5 · –<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>4,4,2,4,2</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 3.5<br><sub>7,3,1,3,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>3,2,6,2,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.5 | 2.0 | 29.2 |
| Onyeka Okongwu | 99% | 32.5<br><sub>36,34,29,33,27</sub> | 15.3<br><sub>28,16,6,4,11</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 8.8<br><sub>9,7,9,9,8</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>2,1,2,2,5</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>5,2,1,0,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.1 | 1.0 | 1.5 | 27.0 |
| Luguentz Dort | 99% | 27.5<br><sub>31,23,31,29,28</sub> | 10.9<br><sub>16,2,16,14,16</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>3,1,7,2,6</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>0,0,1,1,1</sub> |  | 1.6<br><sub>3,0,2,2,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.3 | 1.0 | 16.1 |
| Kingston Flemings | 67% | 25.4<br><sub>-,-,27,25,30</sub> | 8.3<br><sub>-,-,10,2,4</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>-,-,5,3,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 4.4<br><sub>-,-,6,2,7</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 0.6<br><sub>-,-,1,0,0</sub> |  | 0.9 | 0.3 | 2.1 | 16.0 |
| Aaron Wiggins | 98% | 24.9<br><sub>26,34,19,21,22</sub> | 13.0<br><sub>14,19,9,11,15</sub> |  | 3.2<br><sub>3,2,6,0,1</sub> |  | 2.2<br><sub>1,3,1,2,4</sub> |  | 2.0<br><sub>4,4,1,3,3</sub> |  | 0.9 | 0.3 | 1.3 | 18.4 |
| Zuby Ejiofor | 88% | 16.4<br><sub>12,14,19,15,21</sub> | 5.5<br><sub>3,5,4,3,10</sub> |  | 3.6<br><sub>3,2,4,1,5</sub> |  | 1.3<br><sub>0,2,1,2,1</sub> |  | 0.5<br><sub>1,0,0,1,1</sub> |  | 0.5 | 0.4 | 0.7 | 10.4 |
| Corey Kispert | 84% | 15.8<br><sub>17,16,19,12,19</sub> | 8.7<br><sub>8,7,18,4,12</sub> |  | 2.4<br><sub>1,3,4,0,10</sub> |  | 1.3<br><sub>2,0,3,1,3</sub> |  | 1.2<br><sub>2,1,4,0,2</sub> |  | 0.3 | 0.1 | 0.6 | 12.4 |
| Jalen Wilson | 30% | 9.4<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.9 |
| Rafael Castro | 3% | 8.4 | 3.6 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 6.0 |
| RayJ Dennis | 58% | 8.1<br><sub>10,13,-,-,4</sub> | 3.4<br><sub>3,8,-,-,0</sub> |  | 1.3<br><sub>3,4,-,-,0</sub> |  | 1.5<br><sub>5,2,-,-,0</sub> |  | 0.3<br><sub>1,0,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 6.2 |
| Dorian Finney-Smith | 52% | 6.7<br><sub>5,3,-,-,4</sub> | 1.7<br><sub>0,0,-,-,2</sub> |  | 1.0<br><sub>2,0,-,-,1</sub> |  | 0.4<br><sub>0,1,-,-,0</sub> |  | 0.1<br><sub>0,0,-,-,0</sub> |  | 0.2 | 0.1 | 0.2 | 3.1 |

</details>


### TOR @ SAS
Out: Stephon Castle (SAS), Tobias Harris (SAS), RJ Barrett (TOR), Kawhi Leonard (TOR)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Allen Graves REB under 4.5 | TOR @ SAS | draftkings | 2.15 | 2.15 | 1.73 | 57.6% | 43.5% | 46.6% | +0.1% | +23.9% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.5–113.4 | TOR 37% | 2.72 / 1.58 | SAS -5.5 | 221.5 | SAS -13.5 covers 27%; o215.5 63% |
| Expected (weighted by chance each plays) | 108.4–113.7 | TOR 36% | 2.80 / 1.56 | SAS -5.5 | 222.5 | SAS -13.5 covers 29%; o215.5 64% |
| if Julian Champagnie plays | 108.4–114.2 | TOR 34% | 2.93 / 1.52 | SAS -5.5 | 222.5 | SAS -13.5 covers 29%; o215.5 64% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julian Champagnie (SAS) | Questionable | 55% | 30.6 | 12.5 | 5.1 | 1.8 | 2.4 | 0.9 | 0.5 | 1.0 | 19.4 | full tables below |

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scottie Barnes | 98% | 36.1<br><sub>-,37,38,36,38</sub> | 24.6<br><sub>-,29,31,34,41</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>-,5,5,1,10</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>-,5,8,5,4</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>-,0,2,2,2</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.4 | 1.2 | 3.0 | 38.1 |
| Immanuel Quickley | 96% | 33.1<br><sub>34,33,32,38,33</sub> | 18.1<br><sub>24,18,13,24,18</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>3,3,3,10,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 7.0<br><sub>5,10,6,14,14</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>4,3,2,4,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.1 | 1.7 | 29.2 |
| Ja'Kobe Walter | 99% | 32.4<br><sub>38,33,36,24,36</sub> | 11.8<br><sub>18,8,15,3,15</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>7,3,6,3,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>6,3,2,3,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 2.0<br><sub>3,2,2,0,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.3 | 0.2 | 1.0 | 18.1 |
| Jakob Poeltl | 97% | 27.6<br><sub>29,32,28,35,27</sub> | 11.4<br><sub>8,10,15,17,6</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 7.9<br><sub>9,9,10,9,7</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>5,3,3,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.8 | 1.3 | 21.6 |
| Collin Murray-Boyles | 88% | 26.0<br><sub>5,-,24,25,27</sub> | 11.9<br><sub>1,-,6,19,18</sub> |  | 5.6<br><sub>2,-,10,7,5</sub> |  | 2.0<br><sub>1,-,1,1,0</sub> |  | 0.5<br><sub>0,-,0,1,0</sub> |  | 1.1 | 0.9 | 1.6 | 19.5 |
| Allen Graves | 99% | 24.6<br><sub>31,33,31,33,23</sub> | 7.7<br><sub>9,20,7,9,7</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>4,10,2,9,3</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.1<br><sub>0,1,0,1,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0<br><sub>1,2,2,3,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.8 | 0.3 | 0.6 | 13.1 |
| Jamal Shead | 99% | 22.2<br><sub>24,15,26,18,20</sub> | 7.7<br><sub>15,0,11,4,4</sub> |  | 1.8<br><sub>1,1,2,2,3</sub> |  | 5.5<br><sub>6,4,6,7,6</sub> |  | 0.9<br><sub>1,0,3,0,0</sub> |  | 0.8 | 0.2 | 1.5 | 15.0 |
| Jamison Battle | 99% | 21.0<br><sub>33,20,13,23,21</sub> | 8.7<br><sub>19,10,13,9,2</sub> |  | 2.8<br><sub>5,5,2,3,4</sub> |  | 0.8<br><sub>0,0,0,0,1</sub> |  | 1.4<br><sub>5,2,3,1,0</sub> |  | 0.4 | 0.1 | 0.5 | 12.3 |
| Trayce Jackson-Davis | 64% | 11.7<br><sub>17,16,5,-,11</sub> | 4.3<br><sub>3,8,0,-,7</sub> |  | 3.5<br><sub>7,2,2,-,3</sub> |  | 0.8<br><sub>1,1,0,-,1</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.6 | 0.5 | 0.5 | 8.6 |
| Alijah Martin | 98% | 9.6<br><sub>17,16,8,7,5</sub> | 3.4<br><sub>2,0,0,5,0</sub> |  | 1.4<br><sub>2,2,2,0,0</sub> |  | 0.6<br><sub>0,1,0,0,0</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.1 | 0.6 | 5.3 |
| Nate Bittle | 3% | 8.5 | 3.7 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Kyle Anderson | 38% | 8.4<br><sub>4,-,-,-,-</sub> | 2.5<br><sub>0,-,-,-,-</sub> |  | 1.5<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.4 |
| Malachi Smith | 58% | 7.7<br><sub>8,5,-,-,-</sub> | 2.7<br><sub>0,2,-,-,-</sub> |  | 1.1<br><sub>1,0,-,-,-</sub> |  | 1.0<br><sub>3,1,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.8 |
| Kevin McCullar Jr. | 16% | 7.4<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.4 |
| Jaden Bradley | 35% | 6.8<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.8 |

</details>

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama | 99% | 34.7<br><sub>-,35,35,31,-</sub> | 32.5<br><sub>-,44,25,40,-</sub> | 30.5 · –<br><sub>o 48% · u 52%</sub> | 12.9<br><sub>-,16,16,10,-</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>-,3,2,3,-</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>-,3,2,1,-</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 3.6 | 3.3 | 49.3 |
| Devin Vassell | 99% | 34.3<br><sub>34,38,35,23,36</sub> | 14.3<br><sub>16,18,5,8,17</sub> | 11.5 · –<br><sub>o 54% · u 46%</sub> | 4.3<br><sub>6,3,5,2,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 3.4<br><sub>2,1,3,3,9</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>4,3,1,2,5</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.5 | 1.1 | 22.0 |
| De'Aaron Fox | 99% | 33.1<br><sub>-,-,30,26,34</sub> | 14.8<br><sub>-,-,12,2,17</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>-,-,5,0,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>-,-,2,3,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>-,-,0,0,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.2 | 0.4 | 2.8 | 25.0 |
| Dylan Harper | 99% | 33.0<br><sub>-,-,24,27,-</sub> | 18.6<br><sub>-,-,14,21,-</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>-,-,4,5,-</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 5.0<br><sub>-,-,3,6,-</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>-,-,0,3,-</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 1.0 | 0.4 | 2.4 | 29.0 |
| Keldon Johnson | 99% | 27.0<br><sub>26,33,19,21,21</sub> | 11.1<br><sub>12,3,3,9,16</sub> |  | 5.5<br><sub>4,12,4,2,4</sub> |  | 2.2<br><sub>5,2,0,1,2</sub> |  | 0.9<br><sub>0,0,1,1,2</sub> |  | 0.7 | 0.2 | 1.3 | 18.8 |
| Carter Bryant | 98% | 21.4<br><sub>12,14,14,25,23</sub> | 7.3<br><sub>0,2,3,9,12</sub> |  | 4.0<br><sub>3,6,3,8,5</sub> |  | 1.2<br><sub>2,1,0,3,1</sub> |  | 1.2<br><sub>0,0,1,3,3</sub> |  | 0.4 | 0.6 | 0.8 | 12.5 |
| Luke Kornet | 99% | 18.9<br><sub>29,13,13,11,23</sub> | 4.8<br><sub>18,4,4,0,5</sub> |  | 5.0<br><sub>11,5,2,1,3</sub> |  | 1.6<br><sub>3,3,1,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.8 | 0.6 | 11.4 |
| Harrison Barnes | 98% | 16.7<br><sub>26,15,3,5,12</sub> | 5.7<br><sub>9,5,0,6,4</sub> |  | 2.0<br><sub>2,0,0,0,3</sub> |  | 1.0<br><sub>2,1,0,1,1</sub> |  | 0.7<br><sub>1,1,0,2,1</sub> |  | 0.3 | 0.1 | 0.5 | 8.6 |
| Jordan McLaughlin | 80% | 13.8<br><sub>14,15,-,5,8</sub> | 3.6<br><sub>6,4,-,0,0</sub> |  | 1.8<br><sub>2,2,-,1,1</sub> |  | 1.8<br><sub>0,0,-,2,0</sub> |  | 0.3<br><sub>0,0,-,0,0</sub> |  | 0.8 | 0.1 | 0.6 | 7.2 |
| Tarris Reed Jr. | 63% | 11.2<br><sub>15,-,-,6,9</sub> | 3.0<br><sub>7,-,-,0,0</sub> |  | 4.2<br><sub>7,-,-,1,3</sub> |  | 0.5<br><sub>1,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.5 | 0.8 | 7.7 |
| Ja'Kobi Gillespie | 72% | 9.5<br><sub>15,7,-,-,3</sub> | 2.9<br><sub>3,0,-,-,0</sub> |  | 1.0<br><sub>2,1,-,-,0</sub> |  | 0.9<br><sub>4,0,-,-,0</sub> |  | 0.3<br><sub>1,0,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.9 |
| Maliq Brown | 58% | 8.4<br><sub>1,-,-,-,-</sub> | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 2.2 |
| David Jones Garcia | 52% | 7.8<br><sub>2,-,-,-,-</sub> | 2.8<br><sub>2,-,-,-,-</sub> |  | 1.2<br><sub>0,-,-,-,-</sub> |  | 1.0<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.0 |

</details>

<details><summary>if Julian Champagnie plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama (SAS) | 99% | 32.4<br><sub>-,35,35,31,-</sub> | 29.9<br><sub>-,44,25,40,-</sub> | 30.5 · –<br><sub>o 48% · u 52%</sub> | 12.2<br><sub>-,16,16,10,-</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>-,3,2,3,-</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.1<br><sub>-,3,2,1,-</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 3.5 | 3.0 | 45.6 |
| Devin Vassell (SAS) | 99% | 32.0<br><sub>34,38,35,23,36</sub> | 13.0<br><sub>16,18,5,8,17</sub> | 11.5 · –<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>6,3,5,2,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 3.1<br><sub>2,1,3,3,9</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>4,3,1,2,5</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.5 | 1.0 | 20.0 |
| Julian Champagnie (SAS) | 100% | 30.6<br><sub>30,37,31,30,35</sub> | 12.5<br><sub>22,11,7,14,27</sub> | 10.5 · – | 5.1<br><sub>7,4,4,10,5</sub> | 5.5 | 1.8<br><sub>3,1,3,0,4</sub> | 1.5 | 2.4<br><sub>6,1,1,2,7</sub> | 2.5 | 0.9 | 0.5 | 1.0 | 19.4 |
| De'Aaron Fox (SAS) | 99% | 30.6<br><sub>-,-,30,26,34</sub> | 13.4<br><sub>-,-,12,2,17</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>-,-,5,0,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 5.7<br><sub>-,-,2,3,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.1<br><sub>-,-,0,0,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.1 | 0.3 | 2.5 | 22.7 |
| Dylan Harper (SAS) | 99% | 30.6<br><sub>-,-,24,27,-</sub> | 17.0<br><sub>-,-,14,21,-</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>-,-,4,5,-</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>-,-,3,6,-</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>-,-,0,3,-</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 0.9 | 0.3 | 2.2 | 26.6 |
| Keldon Johnson (SAS) | 99% | 22.8<br><sub>26,33,19,21,21</sub> | 9.1<br><sub>12,3,3,9,16</sub> |  | 4.6<br><sub>4,12,4,2,4</sub> |  | 1.8<br><sub>5,2,0,1,2</sub> |  | 0.8<br><sub>0,0,1,1,2</sub> |  | 0.6 | 0.2 | 1.2 | 15.5 |
| Luke Kornet (SAS) | 99% | 16.2<br><sub>29,13,13,11,23</sub> | 4.2<br><sub>18,4,4,0,5</sub> |  | 4.3<br><sub>11,5,2,1,3</sub> |  | 1.5<br><sub>3,3,1,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 0.5 | 10.0 |
| Carter Bryant (SAS) | 98% | 15.9<br><sub>12,14,14,25,23</sub> | 5.7<br><sub>0,2,3,9,12</sub> |  | 2.9<br><sub>3,6,3,8,5</sub> |  | 1.0<br><sub>2,1,0,3,1</sub> |  | 0.8<br><sub>0,0,1,3,3</sub> |  | 0.3 | 0.4 | 0.7 | 9.6 |
| Harrison Barnes (SAS) | 98% | 12.4<br><sub>26,15,3,5,12</sub> | 4.4<br><sub>9,5,0,6,4</sub> |  | 1.5<br><sub>2,0,0,0,3</sub> |  | 0.7<br><sub>2,1,0,1,1</sub> |  | 0.5<br><sub>1,1,0,2,1</sub> |  | 0.2 | 0.1 | 0.4 | 6.6 |
| Jordan McLaughlin (SAS) | 80% | 11.3<br><sub>14,15,-,5,8</sub> | 3.1<br><sub>6,4,-,0,0</sub> |  | 1.5<br><sub>2,2,-,1,1</sub> |  | 1.6<br><sub>0,0,-,2,0</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.7 | 0.1 | 0.5 | 6.3 |
| Tarris Reed Jr. (SAS) | 63% | 8.5<br><sub>15,-,-,6,9</sub> | 2.4<br><sub>7,-,-,0,0</sub> |  | 3.2<br><sub>7,-,-,1,3</sub> |  | 0.4<br><sub>1,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.4 | 0.6 | 6.0 |
| Ja'Kobi Gillespie (SAS) | 72% | 7.1<br><sub>15,7,-,-,3</sub> | 2.4<br><sub>3,0,-,-,0</sub> |  | 0.8<br><sub>2,1,-,-,0</sub> |  | 0.8<br><sub>4,0,-,-,0</sub> |  | 0.2<br><sub>1,0,-,-,0</sub> |  | 0.2 | 0.1 | 0.2 | 3.9 |
| Maliq Brown (SAS) | 58% | 6.4<br><sub>1,-,-,-,-</sub> | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 1.9 |
| David Jones Garcia (SAS) | 52% | 5.7<br><sub>2,-,-,-,-</sub> | 2.3<br><sub>2,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.0 |
| Scottie Barnes (TOR) | 98% | 36.1<br><sub>-,37,38,36,38</sub> | 24.4<br><sub>-,29,31,34,41</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 7.0<br><sub>-,5,5,1,10</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>-,5,8,5,4</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 1.1<br><sub>-,0,2,2,2</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.4 | 1.2 | 3.0 | 37.9 |
| Immanuel Quickley (TOR) | 96% | 33.1<br><sub>34,33,32,38,33</sub> | 18.1<br><sub>24,18,13,24,18</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>3,3,3,10,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 7.0<br><sub>5,10,6,14,14</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>4,3,2,4,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.1 | 1.7 | 29.2 |
| Ja'Kobe Walter (TOR) | 99% | 32.4<br><sub>38,33,36,24,36</sub> | 11.8<br><sub>18,8,15,3,15</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>7,3,6,3,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>6,3,2,3,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 2.0<br><sub>3,2,2,0,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.3 | 0.2 | 1.0 | 18.1 |
| Jakob Poeltl (TOR) | 97% | 27.4<br><sub>29,32,28,35,27</sub> | 11.4<br><sub>8,10,15,17,6</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 7.8<br><sub>9,9,10,9,7</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>5,3,3,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.8 | 1.4 | 21.6 |
| Collin Murray-Boyles (TOR) | 88% | 26.0<br><sub>5,-,24,25,27</sub> | 11.9<br><sub>1,-,6,19,18</sub> |  | 5.6<br><sub>2,-,10,7,5</sub> |  | 2.0<br><sub>1,-,1,1,0</sub> |  | 0.5<br><sub>0,-,0,1,0</sub> |  | 1.1 | 0.9 | 1.6 | 19.5 |
| Allen Graves (TOR) | 99% | 24.6<br><sub>31,33,31,33,23</sub> | 7.7<br><sub>9,20,7,9,7</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>4,10,2,9,3</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.1<br><sub>0,1,0,1,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0<br><sub>1,2,2,3,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.8 | 0.3 | 0.6 | 13.1 |
| Jamal Shead (TOR) | 99% | 22.2<br><sub>24,15,26,18,20</sub> | 7.6<br><sub>15,0,11,4,4</sub> |  | 1.8<br><sub>1,1,2,2,3</sub> |  | 5.5<br><sub>6,4,6,7,6</sub> |  | 0.9<br><sub>1,0,3,0,0</sub> |  | 0.8 | 0.2 | 1.5 | 14.9 |
| Jamison Battle (TOR) | 99% | 21.0<br><sub>33,20,13,23,21</sub> | 8.7<br><sub>19,10,13,9,2</sub> |  | 2.8<br><sub>5,5,2,3,4</sub> |  | 0.8<br><sub>0,0,0,0,1</sub> |  | 1.4<br><sub>5,2,3,1,0</sub> |  | 0.4 | 0.1 | 0.5 | 12.3 |
| Trayce Jackson-Davis (TOR) | 64% | 11.7<br><sub>17,16,5,-,11</sub> | 4.2<br><sub>3,8,0,-,7</sub> |  | 3.5<br><sub>7,2,2,-,3</sub> |  | 0.8<br><sub>1,1,0,-,1</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.6 | 0.5 | 0.5 | 8.5 |
| Alijah Martin (TOR) | 98% | 9.6<br><sub>17,16,8,7,5</sub> | 3.3<br><sub>2,0,0,5,0</sub> |  | 1.4<br><sub>2,2,2,0,0</sub> |  | 0.6<br><sub>0,1,0,0,0</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 0.4 | 0.1 | 0.6 | 5.3 |
| Nate Bittle (TOR) | 3% | 8.6 | 3.5 |  | 1.5 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.4 | 5.8 |
| Kyle Anderson (TOR) | 38% | 8.3<br><sub>4,-,-,-,-</sub> | 2.5<br><sub>0,-,-,-,-</sub> |  | 1.5<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.4 | 5.5 |
| Malachi Smith (TOR) | 58% | 7.7<br><sub>8,5,-,-,-</sub> | 2.6<br><sub>0,2,-,-,-</sub> |  | 1.2<br><sub>1,0,-,-,-</sub> |  | 1.0<br><sub>3,1,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.8 |
| Kevin McCullar Jr. (TOR) | 16% | 7.4<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.4 |
| Jaden Bradley (TOR) | 35% | 6.7<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.7 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-02/`._
