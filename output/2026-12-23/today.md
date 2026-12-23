# NBA model · Wed 23 Dec 2026 (US date)

Updated **Thu 24 Dec, 02:51 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-23/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| GSW @ LAC | player points | Brandin Podziemski projected 19.6 pts vs DraftKings line 14.5 | minutes 34 vs 33 this season; scoring 0.57/min vs 0.51 this season, 0.49 last season; teammates out: III, Green, Melton, Moody (~130 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander PRA over 64.5 (65+) | OKC @ NOP | draftkings | 25.00 | 19.19 | 9.77 | 10.2% | 3.7% | 5.2% | +30.2% | +155.9% | 0.3% |
| Kevin Durant PRA over 49.5 (50+) | HOU @ PHI | draftkings | 19.80 | 15.53 | 8.11 | 12.3% | 4.7% | 6.4% | +27.5% | +144.0% | 0.4% |
| De'Andre Hunter AST over 3.5 (4+) | DAL @ SAC | draftkings | 9.00 | 7.44 | 4.18 | 23.9% | 10.4% | 13.4% | +20.9% | +115.1% | 0.7% |
| Devin Booker PA over 54.5 (55+) | IND @ PHX | draftkings | 22.00 | 18.21 | 10.27 | 9.7% | 4.2% | 5.5% | +20.8% | +114.3% | 0.2% |
| Kevin Durant PRA over 44.5 (45+) | HOU @ PHI | draftkings | 9.90 | 8.23 | 4.66 | 21.4% | 9.4% | 12.2% | +20.3% | +112.2% | 0.6% |
| Devin Booker PTS over 49.5 (50+) | IND @ PHX | draftkings | 27.00 | 22.52 | 12.86 | 7.8% | 3.5% | 4.4% | +19.8% | +109.9% | 0.2% |
| Devin Booker AST over 9.5 (10+) | IND @ PHX | draftkings | 19.20 | 16.13 | 9.28 | 10.8% | 4.9% | 6.2% | +19.1% | +106.8% | 0.3% |
| Kevin Durant PR over 44.5 (45+) | HOU @ PHI | draftkings | 17.80 | 15.04 | 8.73 | 11.5% | 5.2% | 6.7% | +18.4% | +103.9% | 0.3% |
| Devin Booker PA over 49.5 (50+) | IND @ PHX | draftkings | 12.40 | 10.55 | 6.19 | 16.1% | 7.5% | 9.5% | +17.6% | +100.2% | 0.4% |
| Anthony Davis AST over 5.5 (6+) | CLE @ WAS | draftkings | 15.80 | 13.53 | 8.05 | 12.4% | 5.9% | 7.4% | +16.7% | +96.3% | 0.3% |
| Giannis Antetokounmpo PTS over 49.5 (50+) | CHI @ MIA | draftkings | 29.00 | 25.06 | 15.12 | 6.6% | 3.2% | 4.0% | +15.7% | +91.7% | 0.1% |
| Devin Booker PTS over 44.5 (45+) | IND @ PHX | draftkings | 14.00 | 12.15 | 7.39 | 13.5% | 6.7% | 8.2% | +15.2% | +89.6% | 0.3% |
| Daniel Gafford BLK over 3.5 (4+) | DAL @ SAC | draftkings | 15.20 | 13.32 | 8.22 | 12.2% | 6.2% | 7.5% | +14.1% | +84.9% | 0.2% |
| Giannis Antetokounmpo PA over 54.5 (55+) | CHI @ MIA | draftkings | 22.00 | 19.31 | 11.97 | 8.3% | 4.2% | 5.2% | +13.9% | +83.7% | 0.2% |
| Kevin Durant PR over 39.5 (40+) | HOU @ PHI | draftkings | 8.80 | 7.76 | 4.85 | 20.6% | 10.6% | 12.9% | +13.4% | +81.6% | 0.4% |
| Daniel Gafford BLK over 2.5 (3+) | DAL @ SAC | draftkings | 6.41 | 5.68 | 3.57 | 28.0% | 14.6% | 17.6% | +12.9% | +79.5% | 0.6% |
| Yaxel Lendeborg AST over 7.5 (8+) | GSW @ LAC | draftkings | 12.60 | 11.27 | 7.22 | 13.9% | 7.4% | 8.9% | +11.8% | +74.5% | 0.2% |
| Cooper Flagg PTS over 49.5 (50+) | DAL @ SAC | draftkings | 29.00 | 25.97 | 16.67 | 6.0% | 3.2% | 3.9% | +11.7% | +74.0% | 0.1% |
| Devin Booker AST over 7.5 (8+) | IND @ PHX | draftkings | 6.39 | 5.78 | 3.77 | 26.5% | 14.6% | 17.3% | +10.6% | +69.5% | 0.5% |
| Darius Garland AST over 11.5 (12+) | GSW @ LAC | draftkings | 11.80 | 10.75 | 7.12 | 14.0% | 7.9% | 9.3% | +9.8% | +65.6% | 0.2% |
| Kevin Durant PRA over 39.5 (40+) | HOU @ PHI | draftkings | 4.77 | 4.35 | 2.89 | 34.6% | 19.6% | 23.0% | +9.6% | +65.0% | 0.6% |
| Shai Gilgeous-Alexander AST over 9.5 (10+) | OKC @ NOP | draftkings | 10.50 | 9.62 | 6.44 | 15.5% | 8.9% | 10.4% | +9.2% | +63.0% | 0.2% |
| Trae Young AST over 13.5 (14+) | CLE @ WAS | draftkings | 10.30 | 9.45 | 6.36 | 15.7% | 9.1% | 10.6% | +8.9% | +62.0% | 0.2% |
| Davion Mitchell AST over 13.5 (14+) | CHI @ MIA | draftkings | 14.20 | 13.05 | 8.82 | 11.3% | 6.6% | 7.7% | +8.7% | +61.0% | 0.2% |
| Cooper Flagg PRA over 64.5 (65+) | DAL @ SAC | draftkings | 19.40 | 17.89 | 12.12 | 8.2% | 4.8% | 5.6% | +8.5% | +60.0% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker AST over 6.5 (7+) | IND @ PHX | draftkings | 3.81 | 3.61 | 2.60 | 38.5% | 24.5% | 27.7% | +5.5% | +46.8% | 0.5% |

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| SAC to win | DAL @ SAC | draftkings | 3.33 | Domantas Sabonis | 26.8% | 31.6% | +10.8% |
| Stephen Curry AST over 5.5 (6+) | GSW @ LAC | draftkings | 3.46 | Stephen Curry | void | 50.6% | +5.3% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Mikel Brown Jr. PTS under 16.5 | SAS @ BKN | draftkings | 1.98 | 1.88 | 1.35 | 74.1% | 47.2% | 53.3% | +5.5% | +46.7% | 1.4% |
| Daniel Gafford BLK over 1.5 (2+) | DAL @ SAC | draftkings | 2.73 | 2.60 | 1.89 | 53.0% | 34.2% | 38.5% | +5.0% | +44.7% | 0.7% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| DET @ ATL | Thu 24 Dec 11:00 | 112.4–110.4 | DET 56% | 1.79 / 2.27 | ATL +2.5 | 222.5 | ATL -2.5 covers 38%; o219.5 56% |
| CHA @ ORL | Thu 24 Dec 11:00 | 106.8–109.0 | CHA 44% | 2.28 / 1.78 | ORL -2.5 | 215.5 | ORL -3.5 covers 47%; o207.5 67% |
| CLE @ WAS | Thu 24 Dec 11:00 | 118.6–111.8 | CLE 69% | 1.45 / 3.20 | WAS +7.5 | 230.5 | WAS +7.5 covers 51%; o227.5 56% |
| POR @ BOS | Thu 24 Dec 11:30 | 105.1–117.5 | POR 19% | 5.30 / 1.23 | BOS -12.5 | 222.5 | BOS -10.5 covers 56%; o215.5 65% |
| SAS @ BKN | Thu 24 Dec 11:30 | 116.0–106.5 | SAS 76% | 1.32 / 4.10 | BKN +9.5 | 222.5 | BKN +11.5 covers 56%; o215.5 64% |
| CHI @ MIA | Thu 24 Dec 11:30 | 115.6–124.3 | CHI 26% | 3.78 / 1.36 | MIA -8.5 | 239.5 | MIA -8.5 covers 51%; o237.5 54% |
| UTA @ NYK | Thu 24 Dec 11:30 | 109.5–115.8 | UTA 33% | 3.01 / 1.50 | NYK -6.5 | 225.5 | NYK -6.5 covers 49%; o223.5 54% |
| HOU @ PHI | Thu 24 Dec 11:30 | 112.6–105.5 | HOU 69% | 1.45 / 3.24 | PHI +7.5 | 217.5 | PHI +5.5 covers 45%; o223.5 38% |
| TOR @ MEM | Thu 24 Dec 12:00 | 106.9–111.5 | TOR 37% | 2.68 / 1.60 | MEM -4.5 | 218.5 | MEM -6.5 covers 44%; o216.5 54% |
| MIN @ MIL | Thu 24 Dec 12:00 | 117.9–107.8 | MIN 76% | 1.31 / 4.21 | MIL +9.5 | 225.5 | MIL +10.5 covers 51%; o228.5 44% |
| OKC @ NOP | Thu 24 Dec 12:00 | 117.2–113.1 | OKC 62% | 1.62 / 2.62 | NOP +4.5 | 230.5 | NOP -1.5 covers 35%; o227.5 55% |
| IND @ PHX | Thu 24 Dec 13:00 | 110.5–112.2 | IND 45% | 2.20 / 1.83 | PHX -1.5 | 222.5 | PHX -3.5 covers 45%; o225.5 44% |
| DEN @ LAL | Thu 24 Dec 14:00 | 111.5–117.8 | DEN 33% | 3.04 / 1.49 | LAL -6.5 | 229.5 | LAL -4.5 covers 55%; o232.5 43% |
| DAL @ SAC | Thu 24 Dec 14:00 | 118.2–109.5 | DAL 73% | 1.37 / 3.73 | SAC +8.5 | 227.5 | SAC +7.5 covers 47%; o227.5 50% |
| GSW @ LAC | Thu 24 Dec 14:30 | 110.1–110.6 | GSW 49% | 2.05 / 1.95 | LAC +0.5 | 220.5 | LAC +4.5 covers 63%; o228.5 33% |

### DET @ ATL
Out: Mouhamed Gueye (ATL), Jalen Johnson (ATL), CJ McCollum (ATL), Asa Newell (ATL), Aaron Wiggins (ATL), Cade Cunningham (DET), Jalen Duren (DET), Taurean Prince (DET)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Corey Kispert REB over 3.5 (4+) | DET @ ATL | draftkings | 2.32 | 2.29 | 1.84 | 54.3% | 40.5% | 43.6% | +1.1% | +26.0% | 0.2% |
| Isaiah Joe RA under 5.5 | DET @ ATL | draftkings | 2.09 | 2.08 | 1.68 | 59.7% | 44.8% | 48.1% | +0.6% | +24.8% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.4–110.4 | DET 56% | 1.79 / 2.27 | ATL +2.5 | 222.5 | ATL -2.5 covers 38%; o219.5 56% |
| Expected (weighted by chance each plays) | 112.4–110.3 | DET 56% | 1.80 / 2.26 | ATL +2.5 | 222.5 | ATL -2.5 covers 38%; o219.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rafael Castro (ATL) | Questionable | 55% | 8.6 | 3.6 | 1.5 | 0.8 | 0.2 | 0.3 | 0.2 | 0.4 | 6.0 | small |

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 31.3<br><sub>35,31,36,31,36</sub> | 15.9<br><sub>21,14,15,23,21</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>2,5,1,1,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 4.5<br><sub>3,5,5,4,6</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>5,2,3,4,5</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.3 | 2.2 | 23.5 |
| Duncan Robinson | 99% | 29.1<br><sub>32,30,29,34,33</sub> | 14.4<br><sub>10,17,11,15,22</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>3,3,1,3,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>2,4,2,6,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.5<br><sub>1,3,3,5,5</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.2 | 1.1 | 19.0 |
| Ausar Thompson | 99% | 28.8<br><sub>32,28,31,30,31</sub> | 11.8<br><sub>12,12,18,12,12</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 7.3<br><sub>9,11,13,8,5</sub> | 8.5<br><sub>o 42% · u 58%</sub> | 5.1<br><sub>6,5,4,7,13</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.7 | 1.1 | 1.9 | 24.2 |
| Isaiah Joe | 98% | 26.9<br><sub>35,-,31,27,30</sub> | 13.2<br><sub>15,-,13,6,14</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>4,-,0,4,0</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>7,-,3,1,8</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>3,-,3,0,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.2 | 1.1 | 18.3 |
| John Collins | 99% | 26.5<br><sub>18,30,30,30,31</sub> | 13.7<br><sub>8,15,13,16,17</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>1,5,13,10,5</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>2,2,3,4,0</sub> |  | 1.5<br><sub>0,3,1,3,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.7 | 1.7 | 20.6 |
| Kevin Huerter | 99% | 25.7<br><sub>19,22,34,29,25</sub> | 10.6<br><sub>8,10,17,15,8</sub> |  | 2.9<br><sub>1,3,2,2,3</sub> |  | 2.9<br><sub>3,3,6,6,2</sub> |  | 1.3<br><sub>0,1,3,3,0</sub> |  | 1.0 | 0.5 | 1.4 | 16.4 |
| Paul Reed | 91% | 20.2<br><sub>-,-,-,18,21</sub> | 9.9<br><sub>-,-,-,4,12</sub> |  | 5.9<br><sub>-,-,-,5,8</sub> |  | 1.6<br><sub>-,-,-,1,2</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 1.2 | 0.9 | 1.2 | 17.4 |
| Ronald Holland II | 99% | 14.9<br><sub>16,21,16,18,12</sub> | 6.6<br><sub>9,11,11,7,9</sub> |  | 3.0<br><sub>3,3,2,4,2</sub> |  | 1.1<br><sub>0,2,3,2,1</sub> |  | 0.5<br><sub>0,1,1,1,1</sub> |  | 0.8 | 0.3 | 0.8 | 10.7 |
| Javonte Green | 99% | 11.9<br><sub>-,-,-,7,9</sub> | 4.6<br><sub>-,-,-,3,6</sub> |  | 1.8<br><sub>-,-,-,0,0</sub> |  | 0.4<br><sub>-,-,-,0,1</sub> |  | 0.5<br><sub>-,-,-,0,2</sub> |  | 0.7 | 0.2 | 0.4 | 6.8 |
| Ebuka Okorie | 88% | 10.2<br><sub>15,19,12,16,12</sub> | 5.1<br><sub>10,4,8,14,6</sub> |  | 0.6<br><sub>0,0,1,0,0</sub> |  | 0.9<br><sub>0,2,2,1,1</sub> |  | 0.3<br><sub>0,0,1,2,0</sub> |  | 0.4 | 0.1 | 0.7 | 6.7 |
| Tolu Smith | 58% | 9.4<br><sub>25,16,18,-,-</sub> | 3.5<br><sub>4,0,9,-,-</sub> |  | 3.5<br><sub>9,6,5,-,-</sub> |  | 0.5<br><sub>3,1,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.2 | 0.5 | 0.6 | 7.5 |
| Ugonna Onyenso | 2% | 8.4 | 3.9 |  | 1.5 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.5 | 6.2 |
| Elijah Harkless | 38% | 7.7<br><sub>-,2,-,-,-</sub> | 2.9<br><sub>-,0,-,-,-</sub> |  | 1.0<br><sub>-,0,-,-,-</sub> |  | 1.7<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.7 | 5.5 |
| Chaz Lanier | 52% | 6.7<br><sub>10,23,3,-,-</sub> | 2.6<br><sub>5,14,3,-,-</sub> |  | 0.5<br><sub>0,1,0,-,-</sub> |  | 0.4<br><sub>0,3,0,-,-</sub> |  | 0.3<br><sub>1,4,1,-,-</sub> |  | 0.2 | 0.0 | 0.1 | 3.6 |
| Isaac Jones | 38% | 5.9<br><sub>5,-,-,-,-</sub> | 2.0<br><sub>4,-,-,-,-</sub> |  | 1.7<br><sub>1,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.0 |

</details>

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nickeil Alexander-Walker | 99% | 35.7<br><sub>34,31,33,32,36</sub> | 25.2<br><sub>24,15,32,24,22</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>3,1,4,7,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.5<br><sub>2,3,4,6,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>3,3,5,3,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.7 | 2.8 | 32.4 |
| Dyson Daniels | 99% | 35.6<br><sub>27,30,35,33,34</sub> | 11.0<br><sub>2,7,12,8,6</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 8.6<br><sub>4,15,11,9,6</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>3,11,8,7,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 0.5<br><sub>0,0,0,0,0</sub> |  | 2.9 | 0.5 | 1.9 | 26.0 |
| Onyeka Okongwu | 99% | 34.3<br><sub>25,28,29,26,36</sub> | 17.0<br><sub>22,18,17,9,28</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 8.6<br><sub>5,5,8,8,10</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 3.0<br><sub>3,2,2,3,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>2,4,3,1,6</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.1 | 1.1 | 1.9 | 28.5 |
| Kingston Flemings | 93% | 33.8<br><sub>39,34,35,33,36</sub> | 11.8<br><sub>16,18,19,12,14</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>4,2,6,2,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 6.4<br><sub>17,6,3,6,8</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 0.9<br><sub>0,0,2,2,0</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 1.0 | 0.3 | 3.0 | 22.3 |
| Luguentz Dort | 99% | 33.0<br><sub>-,29,33,30,33</sub> | 11.9<br><sub>-,5,11,6,15</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>-,3,5,4,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>-,1,4,0,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>-,1,0,2,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.4 | 0.4 | 1.4 | 17.7 |
| Corey Kispert | 96% | 26.0<br><sub>20,19,25,31,21</sub> | 14.0<br><sub>10,7,16,15,9</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>8,2,4,3,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>1,1,2,5,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>2,1,2,2,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.4 | 0.2 | 1.2 | 20.0 |
| Zuby Ejiofor | 98% | 22.0<br><sub>27,19,20,18,18</sub> | 8.2<br><sub>13,7,9,8,12</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>8,4,8,3,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.4<br><sub>0,0,1,1,0</sub> |  | 0.8<br><sub>2,0,2,1,2</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.5 | 0.5 | 1.0 | 14.3 |
| Jock Landale | 76% | 17.9<br><sub>23,11,19,22,12</sub> | 7.8<br><sub>19,7,4,9,0</sub> |  | 4.6<br><sub>8,3,5,5,3</sub> |  | 1.5<br><sub>2,0,1,4,2</sub> |  | 0.8<br><sub>5,1,0,0,0</sub> |  | 0.5 | 0.6 | 0.9 | 13.9 |
| RayJ Dennis | 58% | 11.9<br><sub>-,4,-,9,11</sub> | 5.0<br><sub>-,4,-,5,2</sub> |  | 1.6<br><sub>-,1,-,0,0</sub> |  | 1.9<br><sub>-,0,-,1,0</sub> |  | 0.6<br><sub>-,0,-,1,0</sub> |  | 0.4 | 0.2 | 0.9 | 8.4 |
| Jalen Wilson | 48% | 10.3<br><sub>-,3,-,6,-</sub> | 4.2<br><sub>-,0,-,3,-</sub> |  | 1.7<br><sub>-,0,-,1,-</sub> |  | 0.7<br><sub>-,0,-,0,-</sub> |  | 0.3<br><sub>-,0,-,1,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.5 |
| Dorian Finney-Smith | 48% | 9.1<br><sub>-,4,-,-,4</sub> | 2.2<br><sub>-,0,-,-,2</sub> |  | 1.5<br><sub>-,0,-,-,1</sub> |  | 0.5<br><sub>-,0,-,-,0</sub> |  | 0.2<br><sub>-,0,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.1 |

</details>


### CHA @ ORL
Out: Paolo Banchero (ORL), Goga Bitadze (ORL), Jonathan Isaac (ORL), Noah Penda (ORL), Franz Wagner (ORL), Moussa Diabate (CHA), Kon Knueppel (CHA)

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 35.1<br><sub>33,32,36,43,37</sub> | 17.7<br><sub>4,7,14,28,17</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 8.6<br><sub>9,6,8,8,16</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>3,3,6,3,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>0,1,3,2,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.9 | 2.8 | 28.9 |
| Grayson Allen | 99% | 32.6<br><sub>29,28,36,39,36</sub> | 15.0<br><sub>16,7,28,8,22</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>0,3,1,4,6</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>2,5,4,2,4</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>4,1,5,0,5</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.3 | 1.6 | 21.7 |
| Brandon Miller | 99% | 32.2<br><sub>33,32,17,38,31</sub> | 19.3<br><sub>23,23,7,18,14</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>4,13,5,2,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>4,6,4,4,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 2.9<br><sub>2,1,1,2,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.7 | 2.1 | 27.0 |
| Coby White | 88% | 29.1<br><sub>30,28,-,36,25</sub> | 19.9<br><sub>21,21,-,30,18</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>2,5,-,1,0</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 4.1<br><sub>6,2,-,4,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>1,3,-,6,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.2 | 2.6 | 27.2 |
| Dennis Schroder | 91% | 21.6<br><sub>12,18,23,16,18</sub> | 7.1<br><sub>2,5,6,2,6</sub> | 5.5 · –<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>2,2,1,0,6</sub> |  | 3.3<br><sub>4,2,6,4,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 0.7<br><sub>0,0,2,0,0</sub> |  | 0.7 | 0.1 | 1.5 | 12.7 |
| Ryan Kalkbrenner | 99% | 20.8<br><sub>18,21,26,17,26</sub> | 5.7<br><sub>5,7,16,4,10</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 5.9<br><sub>3,10,13,6,7</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>3,0,1,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.4 | 0.9 | 12.7 |
| Christian Anderson | 98% | 17.6<br><sub>16,19,25,14,18</sub> | 6.6<br><sub>12,14,16,2,7</sub> | 5.5 · –<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>3,2,3,3,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.0<br><sub>2,1,4,1,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0<br><sub>4,4,4,0,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.5 | 0.2 | 1.1 | 10.7 |
| Grant Williams | 98% | 17.6<br><sub>22,20,29,13,11</sub> | 5.9<br><sub>8,6,11,5,0</sub> |  | 2.5<br><sub>0,2,4,1,1</sub> |  | 1.0<br><sub>0,1,1,0,0</sub> |  | 0.8<br><sub>2,2,3,1,0</sub> |  | 0.5 | 0.5 | 0.6 | 9.4 |
| Tidjane Salaun | 86% | 15.3<br><sub>15,14,18,12,15</sub> | 5.5<br><sub>9,9,12,6,10</sub> |  | 3.2<br><sub>2,5,3,2,2</sub> |  | 0.7<br><sub>0,0,3,1,0</sub> |  | 0.8<br><sub>3,3,4,2,2</sub> |  | 0.4 | 0.3 | 0.6 | 9.4 |
| Royce O'Neale | 25% | 14.2<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.5 | 7.1 |
| Sion James | 64% | 11.4<br><sub>4,3,14,-,-</sub> | 2.8<br><sub>0,0,4,-,-</sub> |  | 1.8<br><sub>1,0,2,-,-</sub> |  | 0.9<br><sub>0,0,1,-,-</sub> |  | 0.2<br><sub>0,0,1,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.5 |
| Hannes Steinbach | 52% | 9.1<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 6.2 |
| Michael Ajayi | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Kylan Boswell | 2% | 8.4 | 3.4 |  | 1.4 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.4 | 5.7 |
| Liam McNeeley | 38% | 7.7<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.5 |
| PJ Hall | 26% | 7.5<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.4 | 0.5 | 5.5 |

</details>

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Desmond Bane | 99% | 35.6<br><sub>28,31,37,35,27</sub> | 21.2<br><sub>18,22,12,22,30</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,3,5,2,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>4,3,4,4,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>4,7,2,5,7</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.4 | 1.8 | 28.8 |
| Tristan da Silva | 98% | 32.8<br><sub>33,25,33,36,31</sub> | 14.5<br><sub>17,7,12,17,13</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>5,1,4,4,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>5,0,1,2,2</sub> |  | 2.5<br><sub>3,1,3,3,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.3 | 1.2 | 20.5 |
| Wendell Carter Jr. | 99% | 32.4<br><sub>26,21,-,35,26</sub> | 11.8<br><sub>7,11,-,7,15</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 8.0<br><sub>7,8,-,10,7</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>0,0,-,2,2</sub> |  | 0.9<br><sub>1,3,-,1,0</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 0.8 | 0.8 | 1.4 | 21.7 |
| Anthony Black | 99% | 31.3<br><sub>31,31,33,26,28</sub> | 13.5<br><sub>26,7,9,4,11</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>3,3,5,5,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>8,1,5,4,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>5,0,1,0,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.5 | 0.6 | 1.9 | 22.6 |
| Jalen Suggs | 99% | 30.7<br><sub>31,26,36,32,25</sub> | 16.2<br><sub>26,11,45,21,22</sub> | 17.5 · –<br><sub>o 45% · u 55%</sub> | 4.9<br><sub>10,3,7,9,2</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 5.3<br><sub>7,7,7,3,11</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>3,1,3,2,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.6 | 0.5 | 2.7 | 26.4 |
| Nikola Vucevic | 96% | 24.5<br><sub>13,12,33,31,26</sub> | 9.3<br><sub>4,13,6,3,18</sub> | 10.5 · –<br><sub>o 45% · u 55%</sub> | 6.4<br><sub>5,6,11,9,7</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>2,2,2,6,3</sub> |  | 1.0<br><sub>0,1,0,1,2</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.4 | 0.5 | 0.9 | 18.1 |
| Kevin Porter Jr. | 91% | 22.2<br><sub>21,21,18,23,19</sub> | 11.7<br><sub>10,15,4,13,12</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>5,4,1,4,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>0,6,1,1,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.8<br><sub>2,2,0,0,1</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 1.3 | 0.2 | 1.7 | 18.9 |
| Jevon Carter | 80% | 15.5<br><sub>12,19,17,-,17</sub> | 5.3<br><sub>2,9,2,-,0</sub> |  | 1.5<br><sub>1,0,0,-,4</sub> |  | 1.6<br><sub>3,3,1,-,1</sub> |  | 0.8<br><sub>0,2,0,-,0</sub> |  | 0.7 | 0.2 | 0.5 | 8.3 |
| Colin Castleton | 52% | 13.1<br><sub>4,3,-,-,17</sub> | 3.7<br><sub>0,3,-,-,2</sub> |  | 3.5<br><sub>1,1,-,-,3</sub> |  | 0.8<br><sub>0,0,-,-,1</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.3 | 0.6 | 7.9 |
| Jamal Cain | 58% | 12.7<br><sub>4,7,-,-,6</sub> | 4.5<br><sub>3,1,-,-,5</sub> |  | 2.4<br><sub>1,0,-,-,5</sub> |  | 0.6<br><sub>0,0,-,-,0</sub> |  | 0.5<br><sub>1,0,-,-,1</sub> |  | 0.3 | 0.1 | 0.5 | 7.5 |
| Jase Richardson | 58% | 12.3<br><sub>4,8,-,-,12</sub> | 4.4<br><sub>4,4,-,-,3</sub> |  | 1.2<br><sub>0,2,-,-,0</sub> |  | 1.3<br><sub>0,2,-,-,3</sub> |  | 0.3<br><sub>0,0,-,-,1</sub> |  | 0.5 | 0.1 | 0.5 | 7.0 |
| Alex Morales | 58% | 9.3<br><sub>4,4,-,-,6</sub> | 2.1<br><sub>0,0,-,-,5</sub> |  | 1.5<br><sub>1,0,-,-,0</sub> |  | 0.8<br><sub>0,1,-,-,1</sub> |  | 0.1<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.3 |

</details>


### CLE @ WAS
Out: Justin Champagnie (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS), Nae'Qwan Tomlin (CLE)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 118.6–111.8 | CLE 69% | 1.45 / 3.20 | WAS +7.5 | 230.5 | WAS +7.5 covers 51%; o227.5 56% |
| Expected (weighted by chance each plays) | 118.7–111.6 | CLE 69% | 1.44 / 3.26 | WAS +7.5 | 230.5 | WAS +7.5 covers 51%; o227.5 55% |
| if Peyton Watson plays | 118.8–111.5 | CLE 70% | 1.43 / 3.32 | WAS +7.5 | 230.5 | WAS +7.5 covers 50%; o227.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaylon Tyson (CLE) | Questionable | 55% | 15.9 | 5.7 | 2.6 | 1.4 | 0.7 | 0.5 | 0.2 | 0.8 | 9.6 | small |
| Peyton Watson (CLE) | Questionable | 55% | 25.7 | 11.4 | 4.2 | 1.8 | 1.1 | 0.8 | 1.0 | 1.3 | 17.3 | full tables below |

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell | 99% | 36.6<br><sub>36,34,35,37,35</sub> | 29.7<br><sub>23,18,26,28,18</sub> | 25.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>6,3,3,2,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.6<br><sub>7,7,3,4,7</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 3.1<br><sub>2,3,2,5,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.6 | 0.3 | 2.9 | 40.0 |
| James Harden | 99% | 36.5<br><sub>36,33,36,34,35</sub> | 22.2<br><sub>24,26,13,22,17</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>5,4,7,4,2</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 7.4<br><sub>9,7,7,8,7</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 3.0<br><sub>3,4,3,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.5 | 3.3 | 34.6 |
| Evan Mobley | 99% | 35.1<br><sub>35,35,29,36,36</sub> | 19.1<br><sub>12,24,12,13,22</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 9.6<br><sub>8,12,6,9,12</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>4,2,4,1,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>2,3,0,2,4</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.9 | 1.3 | 1.8 | 32.4 |
| Sam Merrill | 99% | 31.8<br><sub>30,30,32,22,34</sub> | 11.6<br><sub>12,12,6,6,26</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>2,3,3,3,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.7<br><sub>2,2,5,4,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.4<br><sub>4,4,2,2,8</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 0.8 | 17.7 |
| Jarrett Allen | 98% | 31.2<br><sub>32,28,28,27,32</sub> | 14.7<br><sub>15,14,12,11,11</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 9.8<br><sub>12,7,7,5,11</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>2,3,2,0,5</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.3 | 1.3 | 26.6 |
| Craig Porter Jr. | 72% | 23.4<br><sub>-,17,14,26,29</sub> | 5.2<br><sub>-,11,2,6,0</sub> | 4.5 · –<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>-,3,2,7,8</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>-,3,2,8,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.3<br><sub>-,1,0,1,0</sub> |  | 1.1 | 0.8 | 1.3 | 14.1 |
| Meleek Thomas | 99% | 23.2<br><sub>17,18,23,20,18</sub> | 10.3<br><sub>13,8,16,5,5</sub> |  | 2.8<br><sub>2,2,3,2,4</sub> |  | 1.8<br><sub>1,0,2,0,3</sub> |  | 1.6<br><sub>2,2,3,1,1</sub> |  | 1.0 | 0.2 | 1.1 | 14.8 |
| Thomas Bryant | 76% | 16.2<br><sub>-,15,13,12,17</sub> | 7.8<br><sub>-,5,5,12,8</sub> |  | 4.5<br><sub>-,2,2,3,2</sub> |  | 0.8<br><sub>-,2,0,2,0</sub> |  | 1.0<br><sub>-,1,0,4,2</sub> |  | 0.4 | 0.4 | 0.6 | 13.1 |
| Tyrese Proctor | 52% | 15.5<br><sub>5,3,-,-,-</sub> | 5.7<br><sub>0,0,-,-,-</sub> |  | 2.1<br><sub>1,2,-,-,-</sub> |  | 1.6<br><sub>0,0,-,-,-</sub> |  | 0.7<br><sub>0,0,-,-,-</sub> |  | 0.5 | 0.1 | 0.8 | 9.4 |
| Mario Hezonja | 48% | 13.4<br><sub>-,3,-,-,-</sub> | 5.4<br><sub>-,3,-,-,-</sub> |  | 3.7<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 10.2 |
| Norchad Omier | 63% | 11.1<br><sub>15,3,-,-,3</sub> | 3.4<br><sub>4,2,-,-,0</sub> |  | 4.1<br><sub>5,0,-,-,2</sub> |  | 0.9<br><sub>0,1,-,-,0</sub> |  | 0.1<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.2 | 0.5 | 8.5 |

</details>

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa | 99% | 35.0<br><sub>34,32,36,37,35</sub> | 17.0<br><sub>15,19,18,10,23</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>4,5,6,9,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.7<br><sub>4,4,2,6,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>3,1,3,0,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.5 | 2.2 | 28.1 |
| Anthony Davis | 99% | 34.8<br><sub>33,38,-,35,33</sub> | 23.7<br><sub>25,31,-,23,15</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 11.6<br><sub>13,19,-,9,16</sub> | 11.5<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>1,3,-,3,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.6<br><sub>0,1,-,0,1</sub> |  | 1.1 | 1.5 | 2.0 | 38.6 |
| Trae Young | 99% | 34.0<br><sub>31,36,33,37,34</sub> | 18.2<br><sub>17,17,13,21,12</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>3,2,2,3,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 9.8<br><sub>6,12,10,9,11</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>2,0,2,5,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 2.8 | 30.7 |
| Kyshawn George | 99% | 33.8<br><sub>31,29,34,33,37</sub> | 16.8<br><sub>5,9,18,18,23</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>9,2,6,3,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 4.3<br><sub>4,1,6,1,3</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>0,0,2,3,2</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.1 | 1.1 | 2.3 | 25.9 |
| Alex Sarr | 99% | 25.7<br><sub>31,18,29,28,27</sub> | 10.9<br><sub>17,5,18,11,12</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 6.2<br><sub>4,8,5,9,5</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>2,1,2,2,1</sub> |  | 1.2<br><sub>3,0,3,2,2</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.7 | 1.4 | 1.1 | 18.9 |
| Bilal Coulibaly | 99% | 21.4<br><sub>12,24,20,17,26</sub> | 6.4<br><sub>0,6,6,2,8</sub> |  | 3.0<br><sub>1,3,4,2,2</sub> |  | 1.3<br><sub>1,1,0,1,0</sub> |  | 0.7<br><sub>0,0,0,0,1</sub> |  | 0.9 | 0.6 | 0.8 | 10.8 |
| Will Riley | 98% | 20.0<br><sub>18,28,28,22,26</sub> | 8.0<br><sub>5,15,10,4,13</sub> |  | 2.2<br><sub>1,1,2,1,4</sub> |  | 1.3<br><sub>2,0,1,0,2</sub> |  | 0.8<br><sub>1,1,2,0,1</sub> |  | 0.7 | 0.2 | 0.9 | 11.4 |
| Tre Johnson | 99% | 14.4<br><sub>19,6,20,-,13</sub> | 6.2<br><sub>8,0,9,-,3</sub> |  | 1.4<br><sub>2,0,3,-,2</sub> |  | 0.7<br><sub>1,0,2,-,0</sub> |  | 0.8<br><sub>2,0,2,-,1</sub> |  | 0.4 | 0.1 | 0.7 | 8.3 |
| Khris Middleton | 96% | 12.0<br><sub>5,13,16,13,6</sub> | 3.6<br><sub>1,3,5,2,0</sub> |  | 1.7<br><sub>0,0,0,3,1</sub> |  | 1.1<br><sub>0,1,2,0,0</sub> |  | 0.3<br><sub>0,1,1,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 6.3 |
| Bub Carrington | 72% | 9.8<br><sub>17,14,6,15,4</sub> | 3.3<br><sub>5,9,3,8,0</sub> |  | 1.1<br><sub>0,4,1,2,1</sub> |  | 1.2<br><sub>0,1,1,0,0</sub> |  | 0.4<br><sub>1,3,1,2,0</sub> |  | 0.3 | 0.1 | 0.6 | 5.6 |
| Deandre Ayton | 48% | 9.3<br><sub>-,-,20,-,-</sub> | 2.9<br><sub>-,-,8,-,-</sub> |  | 3.1<br><sub>-,-,11,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 6.3 |
| Anthony Gill | 16% | 7.5<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |
| Felix Okpara | 48% | 5.9<br><sub>3,-,-,-,-</sub> | 2.4<br><sub>4,-,-,-,-</sub> |  | 1.5<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 4.4 |
| Tre Mann | 48% | 5.8<br><sub>3,-,-,3,-</sub> | 2.1<br><sub>0,-,-,3,-</sub> |  | 0.8<br><sub>1,-,-,0,-</sub> |  | 0.7<br><sub>1,-,-,0,-</sub> |  | 0.1<br><sub>0,-,-,1,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.6 |
| John Ukomadu | 38% | 5.8<br><sub>3,-,-,-,-</sub> | 2.0<br><sub>1,-,-,-,-</sub> |  | 1.6<br><sub>1,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.9 |

</details>

<details><summary>if Peyton Watson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell (CLE) | 99% | 35.1<br><sub>36,34,35,37,35</sub> | 27.4<br><sub>23,18,26,28,18</sub> | 25.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>6,3,3,2,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.2<br><sub>7,7,3,4,7</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 3.0<br><sub>2,3,2,5,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.6 | 0.3 | 2.7 | 37.2 |
| James Harden (CLE) | 99% | 34.8<br><sub>36,33,36,34,35</sub> | 20.5<br><sub>24,26,13,22,17</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>5,4,7,4,2</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 7.0<br><sub>9,7,7,8,7</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.8<br><sub>3,4,3,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.5 | 3.1 | 32.3 |
| Evan Mobley (CLE) | 99% | 33.9<br><sub>35,35,29,36,36</sub> | 18.4<br><sub>12,24,12,13,22</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 9.2<br><sub>8,12,6,9,12</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>4,2,4,1,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>2,3,0,2,4</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.9 | 1.3 | 1.7 | 31.2 |
| Jarrett Allen (CLE) | 98% | 29.3<br><sub>32,28,28,27,32</sub> | 14.1<br><sub>15,14,12,11,11</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 9.2<br><sub>12,7,7,5,11</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>2,3,2,0,5</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.3 | 1.2 | 25.3 |
| Sam Merrill (CLE) | 99% | 27.7<br><sub>30,30,32,22,34</sub> | 9.7<br><sub>12,12,6,6,26</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>2,3,3,3,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.3<br><sub>2,2,5,4,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>4,4,2,2,8</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.2 | 0.7 | 15.0 |
| Peyton Watson (CLE) | 100% | 25.7<br><sub>21,18,30,26,-</sub> | 11.4<br><sub>10,7,17,16,-</sub> | 10.5 · – | 4.2<br><sub>2,4,3,3,-</sub> | 3.5 | 1.8<br><sub>0,1,0,1,-</sub> |  | 1.1<br><sub>0,1,2,0,-</sub> | 1.5 | 0.8 | 1.0 | 1.3 | 17.3 |
| Meleek Thomas (CLE) | 99% | 19.5<br><sub>17,18,23,20,18</sub> | 8.7<br><sub>13,8,16,5,5</sub> |  | 2.4<br><sub>2,2,3,2,4</sub> |  | 1.5<br><sub>1,0,2,0,3</sub> |  | 1.3<br><sub>2,2,3,1,1</sub> |  | 0.8 | 0.1 | 0.9 | 12.6 |
| Craig Porter Jr. (CLE) | 72% | 18.2<br><sub>-,17,14,26,29</sub> | 4.1<br><sub>-,11,2,6,0</sub> | 4.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>-,3,2,7,8</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>-,3,2,8,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.2<br><sub>-,1,0,1,0</sub> |  | 0.9 | 0.6 | 1.0 | 11.1 |
| Thomas Bryant (CLE) | 76% | 14.5<br><sub>-,15,13,12,17</sub> | 7.2<br><sub>-,5,5,12,8</sub> |  | 4.1<br><sub>-,2,2,3,2</sub> |  | 0.8<br><sub>-,2,0,2,0</sub> |  | 0.8<br><sub>-,1,0,4,2</sub> |  | 0.4 | 0.4 | 0.5 | 12.0 |
| Tyrese Proctor (CLE) | 52% | 9.3<br><sub>5,3,-,-,-</sub> | 3.6<br><sub>0,0,-,-,-</sub> |  | 1.3<br><sub>1,2,-,-,-</sub> |  | 1.0<br><sub>0,0,-,-,-</sub> |  | 0.3<br><sub>0,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.8 |
| Mario Hezonja (CLE) | 48% | 8.8<br><sub>-,3,-,-,-</sub> | 3.7<br><sub>-,3,-,-,-</sub> |  | 2.5<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.9 |
| Norchad Omier (CLE) | 63% | 7.9<br><sub>15,3,-,-,3</sub> | 2.6<br><sub>4,2,-,-,0</sub> |  | 2.9<br><sub>5,0,-,-,2</sub> |  | 0.7<br><sub>0,1,-,-,0</sub> |  | 0.1<br><sub>0,0,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 6.2 |
| AJ Dybantsa (WAS) | 99% | 35.1<br><sub>34,32,36,37,35</sub> | 17.0<br><sub>15,19,18,10,23</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>4,5,6,9,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>4,4,2,6,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>3,1,3,0,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.5 | 2.2 | 28.1 |
| Anthony Davis (WAS) | 99% | 34.7<br><sub>33,38,-,35,33</sub> | 23.7<br><sub>25,31,-,23,15</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 11.7<br><sub>13,19,-,9,16</sub> | 11.5<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>1,3,-,3,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.6<br><sub>0,1,-,0,1</sub> |  | 1.1 | 1.5 | 2.0 | 38.6 |
| Trae Young (WAS) | 99% | 33.9<br><sub>31,36,33,37,34</sub> | 18.1<br><sub>17,17,13,21,12</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>3,2,2,3,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 9.8<br><sub>6,12,10,9,11</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>2,0,2,5,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 2.8 | 30.6 |
| Kyshawn George (WAS) | 99% | 33.7<br><sub>31,29,34,33,37</sub> | 16.8<br><sub>5,9,18,18,23</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>9,2,6,3,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 4.3<br><sub>4,1,6,1,3</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>0,0,2,3,2</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.1 | 1.1 | 2.2 | 25.9 |
| Alex Sarr (WAS) | 99% | 25.7<br><sub>31,18,29,28,27</sub> | 10.9<br><sub>17,5,18,11,12</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 6.1<br><sub>4,8,5,9,5</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>2,1,2,2,1</sub> |  | 1.2<br><sub>3,0,3,2,2</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.7 | 1.4 | 1.1 | 18.9 |
| Bilal Coulibaly (WAS) | 99% | 21.4<br><sub>12,24,20,17,26</sub> | 6.4<br><sub>0,6,6,2,8</sub> |  | 3.0<br><sub>1,3,4,2,2</sub> |  | 1.3<br><sub>1,1,0,1,0</sub> |  | 0.6<br><sub>0,0,0,0,1</sub> |  | 0.9 | 0.6 | 0.8 | 10.7 |
| Will Riley (WAS) | 98% | 19.9<br><sub>18,28,28,22,26</sub> | 7.9<br><sub>5,15,10,4,13</sub> |  | 2.2<br><sub>1,1,2,1,4</sub> |  | 1.3<br><sub>2,0,1,0,2</sub> |  | 0.8<br><sub>1,1,2,0,1</sub> |  | 0.6 | 0.2 | 0.9 | 11.4 |
| Tre Johnson (WAS) | 99% | 14.4<br><sub>19,6,20,-,13</sub> | 6.1<br><sub>8,0,9,-,3</sub> |  | 1.4<br><sub>2,0,3,-,2</sub> |  | 0.7<br><sub>1,0,2,-,0</sub> |  | 0.8<br><sub>2,0,2,-,1</sub> |  | 0.4 | 0.1 | 0.7 | 8.3 |
| Khris Middleton (WAS) | 96% | 11.9<br><sub>5,13,16,13,6</sub> | 3.5<br><sub>1,3,5,2,0</sub> |  | 1.6<br><sub>0,0,0,3,1</sub> |  | 1.1<br><sub>0,1,2,0,0</sub> |  | 0.3<br><sub>0,1,1,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 6.2 |
| Bub Carrington (WAS) | 72% | 9.8<br><sub>17,14,6,15,4</sub> | 3.4<br><sub>5,9,3,8,0</sub> |  | 1.1<br><sub>0,4,1,2,1</sub> |  | 1.2<br><sub>0,1,1,0,0</sub> |  | 0.4<br><sub>1,3,1,2,0</sub> |  | 0.3 | 0.1 | 0.6 | 5.7 |
| Deandre Ayton (WAS) | 48% | 9.3<br><sub>-,-,20,-,-</sub> | 2.9<br><sub>-,-,8,-,-</sub> |  | 3.1<br><sub>-,-,11,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 6.4 |
| Anthony Gill (WAS) | 16% | 7.3<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Felix Okpara (WAS) | 48% | 5.9<br><sub>3,-,-,-,-</sub> | 2.4<br><sub>4,-,-,-,-</sub> |  | 1.5<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 4.3 |
| Tre Mann (WAS) | 48% | 5.8<br><sub>3,-,-,3,-</sub> | 2.1<br><sub>0,-,-,3,-</sub> |  | 0.8<br><sub>1,-,-,0,-</sub> |  | 0.7<br><sub>1,-,-,0,-</sub> |  | 0.1<br><sub>0,-,-,1,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.6 |
| John Ukomadu (WAS) | 38% | 5.8<br><sub>3,-,-,-,-</sub> | 2.0<br><sub>1,-,-,-,-</sub> |  | 1.5<br><sub>1,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.9 |

</details>


### POR @ BOS
Out: Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR), Chris Youngblood (POR)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 105.1–117.5 | POR 19% | 5.30 / 1.23 | BOS -12.5 | 222.5 | BOS -10.5 covers 56%; o215.5 65% |
| Expected (weighted by chance each plays) | 105.4–117.4 | POR 21% | 4.85 / 1.26 | BOS -12.5 | 223.5 | BOS -10.5 covers 55%; o215.5 65% |
| if Ja Morant plays | 106.7–116.4 | POR 25% | 4.08 / 1.32 | BOS -9.5 | 222.5 | BOS -10.5 covers 48%; o215.5 66% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Robert Williams III (POR) | Questionable | 55% | 17.3 | 5.7 | 5.9 | 1.0 | 0.1 | 0.5 | 0.9 | 0.8 | 12.5 | small |
| Amari Williams (BOS) | Questionable | 55% | 5.3 | 1.7 | 1.6 | 0.4 | 0.0 | 0.2 | 0.3 | 0.4 | 3.6 | small |
| Devin Carter (BOS) | Questionable | 55% | 7.0 | 3.0 | 1.4 | 0.9 | 0.2 | 0.4 | 0.1 | 0.5 | 5.3 | small |
| Ja Morant (POR) | Doubtful | 20% | 32.0 | 19.2 | 3.5 | 6.2 | 1.6 | 0.9 | 0.2 | 3.1 | 28.8 | full tables below |

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija | 97% | 36.1<br><sub>35,37,36,40,32</sub> | 25.5<br><sub>25,25,22,16,12</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 7.5<br><sub>8,3,10,12,6</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 7.5<br><sub>11,6,7,9,6</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>3,1,1,2,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.5 | 4.5 | 40.4 |
| Toumani Camara | 99% | 35.5<br><sub>37,35,37,39,31</sub> | 14.7<br><sub>20,13,18,23,13</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 4.8<br><sub>4,4,6,3,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>2,2,0,2,1</sub> |  | 2.5<br><sub>4,3,6,7,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.4 | 1.9 | 21.6 |
| Jrue Holiday | 67% | 33.3<br><sub>-,-,-,34,28</sub> | 15.5<br><sub>-,-,-,9,14</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>-,-,-,9,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 6.2<br><sub>-,-,-,6,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>-,-,-,1,3</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.1 | 0.2 | 2.8 | 26.3 |
| Scoot Henderson | 99% | 32.7<br><sub>25,29,22,29,32</sub> | 16.2<br><sub>19,11,6,18,11</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>3,4,1,3,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 3.7<br><sub>2,2,4,3,0</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>5,2,2,2,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.2 | 2.6 | 23.1 |
| Donovan Clingan | 99% | 29.8<br><sub>31,27,30,31,21</sub> | 11.9<br><sub>10,13,9,4,13</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 10.5<br><sub>12,8,9,10,8</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>3,3,3,1,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.4 | 1.5 | 24.8 |
| Sidy Cissoko | 99% | 28.3<br><sub>29,24,27,14,24</sub> | 8.7<br><sub>3,9,8,2,1</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>7,5,4,2,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>5,0,0,1,2</sub> |  | 1.3<br><sub>0,1,2,0,0</sub> |  | 0.9 | 0.4 | 1.3 | 14.5 |
| Jayson Kent | 91% | 25.8<br><sub>26,26,34,18,21</sub> | 9.0<br><sub>14,10,14,6,4</sub> |  | 3.4<br><sub>4,5,4,4,3</sub> |  | 0.7<br><sub>0,1,1,0,0</sub> |  | 1.6<br><sub>4,2,4,2,0</sub> |  | 0.8 | 0.1 | 1.1 | 13.0 |
| Micah Potter | 64% | 12.9<br><sub>5,1,-,-,6</sub> | 4.9<br><sub>3,0,-,-,4</sub> |  | 3.2<br><sub>1,0,-,-,2</sub> |  | 0.8<br><sub>0,0,-,-,0</sub> |  | 0.6<br><sub>1,0,-,-,0</sub> |  | 0.3 | 0.2 | 0.6 | 8.8 |
| Branden Carlson | 58% | 12.7<br><sub>-,8,-,-,11</sub> | 3.9<br><sub>-,3,-,-,4</sub> |  | 2.7<br><sub>-,1,-,-,2</sub> |  | 0.6<br><sub>-,1,-,-,1</sub> |  | 0.3<br><sub>-,1,-,-,0</sub> |  | 0.3 | 0.4 | 0.6 | 7.3 |
| Yang Hansen | 52% | 11.0<br><sub>-,-,-,-,6</sub> | 3.7<br><sub>-,-,-,-,4</sub> |  | 2.6<br><sub>-,-,-,-,2</sub> |  | 0.9<br><sub>-,-,-,-,2</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.7 | 7.2 |
| John Tonje | 58% | 8.8<br><sub>-,1,-,-,-</sub> | 4.0<br><sub>-,3,-,-,-</sub> |  | 1.8<br><sub>-,1,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,1,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.5 |

</details>

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 34.7<br><sub>38,-,40,30,36</sub> | 27.2<br><sub>36,-,36,35,35</sub> | 27.5 · –<br><sub>o 48% · u 52%</sub> | 8.0<br><sub>6,-,7,6,9</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>11,-,6,11,4</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 3.2<br><sub>5,-,4,7,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.4 | 0.5 | 3.0 | 41.7 |
| Derrick White | 98% | 31.0<br><sub>36,31,-,27,36</sub> | 14.5<br><sub>22,23,-,11,16</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>0,4,-,6,5</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>4,9,-,5,7</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>3,3,-,3,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.3 | 0.8 | 1.3 | 22.8 |
| Paul George | 84% | 29.2<br><sub>-,25,-,22,32</sub> | 17.3<br><sub>-,10,-,23,30</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>-,3,-,1,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.5<br><sub>-,6,-,1,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>-,2,-,5,6</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.9 | 0.4 | 2.0 | 25.4 |
| Payton Pritchard | 88% | 28.1<br><sub>-,-,-,31,31</sub> | 13.4<br><sub>-,-,-,16,12</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>-,-,-,2,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>-,-,-,6,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>-,-,-,2,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.1 | 1.2 | 20.2 |
| Neemias Queta | 92% | 22.0<br><sub>-,27,28,12,-</sub> | 11.0<br><sub>-,17,18,2,-</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>-,7,11,5,-</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>-,4,6,3,-</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.3<br><sub>-,1,0,0,-</sub> |  | 0.7 | 1.1 | 1.3 | 20.2 |
| Mitchell Robinson | 99% | 20.0<br><sub>28,-,20,18,26</sub> | 6.7<br><sub>7,-,9,4,12</sub> |  | 7.0<br><sub>7,-,5,7,11</sub> |  | 1.0<br><sub>0,-,2,0,4</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.3 | 0.8 | 14.6 |
| Baylor Scheierman | 84% | 20.0<br><sub>30,26,30,-,18</sub> | 7.4<br><sub>12,25,14,-,2</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>5,14,7,-,9</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>3,5,2,-,1</sub> |  | 1.0<br><sub>4,5,2,-,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.1 | 0.8 | 13.7 |
| Sam Hauser | 99% | 19.2<br><sub>30,22,34,24,13</sub> | 7.2<br><sub>16,14,13,14,3</sub> | 5.5 · –<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>3,1,4,3,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2<br><sub>3,4,1,1,4</sub> |  | 1.3<br><sub>4,4,3,3,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.5 | 0.2 | 0.5 | 11.1 |
| Jordan Walsh | 93% | 15.2<br><sub>13,18,25,17,19</sub> | 5.0<br><sub>5,11,12,8,2</sub> |  | 2.9<br><sub>3,5,4,1,4</sub> |  | 0.6<br><sub>1,0,0,1,1</sub> |  | 0.6<br><sub>1,3,2,2,0</sub> |  | 0.6 | 0.3 | 0.4 | 8.6 |
| Luka Garza | 71% | 14.7<br><sub>17,21,-,18,20</sub> | 7.2<br><sub>2,20,-,10,6</sub> |  | 3.1<br><sub>3,1,-,5,3</sub> |  | 1.2<br><sub>1,3,-,5,0</sub> |  | 0.8<br><sub>0,3,-,2,2</sub> |  | 0.4 | 0.5 | 0.6 | 11.7 |
| Hugo Gonzalez | 91% | 12.9<br><sub>17,28,11,29,9</sub> | 3.8<br><sub>3,6,0,15,0</sub> |  | 2.7<br><sub>6,8,2,3,5</sub> |  | 0.7<br><sub>0,2,0,2,0</sub> |  | 0.3<br><sub>0,0,0,2,0</sub> |  | 0.5 | 0.3 | 0.5 | 7.2 |
| Mike Conley | 52% | 8.5<br><sub>15,10,28,-,-</sub> | 3.0<br><sub>6,0,12,-,-</sub> |  | 0.9<br><sub>1,1,4,-,-</sub> |  | 1.6<br><sub>5,5,8,-,-</sub> |  | 0.3<br><sub>2,0,0,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 5.6 |
| Ron Harper Jr. | 63% | 7.3<br><sub>13,20,17,12,-</sub> | 2.8<br><sub>6,6,5,6,-</sub> |  | 0.9<br><sub>1,2,1,1,-</sub> |  | 0.4<br><sub>0,1,2,0,-</sub> |  | 0.3<br><sub>2,2,1,2,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.1 |
| Dillon Mitchell | 26% | 5.9<br><sub>-,6,-,-,-</sub> | 2.4<br><sub>-,2,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 3.1 |
| Chris Cenac Jr. | 26% | 5.7<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.1 |

</details>

<details><summary>if Ja Morant plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 99% | 34.7<br><sub>38,-,40,30,36</sub> | 27.0<br><sub>36,-,36,35,35</sub> | 27.5 · –<br><sub>o 48% · u 52%</sub> | 8.0<br><sub>6,-,7,6,9</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>11,-,6,11,4</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 3.2<br><sub>5,-,4,7,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.4 | 0.5 | 3.1 | 41.5 |
| Derrick White (BOS) | 98% | 31.0<br><sub>36,31,-,27,36</sub> | 14.3<br><sub>22,23,-,11,16</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>0,4,-,6,5</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>4,9,-,5,7</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>3,3,-,3,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.3 | 0.8 | 1.3 | 22.6 |
| Paul George (BOS) | 84% | 29.2<br><sub>-,25,-,22,32</sub> | 17.2<br><sub>-,10,-,23,30</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>-,3,-,1,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.5<br><sub>-,6,-,1,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>-,2,-,5,6</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.9 | 0.4 | 2.0 | 25.3 |
| Payton Pritchard (BOS) | 88% | 28.1<br><sub>-,-,-,31,31</sub> | 13.4<br><sub>-,-,-,16,12</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>-,-,-,2,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>-,-,-,6,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>-,-,-,2,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.1 | 1.2 | 20.2 |
| Neemias Queta (BOS) | 92% | 22.0<br><sub>-,27,28,12,-</sub> | 10.9<br><sub>-,17,18,2,-</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>-,7,11,5,-</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>-,4,6,3,-</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.3<br><sub>-,1,0,0,-</sub> |  | 0.7 | 1.1 | 1.3 | 20.1 |
| Baylor Scheierman (BOS) | 84% | 20.1<br><sub>30,26,30,-,18</sub> | 7.4<br><sub>12,25,14,-,2</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>5,14,7,-,9</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>3,5,2,-,1</sub> |  | 1.1<br><sub>4,5,2,-,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.1 | 0.8 | 13.8 |
| Mitchell Robinson (BOS) | 99% | 19.9<br><sub>28,-,20,18,26</sub> | 6.7<br><sub>7,-,9,4,12</sub> |  | 7.0<br><sub>7,-,5,7,11</sub> |  | 1.0<br><sub>0,-,2,0,4</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.3 | 0.8 | 14.6 |
| Sam Hauser (BOS) | 99% | 19.3<br><sub>30,22,34,24,13</sub> | 7.2<br><sub>16,14,13,14,3</sub> | 5.5 · –<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>3,1,4,3,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.3<br><sub>3,4,1,1,4</sub> |  | 1.3<br><sub>4,4,3,3,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.5 | 0.2 | 0.5 | 11.2 |
| Jordan Walsh (BOS) | 93% | 15.2<br><sub>13,18,25,17,19</sub> | 5.0<br><sub>5,11,12,8,2</sub> |  | 2.9<br><sub>3,5,4,1,4</sub> |  | 0.6<br><sub>1,0,0,1,1</sub> |  | 0.6<br><sub>1,3,2,2,0</sub> |  | 0.6 | 0.3 | 0.4 | 8.5 |
| Luka Garza (BOS) | 71% | 14.7<br><sub>17,21,-,18,20</sub> | 7.2<br><sub>2,20,-,10,6</sub> |  | 3.1<br><sub>3,1,-,5,3</sub> |  | 1.2<br><sub>1,3,-,5,0</sub> |  | 0.8<br><sub>0,3,-,2,2</sub> |  | 0.4 | 0.5 | 0.6 | 11.6 |
| Hugo Gonzalez (BOS) | 91% | 13.0<br><sub>17,28,11,29,9</sub> | 3.8<br><sub>3,6,0,15,0</sub> |  | 2.7<br><sub>6,8,2,3,5</sub> |  | 0.7<br><sub>0,2,0,2,0</sub> |  | 0.3<br><sub>0,0,0,2,0</sub> |  | 0.5 | 0.3 | 0.5 | 7.2 |
| Mike Conley (BOS) | 52% | 8.5<br><sub>15,10,28,-,-</sub> | 3.0<br><sub>6,0,12,-,-</sub> |  | 0.9<br><sub>1,1,4,-,-</sub> |  | 1.6<br><sub>5,5,8,-,-</sub> |  | 0.3<br><sub>2,0,0,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 5.5 |
| Ron Harper Jr. (BOS) | 63% | 7.4<br><sub>13,20,17,12,-</sub> | 2.8<br><sub>6,6,5,6,-</sub> |  | 0.9<br><sub>1,2,1,1,-</sub> |  | 0.4<br><sub>0,1,2,0,-</sub> |  | 0.3<br><sub>2,2,1,2,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.1 |
| Dillon Mitchell (BOS) | 26% | 5.9<br><sub>-,6,-,-,-</sub> | 2.4<br><sub>-,2,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 3.0 |
| Chris Cenac Jr. (BOS) | 26% | 5.8<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.2 |
| Deni Avdija (POR) | 97% | 35.2<br><sub>35,37,36,40,32</sub> | 22.2<br><sub>25,25,22,16,12</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 7.4<br><sub>8,3,10,12,6</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 6.2<br><sub>11,6,7,9,6</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>3,1,1,2,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.5 | 3.8 | 35.9 |
| Toumani Camara (POR) | 99% | 34.6<br><sub>37,35,37,39,31</sub> | 13.2<br><sub>20,13,18,23,13</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>4,4,6,3,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>2,2,0,2,1</sub> |  | 2.4<br><sub>4,3,6,7,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.4 | 1.5 | 19.7 |
| Ja Morant (POR) | 100% | 32.0<br><sub>39,34,36,39,17</sub> | 19.2<br><sub>20,21,21,31,11</sub> |  | 3.5<br><sub>1,7,5,3,1</sub> |  | 6.2<br><sub>7,4,13,7,5</sub> |  | 1.6<br><sub>2,1,1,4,1</sub> |  | 0.9 | 0.2 | 3.1 | 28.8 |
| Jrue Holiday (POR) | 67% | 30.7<br><sub>-,-,-,34,28</sub> | 13.2<br><sub>-,-,-,9,14</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>-,-,-,9,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>-,-,-,6,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>-,-,-,1,3</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.0 | 0.2 | 2.3 | 22.1 |
| Scoot Henderson (POR) | 99% | 29.7<br><sub>25,29,22,29,32</sub> | 13.5<br><sub>19,11,6,18,11</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>3,4,1,3,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 2.8<br><sub>2,2,4,3,0</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>5,2,2,2,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.2 | 2.1 | 19.2 |
| Donovan Clingan (POR) | 99% | 28.8<br><sub>31,27,30,31,21</sub> | 10.6<br><sub>10,13,9,4,13</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 10.2<br><sub>12,8,9,10,8</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>3,3,3,1,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.8<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.4 | 1.2 | 22.8 |
| Sidy Cissoko (POR) | 99% | 25.2<br><sub>29,24,27,14,24</sub> | 7.3<br><sub>3,9,8,2,1</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>7,5,4,2,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>5,0,0,1,2</sub> |  | 1.0<br><sub>0,1,2,0,0</sub> |  | 0.8 | 0.3 | 1.0 | 12.2 |
| Jayson Kent (POR) | 91% | 20.7<br><sub>26,26,34,18,21</sub> | 6.8<br><sub>14,10,14,6,4</sub> |  | 2.8<br><sub>4,5,4,4,3</sub> |  | 0.5<br><sub>0,1,1,0,0</sub> |  | 1.2<br><sub>4,2,4,2,0</sub> |  | 0.6 | 0.1 | 0.8 | 10.1 |
| Branden Carlson (POR) | 58% | 9.7<br><sub>-,8,-,-,11</sub> | 3.0<br><sub>-,3,-,-,4</sub> |  | 2.2<br><sub>-,1,-,-,2</sub> |  | 0.4<br><sub>-,1,-,-,1</sub> |  | 0.2<br><sub>-,1,-,-,0</sub> |  | 0.2 | 0.3 | 0.4 | 5.6 |
| Micah Potter (POR) | 64% | 9.0<br><sub>5,1,-,-,6</sub> | 3.2<br><sub>3,0,-,-,4</sub> |  | 2.3<br><sub>1,0,-,-,2</sub> |  | 0.5<br><sub>0,0,-,-,0</sub> |  | 0.3<br><sub>1,0,-,-,0</sub> |  | 0.2 | 0.1 | 0.4 | 6.0 |
| Yang Hansen (POR) | 52% | 7.5<br><sub>-,-,-,-,6</sub> | 2.6<br><sub>-,-,-,-,4</sub> |  | 1.8<br><sub>-,-,-,-,2</sub> |  | 0.6<br><sub>-,-,-,-,2</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.1 | 0.2 | 0.5 | 5.0 |
| John Tonje (POR) | 58% | 6.2<br><sub>-,1,-,-,-</sub> | 3.2<br><sub>-,3,-,-,-</sub> |  | 1.4<br><sub>-,1,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,1,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.1 |

</details>


### SAS @ BKN
Out: Nolan Traore (BKN), De'Aaron Fox (SAS), Keldon Johnson (SAS)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 116.0–106.5 | SAS 76% | 1.32 / 4.10 | BKN +9.5 | 222.5 | BKN +11.5 covers 56%; o215.5 64% |
| Expected (weighted by chance each plays) | 115.5–107.3 | SAS 73% | 1.37 / 3.69 | BKN +8.5 | 222.5 | BKN +11.5 covers 59%; o215.5 65% |
| if Day'Ron Sharpe plays | 115.1–107.7 | SAS 71% | 1.42 / 3.39 | BKN +7.5 | 222.5 | BKN +11.5 covers 61%; o215.5 65% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Maliq Brown (SAS) | Day-To-Day | 70% | 6.6 | 0.4 | 1.6 | 0.6 | 0.0 | 0.1 | 0.1 | 0.4 | 2.5 | small |
| Day'Ron Sharpe (BKN) | Questionable | 55% | 23.3 | 9.4 | 7.6 | 3.3 | 0.3 | 1.0 | 0.7 | 1.5 | 20.3 | full tables below |

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama | 99% | 31.2<br><sub>31,27,34,35,-</sub> | 29.0<br><sub>39,26,28,27,-</sub> | 30.5 · –<br><sub>o 47% · u 53%</sub> | 11.4<br><sub>12,16,13,12,-</sub> | 11.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>1,3,3,1,-</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>2,2,3,0,-</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.2 | 3.1 | 2.4 | 43.5 |
| Stephon Castle | 99% | 30.3<br><sub>36,28,36,32,31</sub> | 17.0<br><sub>23,21,15,16,25</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>6,2,4,4,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 7.4<br><sub>14,8,10,9,6</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>3,0,2,2,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.4 | 2.7 | 29.0 |
| Devin Vassell | 99% | 29.6<br><sub>36,27,35,31,-</sub> | 11.7<br><sub>16,13,8,21,-</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>2,2,3,6,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>0,3,2,5,-</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>2,2,0,3,-</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.4 | 0.9 | 18.3 |
| Dylan Harper | 99% | 28.6<br><sub>-,32,32,34,32</sub> | 17.0<br><sub>-,17,25,13,30</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>-,4,3,7,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>-,7,4,7,7</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 1.1<br><sub>-,1,1,0,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.0 | 0.2 | 1.8 | 26.3 |
| Julian Champagnie | 99% | 28.5<br><sub>32,31,31,33,35</sub> | 10.0<br><sub>6,6,14,24,8</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>4,7,5,9,7</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>2,2,0,1,4</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>1,2,4,4,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.5 | 0.8 | 16.6 |
| Tobias Harris | 98% | 23.7<br><sub>22,-,23,-,26</sub> | 11.7<br><sub>11,-,10,-,16</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 5.1<br><sub>6,-,12,-,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>2,-,1,-,2</sub> |  | 1.0<br><sub>1,-,0,-,3</sub> |  | 1.1 | 0.5 | 1.2 | 18.6 |
| Carter Bryant | 99% | 22.6<br><sub>26,28,20,30,27</sub> | 6.9<br><sub>5,10,3,5,19</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>3,2,0,7,8</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>3,0,2,2,1</sub> |  | 1.1<br><sub>1,2,1,1,4</sub> |  | 0.8 | 0.5 | 0.9 | 12.0 |
| Luke Kornet | 99% | 14.7<br><sub>-,-,12,13,22</sub> | 3.7<br><sub>-,-,4,0,6</sub> |  | 3.8<br><sub>-,-,4,3,5</sub> |  | 1.2<br><sub>-,-,0,0,3</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.5 | 0.5 | 0.5 | 8.6 |
| Jordan McLaughlin | 91% | 13.8<br><sub>15,17,12,8,14</sub> | 3.7<br><sub>5,4,0,0,4</sub> |  | 1.9<br><sub>1,6,2,3,1</sub> |  | 1.9<br><sub>4,2,0,1,1</sub> |  | 0.3<br><sub>1,0,0,0,1</sub> |  | 0.9 | 0.2 | 0.7 | 7.5 |
| Harrison Barnes | 84% | 12.6<br><sub>13,14,-,20,6</sub> | 4.1<br><sub>4,0,-,3,0</sub> |  | 1.4<br><sub>2,0,-,1,0</sub> |  | 0.9<br><sub>1,0,-,1,0</sub> |  | 0.5<br><sub>1,0,-,1,0</sub> |  | 0.3 | 0.1 | 0.4 | 6.4 |
| Ja'Kobi Gillespie | 88% | 9.9<br><sub>11,11,3,4,15</sub> | 3.2<br><sub>0,3,0,0,2</sub> |  | 0.7<br><sub>1,0,0,0,1</sub> |  | 0.8<br><sub>2,0,0,0,1</sub> |  | 0.3<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.1 | 0.3 | 4.7 |
| Tarris Reed Jr. | 88% | 9.8<br><sub>18,20,2,1,21</sub> | 2.8<br><sub>8,6,0,0,6</sub> |  | 3.2<br><sub>4,8,0,1,9</sub> |  | 0.4<br><sub>0,0,0,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.5 | 0.7 | 6.3 |
| David Jones Garcia | 63% | 7.8<br><sub>-,2,-,1,10</sub> | 3.5<br><sub>-,0,-,0,2</sub> |  | 1.6<br><sub>-,1,-,0,4</sub> |  | 1.3<br><sub>-,0,-,0,3</sub> |  | 0.2<br><sub>-,0,-,0,0</sub> |  | 0.4 | 0.2 | 0.6 | 6.5 |

</details>

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 30.5<br><sub>35,35,37,38,22</sub> | 18.0<br><sub>25,28,24,15,10</sub> | 19.5 · –<br><sub>o 45% · u 55%</sub> | 6.1<br><sub>11,5,9,8,5</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>1,3,3,8,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>3,2,3,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.1 | 2.9 | 27.9 |
| Trey Murphy III | 99% | 30.2<br><sub>-,33,35,33,-</sub> | 14.5<br><sub>-,19,13,22,-</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>-,5,5,0,-</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>-,3,2,2,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>-,4,3,5,-</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.2 | 0.3 | 1.4 | 21.5 |
| Mikel Brown Jr. | 99% | 25.7<br><sub>31,31,32,32,-</sub> | 13.3<br><sub>22,21,20,20,-</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>2,2,2,8,-</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>8,1,4,4,-</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 2.0<br><sub>3,5,4,4,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.1 | 1.8 | 19.5 |
| Egor Demin | 99% | 22.0<br><sub>27,21,-,25,30</sub> | 10.2<br><sub>19,16,-,17,19</sub> |  | 2.5<br><sub>4,0,-,6,2</sub> |  | 2.8<br><sub>3,2,-,4,2</sub> |  | 1.5<br><sub>2,4,-,5,3</sub> |  | 0.7 | 0.3 | 1.7 | 15.5 |
| Danny Wolf | 98% | 21.6<br><sub>15,32,20,21,25</sub> | 7.9<br><sub>0,10,5,5,8</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>3,4,7,3,10</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>0,2,2,1,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1<br><sub>0,2,1,1,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.5 | 0.4 | 1.1 | 15.0 |
| Noah Clowney | 99% | 20.7<br><sub>38,19,27,9,24</sub> | 7.4<br><sub>21,3,6,0,7</sub> |  | 3.3<br><sub>4,3,7,1,4</sub> |  | 1.2<br><sub>1,0,3,0,4</sub> |  | 1.0<br><sub>2,1,1,0,1</sub> |  | 0.5 | 0.4 | 0.8 | 12.0 |
| Jordan Poole | 98% | 17.2<br><sub>23,16,20,16,18</sub> | 9.0<br><sub>10,8,8,3,17</sub> |  | 1.7<br><sub>1,2,2,1,3</sub> |  | 1.9<br><sub>2,0,0,1,2</sub> |  | 1.2<br><sub>2,2,2,1,2</sub> |  | 0.5 | 0.2 | 1.3 | 12.7 |
| Keon Ellis | 98% | 15.7<br><sub>23,4,21,18,22</sub> | 4.4<br><sub>0,2,6,3,13</sub> |  | 1.5<br><sub>2,0,2,0,2</sub> |  | 1.1<br><sub>2,0,4,0,0</sub> |  | 0.5<br><sub>0,0,2,0,1</sub> |  | 0.7 | 0.3 | 0.5 | 7.0 |
| Moritz Wagner | 98% | 14.9<br><sub>-,-,6,13,17</sub> | 8.4<br><sub>-,-,2,5,9</sub> |  | 3.5<br><sub>-,-,1,6,5</sub> |  | 1.4<br><sub>-,-,0,4,3</sub> |  | 0.7<br><sub>-,-,0,0,2</sub> |  | 0.5 | 0.2 | 1.0 | 13.3 |
| Joshua Jefferson | 64% | 14.3<br><sub>-,-,-,-,26</sub> | 4.5<br><sub>-,-,-,-,6</sub> |  | 3.6<br><sub>-,-,-,-,9</sub> |  | 0.8<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.5 | 0.4 | 0.8 | 8.9 |
| Grant Nelson | 98% | 13.8<br><sub>21,14,15,9,24</sub> | 3.7<br><sub>6,2,4,4,4</sub> |  | 2.6<br><sub>2,6,3,1,2</sub> |  | 2.3<br><sub>0,4,3,1,7</sub> |  | 0.0<br><sub>0,0,1,0,0</sub> |  | 0.4 | 0.6 | 0.6 | 8.6 |
| Tyler Bilodeau | 52% | 12.5<br><sub>-,-,-,-,32</sub> | 4.6<br><sub>-,-,-,-,19</sub> |  | 2.5<br><sub>-,-,-,-,6</sub> |  | 1.0<br><sub>-,-,-,-,4</sub> |  | 0.5<br><sub>-,-,-,-,4</sub> |  | 0.3 | 0.4 | 0.5 | 8.1 |
| Ben Saraf | 48% | 8.9<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.9 | 6.2 |
| Josh Minott | 35% | 7.1<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.3 | 5.1 |
| Drake Powell | 52% | 7.1<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.4 |
| Chaney Johnson | 52% | 6.6<br><sub>1,-,-,-,-</sub> | 2.0<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.5 |

</details>

<details><summary>if Day'Ron Sharpe plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle (BKN) | 99% | 29.7<br><sub>35,35,37,38,22</sub> | 17.3<br><sub>25,28,24,15,10</sub> | 19.5 · –<br><sub>o 45% · u 55%</sub> | 5.9<br><sub>11,5,9,8,5</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>1,3,3,8,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>3,2,3,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.1 | 2.8 | 26.8 |
| Trey Murphy III (BKN) | 99% | 29.2<br><sub>-,33,35,33,-</sub> | 14.0<br><sub>-,19,13,22,-</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>-,5,5,0,-</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>-,3,2,2,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>-,4,3,5,-</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.3 | 1.3 | 20.7 |
| Mikel Brown Jr. (BKN) | 99% | 24.7<br><sub>31,31,32,32,-</sub> | 12.7<br><sub>22,21,20,20,-</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>2,2,2,8,-</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>8,1,4,4,-</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 1.9<br><sub>3,5,4,4,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.1 | 1.8 | 18.5 |
| Day'Ron Sharpe (BKN) | 100% | 23.3<br><sub>27,34,27,27,-</sub> | 9.4<br><sub>5,9,9,11,-</sub> | 8.5 · – | 7.6<br><sub>8,11,13,6,-</sub> | 7.5 | 3.3<br><sub>4,6,4,2,-</sub> | 3.5 | 0.3<br><sub>0,0,0,1,-</sub> |  | 1.0 | 0.7 | 1.5 | 20.3 |
| Danny Wolf (BKN) | 98% | 20.6<br><sub>15,32,20,21,25</sub> | 7.5<br><sub>0,10,5,5,8</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>3,4,7,3,10</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>0,2,2,1,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1<br><sub>0,2,1,1,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.5 | 0.4 | 1.1 | 14.3 |
| Egor Demin (BKN) | 99% | 20.4<br><sub>27,21,-,25,30</sub> | 9.5<br><sub>19,16,-,17,19</sub> |  | 2.3<br><sub>4,0,-,6,2</sub> |  | 2.6<br><sub>3,2,-,4,2</sub> |  | 1.4<br><sub>2,4,-,5,3</sub> |  | 0.7 | 0.3 | 1.5 | 14.3 |
| Noah Clowney (BKN) | 99% | 20.0<br><sub>38,19,27,9,24</sub> | 7.2<br><sub>21,3,6,0,7</sub> |  | 3.3<br><sub>4,3,7,1,4</sub> |  | 1.2<br><sub>1,0,3,0,4</sub> |  | 0.9<br><sub>2,1,1,0,1</sub> |  | 0.5 | 0.4 | 0.8 | 11.7 |
| Jordan Poole (BKN) | 98% | 16.3<br><sub>23,16,20,16,18</sub> | 8.6<br><sub>10,8,8,3,17</sub> |  | 1.6<br><sub>1,2,2,1,3</sub> |  | 1.8<br><sub>2,0,0,1,2</sub> |  | 1.2<br><sub>2,2,2,1,2</sub> |  | 0.5 | 0.2 | 1.2 | 12.0 |
| Keon Ellis (BKN) | 98% | 14.5<br><sub>23,4,21,18,22</sub> | 4.0<br><sub>0,2,6,3,13</sub> |  | 1.4<br><sub>2,0,2,0,2</sub> |  | 1.0<br><sub>2,0,4,0,0</sub> |  | 0.4<br><sub>0,0,2,0,1</sub> |  | 0.7 | 0.3 | 0.5 | 6.4 |
| Joshua Jefferson (BKN) | 64% | 13.4<br><sub>-,-,-,-,26</sub> | 4.0<br><sub>-,-,-,-,6</sub> |  | 3.5<br><sub>-,-,-,-,9</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.5 | 0.3 | 0.7 | 8.1 |
| Grant Nelson (BKN) | 98% | 12.8<br><sub>21,14,15,9,24</sub> | 3.2<br><sub>6,2,4,4,4</sub> |  | 2.5<br><sub>2,6,3,1,2</sub> |  | 2.3<br><sub>0,4,3,1,7</sub> |  | 0.0<br><sub>0,0,1,0,0</sub> |  | 0.4 | 0.5 | 0.5 | 8.0 |
| Moritz Wagner (BKN) | 98% | 12.8<br><sub>-,-,6,13,17</sub> | 7.6<br><sub>-,-,2,5,9</sub> |  | 2.9<br><sub>-,-,1,6,5</sub> |  | 1.3<br><sub>-,-,0,4,3</sub> |  | 0.6<br><sub>-,-,0,0,2</sub> |  | 0.4 | 0.2 | 0.8 | 11.8 |
| Tyler Bilodeau (BKN) | 52% | 11.8<br><sub>-,-,-,-,32</sub> | 4.4<br><sub>-,-,-,-,19</sub> |  | 2.4<br><sub>-,-,-,-,6</sub> |  | 1.0<br><sub>-,-,-,-,4</sub> |  | 0.5<br><sub>-,-,-,-,4</sub> |  | 0.3 | 0.3 | 0.5 | 7.8 |
| Ben Saraf (BKN) | 48% | 8.2<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.8 | 5.7 |
| Josh Minott (BKN) | 35% | 6.6<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.3 | 4.8 |
| Drake Powell (BKN) | 52% | 6.6<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.1 |
| Chaney Johnson (BKN) | 52% | 6.1<br><sub>1,-,-,-,-</sub> | 1.8<br><sub>0,-,-,-,-</sub> |  | 1.0<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.2 |
| Victor Wembanyama (SAS) | 99% | 31.3<br><sub>31,27,34,35,-</sub> | 29.1<br><sub>39,26,28,27,-</sub> | 30.5 · –<br><sub>o 47% · u 53%</sub> | 11.4<br><sub>12,16,13,12,-</sub> | 11.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>1,3,3,1,-</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>2,2,3,0,-</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.2 | 3.1 | 2.5 | 43.6 |
| Stephon Castle (SAS) | 99% | 30.4<br><sub>36,28,36,32,31</sub> | 17.0<br><sub>23,21,15,16,25</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>6,2,4,4,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 7.4<br><sub>14,8,10,9,6</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>3,0,2,2,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.4 | 2.7 | 29.0 |
| Devin Vassell (SAS) | 99% | 29.7<br><sub>36,27,35,31,-</sub> | 11.6<br><sub>16,13,8,21,-</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>2,2,3,6,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>0,3,2,5,-</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>2,2,0,3,-</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.4 | 0.9 | 18.2 |
| Dylan Harper (SAS) | 99% | 28.6<br><sub>-,32,32,34,32</sub> | 17.0<br><sub>-,17,25,13,30</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 4.5<br><sub>-,4,3,7,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>-,7,4,7,7</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 1.1<br><sub>-,1,1,0,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.0 | 0.2 | 1.8 | 26.3 |
| Julian Champagnie (SAS) | 99% | 28.5<br><sub>32,31,31,33,35</sub> | 10.0<br><sub>6,6,14,24,8</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>4,7,5,9,7</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>2,2,0,1,4</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>1,2,4,4,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.5 | 0.9 | 16.5 |
| Tobias Harris (SAS) | 98% | 23.8<br><sub>22,-,23,-,26</sub> | 11.7<br><sub>11,-,10,-,16</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>6,-,12,-,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>2,-,1,-,2</sub> |  | 1.0<br><sub>1,-,0,-,3</sub> |  | 1.1 | 0.5 | 1.2 | 18.6 |
| Carter Bryant (SAS) | 99% | 22.5<br><sub>26,28,20,30,27</sub> | 6.8<br><sub>5,10,3,5,19</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>3,2,0,7,8</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>3,0,2,2,1</sub> |  | 1.1<br><sub>1,2,1,1,4</sub> |  | 0.8 | 0.5 | 0.9 | 11.9 |
| Luke Kornet (SAS) | 99% | 14.8<br><sub>-,-,12,13,22</sub> | 3.7<br><sub>-,-,4,0,6</sub> |  | 3.8<br><sub>-,-,4,3,5</sub> |  | 1.2<br><sub>-,-,0,0,3</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.5 | 0.5 | 0.5 | 8.6 |
| Jordan McLaughlin (SAS) | 91% | 13.8<br><sub>15,17,12,8,14</sub> | 3.6<br><sub>5,4,0,0,4</sub> |  | 2.0<br><sub>1,6,2,3,1</sub> |  | 1.9<br><sub>4,2,0,1,1</sub> |  | 0.3<br><sub>1,0,0,0,1</sub> |  | 0.9 | 0.2 | 0.7 | 7.5 |
| Harrison Barnes (SAS) | 84% | 12.7<br><sub>13,14,-,20,6</sub> | 4.2<br><sub>4,0,-,3,0</sub> |  | 1.4<br><sub>2,0,-,1,0</sub> |  | 0.9<br><sub>1,0,-,1,0</sub> |  | 0.5<br><sub>1,0,-,1,0</sub> |  | 0.3 | 0.1 | 0.4 | 6.4 |
| Ja'Kobi Gillespie (SAS) | 88% | 9.9<br><sub>11,11,3,4,15</sub> | 3.2<br><sub>0,3,0,0,2</sub> |  | 0.8<br><sub>1,0,0,0,1</sub> |  | 0.8<br><sub>2,0,0,0,1</sub> |  | 0.4<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.1 | 0.3 | 4.8 |
| Tarris Reed Jr. (SAS) | 88% | 9.9<br><sub>18,20,2,1,21</sub> | 2.8<br><sub>8,6,0,0,6</sub> |  | 3.3<br><sub>4,8,0,1,9</sub> |  | 0.4<br><sub>0,0,0,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.5 | 0.7 | 6.4 |
| David Jones Garcia (SAS) | 63% | 7.7<br><sub>-,2,-,1,10</sub> | 3.5<br><sub>-,0,-,0,2</sub> |  | 1.6<br><sub>-,1,-,0,4</sub> |  | 1.3<br><sub>-,0,-,0,3</sub> |  | 0.2<br><sub>-,0,-,0,0</sub> |  | 0.4 | 0.2 | 0.6 | 6.4 |

</details>


### CHI @ MIA
Out: Jalen Smith (CHI)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 115.6–124.3 | CHI 26% | 3.78 / 1.36 | MIA -8.5 | 239.5 | MIA -8.5 covers 51%; o237.5 54% |
| Expected (weighted by chance each plays) | 115.7–124.1 | CHI 26% | 3.79 / 1.36 | MIA -8.5 | 239.5 | MIA -8.5 covers 50%; o237.5 54% |
| if Caleb Wilson plays | 115.6–124.3 | CHI 26% | 3.78 / 1.36 | MIA -8.5 | 239.5 | MIA -8.5 covers 51%; o237.5 54% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keshad Johnson (MIA) | Questionable | 55% | 6.0 | 2.9 | 1.4 | 0.3 | 0.1 | 0.3 | 0.2 | 0.3 | 4.5 | small |
| Vladislav Goldin (MIA) | Questionable | 55% | 5.2 | 1.9 | 1.7 | 0.5 | 0.0 | 0.1 | 0.5 | 0.4 | 4.1 | small |
| Noa Essengue (CHI) | Questionable | 55% | 13.3 | 5.8 | 2.9 | 0.7 | 0.6 | 0.5 | 0.2 | 0.7 | 9.3 | small |
| Caleb Wilson (CHI) | Doubtful | 20% | 22.7 | 13.4 | 4.7 | 1.6 | 1.4 | 1.0 | 0.5 | 2.0 | 19.6 | full tables below |

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell | 99% | 31.5<br><sub>34,25,31,26,36</sub> | 23.9<br><sub>34,14,24,16,40</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>3,2,1,4,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>2,2,1,0,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.6<br><sub>5,2,4,2,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.2 | 2.1 | 29.6 |
| Josh Giddey | 99% | 30.1<br><sub>30,26,33,24,35</sub> | 13.0<br><sub>14,9,13,2,14</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 7.3<br><sub>8,10,10,4,10</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 9.2<br><sub>7,6,10,6,14</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>2,1,1,0,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.8 | 0.5 | 2.7 | 29.5 |
| Matas Buzelis | 99% | 29.3<br><sub>22,28,25,25,31</sub> | 17.6<br><sub>12,19,12,19,14</sub> | 14.5 · –<br><sub>o 53% · u 47%</sub> | 5.4<br><sub>5,3,2,3,8</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>0,4,1,0,4</sub> |  | 2.2<br><sub>0,3,3,3,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.6 | 1.1 | 1.9 | 25.1 |
| Isaac Okoro | 99% | 27.0<br><sub>27,26,35,24,25</sub> | 9.0<br><sub>12,15,14,2,3</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>4,2,1,4,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>2,1,5,0,1</sub> |  | 1.0<br><sub>0,2,3,0,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.8 | 0.4 | 0.8 | 14.1 |
| Nic Claxton | 99% | 23.2<br><sub>25,18,20,22,32</sub> | 8.5<br><sub>6,6,8,6,17</sub> | 10.5 · –<br><sub>o 44% · u 56%</sub> | 5.8<br><sub>6,5,4,4,9</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>3,1,1,1,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.1 | 16.1 |
| Tre Jones | 99% | 20.8<br><sub>18,17,19,21,20</sub> | 13.1<br><sub>13,13,15,23,12</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>3,0,3,1,5</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 4.9<br><sub>4,11,4,5,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 0.4<br><sub>0,0,0,1,1</sub> |  | 0.8 | 0.2 | 1.6 | 20.6 |
| Patrick Williams | 98% | 20.1<br><sub>22,21,25,27,18</sub> | 7.0<br><sub>10,11,5,8,9</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>5,3,3,6,4</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>0,0,3,5,0</sub> |  | 0.9<br><sub>2,2,1,2,3</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.4 | 0.9 | 11.6 |
| Buddy Hield | 98% | 16.4<br><sub>13,16,20,18,13</sub> | 8.2<br><sub>6,16,7,3,0</sub> |  | 2.6<br><sub>2,5,4,4,2</sub> |  | 1.6<br><sub>1,3,4,3,2</sub> |  | 1.4<br><sub>2,4,1,1,0</sub> |  | 0.6 | 0.2 | 0.9 | 12.3 |
| Leonard Miller | 64% | 12.5<br><sub>-,7,-,21,9</sub> | 5.8<br><sub>-,7,-,15,2</sub> |  | 3.2<br><sub>-,3,-,4,2</sub> |  | 0.8<br><sub>-,0,-,2,1</sub> |  | 0.4<br><sub>-,0,-,1,0</sub> |  | 0.3 | 0.3 | 0.6 | 9.8 |
| Jordan Hawkins | 91% | 11.6<br><sub>-,-,4,10,-</sub> | 5.3<br><sub>-,-,0,4,-</sub> |  | 1.3<br><sub>-,-,1,0,-</sub> |  | 0.8<br><sub>-,-,0,1,-</sub> |  | 0.7<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 7.4 |
| Zach Collins | 63% | 11.0<br><sub>-,6,-,16,5</sub> | 4.3<br><sub>-,2,-,6,2</sub> |  | 3.0<br><sub>-,5,-,1,2</sub> |  | 1.0<br><sub>-,0,-,0,0</sub> |  | 0.3<br><sub>-,0,-,2,0</sub> |  | 0.2 | 0.3 | 0.6 | 8.3 |
| Jaylin Sellers | 88% | 8.2<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.7 |
| Dailyn Swain | 52% | 6.9<br><sub>-,13,-,8,-</sub> | 2.8<br><sub>-,2,-,3,-</sub> |  | 1.0<br><sub>-,3,-,0,-</sub> |  | 1.0<br><sub>-,5,-,1,-</sub> |  | 0.2<br><sub>-,0,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.8 |
| Tobe Awaka | 48% | 6.8<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 5.3 |
| Drew Peterson | 52% | 5.9<br><sub>-,5,-,-,-</sub> | 1.7<br><sub>-,2,-,-,-</sub> |  | 1.2<br><sub>-,2,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.3 |

</details>

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bam Adebayo | 99% | 35.8<br><sub>35,38,36,34,36</sub> | 22.1<br><sub>30,30,18,30,24</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 10.1<br><sub>7,5,10,15,8</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>1,1,4,2,0</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>2,2,2,2,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.5 | 0.8 | 1.8 | 35.8 |
| Davion Mitchell | 88% | 35.5<br><sub>35,37,-,32,33</sub> | 14.4<br><sub>10,16,-,9,14</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>4,6,-,4,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 9.3<br><sub>14,10,-,9,9</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>2,1,-,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.3 | 0.3 | 2.4 | 26.8 |
| Giannis Antetokounmpo | 93% | 34.1<br><sub>33,34,32,33,29</sub> | 31.2<br><sub>28,12,30,33,24</sub> | 27.5 · –<br><sub>o 53% · u 47%</sub> | 13.0<br><sub>13,20,14,10,9</sub> | 12.5<br><sub>o 50% · u 50%</sub> | 6.0<br><sub>10,3,6,6,4</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 0.5<br><sub>0,0,0,1,1</sub> | 0.5<br><sub>o 44% · u 56%</sub> | 1.1 | 1.4 | 3.1 | 50.2 |
| Pelle Larsson | 98% | 29.0<br><sub>28,30,26,30,33</sub> | 11.8<br><sub>7,8,18,8,20</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>2,4,3,4,10</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>3,5,3,0,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.0<br><sub>0,2,1,1,2</sub> |  | 1.0 | 0.2 | 1.7 | 18.6 |
| Klay Thompson | 98% | 26.7<br><sub>28,22,27,27,30</sub> | 14.3<br><sub>14,11,14,11,18</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>3,2,4,2,1</sub> |  | 2.0<br><sub>3,2,1,1,2</sub> |  | 2.6<br><sub>4,3,4,3,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.8 | 0.6 | 0.9 | 18.7 |
| Andrew Wiggins | 67% | 19.5<br><sub>18,16,-,-,18</sub> | 8.1<br><sub>6,3,-,-,5</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>3,2,-,-,1</sub> |  | 1.4<br><sub>0,0,-,-,3</sub> |  | 1.0<br><sub>0,1,-,-,1</sub> |  | 0.7 | 0.6 | 0.8 | 12.2 |
| Ryan Conwell | 99% | 18.7<br><sub>20,27,20,24,15</sub> | 7.3<br><sub>9,14,9,3,3</sub> | 8.5 · –<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>0,0,2,0,1</sub> |  | 1.3<br><sub>2,1,3,0,4</sub> |  | 1.1<br><sub>2,4,3,1,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.2 | 0.9 | 10.2 |
| Nikola Jovic | 91% | 17.3<br><sub>16,9,23,25,22</sub> | 6.8<br><sub>15,6,5,15,10</sub> |  | 3.1<br><sub>2,0,5,4,2</sub> |  | 2.4<br><sub>0,1,4,5,4</sub> |  | 1.0<br><sub>4,2,1,3,2</sub> |  | 0.5 | 0.3 | 0.8 | 12.2 |
| Bobby Portis | 99% | 16.1<br><sub>15,16,14,19,19</sub> | 7.2<br><sub>3,6,2,6,8</sub> |  | 4.5<br><sub>4,4,2,9,4</sub> |  | 0.9<br><sub>0,1,2,1,1</sub> |  | 1.0<br><sub>1,2,0,1,2</sub> |  | 0.5 | 0.2 | 0.6 | 12.7 |
| Tim Hardaway Jr. | 48% | 11.2<br><sub>-,-,19,16,-</sub> | 4.7<br><sub>-,-,14,4,-</sub> |  | 1.3<br><sub>-,-,5,2,-</sub> |  | 0.6<br><sub>-,-,1,1,-</sub> |  | 0.6<br><sub>-,-,2,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 6.6 |
| Myron Gardner | 64% | 10.1<br><sub>-,-,13,-,5</sub> | 3.3<br><sub>-,-,3,-,2</sub> |  | 2.3<br><sub>-,-,2,-,2</sub> |  | 0.8<br><sub>-,-,1,-,0</sub> |  | 0.3<br><sub>-,-,1,-,0</sub> |  | 0.4 | 0.3 | 0.4 | 6.3 |
| Dru Smith | 52% | 10.1<br><sub>13,10,26,-,-</sub> | 2.7<br><sub>3,0,4,-,-</sub> |  | 1.5<br><sub>2,1,2,-,-</sub> |  | 1.6<br><sub>0,4,4,-,-</sub> |  | 0.1<br><sub>1,0,0,-,-</sub> |  | 1.0 | 0.2 | 0.5 | 5.8 |
| Simone Fontecchio | 38% | 8.1<br><sub>-,-,2,-,-</sub> | 4.0<br><sub>-,-,0,-,-</sub> |  | 1.5<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 6.0 |
| Nick Richards | 38% | 5.7<br><sub>-,-,1,-,-</sub> | 2.5<br><sub>-,-,0,-,-</sub> |  | 2.2<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 4.9 |
| Tre Donaldson | 23% | 5.2<br><sub>-,-,2,-,-</sub> | 2.6<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 3.2 |

</details>

<details><summary>if Caleb Wilson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell (CHI) | 99% | 31.5<br><sub>34,25,31,26,36</sub> | 22.7<br><sub>34,14,24,16,40</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>3,2,1,4,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>2,2,1,0,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.6<br><sub>5,2,4,2,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.2 | 2.1 | 28.5 |
| Josh Giddey (CHI) | 99% | 30.2<br><sub>30,26,33,24,35</sub> | 12.4<br><sub>14,9,13,2,14</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 7.3<br><sub>8,10,10,4,10</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 9.2<br><sub>7,6,10,6,14</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>2,1,1,0,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.5 | 2.7 | 28.9 |
| Matas Buzelis (CHI) | 99% | 29.3<br><sub>22,28,25,25,31</sub> | 16.5<br><sub>12,19,12,19,14</sub> | 14.5 · –<br><sub>o 53% · u 47%</sub> | 5.4<br><sub>5,3,2,3,8</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>0,4,1,0,4</sub> |  | 2.2<br><sub>0,3,3,3,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.6 | 1.1 | 1.9 | 24.0 |
| Isaac Okoro (CHI) | 99% | 27.1<br><sub>27,26,35,24,25</sub> | 8.5<br><sub>12,15,14,2,3</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>4,2,1,4,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>2,1,5,0,1</sub> |  | 0.9<br><sub>0,2,3,0,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.8 | 0.4 | 0.8 | 13.6 |
| Nic Claxton (CHI) | 99% | 23.4<br><sub>25,18,20,22,32</sub> | 8.0<br><sub>6,6,8,6,17</sub> | 10.5 · –<br><sub>o 44% · u 56%</sub> | 5.9<br><sub>6,5,4,4,9</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>3,1,1,1,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 1.1 | 15.7 |
| Caleb Wilson (CHI) | 100% | 22.7<br><sub>-,-,-,-,-</sub> | 13.4<br><sub>-,-,-,-,-</sub> |  | 4.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.0 | 0.5 | 2.0 | 19.6 |
| Tre Jones (CHI) | 99% | 20.7<br><sub>18,17,19,21,20</sub> | 12.3<br><sub>13,13,15,23,12</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>3,0,3,1,5</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 4.9<br><sub>4,11,4,5,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 0.4<br><sub>0,0,0,1,1</sub> |  | 0.8 | 0.2 | 1.6 | 19.7 |
| Patrick Williams (CHI) | 98% | 20.0<br><sub>22,21,25,27,18</sub> | 6.6<br><sub>10,11,5,8,9</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>5,3,3,6,4</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>0,0,3,5,0</sub> |  | 0.9<br><sub>2,2,1,2,3</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.4 | 0.9 | 11.2 |
| Buddy Hield (CHI) | 98% | 16.4<br><sub>13,16,20,18,13</sub> | 7.7<br><sub>6,16,7,3,0</sub> |  | 2.6<br><sub>2,5,4,4,2</sub> |  | 1.6<br><sub>1,3,4,3,2</sub> |  | 1.3<br><sub>2,4,1,1,0</sub> |  | 0.6 | 0.2 | 0.9 | 11.8 |
| Leonard Miller (CHI) | 64% | 12.4<br><sub>-,7,-,21,9</sub> | 5.4<br><sub>-,7,-,15,2</sub> |  | 3.2<br><sub>-,3,-,4,2</sub> |  | 0.9<br><sub>-,0,-,2,1</sub> |  | 0.4<br><sub>-,0,-,1,0</sub> |  | 0.3 | 0.3 | 0.6 | 9.5 |
| Jordan Hawkins (CHI) | 91% | 11.5<br><sub>-,-,4,10,-</sub> | 5.0<br><sub>-,-,0,4,-</sub> |  | 1.3<br><sub>-,-,1,0,-</sub> |  | 0.8<br><sub>-,-,0,1,-</sub> |  | 0.6<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.2 | 0.5 | 7.1 |
| Zach Collins (CHI) | 63% | 11.0<br><sub>-,6,-,16,5</sub> | 4.0<br><sub>-,2,-,6,2</sub> |  | 2.9<br><sub>-,5,-,1,2</sub> |  | 1.0<br><sub>-,0,-,0,0</sub> |  | 0.3<br><sub>-,0,-,2,0</sub> |  | 0.2 | 0.2 | 0.6 | 8.0 |
| Jaylin Sellers (CHI) | 88% | 8.2<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.4 |
| Dailyn Swain (CHI) | 52% | 7.0<br><sub>-,13,-,8,-</sub> | 2.7<br><sub>-,2,-,3,-</sub> |  | 1.0<br><sub>-,3,-,0,-</sub> |  | 1.1<br><sub>-,5,-,1,-</sub> |  | 0.1<br><sub>-,0,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.7 |
| Tobe Awaka (CHI) | 48% | 6.9<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 5.2 |
| Drew Peterson (CHI) | 52% | 5.8<br><sub>-,5,-,-,-</sub> | 1.6<br><sub>-,2,-,-,-</sub> |  | 1.2<br><sub>-,2,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.2 |
| Bam Adebayo (MIA) | 99% | 35.8<br><sub>35,38,36,34,36</sub> | 22.1<br><sub>30,30,18,30,24</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 10.1<br><sub>7,5,10,15,8</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>1,1,4,2,0</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>2,2,2,2,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.5 | 0.8 | 1.8 | 35.8 |
| Davion Mitchell (MIA) | 88% | 35.5<br><sub>35,37,-,32,33</sub> | 14.4<br><sub>10,16,-,9,14</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>4,6,-,4,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 9.3<br><sub>14,10,-,9,9</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>2,1,-,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.3 | 0.3 | 2.4 | 26.8 |
| Giannis Antetokounmpo (MIA) | 93% | 34.1<br><sub>33,34,32,33,29</sub> | 31.2<br><sub>28,12,30,33,24</sub> | 27.5 · –<br><sub>o 53% · u 47%</sub> | 13.0<br><sub>13,20,14,10,9</sub> | 12.5<br><sub>o 50% · u 50%</sub> | 6.0<br><sub>10,3,6,6,4</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 0.5<br><sub>0,0,0,1,1</sub> | 0.5<br><sub>o 44% · u 56%</sub> | 1.1 | 1.4 | 3.1 | 50.2 |
| Pelle Larsson (MIA) | 98% | 29.0<br><sub>28,30,26,30,33</sub> | 11.8<br><sub>7,8,18,8,20</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>2,4,3,4,10</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>3,5,3,0,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.0<br><sub>0,2,1,1,2</sub> |  | 1.0 | 0.2 | 1.7 | 18.6 |
| Klay Thompson (MIA) | 98% | 26.7<br><sub>28,22,27,27,30</sub> | 14.3<br><sub>14,11,14,11,18</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>3,2,4,2,1</sub> |  | 2.0<br><sub>3,2,1,1,2</sub> |  | 2.6<br><sub>4,3,4,3,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.8 | 0.6 | 0.9 | 18.7 |
| Andrew Wiggins (MIA) | 67% | 19.5<br><sub>18,16,-,-,18</sub> | 8.1<br><sub>6,3,-,-,5</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>3,2,-,-,1</sub> |  | 1.4<br><sub>0,0,-,-,3</sub> |  | 1.0<br><sub>0,1,-,-,1</sub> |  | 0.7 | 0.6 | 0.8 | 12.2 |
| Ryan Conwell (MIA) | 99% | 18.7<br><sub>20,27,20,24,15</sub> | 7.3<br><sub>9,14,9,3,3</sub> | 8.5 · –<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>0,0,2,0,1</sub> |  | 1.3<br><sub>2,1,3,0,4</sub> |  | 1.1<br><sub>2,4,3,1,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.2 | 0.9 | 10.2 |
| Nikola Jovic (MIA) | 91% | 17.3<br><sub>16,9,23,25,22</sub> | 6.8<br><sub>15,6,5,15,10</sub> |  | 3.1<br><sub>2,0,5,4,2</sub> |  | 2.4<br><sub>0,1,4,5,4</sub> |  | 1.0<br><sub>4,2,1,3,2</sub> |  | 0.5 | 0.3 | 0.8 | 12.2 |
| Bobby Portis (MIA) | 99% | 16.1<br><sub>15,16,14,19,19</sub> | 7.2<br><sub>3,6,2,6,8</sub> |  | 4.5<br><sub>4,4,2,9,4</sub> |  | 0.9<br><sub>0,1,2,1,1</sub> |  | 1.0<br><sub>1,2,0,1,2</sub> |  | 0.5 | 0.2 | 0.6 | 12.7 |
| Tim Hardaway Jr. (MIA) | 48% | 11.2<br><sub>-,-,19,16,-</sub> | 4.7<br><sub>-,-,14,4,-</sub> |  | 1.3<br><sub>-,-,5,2,-</sub> |  | 0.6<br><sub>-,-,1,1,-</sub> |  | 0.6<br><sub>-,-,2,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 6.6 |
| Myron Gardner (MIA) | 64% | 10.1<br><sub>-,-,13,-,5</sub> | 3.3<br><sub>-,-,3,-,2</sub> |  | 2.3<br><sub>-,-,2,-,2</sub> |  | 0.8<br><sub>-,-,1,-,0</sub> |  | 0.3<br><sub>-,-,1,-,0</sub> |  | 0.4 | 0.3 | 0.4 | 6.3 |
| Dru Smith (MIA) | 52% | 10.1<br><sub>13,10,26,-,-</sub> | 2.7<br><sub>3,0,4,-,-</sub> |  | 1.5<br><sub>2,1,2,-,-</sub> |  | 1.6<br><sub>0,4,4,-,-</sub> |  | 0.1<br><sub>1,0,0,-,-</sub> |  | 1.0 | 0.2 | 0.5 | 5.8 |
| Simone Fontecchio (MIA) | 38% | 8.1<br><sub>-,-,2,-,-</sub> | 4.0<br><sub>-,-,0,-,-</sub> |  | 1.5<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 6.0 |
| Nick Richards (MIA) | 38% | 5.7<br><sub>-,-,1,-,-</sub> | 2.5<br><sub>-,-,0,-,-</sub> |  | 2.2<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 4.9 |
| Tre Donaldson (MIA) | 23% | 5.2<br><sub>-,-,2,-,-</sub> | 2.6<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 3.2 |

</details>


### UTA @ NYK
Out: Jordan Clarkson (NYK), Mohamed Diawara (NYK), Miles McBride (NYK), Landry Shamet (NYK), Josh Green (UTA), Darryn Peterson (UTA)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| OG Anunoby STL over 1.5 (2+) | UTA @ NYK | draftkings | 2.39 | 2.38 | 1.95 | 51.1% | 39.4% | 42.1% | +0.6% | +22.2% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.5–115.8 | UTA 33% | 3.01 / 1.50 | NYK -6.5 | 225.5 | NYK -6.5 covers 49%; o223.5 54% |
| Expected (weighted by chance each plays) | 109.6–117.0 | UTA 30% | 3.29 / 1.44 | NYK -7.5 | 226.5 | NYK -6.5 covers 52%; o223.5 56% |
| if Jalen Brunson plays | 109.8–118.1 | UTA 28% | 3.58 / 1.39 | NYK -8.5 | 227.5 | NYK -6.5 covers 55%; o223.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson (NYK) | Questionable | 55% | 36.3 | 29.6 | 3.0 | 6.9 | 2.6 | 1.1 | 0.2 | 2.5 | 39.5 | full tables below |

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 34.0<br><sub>32,38,28,27,36</sub> | 17.9<br><sub>12,25,17,9,21</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>2,2,2,1,6</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>8,8,2,5,12</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>0,3,4,0,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.2 | 2.9 | 27.6 |
| Lauri Markkanen | 98% | 32.4<br><sub>23,35,26,27,35</sub> | 18.2<br><sub>9,19,11,13,20</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 6.3<br><sub>4,5,6,4,9</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>2,0,2,3,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>0,4,3,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.5 | 1.5 | 26.2 |
| Ace Bailey | 99% | 30.5<br><sub>18,33,30,30,34</sub> | 13.9<br><sub>8,17,14,18,24</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>3,3,1,3,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>0,2,1,5,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>0,3,1,3,5</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.7 | 1.4 | 20.3 |
| Jusuf Nurkic | 97% | 22.0<br><sub>25,21,22,26,20</sub> | 8.1<br><sub>15,2,6,9,4</sub> | 6.5 · –<br><sub>o 55% · u 45%</sub> | 8.4<br><sub>11,9,5,12,8</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 4.4<br><sub>6,6,2,8,6</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 0.5<br><sub>1,0,0,1,0</sub> |  | 0.9 | 0.5 | 1.8 | 20.9 |
| Brice Sensabaugh | 99% | 21.0<br><sub>30,22,25,21,19</sub> | 11.3<br><sub>35,6,13,20,9</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>9,6,13,1,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>0,0,0,3,0</sub> |  | 1.7<br><sub>6,1,1,3,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.6 | 0.2 | 1.2 | 16.1 |
| Jaxson Hayes | 98% | 21.0<br><sub>19,21,16,18,28</sub> | 7.6<br><sub>5,16,2,1,19</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>9,3,2,5,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,2,1,0,5</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.0 | 14.2 |
| Jaren Jackson Jr. | 98% | 20.7<br><sub>-,17,16,17,21</sub> | 12.4<br><sub>-,13,12,17,10</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>-,4,1,2,7</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>-,2,1,0,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>-,1,1,1,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.7 | 0.9 | 1.6 | 17.5 |
| Svi Mykhailiuk | 88% | 19.5<br><sub>18,25,21,18,22</sub> | 6.7<br><sub>9,6,3,6,3</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>0,1,1,0,3</sub> |  | 1.4<br><sub>1,2,2,0,3</sub> |  | 1.1<br><sub>3,0,1,2,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.4 | 0.1 | 0.8 | 10.1 |
| Cam Thomas | 97% | 14.3<br><sub>9,12,16,23,12</sub> | 7.2<br><sub>7,10,7,19,5</sub> |  | 1.5<br><sub>1,2,2,4,1</sub> |  | 2.0<br><sub>1,2,7,5,0</sub> |  | 0.7<br><sub>1,2,0,3,1</sub> |  | 0.3 | 0.1 | 0.9 | 10.7 |
| Isaiah Collier | 52% | 13.1<br><sub>10,-,16,21,-</sub> | 5.2<br><sub>3,-,5,8,-</sub> |  | 1.7<br><sub>1,-,1,2,-</sub> |  | 3.0<br><sub>5,-,4,1,-</sub> |  | 0.3<br><sub>1,-,0,2,-</sub> |  | 0.5 | 0.1 | 1.2 | 9.8 |
| Josh Okogie | 99% | 12.8<br><sub>14,6,11,13,14</sub> | 3.4<br><sub>0,0,5,9,0</sub> |  | 1.9<br><sub>2,1,2,4,4</sub> |  | 0.7<br><sub>3,2,0,0,0</sub> |  | 0.3<br><sub>0,0,1,1,0</sub> |  | 0.6 | 0.2 | 0.5 | 5.9 |
| Mo Bamba | 52% | 9.2<br><sub>5,-,6,-,-</sub> | 2.8<br><sub>2,-,0,-,-</sub> |  | 2.9<br><sub>1,-,0,-,-</sub> |  | 0.4<br><sub>1,-,0,-,-</sub> |  | 0.1<br><sub>0,-,0,-,-</sub> |  | 0.2 | 0.5 | 0.4 | 6.1 |
| Kyle Filipowski | 52% | 9.0<br><sub>5,-,7,-,-</sub> | 4.4<br><sub>7,-,1,-,-</sub> |  | 2.8<br><sub>1,-,0,-,-</sub> |  | 0.9<br><sub>1,-,0,-,-</sub> |  | 0.3<br><sub>1,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.6 | 8.1 |

</details>

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Mikal Bridges | 99% | 35.9<br><sub>38,41,32,35,36</sub> | 18.6<br><sub>16,30,5,18,14</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>7,3,1,5,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 4.6<br><sub>4,3,3,4,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>4,6,1,4,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.6 | 1.7 | 27.6 |
| OG Anunoby | 99% | 34.7<br><sub>26,31,34,33,34</sub> | 22.9<br><sub>21,17,20,10,15</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>8,5,10,2,5</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>1,3,2,2,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.8<br><sub>7,4,2,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.8 | 0.9 | 1.8 | 31.5 |
| Karl-Anthony Towns | 99% | 34.4<br><sub>31,28,36,33,36</sub> | 24.8<br><sub>15,17,16,23,22</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 14.0<br><sub>15,13,11,15,19</sub> | 12.5<br><sub>o 54% · u 46%</sub> | 5.4<br><sub>1,2,4,4,6</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.9<br><sub>0,0,1,2,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.9 | 3.0 | 44.2 |
| Josh Hart | 99% | 34.0<br><sub>32,27,35,32,35</sub> | 13.8<br><sub>2,4,18,5,9</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 7.5<br><sub>5,7,4,7,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 6.4<br><sub>1,9,2,8,4</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>0,0,5,1,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.4 | 0.3 | 2.0 | 27.6 |
| Jose Alvarado | 88% | 25.9<br><sub>6,-,1,17,29</sub> | 11.0<br><sub>0,-,0,8,10</sub> |  | 2.8<br><sub>0,-,0,1,3</sub> |  | 4.3<br><sub>0,-,0,1,5</sub> |  | 1.8<br><sub>0,-,0,2,2</sub> |  | 1.2 | 0.3 | 1.4 | 18.1 |
| Tyler Kolek | 84% | 24.3<br><sub>17,12,9,17,20</sub> | 10.1<br><sub>11,3,2,6,13</sub> |  | 3.0<br><sub>1,2,0,2,1</sub> |  | 6.5<br><sub>4,4,3,4,2</sub> |  | 1.4<br><sub>1,0,0,2,3</sub> |  | 0.8 | 0.2 | 1.4 | 19.6 |
| Dalton Knecht | 67% | 17.1<br><sub>-,4,12,17,17</sub> | 7.2<br><sub>-,0,7,3,3</sub> |  | 2.7<br><sub>-,0,1,3,3</sub> |  | 0.9<br><sub>-,1,0,0,0</sub> |  | 1.1<br><sub>-,0,1,1,1</sub> |  | 0.3 | 0.3 | 0.7 | 10.8 |
| James Wiseman | 88% | 15.8<br><sub>6,17,12,15,12</sub> | 5.6<br><sub>1,6,4,4,2</sub> |  | 5.3<br><sub>3,6,6,8,2</sub> |  | 0.8<br><sub>0,2,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.8 | 0.9 | 11.6 |
| Pacome Dadiet | 64% | 15.2<br><sub>-,2,-,4,14</sub> | 6.4<br><sub>-,0,-,0,12</sub> |  | 2.1<br><sub>-,0,-,0,0</sub> |  | 1.0<br><sub>-,0,-,0,1</sub> |  | 0.9<br><sub>-,0,-,0,3</sub> |  | 0.5 | 0.2 | 0.6 | 9.6 |
| Andre Drummond | 52% | 14.9<br><sub>12,-,-,-,-</sub> | 4.8<br><sub>2,-,-,-,-</sub> |  | 6.7<br><sub>5,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.5 | 0.7 | 0.7 | 12.4 |
| Jaden Akins | 48% | 9.5<br><sub>-,-,-,-,6</sub> | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.5 | 1.3 |
| Tyler Nickel | 67% | 8.7<br><sub>-,-,1,-,-</sub> | 3.4<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 4.2 |

</details>

<details><summary>if Jalen Brunson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson (NYK) | 100% | 36.3<br><sub>37,36,39,37,-</sub> | 29.6<br><sub>24,17,25,28,-</sub> | 27.5 · – | 3.0<br><sub>3,3,1,1,-</sub> | 2.5 | 6.9<br><sub>6,3,12,4,-</sub> | 5.5 | 2.6<br><sub>2,1,1,2,-</sub> | 2.5 | 1.1 | 0.2 | 2.5 | 39.5 |
| Mikal Bridges (NYK) | 99% | 34.7<br><sub>38,41,32,35,36</sub> | 15.3<br><sub>16,30,5,18,14</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>7,3,1,5,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>4,3,3,4,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>4,6,1,4,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.6 | 1.2 | 23.2 |
| OG Anunoby (NYK) | 99% | 33.9<br><sub>26,31,34,33,34</sub> | 17.9<br><sub>21,17,20,10,15</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 5.5<br><sub>8,5,10,2,5</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>1,3,2,2,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.5<br><sub>7,4,2,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.8 | 0.9 | 1.4 | 25.7 |
| Karl-Anthony Towns (NYK) | 99% | 33.8<br><sub>31,28,36,33,36</sub> | 21.6<br><sub>15,17,16,23,22</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 13.5<br><sub>15,13,11,15,19</sub> | 12.5<br><sub>o 54% · u 46%</sub> | 4.6<br><sub>1,2,4,4,6</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.8<br><sub>0,0,1,2,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.9 | 2.6 | 39.6 |
| Josh Hart (NYK) | 99% | 33.4<br><sub>32,27,35,32,35</sub> | 11.4<br><sub>2,4,18,5,9</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 7.4<br><sub>5,7,4,7,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>1,9,2,8,4</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>0,0,5,1,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.4 | 0.3 | 1.6 | 24.0 |
| Jose Alvarado (NYK) | 88% | 19.3<br><sub>6,-,1,17,29</sub> | 7.2<br><sub>0,-,0,8,10</sub> |  | 2.1<br><sub>0,-,0,1,3</sub> |  | 3.0<br><sub>0,-,0,1,5</sub> |  | 1.1<br><sub>0,-,0,2,2</sub> |  | 0.9 | 0.2 | 1.0 | 12.3 |
| Tyler Kolek (NYK) | 84% | 18.1<br><sub>17,12,9,17,20</sub> | 6.7<br><sub>11,3,2,6,13</sub> |  | 2.2<br><sub>1,2,0,2,1</sub> |  | 4.5<br><sub>4,4,3,4,2</sub> |  | 0.9<br><sub>1,0,0,2,3</sub> |  | 0.6 | 0.1 | 1.0 | 13.4 |
| Dalton Knecht (NYK) | 67% | 14.2<br><sub>-,4,12,17,17</sub> | 5.5<br><sub>-,0,7,3,3</sub> |  | 2.2<br><sub>-,0,1,3,3</sub> |  | 0.8<br><sub>-,1,0,0,0</sub> |  | 0.8<br><sub>-,0,1,1,1</sub> |  | 0.3 | 0.2 | 0.5 | 8.5 |
| James Wiseman (NYK) | 88% | 13.2<br><sub>6,17,12,15,12</sub> | 4.3<br><sub>1,6,4,4,2</sub> |  | 4.4<br><sub>3,6,6,8,2</sub> |  | 0.6<br><sub>0,2,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.7 | 0.8 | 9.3 |
| Pacome Dadiet (NYK) | 64% | 12.6<br><sub>-,2,-,4,14</sub> | 4.9<br><sub>-,0,-,0,12</sub> |  | 1.7<br><sub>-,0,-,0,0</sub> |  | 0.9<br><sub>-,0,-,0,1</sub> |  | 0.6<br><sub>-,0,-,0,3</sub> |  | 0.4 | 0.2 | 0.4 | 7.5 |
| Andre Drummond (NYK) | 52% | 12.3<br><sub>12,-,-,-,-</sub> | 3.6<br><sub>2,-,-,-,-</sub> |  | 5.4<br><sub>5,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.6 | 0.6 | 9.8 |
| Jaden Akins (NYK) | 48% | 7.4<br><sub>-,-,-,-,6</sub> | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 1.0 |
| Tyler Nickel (NYK) | 67% | 6.4<br><sub>-,-,1,-,-</sub> | 2.8<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.4 |
| Keyonte George (UTA) | 99% | 34.1<br><sub>32,38,28,27,36</sub> | 18.0<br><sub>12,25,17,9,21</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>2,2,2,1,6</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>8,8,2,5,12</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>0,3,4,0,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.2 | 2.9 | 27.6 |
| Lauri Markkanen (UTA) | 98% | 32.3<br><sub>23,35,26,27,35</sub> | 18.2<br><sub>9,19,11,13,20</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 6.3<br><sub>4,5,6,4,9</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>2,0,2,3,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>0,4,3,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.5 | 1.5 | 26.2 |
| Ace Bailey (UTA) | 99% | 30.5<br><sub>18,33,30,30,34</sub> | 13.8<br><sub>8,17,14,18,24</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>3,3,1,3,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>0,2,1,5,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>0,3,1,3,5</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.7 | 1.4 | 20.1 |
| Jusuf Nurkic (UTA) | 97% | 22.0<br><sub>25,21,22,26,20</sub> | 8.1<br><sub>15,2,6,9,4</sub> | 6.5 · –<br><sub>o 55% · u 45%</sub> | 8.4<br><sub>11,9,5,12,8</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 4.4<br><sub>6,6,2,8,6</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 0.5<br><sub>1,0,0,1,0</sub> |  | 0.9 | 0.5 | 1.8 | 20.9 |
| Brice Sensabaugh (UTA) | 99% | 21.0<br><sub>30,22,25,21,19</sub> | 11.3<br><sub>35,6,13,20,9</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>9,6,13,1,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>0,0,0,3,0</sub> |  | 1.7<br><sub>6,1,1,3,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.6 | 0.2 | 1.2 | 16.1 |
| Jaxson Hayes (UTA) | 98% | 20.9<br><sub>19,21,16,18,28</sub> | 7.6<br><sub>5,16,2,1,19</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>9,3,2,5,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,2,1,0,5</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.0 | 14.2 |
| Jaren Jackson Jr. (UTA) | 98% | 20.7<br><sub>-,17,16,17,21</sub> | 12.4<br><sub>-,13,12,17,10</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>-,4,1,2,7</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>-,2,1,0,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>-,1,1,1,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.8 | 0.9 | 1.6 | 17.6 |
| Svi Mykhailiuk (UTA) | 88% | 19.5<br><sub>18,25,21,18,22</sub> | 6.7<br><sub>9,6,3,6,3</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>0,1,1,0,3</sub> |  | 1.4<br><sub>1,2,2,0,3</sub> |  | 1.1<br><sub>3,0,1,2,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.4 | 0.1 | 0.8 | 10.2 |
| Cam Thomas (UTA) | 97% | 14.3<br><sub>9,12,16,23,12</sub> | 7.3<br><sub>7,10,7,19,5</sub> |  | 1.5<br><sub>1,2,2,4,1</sub> |  | 2.0<br><sub>1,2,7,5,0</sub> |  | 0.7<br><sub>1,2,0,3,1</sub> |  | 0.3 | 0.1 | 0.9 | 10.8 |
| Isaiah Collier (UTA) | 52% | 13.0<br><sub>10,-,16,21,-</sub> | 5.1<br><sub>3,-,5,8,-</sub> |  | 1.7<br><sub>1,-,1,2,-</sub> |  | 2.9<br><sub>5,-,4,1,-</sub> |  | 0.3<br><sub>1,-,0,2,-</sub> |  | 0.5 | 0.1 | 1.2 | 9.8 |
| Josh Okogie (UTA) | 99% | 12.7<br><sub>14,6,11,13,14</sub> | 3.4<br><sub>0,0,5,9,0</sub> |  | 1.9<br><sub>2,1,2,4,4</sub> |  | 0.7<br><sub>3,2,0,0,0</sub> |  | 0.3<br><sub>0,0,1,1,0</sub> |  | 0.6 | 0.2 | 0.5 | 6.0 |
| Mo Bamba (UTA) | 52% | 9.2<br><sub>5,-,6,-,-</sub> | 2.8<br><sub>2,-,0,-,-</sub> |  | 2.9<br><sub>1,-,0,-,-</sub> |  | 0.4<br><sub>1,-,0,-,-</sub> |  | 0.1<br><sub>0,-,0,-,-</sub> |  | 0.2 | 0.5 | 0.4 | 6.1 |
| Kyle Filipowski (UTA) | 52% | 9.0<br><sub>5,-,7,-,-</sub> | 4.3<br><sub>7,-,1,-,-</sub> |  | 2.8<br><sub>1,-,0,-,-</sub> |  | 0.9<br><sub>1,-,0,-,-</sub> |  | 0.3<br><sub>1,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.6 | 8.0 |

</details>


### HOU @ PHI
Out: Joel Embiid (PHI), Ariel Hukporti (PHI), LeBron James (PHI), Jabari Smith Jr. (HOU)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dean Wade AST under 1.5 | HOU @ PHI | draftkings | 2.26 | 2.25 | 1.82 | 54.9% | 41.3% | 44.4% | +0.4% | +24.0% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.6–105.5 | HOU 69% | 1.45 / 3.24 | PHI +7.5 | 217.5 | PHI +5.5 covers 45%; o223.5 38% |
| Expected (weighted by chance each plays) | 113.8–105.6 | HOU 72% | 1.39 / 3.54 | PHI +8.5 | 219.5 | PHI +5.5 covers 42%; o223.5 41% |
| if Tari Eason plays | 114.1–105.9 | HOU 72% | 1.40 / 3.52 | PHI +8.5 | 219.5 | PHI +5.5 covers 42%; o223.5 42% |
| if Marcus Smart plays | 114.2–106.0 | HOU 72% | 1.39 / 3.54 | PHI +8.5 | 219.5 | PHI +5.5 covers 42%; o223.5 42% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rayan Rupert (PHI) | Doubtful | 20% | 8.6 | 3.3 | 1.8 | 0.6 | 0.2 | 0.5 | 0.1 | 0.5 | 5.7 | small |
| Tari Eason (HOU) | Questionable | 55% | 30.1 | 12.5 | 6.9 | 2.0 | 1.4 | 1.3 | 0.9 | 1.5 | 21.5 | full tables below |
| Marcus Smart (HOU) | Questionable | 55% | 27.4 | 9.6 | 3.2 | 3.3 | 1.3 | 1.1 | 0.5 | 1.9 | 16.1 | full tables below |

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 99% | 36.8<br><sub>38,37,30,29,35</sub> | 26.8<br><sub>26,27,21,16,21</sub> | 22.5 · –<br><sub>o 52% · u 48%</sub> | 5.3<br><sub>3,9,1,1,1</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 5.3<br><sub>6,3,3,3,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>1,2,0,0,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.8 | 3.2 | 37.4 |
| Amen Thompson | 98% | 36.3<br><sub>38,42,21,32,31</sub> | 19.6<br><sub>31,26,10,16,4</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 8.1<br><sub>7,17,4,5,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>1,6,5,4,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 0.8<br><sub>2,2,1,1,1</sub> |  | 1.2 | 0.7 | 2.4 | 32.0 |
| Alperen Sengun | 88% | 36.2<br><sub>33,-,26,34,36</sub> | 25.4<br><sub>18,-,15,25,26</sub> | 22.5 · –<br><sub>o 51% · u 49%</sub> | 10.1<br><sub>8,-,6,5,10</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 8.0<br><sub>11,-,5,7,7</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 0.8<br><sub>0,-,0,1,2</sub> |  | 1.0 | 1.0 | 3.4 | 43.5 |
| Fred VanVleet | 86% | 34.6<br><sub>34,-,24,27,34</sub> | 16.7<br><sub>3,-,11,9,22</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>1,-,3,3,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 6.2<br><sub>7,-,5,7,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>1,-,3,1,6</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.5 | 0.5 | 1.6 | 26.6 |
| Reed Sheppard | 98% | 27.8<br><sub>13,19,21,21,20</sub> | 13.1<br><sub>0,0,13,12,6</sub> |  | 2.8<br><sub>0,1,3,1,2</sub> |  | 3.2<br><sub>2,0,4,1,3</sub> |  | 2.4<br><sub>0,0,2,1,2</sub> |  | 1.6 | 0.6 | 1.5 | 19.2 |
| Steven Adams | 52% | 20.0<br><sub>-,18,9,-,-</sub> | 5.1<br><sub>-,6,2,-,-</sub> |  | 7.9<br><sub>-,13,5,-,-</sub> |  | 1.2<br><sub>-,2,1,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.5 | 0.6 | 0.9 | 14.3 |
| Bogdan Bogdanovic | 66% | 19.4<br><sub>-,10,10,-,6</sub> | 7.0<br><sub>-,6,0,-,0</sub> |  | 2.4<br><sub>-,0,0,-,0</sub> |  | 1.6<br><sub>-,0,0,-,0</sub> |  | 1.1<br><sub>-,2,0,-,0</sub> |  | 0.6 | 0.2 | 0.8 | 10.9 |
| Clint Capela | 67% | 18.2<br><sub>4,-,14,14,10</sub> | 4.7<br><sub>0,-,4,2,4</sub> |  | 7.2<br><sub>0,-,6,5,9</sub> |  | 1.1<br><sub>0,-,0,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.6 | 1.1 | 0.7 | 13.0 |
| Isaiah Crawford | 58% | 17.9<br><sub>-,6,9,3,-</sub> | 5.1<br><sub>-,0,0,0,-</sub> |  | 3.6<br><sub>-,0,1,2,-</sub> |  | 0.8<br><sub>-,1,0,0,-</sub> |  | 0.5<br><sub>-,0,0,0,-</sub> |  | 0.5 | 0.4 | 0.6 | 9.6 |
| Jae'Sean Tate | 66% | 17.8<br><sub>-,-,6,3,6</sub> | 5.2<br><sub>-,-,0,1,0</sub> |  | 4.3<br><sub>-,-,1,2,5</sub> |  | 1.2<br><sub>-,-,0,1,1</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 10.7 |
| Bruce Thornton | 52% | 14.5<br><sub>-,-,9,-,-</sub> | 5.5<br><sub>-,-,10,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,1,-,-</sub> |  | 0.6 | 0.2 | 0.7 | 6.8 |
| Julian Phillips | 2% | 13.9 | 4.5 |  | 1.6 |  | 0.6 |  | 0.5 |  | 0.7 | 0.2 | 0.5 | 6.6 |
| Oscar Tshiebwe | 48% | 13.8<br><sub>-,-,-,-,-</sub> | 4.5<br><sub>-,-,-,-,-</sub> |  | 6.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.4 | 0.6 | 11.4 |
| Quadir Copeland | 2% | 8.5 | 3.5 |  | 1.5 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 5.8 |

</details>

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 98% | 36.5<br><sub>33,34,31,33,36</sub> | 26.0<br><sub>19,29,15,31,18</sub> | 26.5 · –<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>4,1,3,2,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 6.2<br><sub>4,2,2,4,3</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>0,0,1,5,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.3 | 0.5 | 2.5 | 35.5 |
| VJ Edgecombe | 99% | 36.2<br><sub>30,38,34,40,37</sub> | 15.8<br><sub>7,9,5,16,9</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 5.4<br><sub>3,5,3,5,7</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 5.3<br><sub>3,6,4,4,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>1,0,1,3,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.6 | 0.5 | 1.9 | 26.5 |
| Jaylen Brown | 99% | 32.5<br><sub>-,-,-,25,32</sub> | 23.2<br><sub>-,-,-,6,25</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>-,-,-,3,3</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>-,-,-,2,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>-,-,-,0,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.4 | 3.1 | 32.6 |
| Dean Wade | 88% | 26.0<br><sub>-,-,-,23,21</sub> | 4.7<br><sub>-,-,-,3,6</sub> | 5.5 · –<br><sub>o 44% · u 56%</sub> | 4.4<br><sub>-,-,-,5,1</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>-,-,-,4,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.6<br><sub>-,-,-,1,2</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.0 | 0.3 | 0.6 | 10.7 |
| Kentavious Caldwell-Pope | 99% | 24.7<br><sub>25,30,25,16,22</sub> | 6.5<br><sub>3,11,6,0,3</sub> | 7.5 · –<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>1,2,2,1,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.9<br><sub>1,3,0,0,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.3 | 0.8 | 10.5 |
| Anfernee Simons | 99% | 21.2<br><sub>28,24,20,12,14</sub> | 9.7<br><sub>6,9,8,2,5</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>3,2,1,1,0</sub> |  | 1.5<br><sub>1,0,1,0,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>0,3,2,0,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.5 | 0.1 | 0.9 | 12.9 |
| Adem Bona | 99% | 20.0<br><sub>13,8,14,4,25</sub> | 4.6<br><sub>6,2,2,0,4</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>3,6,3,0,3</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 0.9<br><sub>1,0,1,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.0 | 10.9 |
| Dominick Barlow | 88% | 19.5<br><sub>23,14,14,18,14</sub> | 6.7<br><sub>12,6,6,2,4</sub> |  | 4.3<br><sub>5,2,2,4,2</sub> |  | 0.9<br><sub>2,1,0,0,0</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.7 | 0.7 | 0.7 | 11.9 |
| Jabari Walker | 98% | 14.5<br><sub>9,7,9,-,6</sub> | 5.3<br><sub>0,0,3,-,1</sub> |  | 3.9<br><sub>2,3,1,-,1</sub> |  | 0.8<br><sub>0,1,0,-,0</sub> |  | 0.4<br><sub>0,0,1,-,0</sub> |  | 0.4 | 0.2 | 0.6 | 10.0 |
| Justin Edwards | 52% | 12.1<br><sub>5,9,12,-,-</sub> | 4.5<br><sub>2,0,6,-,-</sub> |  | 1.5<br><sub>1,0,0,-,-</sub> |  | 0.6<br><sub>0,1,1,-,-</sub> |  | 0.5<br><sub>0,0,2,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 6.6 |
| Labaron Philon Jr. | 58% | 10.8<br><sub>9,3,14,-,-</sub> | 4.7<br><sub>10,2,7,-,-</sub> |  | 1.1<br><sub>1,0,0,-,-</sub> |  | 1.2<br><sub>0,0,2,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 7.0 |
| Tacko Fall | 63% | 8.1<br><sub>7,5,2,-,-</sub> | 2.4<br><sub>2,2,0,-,-</sub> |  | 2.2<br><sub>3,2,0,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.1 | 0.8 | 0.5 | 4.9 |
| Caleb Love | 63% | 7.3<br><sub>-,-,9,-,-</sub> | 2.9<br><sub>-,-,3,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,1,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.1 |

</details>

<details><summary>if Tari Eason plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant (HOU) | 99% | 37.0<br><sub>38,37,30,29,35</sub> | 26.5<br><sub>26,27,21,16,21</sub> | 22.5 · –<br><sub>o 52% · u 48%</sub> | 5.2<br><sub>3,9,1,1,1</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 5.0<br><sub>6,3,3,3,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>1,2,0,0,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.7 | 0.8 | 3.0 | 36.7 |
| Alperen Sengun (HOU) | 88% | 36.2<br><sub>33,-,26,34,36</sub> | 24.3<br><sub>18,-,15,25,26</sub> | 22.5 · –<br><sub>o 51% · u 49%</sub> | 9.9<br><sub>8,-,6,5,10</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 7.8<br><sub>11,-,5,7,7</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 0.8<br><sub>0,-,0,1,2</sub> |  | 1.0 | 0.9 | 3.0 | 42.0 |
| Amen Thompson (HOU) | 98% | 36.1<br><sub>38,42,21,32,31</sub> | 18.4<br><sub>31,26,10,16,4</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 7.9<br><sub>7,17,4,5,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>1,6,5,4,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 0.8<br><sub>2,2,1,1,1</sub> |  | 1.1 | 0.7 | 2.2 | 30.3 |
| Fred VanVleet (HOU) | 86% | 34.5<br><sub>34,-,24,27,34</sub> | 15.2<br><sub>3,-,11,9,22</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>1,-,3,3,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 6.0<br><sub>7,-,5,7,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>1,-,3,1,6</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.4 | 0.5 | 1.5 | 24.9 |
| Tari Eason (HOU) | 100% | 30.1<br><sub>23,37,20,26,28</sub> | 12.5<br><sub>10,16,15,15,13</sub> | 11.5 · – | 6.9<br><sub>4,7,5,7,3</sub> | 6.5 | 2.0<br><sub>1,3,3,2,2</sub> | 1.5 | 1.4<br><sub>0,2,1,3,3</sub> | 1.5 | 1.3 | 0.9 | 1.5 | 21.5 |
| Reed Sheppard (HOU) | 98% | 25.5<br><sub>13,19,21,21,20</sub> | 11.3<br><sub>0,0,13,12,6</sub> |  | 2.5<br><sub>0,1,3,1,2</sub> |  | 2.8<br><sub>2,0,4,1,3</sub> |  | 2.0<br><sub>0,0,2,1,2</sub> |  | 1.4 | 0.5 | 1.2 | 16.7 |
| Steven Adams (HOU) | 52% | 17.2<br><sub>-,18,9,-,-</sub> | 4.3<br><sub>-,6,2,-,-</sub> |  | 6.8<br><sub>-,13,5,-,-</sub> |  | 1.1<br><sub>-,2,1,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.4 | 0.5 | 0.8 | 12.2 |
| Bogdan Bogdanovic (HOU) | 66% | 15.2<br><sub>-,10,10,-,6</sub> | 5.3<br><sub>-,6,0,-,0</sub> |  | 1.8<br><sub>-,0,0,-,0</sub> |  | 1.2<br><sub>-,0,0,-,0</sub> |  | 0.7<br><sub>-,2,0,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 8.3 |
| Clint Capela (HOU) | 67% | 14.7<br><sub>4,-,14,14,10</sub> | 3.6<br><sub>0,-,4,2,4</sub> |  | 5.8<br><sub>0,-,6,5,9</sub> |  | 0.9<br><sub>0,-,0,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.8 | 0.6 | 10.3 |
| Jae'Sean Tate (HOU) | 66% | 12.2<br><sub>-,-,6,3,6</sub> | 3.5<br><sub>-,-,0,1,0</sub> |  | 2.9<br><sub>-,-,1,2,5</sub> |  | 0.8<br><sub>-,-,0,1,1</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 7.3 |
| Isaiah Crawford (HOU) | 58% | 11.9<br><sub>-,6,9,3,-</sub> | 3.3<br><sub>-,0,0,0,-</sub> |  | 2.4<br><sub>-,0,1,2,-</sub> |  | 0.6<br><sub>-,1,0,0,-</sub> |  | 0.3<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.3 | 0.4 | 6.3 |
| Oscar Tshiebwe (HOU) | 48% | 11.2<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 4.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 9.2 |
| Bruce Thornton (HOU) | 52% | 11.0<br><sub>-,-,9,-,-</sub> | 4.5<br><sub>-,-,10,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,1,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 5.5 |
| Julian Phillips (HOU) | 2% | 10.8 | 3.5 |  | 1.3 |  | 0.5 |  | 0.3 |  | 0.5 | 0.2 | 0.3 | 5.3 |
| Quadir Copeland (HOU) | 2% | 8.5 | 3.4 |  | 1.6 |  | 0.7 |  | 0.2 |  | 0.3 | 0.2 | 0.5 | 5.8 |
| Tyrese Maxey (PHI) | 98% | 36.5<br><sub>33,34,31,33,36</sub> | 26.0<br><sub>19,29,15,31,18</sub> | 26.5 · –<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>4,1,3,2,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 6.2<br><sub>4,2,2,4,3</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>0,0,1,5,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.5 | 2.5 | 35.5 |
| VJ Edgecombe (PHI) | 99% | 36.1<br><sub>30,38,34,40,37</sub> | 15.9<br><sub>7,9,5,16,9</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>3,5,3,5,7</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 5.3<br><sub>3,6,4,4,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>1,0,1,3,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.6 | 0.5 | 1.9 | 26.7 |
| Jaylen Brown (PHI) | 99% | 32.4<br><sub>-,-,-,25,32</sub> | 23.2<br><sub>-,-,-,6,25</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>-,-,-,3,3</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>-,-,-,2,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>-,-,-,0,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.4 | 3.1 | 32.5 |
| Dean Wade (PHI) | 88% | 26.0<br><sub>-,-,-,23,21</sub> | 4.7<br><sub>-,-,-,3,6</sub> | 5.5 · –<br><sub>o 44% · u 56%</sub> | 4.4<br><sub>-,-,-,5,1</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>-,-,-,4,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.6<br><sub>-,-,-,1,2</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.9 | 0.3 | 0.6 | 10.7 |
| Kentavious Caldwell-Pope (PHI) | 99% | 24.6<br><sub>25,30,25,16,22</sub> | 6.4<br><sub>3,11,6,0,3</sub> | 7.5 · –<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>1,2,2,1,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.9<br><sub>1,3,0,0,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.3 | 0.8 | 10.5 |
| Anfernee Simons (PHI) | 99% | 21.2<br><sub>28,24,20,12,14</sub> | 9.8<br><sub>6,9,8,2,5</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>3,2,1,1,0</sub> |  | 1.5<br><sub>1,0,1,0,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>0,3,2,0,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.5 | 0.1 | 0.9 | 12.9 |
| Adem Bona (PHI) | 99% | 20.0<br><sub>13,8,14,4,25</sub> | 4.6<br><sub>6,2,2,0,4</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>3,6,3,0,3</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 0.9<br><sub>1,0,1,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.0 | 10.9 |
| Dominick Barlow (PHI) | 88% | 19.5<br><sub>23,14,14,18,14</sub> | 6.7<br><sub>12,6,6,2,4</sub> |  | 4.3<br><sub>5,2,2,4,2</sub> |  | 0.9<br><sub>2,1,0,0,0</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.7 | 0.7 | 0.7 | 11.9 |
| Jabari Walker (PHI) | 98% | 14.5<br><sub>9,7,9,-,6</sub> | 5.3<br><sub>0,0,3,-,1</sub> |  | 3.9<br><sub>2,3,1,-,1</sub> |  | 0.8<br><sub>0,1,0,-,0</sub> |  | 0.4<br><sub>0,0,1,-,0</sub> |  | 0.4 | 0.2 | 0.6 | 10.0 |
| Justin Edwards (PHI) | 52% | 12.2<br><sub>5,9,12,-,-</sub> | 4.6<br><sub>2,0,6,-,-</sub> |  | 1.5<br><sub>1,0,0,-,-</sub> |  | 0.6<br><sub>0,1,1,-,-</sub> |  | 0.5<br><sub>0,0,2,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 6.7 |
| Labaron Philon Jr. (PHI) | 58% | 10.9<br><sub>9,3,14,-,-</sub> | 4.7<br><sub>10,2,7,-,-</sub> |  | 1.1<br><sub>1,0,0,-,-</sub> |  | 1.2<br><sub>0,0,2,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 7.0 |
| Tacko Fall (PHI) | 63% | 8.2<br><sub>7,5,2,-,-</sub> | 2.5<br><sub>2,2,0,-,-</sub> |  | 2.2<br><sub>3,2,0,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.1 | 0.8 | 0.5 | 5.0 |
| Caleb Love (PHI) | 63% | 7.3<br><sub>-,-,9,-,-</sub> | 2.9<br><sub>-,-,3,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,1,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.1 |

</details>

<details><summary>if Marcus Smart plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant (HOU) | 99% | 36.9<br><sub>38,37,30,29,35</sub> | 26.9<br><sub>26,27,21,16,21</sub> | 22.5 · –<br><sub>o 52% · u 48%</sub> | 5.2<br><sub>3,9,1,1,1</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 4.8<br><sub>6,3,3,3,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>1,2,0,0,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.7 | 0.9 | 3.0 | 37.0 |
| Alperen Sengun (HOU) | 88% | 36.1<br><sub>33,-,26,34,36</sub> | 25.1<br><sub>18,-,15,25,26</sub> | 22.5 · –<br><sub>o 51% · u 49%</sub> | 10.0<br><sub>8,-,6,5,10</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>11,-,5,7,7</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 0.8<br><sub>0,-,0,1,2</sub> |  | 1.0 | 0.9 | 3.0 | 42.7 |
| Amen Thompson (HOU) | 98% | 35.6<br><sub>38,42,21,32,31</sub> | 18.7<br><sub>31,26,10,16,4</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 7.9<br><sub>7,17,4,5,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>1,6,5,4,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 0.7<br><sub>2,2,1,1,1</sub> |  | 1.1 | 0.7 | 2.1 | 30.4 |
| Fred VanVleet (HOU) | 86% | 34.1<br><sub>34,-,24,27,34</sub> | 15.4<br><sub>3,-,11,9,22</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>1,-,3,3,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 5.7<br><sub>7,-,5,7,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>1,-,3,1,6</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.4 | 0.5 | 1.5 | 24.7 |
| Marcus Smart (HOU) | 100% | 27.4<br><sub>23,33,19,23,21</sub> | 9.6<br><sub>10,9,7,22,4</sub> |  | 3.2<br><sub>3,5,1,0,6</sub> |  | 3.3<br><sub>3,4,5,3,2</sub> |  | 1.3<br><sub>1,1,2,4,0</sub> |  | 1.1 | 0.5 | 1.9 | 16.1 |
| Reed Sheppard (HOU) | 98% | 24.5<br><sub>13,19,21,21,20</sub> | 11.1<br><sub>0,0,13,12,6</sub> |  | 2.5<br><sub>0,1,3,1,2</sub> |  | 2.5<br><sub>2,0,4,1,3</sub> |  | 1.9<br><sub>0,0,2,1,2</sub> |  | 1.4 | 0.5 | 1.2 | 16.1 |
| Steven Adams (HOU) | 52% | 17.1<br><sub>-,18,9,-,-</sub> | 4.3<br><sub>-,6,2,-,-</sub> |  | 6.8<br><sub>-,13,5,-,-</sub> |  | 1.1<br><sub>-,2,1,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.4 | 0.5 | 0.8 | 12.1 |
| Clint Capela (HOU) | 67% | 15.0<br><sub>4,-,14,14,10</sub> | 3.8<br><sub>0,-,4,2,4</sub> |  | 5.9<br><sub>0,-,6,5,9</sub> |  | 0.9<br><sub>0,-,0,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.5 | 0.9 | 0.6 | 10.5 |
| Bogdan Bogdanovic (HOU) | 66% | 14.1<br><sub>-,10,10,-,6</sub> | 5.0<br><sub>-,6,0,-,0</sub> |  | 1.7<br><sub>-,0,0,-,0</sub> |  | 1.1<br><sub>-,0,0,-,0</sub> |  | 0.7<br><sub>-,2,0,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 7.8 |
| Isaiah Crawford (HOU) | 58% | 13.4<br><sub>-,6,9,3,-</sub> | 3.8<br><sub>-,0,0,0,-</sub> |  | 2.8<br><sub>-,0,1,2,-</sub> |  | 0.7<br><sub>-,1,0,0,-</sub> |  | 0.3<br><sub>-,0,0,0,-</sub> |  | 0.4 | 0.3 | 0.5 | 7.2 |
| Jae'Sean Tate (HOU) | 66% | 13.2<br><sub>-,-,6,3,6</sub> | 3.9<br><sub>-,-,0,1,0</sub> |  | 3.2<br><sub>-,-,1,2,5</sub> |  | 0.9<br><sub>-,-,0,1,1</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 8.0 |
| Julian Phillips (HOU) | 2% | 12.4 | 4.2 |  | 1.4 |  | 0.6 |  | 0.4 |  | 0.6 | 0.2 | 0.4 | 6.2 |
| Oscar Tshiebwe (HOU) | 48% | 11.2<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 4.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 9.2 |
| Bruce Thornton (HOU) | 52% | 9.7<br><sub>-,-,9,-,-</sub> | 4.0<br><sub>-,-,10,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,1,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.9 |
| Quadir Copeland (HOU) | 2% | 9.1 | 3.7 |  | 1.6 |  | 0.8 |  | 0.3 |  | 0.2 | 0.2 | 0.5 | 6.1 |
| Tyrese Maxey (PHI) | 98% | 36.5<br><sub>33,34,31,33,36</sub> | 26.0<br><sub>19,29,15,31,18</sub> | 26.5 · –<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>4,1,3,2,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 6.2<br><sub>4,2,2,4,3</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>0,0,1,5,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.3 | 0.5 | 2.5 | 35.5 |
| VJ Edgecombe (PHI) | 99% | 36.1<br><sub>30,38,34,40,37</sub> | 16.0<br><sub>7,9,5,16,9</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>3,5,3,5,7</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>3,6,4,4,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>1,0,1,3,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.6 | 0.5 | 1.9 | 26.6 |
| Jaylen Brown (PHI) | 99% | 32.4<br><sub>-,-,-,25,32</sub> | 23.2<br><sub>-,-,-,6,25</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>-,-,-,3,3</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>-,-,-,2,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>-,-,-,0,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.4 | 3.1 | 32.5 |
| Dean Wade (PHI) | 88% | 26.0<br><sub>-,-,-,23,21</sub> | 4.7<br><sub>-,-,-,3,6</sub> | 5.5 · –<br><sub>o 44% · u 56%</sub> | 4.4<br><sub>-,-,-,5,1</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>-,-,-,4,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.6<br><sub>-,-,-,1,2</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.0 | 0.3 | 0.6 | 10.7 |
| Kentavious Caldwell-Pope (PHI) | 99% | 24.6<br><sub>25,30,25,16,22</sub> | 6.5<br><sub>3,11,6,0,3</sub> | 7.5 · –<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>1,2,2,1,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.9<br><sub>1,3,0,0,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.3 | 0.8 | 10.5 |
| Anfernee Simons (PHI) | 99% | 21.2<br><sub>28,24,20,12,14</sub> | 9.7<br><sub>6,9,8,2,5</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>3,2,1,1,0</sub> |  | 1.5<br><sub>1,0,1,0,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>0,3,2,0,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.5 | 0.1 | 0.9 | 12.9 |
| Adem Bona (PHI) | 99% | 20.0<br><sub>13,8,14,4,25</sub> | 4.6<br><sub>6,2,2,0,4</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>3,6,3,0,3</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 0.9<br><sub>1,0,1,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.0 | 10.9 |
| Dominick Barlow (PHI) | 88% | 19.5<br><sub>23,14,14,18,14</sub> | 6.7<br><sub>12,6,6,2,4</sub> |  | 4.3<br><sub>5,2,2,4,2</sub> |  | 0.9<br><sub>2,1,0,0,0</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.7 | 0.7 | 0.7 | 11.9 |
| Jabari Walker (PHI) | 98% | 14.5<br><sub>9,7,9,-,6</sub> | 5.3<br><sub>0,0,3,-,1</sub> |  | 3.9<br><sub>2,3,1,-,1</sub> |  | 0.8<br><sub>0,1,0,-,0</sub> |  | 0.4<br><sub>0,0,1,-,0</sub> |  | 0.4 | 0.2 | 0.6 | 10.0 |
| Justin Edwards (PHI) | 52% | 12.2<br><sub>5,9,12,-,-</sub> | 4.5<br><sub>2,0,6,-,-</sub> |  | 1.5<br><sub>1,0,0,-,-</sub> |  | 0.6<br><sub>0,1,1,-,-</sub> |  | 0.5<br><sub>0,0,2,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 6.7 |
| Labaron Philon Jr. (PHI) | 58% | 10.9<br><sub>9,3,14,-,-</sub> | 4.7<br><sub>10,2,7,-,-</sub> |  | 1.1<br><sub>1,0,0,-,-</sub> |  | 1.2<br><sub>0,0,2,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 7.0 |
| Tacko Fall (PHI) | 63% | 8.2<br><sub>7,5,2,-,-</sub> | 2.4<br><sub>2,2,0,-,-</sub> |  | 2.2<br><sub>3,2,0,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.1 | 0.8 | 0.5 | 5.0 |
| Caleb Love (PHI) | 63% | 7.3<br><sub>-,-,9,-,-</sub> | 2.9<br><sub>-,-,3,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.1 |

</details>


### TOR @ MEM
Out: GG Jackson (MEM), Ty Jerome (MEM), Scottie Barnes (TOR), Trayce Jackson-Davis (TOR), Kawhi Leonard (TOR)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.9–111.5 | TOR 37% | 2.68 / 1.60 | MEM -4.5 | 218.5 | MEM -6.5 covers 44%; o216.5 54% |
| Expected (weighted by chance each plays) | 107.4–112.6 | TOR 34% | 2.96 / 1.51 | MEM -5.5 | 219.5 | MEM -6.5 covers 46%; o216.5 57% |
| if Jakob Poeltl plays | 107.7–111.4 | TOR 40% | 2.50 / 1.66 | MEM -3.5 | 218.5 | MEM -6.5 covers 42%; o216.5 55% |
| if Jaylen Wells plays | 106.7–112.4 | TOR 34% | 2.94 / 1.52 | MEM -5.5 | 219.5 | MEM -6.5 covers 47%; o216.5 55% |
| if Cedric Coward plays | 106.9–113.4 | TOR 32% | 3.14 / 1.47 | MEM -6.5 | 220.5 | MEM -6.5 covers 50%; o216.5 58% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jakob Poeltl (TOR) | Day-To-Day | 70% | 25.1 | 10.9 | 7.2 | 1.9 | 0.0 | 1.0 | 1.0 | 1.5 | 20.0 | full tables below |
| Jaylen Wells (MEM) | Doubtful | 20% | 23.7 | 10.2 | 3.2 | 1.1 | 1.4 | 0.7 | 0.1 | 0.8 | 14.5 | full tables below |
| Cedric Coward (MEM) | Questionable | 55% | 31.7 | 19.5 | 7.5 | 3.5 | 2.4 | 1.0 | 0.6 | 3.0 | 30.5 | full tables below |
| Lawson Lovering (MEM) | Day-To-Day | 70% | 7.7 | 2.1 | 1.8 | 0.4 | 0.0 | 0.2 | 0.3 | 0.5 | 4.4 | small |

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett | 99% | 35.3<br><sub>-,33,39,36,33</sub> | 22.0<br><sub>-,17,19,16,9</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 6.3<br><sub>-,4,8,9,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 4.3<br><sub>-,2,6,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>-,2,0,0,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.4 | 2.8 | 32.6 |
| Immanuel Quickley | 98% | 33.7<br><sub>32,28,38,29,35</sub> | 20.5<br><sub>17,9,30,18,40</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>5,5,1,1,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>2,6,6,7,6</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 2.8<br><sub>0,1,4,4,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.1 | 2.0 | 31.5 |
| Ja'Kobe Walter | 99% | 32.6<br><sub>30,32,34,32,31</sub> | 12.7<br><sub>2,12,16,17,5</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,2,8,3,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>2,4,3,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.1<br><sub>0,3,3,3,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.3 | 0.3 | 1.1 | 18.8 |
| Collin Murray-Boyles | 88% | 31.8<br><sub>-,-,28,31,35</sub> | 14.8<br><sub>-,-,17,20,22</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 7.1<br><sub>-,-,7,8,11</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>-,-,6,6,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.6<br><sub>-,-,1,0,1</sub> |  | 1.9 | 1.9 | 2.0 | 24.8 |
| Jamal Shead | 99% | 29.6<br><sub>18,20,31,27,33</sub> | 10.6<br><sub>3,3,4,11,8</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>0,3,1,0,5</sub> |  | 6.7<br><sub>0,8,8,5,4</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.2<br><sub>1,0,0,1,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.2 | 0.3 | 2.0 | 19.5 |
| Allen Graves | 99% | 27.5<br><sub>15,32,27,30,24</sub> | 8.0<br><sub>7,4,12,4,2</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 5.6<br><sub>2,7,9,6,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.0<br><sub>0,0,1,1,0</sub> |  | 0.8<br><sub>1,0,1,0,0</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.9 | 0.4 | 1.0 | 14.7 |
| Jamison Battle | 72% | 26.2<br><sub>30,-,-,22,24</sub> | 11.2<br><sub>15,-,-,10,11</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>11,-,-,6,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 0.9<br><sub>2,-,-,1,0</sub> |  | 1.9<br><sub>2,-,-,2,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.6 | 0.2 | 0.8 | 16.4 |
| Alijah Martin | 96% | 17.3<br><sub>16,16,17,15,16</sub> | 6.1<br><sub>3,3,9,6,3</sub> |  | 2.8<br><sub>3,4,3,5,4</sub> |  | 1.1<br><sub>1,0,1,1,0</sub> |  | 0.6<br><sub>1,0,1,1,1</sub> |  | 0.7 | 0.2 | 0.9 | 9.9 |
| Malachi Smith | 86% | 13.4<br><sub>15,13,8,6,4</sub> | 4.2<br><sub>8,6,0,0,0</sub> |  | 1.9<br><sub>2,1,1,0,0</sub> |  | 1.3<br><sub>1,0,0,0,0</sub> |  | 0.4<br><sub>2,1,0,0,0</sub> |  | 0.5 | 0.2 | 0.5 | 7.5 |
| Kyle Anderson | 48% | 10.1<br><sub>5,2,3,-,-</sub> | 2.9<br><sub>2,0,0,-,-</sub> |  | 1.9<br><sub>1,1,0,-,-</sub> |  | 1.6<br><sub>1,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.4 | 0.5 | 6.4 |
| Nate Bittle | 67% | 9.6<br><sub>11,7,-,12,4</sub> | 4.1<br><sub>3,0,-,6,2</sub> |  | 1.9<br><sub>0,3,-,4,3</sub> |  | 0.5<br><sub>1,1,-,1,0</sub> |  | 0.3<br><sub>1,0,-,0,0</sub> |  | 0.3 | 0.6 | 0.5 | 6.4 |
| Kevin McCullar Jr. | 11% | 9.2<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 5.5 |
| Tyreke Key | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Jaden Bradley | 52% | 8.5<br><sub>2,-,-,-,-</sub> | 2.9<br><sub>0,-,-,-,-</sub> |  | 1.2<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 5.1 |

</details>

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer | 99% | 33.0<br><sub>35,32,27,36,34</sub> | 17.9<br><sub>12,20,25,11,14</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>1,4,5,6,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>6,11,3,7,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>3,3,2,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 2.7 | 28.8 |
| Kris Murray | 98% | 28.9<br><sub>26,31,23,31,28</sub> | 7.0<br><sub>4,7,0,8,7</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>5,6,2,6,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>4,2,0,1,6</sub> |  | 0.7<br><sub>0,1,0,2,1</sub> |  | 1.1 | 0.6 | 1.2 | 13.8 |
| Jerami Grant | 99% | 26.9<br><sub>25,21,21,20,26</sub> | 13.6<br><sub>18,11,12,9,9</sub> |  | 2.6<br><sub>3,0,1,2,4</sub> |  | 1.8<br><sub>2,3,2,0,2</sub> |  | 1.7<br><sub>4,1,0,1,3</sub> |  | 0.7 | 0.7 | 1.6 | 18.1 |
| Cameron Boozer | 98% | 26.1<br><sub>-,-,-,-,20</sub> | 14.5<br><sub>-,-,-,-,11</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 6.8<br><sub>-,-,-,-,6</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>-,-,-,-,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.7 | 0.7 | 2.7 | 25.3 |
| Isaiah Stewart | 99% | 22.9<br><sub>20,20,21,22,21</sub> | 11.5<br><sub>15,11,3,14,12</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>8,5,4,5,5</sub> | 4.5<br><sub>o 46% · u 53%</sub> | 0.9<br><sub>1,0,0,0,0</sub> |  | 0.8<br><sub>2,2,0,0,0</sub> |  | 0.4 | 1.4 | 1.3 | 17.8 |
| Zach Edey | 98% | 22.2<br><sub>26,26,19,25,15</sub> | 9.6<br><sub>10,6,9,6,11</sub> | 10.5 · –<br><sub>o 42% · u 58%</sub> | 7.9<br><sub>6,6,6,8,8</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.1<br><sub>2,0,0,3,1</sub> |  | 0.1<br><sub>0,0,1,0,0</sub> |  | 0.5 | 1.4 | 1.3 | 18.6 |
| Taylor Hendricks | 98% | 20.4<br><sub>14,12,22,11,12</sub> | 8.5<br><sub>6,2,13,2,3</sub> |  | 3.9<br><sub>2,2,3,1,2</sub> |  | 0.9<br><sub>0,0,1,0,1</sub> |  | 0.9<br><sub>1,0,2,0,0</sub> |  | 0.7 | 0.5 | 1.0 | 13.3 |
| Scotty Pippen Jr. | 98% | 20.2<br><sub>10,12,18,15,17</sub> | 9.7<br><sub>6,3,12,5,0</sub> |  | 2.7<br><sub>0,4,1,2,3</sub> |  | 3.1<br><sub>1,2,2,0,2</sub> |  | 1.0<br><sub>2,1,1,1,0</sub> |  | 1.1 | 0.3 | 1.9 | 15.5 |
| Javon Small | 99% | 19.6<br><sub>14,17,21,12,14</sub> | 9.9<br><sub>13,11,10,4,10</sub> |  | 2.9<br><sub>1,1,3,2,4</sub> |  | 3.9<br><sub>7,6,5,1,1</sub> |  | 1.2<br><sub>1,3,2,0,2</sub> |  | 0.7 | 0.2 | 1.5 | 16.6 |
| Olivier-Maxence Prosper | 63% | 16.3<br><sub>-,-,5,-,12</sub> | 7.8<br><sub>-,-,6,-,0</sub> |  | 2.9<br><sub>-,-,0,-,1</sub> |  | 0.8<br><sub>-,-,0,-,1</sub> |  | 0.7<br><sub>-,-,1,-,0</sub> |  | 0.6 | 0.2 | 0.8 | 11.4 |
| Jahmai Mashack | 91% | 14.7<br><sub>11,12,16,11,-</sub> | 3.6<br><sub>1,4,3,0,-</sub> |  | 1.9<br><sub>2,2,2,1,-</sub> |  | 1.5<br><sub>0,1,1,2,-</sub> |  | 0.2<br><sub>0,0,1,0,-</sub> |  | 0.7 | 0.3 | 0.9 | 7.0 |

</details>

<details><summary>if Jakob Poeltl plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer (MEM) | 99% | 32.9<br><sub>35,32,27,36,34</sub> | 17.8<br><sub>12,20,25,11,14</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>1,4,5,6,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>6,11,3,7,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>3,3,2,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 2.6 | 28.7 |
| Kris Murray (MEM) | 98% | 29.0<br><sub>26,31,23,31,28</sub> | 7.0<br><sub>4,7,0,8,7</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>5,6,2,6,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>4,2,0,1,6</sub> |  | 0.7<br><sub>0,1,0,2,1</sub> |  | 1.1 | 0.6 | 1.2 | 13.8 |
| Jerami Grant (MEM) | 99% | 26.9<br><sub>25,21,21,20,26</sub> | 13.6<br><sub>18,11,12,9,9</sub> |  | 2.6<br><sub>3,0,1,2,4</sub> |  | 1.8<br><sub>2,3,2,0,2</sub> |  | 1.7<br><sub>4,1,0,1,3</sub> |  | 0.7 | 0.7 | 1.6 | 18.1 |
| Cameron Boozer (MEM) | 98% | 26.2<br><sub>-,-,-,-,20</sub> | 14.5<br><sub>-,-,-,-,11</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 6.8<br><sub>-,-,-,-,6</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>-,-,-,-,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.7 | 0.7 | 2.7 | 25.3 |
| Isaiah Stewart (MEM) | 99% | 22.9<br><sub>20,20,21,22,21</sub> | 11.5<br><sub>15,11,3,14,12</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>8,5,4,5,5</sub> | 4.5<br><sub>o 46% · u 53%</sub> | 0.9<br><sub>1,0,0,0,0</sub> |  | 0.8<br><sub>2,2,0,0,0</sub> |  | 0.4 | 1.5 | 1.3 | 17.8 |
| Zach Edey (MEM) | 98% | 22.3<br><sub>26,26,19,25,15</sub> | 9.6<br><sub>10,6,9,6,11</sub> | 10.5 · –<br><sub>o 42% · u 58%</sub> | 7.9<br><sub>6,6,6,8,8</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.1<br><sub>2,0,0,3,1</sub> |  | 0.1<br><sub>0,0,1,0,0</sub> |  | 0.5 | 1.4 | 1.3 | 18.6 |
| Taylor Hendricks (MEM) | 98% | 20.3<br><sub>14,12,22,11,12</sub> | 8.5<br><sub>6,2,13,2,3</sub> |  | 3.9<br><sub>2,2,3,1,2</sub> |  | 0.9<br><sub>0,0,1,0,1</sub> |  | 0.9<br><sub>1,0,2,0,0</sub> |  | 0.7 | 0.5 | 1.0 | 13.3 |
| Scotty Pippen Jr. (MEM) | 98% | 20.2<br><sub>10,12,18,15,17</sub> | 9.7<br><sub>6,3,12,5,0</sub> |  | 2.7<br><sub>0,4,1,2,3</sub> |  | 3.1<br><sub>1,2,2,0,2</sub> |  | 1.0<br><sub>2,1,1,1,0</sub> |  | 1.1 | 0.3 | 1.9 | 15.5 |
| Javon Small (MEM) | 99% | 19.6<br><sub>14,17,21,12,14</sub> | 9.8<br><sub>13,11,10,4,10</sub> |  | 2.9<br><sub>1,1,3,2,4</sub> |  | 3.9<br><sub>7,6,5,1,1</sub> |  | 1.2<br><sub>1,3,2,0,2</sub> |  | 0.7 | 0.2 | 1.5 | 16.6 |
| Olivier-Maxence Prosper (MEM) | 63% | 16.2<br><sub>-,-,5,-,12</sub> | 7.8<br><sub>-,-,6,-,0</sub> |  | 2.9<br><sub>-,-,0,-,1</sub> |  | 0.8<br><sub>-,-,0,-,1</sub> |  | 0.7<br><sub>-,-,1,-,0</sub> |  | 0.6 | 0.2 | 0.8 | 11.4 |
| Jahmai Mashack (MEM) | 91% | 14.8<br><sub>11,12,16,11,-</sub> | 3.7<br><sub>1,4,3,0,-</sub> |  | 1.9<br><sub>2,2,2,1,-</sub> |  | 1.5<br><sub>0,1,1,2,-</sub> |  | 0.2<br><sub>0,0,1,0,-</sub> |  | 0.7 | 0.3 | 0.9 | 7.1 |
| RJ Barrett (TOR) | 99% | 33.9<br><sub>-,33,39,36,33</sub> | 20.5<br><sub>-,17,19,16,9</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>-,4,8,9,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 4.0<br><sub>-,2,6,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>-,2,0,0,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.4 | 2.7 | 30.4 |
| Immanuel Quickley (TOR) | 98% | 32.8<br><sub>32,28,38,29,35</sub> | 20.0<br><sub>17,9,30,18,40</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>5,5,1,1,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>2,6,6,7,6</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>0,1,4,4,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.1 | 2.0 | 30.8 |
| Ja'Kobe Walter (TOR) | 99% | 31.1<br><sub>30,32,34,32,31</sub> | 11.7<br><sub>2,12,16,17,5</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>3,2,8,3,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>2,4,3,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.9<br><sub>0,3,3,3,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.3 | 1.1 | 17.4 |
| Collin Murray-Boyles (TOR) | 88% | 29.0<br><sub>-,-,28,31,35</sub> | 13.4<br><sub>-,-,17,20,22</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 6.5<br><sub>-,-,7,8,11</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>-,-,6,6,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.6<br><sub>-,-,1,0,1</sub> |  | 1.8 | 1.6 | 1.9 | 22.5 |
| Jamal Shead (TOR) | 99% | 26.5<br><sub>18,20,31,27,33</sub> | 9.1<br><sub>3,3,4,11,8</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>0,3,1,0,5</sub> |  | 6.2<br><sub>0,8,8,5,4</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.0<br><sub>1,0,0,1,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.0 | 0.3 | 1.9 | 17.3 |
| Allen Graves (TOR) | 99% | 25.2<br><sub>15,32,27,30,24</sub> | 7.3<br><sub>7,4,12,4,2</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>2,7,9,6,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 0.9<br><sub>0,0,1,1,0</sub> |  | 0.7<br><sub>1,0,1,0,0</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.8 | 0.4 | 0.9 | 13.3 |
| Jakob Poeltl (TOR) | 100% | 25.1<br><sub>29,30,15,-,-</sub> | 10.9<br><sub>10,24,8,-,-</sub> |  | 7.2<br><sub>1,4,5,-,-</sub> |  | 1.9<br><sub>0,1,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 1.0 | 1.0 | 1.5 | 20.0 |
| Jamison Battle (TOR) | 72% | 23.9<br><sub>30,-,-,22,24</sub> | 10.1<br><sub>15,-,-,10,11</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>11,-,-,6,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 0.9<br><sub>2,-,-,1,0</sub> |  | 1.7<br><sub>2,-,-,2,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.6 | 0.1 | 0.8 | 14.8 |
| Alijah Martin (TOR) | 96% | 15.1<br><sub>16,16,17,15,16</sub> | 5.2<br><sub>3,3,9,6,3</sub> |  | 2.4<br><sub>3,4,3,5,4</sub> |  | 0.9<br><sub>1,0,1,1,0</sub> |  | 0.5<br><sub>1,0,1,1,1</sub> |  | 0.6 | 0.2 | 0.9 | 8.5 |
| Malachi Smith (TOR) | 86% | 10.1<br><sub>15,13,8,6,4</sub> | 3.2<br><sub>8,6,0,0,0</sub> |  | 1.5<br><sub>2,1,1,0,0</sub> |  | 1.0<br><sub>1,0,0,0,0</sub> |  | 0.2<br><sub>2,1,0,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 5.7 |
| Tyreke Key (TOR) | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Nate Bittle (TOR) | 67% | 8.0<br><sub>11,7,-,12,4</sub> | 3.6<br><sub>3,0,-,6,2</sub> |  | 1.7<br><sub>0,3,-,4,3</sub> |  | 0.4<br><sub>1,1,-,1,0</sub> |  | 0.3<br><sub>1,0,-,0,0</sub> |  | 0.2 | 0.5 | 0.4 | 5.8 |
| Kevin McCullar Jr. (TOR) | 11% | 7.7<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.7 |
| Kyle Anderson (TOR) | 48% | 7.5<br><sub>5,2,3,-,-</sub> | 2.2<br><sub>2,0,0,-,-</sub> |  | 1.4<br><sub>1,1,0,-,-</sub> |  | 1.2<br><sub>1,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 4.9 |
| Jaden Bradley (TOR) | 52% | 6.7<br><sub>2,-,-,-,-</sub> | 2.4<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.2 |

</details>

<details><summary>if Jaylen Wells plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer (MEM) | 99% | 32.1<br><sub>35,32,27,36,34</sub> | 17.1<br><sub>12,20,25,11,14</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>1,4,5,6,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>6,11,3,7,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>3,3,2,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 2.6 | 27.6 |
| Kris Murray (MEM) | 98% | 27.0<br><sub>26,31,23,31,28</sub> | 6.4<br><sub>4,7,0,8,7</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>5,6,2,6,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>4,2,0,1,6</sub> |  | 0.6<br><sub>0,1,0,2,1</sub> |  | 1.0 | 0.5 | 1.1 | 12.6 |
| Cameron Boozer (MEM) | 98% | 25.0<br><sub>-,-,-,-,20</sub> | 14.2<br><sub>-,-,-,-,11</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 6.5<br><sub>-,-,-,-,6</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>-,-,-,-,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.6 | 0.7 | 2.8 | 24.4 |
| Jerami Grant (MEM) | 99% | 24.5<br><sub>25,21,21,20,26</sub> | 12.4<br><sub>18,11,12,9,9</sub> |  | 2.4<br><sub>3,0,1,2,4</sub> |  | 1.6<br><sub>2,3,2,0,2</sub> |  | 1.6<br><sub>4,1,0,1,3</sub> |  | 0.7 | 0.6 | 1.4 | 16.4 |
| Jaylen Wells (MEM) | 100% | 23.7<br><sub>23,24,24,23,11</sub> | 10.2<br><sub>6,11,0,6,7</sub> |  | 3.2<br><sub>0,5,4,5,2</sub> |  | 1.1<br><sub>2,2,0,0,0</sub> |  | 1.4<br><sub>1,2,0,1,1</sub> |  | 0.7 | 0.1 | 0.8 | 14.5 |
| Zach Edey (MEM) | 98% | 20.7<br><sub>26,26,19,25,15</sub> | 8.8<br><sub>10,6,9,6,11</sub> | 10.5 · –<br><sub>o 42% · u 58%</sub> | 7.3<br><sub>6,6,6,8,8</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.0<br><sub>2,0,0,3,1</sub> |  | 0.0<br><sub>0,0,1,0,0</sub> |  | 0.4 | 1.4 | 1.3 | 17.2 |
| Isaiah Stewart (MEM) | 99% | 20.3<br><sub>20,20,21,22,21</sub> | 10.2<br><sub>15,11,3,14,12</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>8,5,4,5,5</sub> | 4.5<br><sub>o 46% · u 53%</sub> | 0.8<br><sub>1,0,0,0,0</sub> |  | 0.7<br><sub>2,2,0,0,0</sub> |  | 0.3 | 1.3 | 1.2 | 15.7 |
| Scotty Pippen Jr. (MEM) | 98% | 18.0<br><sub>10,12,18,15,17</sub> | 9.0<br><sub>6,3,12,5,0</sub> |  | 2.4<br><sub>0,4,1,2,3</sub> |  | 2.7<br><sub>1,2,2,0,2</sub> |  | 0.9<br><sub>2,1,1,1,0</sub> |  | 1.0 | 0.3 | 1.7 | 14.0 |
| Taylor Hendricks (MEM) | 98% | 17.9<br><sub>14,12,22,11,12</sub> | 7.7<br><sub>6,2,13,2,3</sub> |  | 3.4<br><sub>2,2,3,1,2</sub> |  | 0.7<br><sub>0,0,1,0,1</sub> |  | 0.8<br><sub>1,0,2,0,0</sub> |  | 0.6 | 0.5 | 0.9 | 11.8 |
| Javon Small (MEM) | 99% | 17.8<br><sub>14,17,21,12,14</sub> | 9.3<br><sub>13,11,10,4,10</sub> |  | 2.6<br><sub>1,1,3,2,4</sub> |  | 3.5<br><sub>7,6,5,1,1</sub> |  | 1.1<br><sub>1,3,2,0,2</sub> |  | 0.6 | 0.2 | 1.4 | 15.4 |
| Olivier-Maxence Prosper (MEM) | 63% | 13.2<br><sub>-,-,5,-,12</sub> | 6.3<br><sub>-,-,6,-,0</sub> |  | 2.3<br><sub>-,-,0,-,1</sub> |  | 0.6<br><sub>-,-,0,-,1</sub> |  | 0.5<br><sub>-,-,1,-,0</sub> |  | 0.4 | 0.2 | 0.7 | 9.2 |
| Jahmai Mashack (MEM) | 91% | 12.6<br><sub>11,12,16,11,-</sub> | 3.0<br><sub>1,4,3,0,-</sub> |  | 1.6<br><sub>2,2,2,1,-</sub> |  | 1.3<br><sub>0,1,1,2,-</sub> |  | 0.2<br><sub>0,0,1,0,-</sub> |  | 0.6 | 0.3 | 0.8 | 5.8 |
| RJ Barrett (TOR) | 99% | 35.3<br><sub>-,33,39,36,33</sub> | 21.9<br><sub>-,17,19,16,9</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 6.3<br><sub>-,4,8,9,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 4.3<br><sub>-,2,6,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>-,2,0,0,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.4 | 2.8 | 32.6 |
| Immanuel Quickley (TOR) | 98% | 33.7<br><sub>32,28,38,29,35</sub> | 20.3<br><sub>17,9,30,18,40</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>5,5,1,1,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>2,6,6,7,6</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 2.8<br><sub>0,1,4,4,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.1 | 2.0 | 31.3 |
| Ja'Kobe Walter (TOR) | 99% | 32.6<br><sub>30,32,34,32,31</sub> | 12.6<br><sub>2,12,16,17,5</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,2,8,3,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>2,4,3,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.1<br><sub>0,3,3,3,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.3 | 0.3 | 1.1 | 18.7 |
| Collin Murray-Boyles (TOR) | 88% | 31.8<br><sub>-,-,28,31,35</sub> | 14.8<br><sub>-,-,17,20,22</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>-,-,7,8,11</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>-,-,6,6,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.6<br><sub>-,-,1,0,1</sub> |  | 1.9 | 1.9 | 2.0 | 24.9 |
| Jamal Shead (TOR) | 99% | 29.6<br><sub>18,20,31,27,33</sub> | 10.6<br><sub>3,3,4,11,8</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>0,3,1,0,5</sub> |  | 6.7<br><sub>0,8,8,5,4</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.2<br><sub>1,0,0,1,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.2 | 0.3 | 2.0 | 19.5 |
| Allen Graves (TOR) | 99% | 27.6<br><sub>15,32,27,30,24</sub> | 8.0<br><sub>7,4,12,4,2</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 5.6<br><sub>2,7,9,6,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.0<br><sub>0,0,1,1,0</sub> |  | 0.8<br><sub>1,0,1,0,0</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.9 | 0.4 | 1.0 | 14.7 |
| Jamison Battle (TOR) | 72% | 26.3<br><sub>30,-,-,22,24</sub> | 11.3<br><sub>15,-,-,10,11</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>11,-,-,6,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 0.9<br><sub>2,-,-,1,0</sub> |  | 1.9<br><sub>2,-,-,2,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.6 | 0.2 | 0.9 | 16.4 |
| Alijah Martin (TOR) | 96% | 17.2<br><sub>16,16,17,15,16</sub> | 6.0<br><sub>3,3,9,6,3</sub> |  | 2.8<br><sub>3,4,3,5,4</sub> |  | 1.1<br><sub>1,0,1,1,0</sub> |  | 0.6<br><sub>1,0,1,1,1</sub> |  | 0.6 | 0.2 | 0.9 | 9.9 |
| Malachi Smith (TOR) | 86% | 13.4<br><sub>15,13,8,6,4</sub> | 4.2<br><sub>8,6,0,0,0</sub> |  | 2.0<br><sub>2,1,1,0,0</sub> |  | 1.4<br><sub>1,0,0,0,0</sub> |  | 0.4<br><sub>2,1,0,0,0</sub> |  | 0.5 | 0.2 | 0.5 | 7.5 |
| Kyle Anderson (TOR) | 48% | 10.2<br><sub>5,2,3,-,-</sub> | 2.9<br><sub>2,0,0,-,-</sub> |  | 1.9<br><sub>1,1,0,-,-</sub> |  | 1.6<br><sub>1,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.4 | 0.5 | 6.5 |
| Nate Bittle (TOR) | 67% | 9.7<br><sub>11,7,-,12,4</sub> | 4.1<br><sub>3,0,-,6,2</sub> |  | 1.9<br><sub>0,3,-,4,3</sub> |  | 0.5<br><sub>1,1,-,1,0</sub> |  | 0.3<br><sub>1,0,-,0,0</sub> |  | 0.3 | 0.6 | 0.5 | 6.4 |
| Kevin McCullar Jr. (TOR) | 11% | 9.5<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 5.7 |
| Tyreke Key (TOR) | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Jaden Bradley (TOR) | 52% | 8.5<br><sub>2,-,-,-,-</sub> | 2.9<br><sub>0,-,-,-,-</sub> |  | 1.2<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 5.1 |

</details>

<details><summary>if Cedric Coward plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer (MEM) | 99% | 31.9<br><sub>35,32,27,36,34</sub> | 16.3<br><sub>12,20,25,11,14</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>1,4,5,6,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 6.7<br><sub>6,11,3,7,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>3,3,2,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 2.5 | 26.6 |
| Cedric Coward (MEM) | 100% | 31.7<br><sub>36,33,24,36,31</sub> | 19.5<br><sub>44,27,11,31,18</sub> | 18.5 · – | 7.5<br><sub>6,10,5,6,9</sub> | 7.5 | 3.5<br><sub>6,4,0,3,6</sub> | 3.5 | 2.4<br><sub>4,2,1,7,4</sub> | 2.5 | 1.0 | 0.6 | 3.0 | 30.5 |
| Kris Murray (MEM) | 98% | 26.0<br><sub>26,31,23,31,28</sub> | 6.0<br><sub>4,7,0,8,7</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>5,6,2,6,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>4,2,0,1,6</sub> |  | 0.6<br><sub>0,1,0,2,1</sub> |  | 1.0 | 0.5 | 0.9 | 11.8 |
| Cameron Boozer (MEM) | 98% | 24.2<br><sub>-,-,-,-,20</sub> | 12.9<br><sub>-,-,-,-,11</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>-,-,-,-,6</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>-,-,-,-,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.6 | 0.7 | 2.6 | 22.6 |
| Jerami Grant (MEM) | 99% | 22.9<br><sub>25,21,21,20,26</sub> | 11.3<br><sub>18,11,12,9,9</sub> |  | 2.2<br><sub>3,0,1,2,4</sub> |  | 1.4<br><sub>2,3,2,0,2</sub> |  | 1.4<br><sub>4,1,0,1,3</sub> |  | 0.6 | 0.6 | 1.1 | 14.8 |
| Zach Edey (MEM) | 98% | 19.7<br><sub>26,26,19,25,15</sub> | 8.3<br><sub>10,6,9,6,11</sub> | 10.5 · –<br><sub>o 42% · u 58%</sub> | 6.9<br><sub>6,6,6,8,8</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 0.9<br><sub>2,0,0,3,1</sub> |  | 0.0<br><sub>0,0,1,0,0</sub> |  | 0.4 | 1.3 | 1.1 | 16.1 |
| Isaiah Stewart (MEM) | 99% | 19.3<br><sub>20,20,21,22,21</sub> | 9.5<br><sub>15,11,3,14,12</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>8,5,4,5,5</sub> | 4.5<br><sub>o 46% · u 53%</sub> | 0.7<br><sub>1,0,0,0,0</sub> |  | 0.6<br><sub>2,2,0,0,0</sub> |  | 0.3 | 1.2 | 1.1 | 14.6 |
| Scotty Pippen Jr. (MEM) | 98% | 17.1<br><sub>10,12,18,15,17</sub> | 8.0<br><sub>6,3,12,5,0</sub> |  | 2.3<br><sub>0,4,1,2,3</sub> |  | 2.4<br><sub>1,2,2,0,2</sub> |  | 0.8<br><sub>2,1,1,1,0</sub> |  | 0.9 | 0.3 | 1.6 | 12.7 |
| Javon Small (MEM) | 99% | 17.0<br><sub>14,17,21,12,14</sub> | 8.5<br><sub>13,11,10,4,10</sub> |  | 2.5<br><sub>1,1,3,2,4</sub> |  | 3.1<br><sub>7,6,5,1,1</sub> |  | 1.0<br><sub>1,3,2,0,2</sub> |  | 0.6 | 0.2 | 1.4 | 14.2 |
| Taylor Hendricks (MEM) | 98% | 15.9<br><sub>14,12,22,11,12</sub> | 6.6<br><sub>6,2,13,2,3</sub> |  | 2.9<br><sub>2,2,3,1,2</sub> |  | 0.7<br><sub>0,0,1,0,1</sub> |  | 0.6<br><sub>1,0,2,0,0</sub> |  | 0.5 | 0.4 | 0.8 | 10.1 |
| Olivier-Maxence Prosper (MEM) | 63% | 12.2<br><sub>-,-,5,-,12</sub> | 5.7<br><sub>-,-,6,-,0</sub> |  | 2.2<br><sub>-,-,0,-,1</sub> |  | 0.6<br><sub>-,-,0,-,1</sub> |  | 0.5<br><sub>-,-,1,-,0</sub> |  | 0.4 | 0.2 | 0.6 | 8.4 |
| Jahmai Mashack (MEM) | 91% | 11.4<br><sub>11,12,16,11,-</sub> | 2.6<br><sub>1,4,3,0,-</sub> |  | 1.4<br><sub>2,2,2,1,-</sub> |  | 1.1<br><sub>0,1,1,2,-</sub> |  | 0.1<br><sub>0,0,1,0,-</sub> |  | 0.5 | 0.2 | 0.7 | 5.1 |
| RJ Barrett (TOR) | 99% | 35.3<br><sub>-,33,39,36,33</sub> | 21.9<br><sub>-,17,19,16,9</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 6.3<br><sub>-,4,8,9,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 4.3<br><sub>-,2,6,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>-,2,0,0,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.4 | 2.8 | 32.6 |
| Immanuel Quickley (TOR) | 98% | 33.7<br><sub>32,28,38,29,35</sub> | 20.4<br><sub>17,9,30,18,40</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>5,5,1,1,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>2,6,6,7,6</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 2.8<br><sub>0,1,4,4,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.1 | 2.0 | 31.3 |
| Ja'Kobe Walter (TOR) | 99% | 32.6<br><sub>30,32,34,32,31</sub> | 12.7<br><sub>2,12,16,17,5</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,2,8,3,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>2,4,3,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.1<br><sub>0,3,3,3,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.3 | 0.3 | 1.1 | 18.8 |
| Collin Murray-Boyles (TOR) | 88% | 31.9<br><sub>-,-,28,31,35</sub> | 14.8<br><sub>-,-,17,20,22</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>-,-,7,8,11</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>-,-,6,6,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.6<br><sub>-,-,1,0,1</sub> |  | 1.9 | 1.9 | 2.0 | 24.9 |
| Jamal Shead (TOR) | 99% | 29.6<br><sub>18,20,31,27,33</sub> | 10.6<br><sub>3,3,4,11,8</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>0,3,1,0,5</sub> |  | 6.7<br><sub>0,8,8,5,4</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.2<br><sub>1,0,0,1,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.1 | 0.3 | 2.0 | 19.5 |
| Allen Graves (TOR) | 99% | 27.6<br><sub>15,32,27,30,24</sub> | 8.0<br><sub>7,4,12,4,2</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 5.6<br><sub>2,7,9,6,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.0<br><sub>0,0,1,1,0</sub> |  | 0.8<br><sub>1,0,1,0,0</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.9 | 0.4 | 1.0 | 14.7 |
| Jamison Battle (TOR) | 72% | 26.3<br><sub>30,-,-,22,24</sub> | 11.2<br><sub>15,-,-,10,11</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>11,-,-,6,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 0.9<br><sub>2,-,-,1,0</sub> |  | 1.9<br><sub>2,-,-,2,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.1 | 0.8 | 16.4 |
| Alijah Martin (TOR) | 96% | 17.2<br><sub>16,16,17,15,16</sub> | 6.0<br><sub>3,3,9,6,3</sub> |  | 2.8<br><sub>3,4,3,5,4</sub> |  | 1.1<br><sub>1,0,1,1,0</sub> |  | 0.6<br><sub>1,0,1,1,1</sub> |  | 0.6 | 0.2 | 0.9 | 9.8 |
| Malachi Smith (TOR) | 86% | 13.4<br><sub>15,13,8,6,4</sub> | 4.2<br><sub>8,6,0,0,0</sub> |  | 2.0<br><sub>2,1,1,0,0</sub> |  | 1.4<br><sub>1,0,0,0,0</sub> |  | 0.4<br><sub>2,1,0,0,0</sub> |  | 0.5 | 0.2 | 0.5 | 7.5 |
| Kyle Anderson (TOR) | 48% | 10.1<br><sub>5,2,3,-,-</sub> | 2.9<br><sub>2,0,0,-,-</sub> |  | 1.9<br><sub>1,1,0,-,-</sub> |  | 1.6<br><sub>1,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.4 | 0.5 | 6.5 |
| Nate Bittle (TOR) | 67% | 9.8<br><sub>11,7,-,12,4</sub> | 4.2<br><sub>3,0,-,6,2</sub> |  | 1.9<br><sub>0,3,-,4,3</sub> |  | 0.5<br><sub>1,1,-,1,0</sub> |  | 0.3<br><sub>1,0,-,0,0</sub> |  | 0.3 | 0.6 | 0.5 | 6.6 |
| Kevin McCullar Jr. (TOR) | 11% | 9.4<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 5.6 |
| Tyreke Key (TOR) | 30% | 8.7<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 5.8 |
| Jaden Bradley (TOR) | 52% | 8.5<br><sub>2,-,-,-,-</sub> | 2.9<br><sub>0,-,-,-,-</sub> |  | 1.2<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 5.1 |

</details>


### MIN @ MIL
Out: Jaime Jaquez Jr. (MIL), Caris LeVert (MIL), Myles Turner (MIL), Joan Beringer (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.9–107.8 | MIN 76% | 1.31 / 4.21 | MIL +9.5 | 225.5 | MIL +10.5 covers 51%; o228.5 44% |
| Expected (weighted by chance each plays) | 119.6–110.4 | MIN 74% | 1.34 / 3.90 | MIL +9.5 | 229.5 | MIL +10.5 covers 54%; o228.5 52% |
| if Terrence Shannon Jr. plays | 119.4–109.5 | MIN 76% | 1.32 / 4.14 | MIL +9.5 | 228.5 | MIL +10.5 covers 52%; o228.5 50% |
| if Tyler Herro plays | 118.6–110.6 | MIN 72% | 1.40 / 3.51 | MIL +8.5 | 228.5 | MIL +10.5 covers 57%; o228.5 51% |
| if Bones Hyland plays | 119.5–109.6 | MIN 76% | 1.32 / 4.14 | MIL +9.5 | 228.5 | MIL +10.5 covers 52%; o228.5 51% |
| if Nate Ament plays | 117.9–108.3 | MIN 75% | 1.33 / 4.02 | MIL +9.5 | 225.5 | MIL +10.5 covers 53%; o228.5 45% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Terrence Shannon Jr. (MIN) | Questionable | 55% | 26.7 | 15.3 | 3.1 | 3.1 | 1.5 | 0.8 | 0.1 | 1.5 | 21.5 | full tables below |
| Tyler Herro (MIL) | Questionable | 55% | 31.6 | 20.2 | 4.1 | 4.5 | 2.7 | 0.9 | 0.3 | 2.8 | 28.8 | full tables below |
| Bones Hyland (MIN) | Questionable | 55% | 22.2 | 14.7 | 2.6 | 4.1 | 2.8 | 0.9 | 0.3 | 1.5 | 21.5 | full tables below |
| Nate Ament (MIL) | Questionable | 55% | 21.6 | 7.4 | 3.3 | 1.0 | 0.7 | 0.6 | 0.3 | 1.2 | 11.8 | full tables below |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels | 91% | 36.1<br><sub>30,39,39,39,32</sub> | 19.7<br><sub>11,21,15,24,13</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 6.8<br><sub>4,13,5,8,4</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 4.2<br><sub>4,7,4,4,0</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.4 | 1.0 | 2.1 | 30.7 |
| Ayo Dosunmu | 99% | 35.7<br><sub>36,36,42,39,24</sub> | 20.9<br><sub>23,18,28,16,7</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>2,4,10,4,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.5<br><sub>8,2,3,4,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>4,2,1,2,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.4 | 0.4 | 2.2 | 29.8 |
| LaMelo Ball | 99% | 34.6<br><sub>-,30,39,32,35</sub> | 26.5<br><sub>-,29,22,28,39</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>-,4,5,3,4</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 8.2<br><sub>-,7,17,8,7</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 4.6<br><sub>-,7,5,2,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.5 | 0.3 | 3.2 | 39.9 |
| Jonathan Kuminga | 98% | 34.2<br><sub>35,29,34,37,29</sub> | 17.8<br><sub>25,7,18,20,7</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>6,3,5,7,6</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>2,1,2,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>5,1,3,3,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.6 | 2.0 | 26.8 |
| Rudy Gobert | 93% | 33.5<br><sub>35,36,18,40,36</sub> | 11.4<br><sub>12,9,5,13,13</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 11.7<br><sub>9,12,5,10,14</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>6,2,3,1,6</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.2 | 1.2 | 25.7 |
| Trey Lyles | 99% | 25.0<br><sub>29,18,26,17,22</sub> | 9.2<br><sub>2,11,21,2,7</sub> |  | 6.0<br><sub>6,4,7,4,5</sub> |  | 1.5<br><sub>0,0,2,4,1</sub> |  | 1.4<br><sub>0,2,4,0,1</sub> |  | 0.7 | 0.4 | 0.8 | 16.8 |
| Jaylen Clark | 88% | 19.9<br><sub>-,-,17,11,17</sub> | 6.5<br><sub>-,-,5,5,4</sub> |  | 2.6<br><sub>-,-,0,4,0</sub> |  | 1.3<br><sub>-,-,3,0,1</sub> |  | 0.8<br><sub>-,-,1,0,0</sub> |  | 1.1 | 0.2 | 0.5 | 10.4 |
| Zyon Pullin | 91% | 18.2<br><sub>25,15,18,3,19</sub> | 7.2<br><sub>25,4,2,0,7</sub> |  | 2.3<br><sub>1,1,2,0,1</sub> |  | 2.8<br><sub>4,3,2,1,4</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.7 | 0.2 | 0.8 | 12.3 |
| Cody Williams | 38% | 8.5<br><sub>2,-,-,-,-</sub> | 0.9<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 2.2 |
| Johni Broome | 72% | 7.8<br><sub>13,4,5,3,2</sub> | 2.7<br><sub>5,0,2,0,0</sub> |  | 2.2<br><sub>3,0,3,1,1</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 5.2 |
| Rocco Zikarsky | 23% | 7.7<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.7 | 0.4 | 5.3 |

</details>

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brayden Burries | 99% | 32.7<br><sub>25,27,38,33,33</sub> | 16.2<br><sub>21,18,16,4,18</sub> |  | 6.5<br><sub>6,3,8,6,5</sub> |  | 4.2<br><sub>4,6,4,4,1</sub> |  | 1.6<br><sub>3,1,1,0,3</sub> |  | 1.4 | 0.2 | 2.1 | 27.0 |
| Ryan Rollins | 99% | 31.8<br><sub>32,23,33,29,33</sub> | 17.4<br><sub>24,16,19,24,20</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>3,3,5,7,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.7<br><sub>4,4,7,5,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,1,3,4,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.6 | 0.4 | 3.3 | 27.9 |
| Kyle Kuzma | 99% | 30.7<br><sub>-,-,34,26,-</sub> | 15.0<br><sub>-,-,17,7,-</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>-,-,5,4,-</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>-,-,5,4,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>-,-,1,1,-</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.7 | 0.6 | 2.2 | 23.2 |
| Kel'el Ware | 99% | 29.8<br><sub>32,28,36,32,25</sub> | 14.1<br><sub>12,7,27,20,12</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 9.0<br><sub>8,9,8,6,10</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>3,3,1,2,2</sub> |  | 1.1<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 1.4 | 1.8 | 25.1 |
| Pete Nance | 98% | 27.2<br><sub>26,30,16,20,30</sub> | 7.5<br><sub>3,7,2,4,5</sub> |  | 3.8<br><sub>1,5,2,1,3</sub> |  | 1.9<br><sub>2,0,1,1,2</sub> |  | 1.1<br><sub>1,2,0,0,0</sub> |  | 0.6 | 0.5 | 0.9 | 13.1 |
| AJ Green | 96% | 26.3<br><sub>22,16,21,19,31</sub> | 9.6<br><sub>10,8,6,1,15</sub> |  | 2.8<br><sub>2,5,1,4,4</sub> |  | 1.9<br><sub>1,1,3,1,1</sub> |  | 1.9<br><sub>2,2,2,0,5</sub> |  | 0.6 | 0.1 | 1.0 | 14.3 |
| Ousmane Dieng | 91% | 25.3<br><sub>16,27,18,24,27</sub> | 9.4<br><sub>4,12,2,9,12</sub> |  | 4.1<br><sub>2,5,1,7,4</sub> |  | 4.0<br><sub>4,4,2,7,6</sub> |  | 1.0<br><sub>0,2,0,1,0</sub> |  | 0.7 | 0.4 | 1.9 | 17.5 |
| Gary Trent Jr. | 67% | 22.3<br><sub>-,12,25,28,19</sub> | 10.3<br><sub>-,12,16,26,9</sub> |  | 1.4<br><sub>-,0,1,1,1</sub> |  | 1.1<br><sub>-,2,2,0,1</sub> |  | 1.7<br><sub>-,3,3,6,1</sub> |  | 0.8 | 0.1 | 0.9 | 12.9 |
| Kasparas Jakucionis | 66% | 17.6<br><sub>-,-,19,14,-</sub> | 7.7<br><sub>-,-,8,1,-</sub> |  | 2.6<br><sub>-,-,3,4,-</sub> |  | 2.7<br><sub>-,-,1,1,-</sub> |  | 0.8<br><sub>-,-,0,0,-</sub> |  | 0.6 | 0.1 | 1.4 | 13.0 |
| Jericho Sims | 58% | 16.5<br><sub>3,21,-,-,20</sub> | 3.3<br><sub>0,4,-,-,6</sub> |  | 4.5<br><sub>0,7,-,-,8</sub> |  | 1.3<br><sub>0,3,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.3 | 0.9 | 9.0 |
| Cormac Ryan | 67% | 12.6<br><sub>-,7,-,14,1</sub> | 5.1<br><sub>-,7,-,5,0</sub> |  | 1.5<br><sub>-,0,-,2,0</sub> |  | 0.9<br><sub>-,0,-,1,0</sub> |  | 0.7<br><sub>-,2,-,1,0</sub> |  | 0.5 | 0.1 | 0.8 | 7.6 |
| Kam Jones | 52% | 10.0<br><sub>-,-,-,-,1</sub> | 2.7<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 1.8<br><sub>-,-,-,-,1</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 5.6 |
| Bogoljub Markovic | 48% | 8.8<br><sub>-,-,-,-,1</sub> | 12.4<br><sub>-,-,-,-,0</sub> |  | 2.2<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.3 | 0.4 | 15.1 |

</details>

<details><summary>if Tyler Herro plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro (MIL) | 100% | 31.6<br><sub>27,28,-,-,-</sub> | 20.2<br><sub>8,15,-,-,-</sub> | 19.5 · – | 4.1<br><sub>2,2,-,-,-</sub> | 3.5 | 4.5<br><sub>5,1,-,-,-</sub> | 4.5 | 2.7<br><sub>2,3,-,-,-</sub> | 2.5 | 0.9 | 0.3 | 2.8 | 28.8 |
| Ryan Rollins (MIL) | 99% | 29.6<br><sub>32,23,33,29,33</sub> | 15.5<br><sub>24,16,19,24,20</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>3,3,5,7,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.8<br><sub>4,4,7,5,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>1,1,3,4,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.4 | 0.4 | 2.5 | 24.7 |
| Brayden Burries (MIL) | 99% | 29.2<br><sub>25,27,38,33,33</sub> | 13.7<br><sub>21,18,16,4,18</sub> |  | 6.0<br><sub>6,3,8,6,5</sub> |  | 3.4<br><sub>4,6,4,4,1</sub> |  | 1.3<br><sub>3,1,1,0,3</sub> |  | 1.3 | 0.2 | 1.6 | 23.0 |
| Kyle Kuzma (MIL) | 99% | 29.0<br><sub>-,-,34,26,-</sub> | 13.4<br><sub>-,-,17,7,-</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>-,-,5,4,-</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>-,-,5,4,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>-,-,1,1,-</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.7 | 0.5 | 1.7 | 20.7 |
| Kel'el Ware (MIL) | 99% | 27.7<br><sub>32,28,36,32,25</sub> | 12.7<br><sub>12,7,27,20,12</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 8.4<br><sub>8,9,8,6,10</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>3,3,1,2,2</sub> |  | 1.0<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 1.4 | 1.4 | 22.9 |
| Pete Nance (MIL) | 98% | 23.7<br><sub>26,30,16,20,30</sub> | 6.2<br><sub>3,7,2,4,5</sub> |  | 3.3<br><sub>1,5,2,1,3</sub> |  | 1.5<br><sub>2,0,1,1,2</sub> |  | 0.8<br><sub>1,2,0,0,0</sub> |  | 0.5 | 0.4 | 0.7 | 11.0 |
| Ousmane Dieng (MIL) | 91% | 21.9<br><sub>16,27,18,24,27</sub> | 7.6<br><sub>4,12,2,9,12</sub> |  | 3.5<br><sub>2,5,1,7,4</sub> |  | 3.3<br><sub>4,4,2,7,6</sub> |  | 0.8<br><sub>0,2,0,1,0</sub> |  | 0.6 | 0.4 | 1.5 | 14.3 |
| AJ Green (MIL) | 96% | 21.0<br><sub>22,16,21,19,31</sub> | 7.2<br><sub>10,8,6,1,15</sub> |  | 2.2<br><sub>2,5,1,4,4</sub> |  | 1.4<br><sub>1,1,3,1,1</sub> |  | 1.3<br><sub>2,2,2,0,5</sub> |  | 0.4 | 0.1 | 0.7 | 10.9 |
| Gary Trent Jr. (MIL) | 67% | 17.9<br><sub>-,12,25,28,19</sub> | 8.1<br><sub>-,12,16,26,9</sub> |  | 1.2<br><sub>-,0,1,1,1</sub> |  | 0.8<br><sub>-,2,2,0,1</sub> |  | 1.2<br><sub>-,3,3,6,1</sub> |  | 0.6 | 0.1 | 0.7 | 10.1 |
| Jericho Sims (MIL) | 58% | 14.5<br><sub>3,21,-,-,20</sub> | 3.0<br><sub>0,4,-,-,6</sub> |  | 4.0<br><sub>0,7,-,-,8</sub> |  | 1.1<br><sub>0,3,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.2 | 0.8 | 8.1 |
| Kasparas Jakucionis (MIL) | 66% | 12.7<br><sub>-,-,19,14,-</sub> | 5.6<br><sub>-,-,8,1,-</sub> |  | 1.9<br><sub>-,-,3,4,-</sub> |  | 1.9<br><sub>-,-,1,1,-</sub> |  | 0.5<br><sub>-,-,0,0,-</sub> |  | 0.4 | 0.1 | 1.1 | 9.4 |
| Cormac Ryan (MIL) | 67% | 9.2<br><sub>-,7,-,14,1</sub> | 4.2<br><sub>-,7,-,5,0</sub> |  | 1.2<br><sub>-,0,-,2,0</sub> |  | 0.7<br><sub>-,0,-,1,0</sub> |  | 0.4<br><sub>-,2,-,1,0</sub> |  | 0.4 | 0.1 | 0.5 | 6.1 |
| Kam Jones (MIL) | 52% | 7.2<br><sub>-,-,-,-,1</sub> | 2.2<br><sub>-,-,-,-,2</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.3 |
| Bogoljub Markovic (MIL) | 48% | 6.4<br><sub>-,-,-,-,1</sub> | 9.3<br><sub>-,-,-,-,0</sub> |  | 1.7<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 11.3 |
| Jaden McDaniels (MIN) | 91% | 36.1<br><sub>30,39,39,39,32</sub> | 19.7<br><sub>11,21,15,24,13</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 6.9<br><sub>4,13,5,8,4</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 4.2<br><sub>4,7,4,4,0</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.4 | 1.0 | 2.2 | 30.7 |
| Ayo Dosunmu (MIN) | 99% | 35.7<br><sub>36,36,42,39,24</sub> | 21.0<br><sub>23,18,28,16,7</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>2,4,10,4,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.5<br><sub>8,2,3,4,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>4,2,1,2,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.4 | 0.4 | 2.2 | 30.0 |
| LaMelo Ball (MIN) | 99% | 34.6<br><sub>-,30,39,32,35</sub> | 26.6<br><sub>-,29,22,28,39</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>-,4,5,3,4</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 8.2<br><sub>-,7,17,8,7</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 4.6<br><sub>-,7,5,2,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.5 | 0.3 | 3.2 | 40.0 |
| Jonathan Kuminga (MIN) | 98% | 34.2<br><sub>35,29,34,37,29</sub> | 17.8<br><sub>25,7,18,20,7</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>6,3,5,7,6</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>2,1,2,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>5,1,3,3,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.6 | 2.0 | 26.8 |
| Rudy Gobert (MIN) | 93% | 33.6<br><sub>35,36,18,40,36</sub> | 11.5<br><sub>12,9,5,13,13</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 11.7<br><sub>9,12,5,10,14</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>6,2,3,1,6</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.2 | 1.2 | 25.9 |
| Trey Lyles (MIN) | 99% | 25.1<br><sub>29,18,26,17,22</sub> | 9.3<br><sub>2,11,21,2,7</sub> |  | 6.0<br><sub>6,4,7,4,5</sub> |  | 1.6<br><sub>0,0,2,4,1</sub> |  | 1.5<br><sub>0,2,4,0,1</sub> |  | 0.7 | 0.4 | 0.8 | 16.9 |
| Jaylen Clark (MIN) | 88% | 19.9<br><sub>-,-,17,11,17</sub> | 6.5<br><sub>-,-,5,5,4</sub> |  | 2.7<br><sub>-,-,0,4,0</sub> |  | 1.3<br><sub>-,-,3,0,1</sub> |  | 0.8<br><sub>-,-,1,0,0</sub> |  | 1.1 | 0.2 | 0.5 | 10.4 |
| Zyon Pullin (MIN) | 91% | 18.1<br><sub>25,15,18,3,19</sub> | 7.2<br><sub>25,4,2,0,7</sub> |  | 2.2<br><sub>1,1,2,0,1</sub> |  | 2.8<br><sub>4,3,2,1,4</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.7 | 0.3 | 0.8 | 12.3 |
| Cody Williams (MIN) | 38% | 8.5<br><sub>2,-,-,-,-</sub> | 0.9<br><sub>0,-,-,-,-</sub> |  | 1.0<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 2.1 |
| Johni Broome (MIN) | 72% | 7.9<br><sub>13,4,5,3,2</sub> | 2.7<br><sub>5,0,2,0,0</sub> |  | 2.2<br><sub>3,0,3,1,1</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 5.3 |
| Rocco Zikarsky (MIN) | 23% | 7.5<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.6 | 0.4 | 5.3 |

</details>

<details><summary>if Bones Hyland plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brayden Burries (MIL) | 99% | 32.7<br><sub>25,27,38,33,33</sub> | 16.4<br><sub>21,18,16,4,18</sub> |  | 6.5<br><sub>6,3,8,6,5</sub> |  | 4.2<br><sub>4,6,4,4,1</sub> |  | 1.6<br><sub>3,1,1,0,3</sub> |  | 1.4 | 0.2 | 2.1 | 27.1 |
| Ryan Rollins (MIL) | 99% | 31.7<br><sub>32,23,33,29,33</sub> | 17.5<br><sub>24,16,19,24,20</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>3,3,5,7,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.7<br><sub>4,4,7,5,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,1,3,4,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.6 | 0.4 | 3.3 | 28.0 |
| Kyle Kuzma (MIL) | 99% | 30.8<br><sub>-,-,34,26,-</sub> | 15.2<br><sub>-,-,17,7,-</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>-,-,5,4,-</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>-,-,5,4,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>-,-,1,1,-</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.7 | 0.6 | 2.2 | 23.5 |
| Kel'el Ware (MIL) | 99% | 29.8<br><sub>32,28,36,32,25</sub> | 14.2<br><sub>12,7,27,20,12</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 9.0<br><sub>8,9,8,6,10</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>3,3,1,2,2</sub> |  | 1.1<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 1.5 | 1.8 | 25.3 |
| Pete Nance (MIL) | 98% | 27.3<br><sub>26,30,16,20,30</sub> | 7.6<br><sub>3,7,2,4,5</sub> |  | 3.8<br><sub>1,5,2,1,3</sub> |  | 1.8<br><sub>2,0,1,1,2</sub> |  | 1.1<br><sub>1,2,0,0,0</sub> |  | 0.6 | 0.5 | 0.9 | 13.3 |
| AJ Green (MIL) | 96% | 26.2<br><sub>22,16,21,19,31</sub> | 9.7<br><sub>10,8,6,1,15</sub> |  | 2.8<br><sub>2,5,1,4,4</sub> |  | 1.9<br><sub>1,1,3,1,1</sub> |  | 1.9<br><sub>2,2,2,0,5</sub> |  | 0.6 | 0.1 | 1.0 | 14.4 |
| Ousmane Dieng (MIL) | 91% | 25.3<br><sub>16,27,18,24,27</sub> | 9.4<br><sub>4,12,2,9,12</sub> |  | 4.1<br><sub>2,5,1,7,4</sub> |  | 4.0<br><sub>4,4,2,7,6</sub> |  | 1.0<br><sub>0,2,0,1,0</sub> |  | 0.7 | 0.5 | 1.9 | 17.5 |
| Gary Trent Jr. (MIL) | 67% | 22.4<br><sub>-,12,25,28,19</sub> | 10.5<br><sub>-,12,16,26,9</sub> |  | 1.4<br><sub>-,0,1,1,1</sub> |  | 1.1<br><sub>-,2,2,0,1</sub> |  | 1.7<br><sub>-,3,3,6,1</sub> |  | 0.8 | 0.1 | 0.9 | 13.0 |
| Kasparas Jakucionis (MIL) | 66% | 17.6<br><sub>-,-,19,14,-</sub> | 7.8<br><sub>-,-,8,1,-</sub> |  | 2.6<br><sub>-,-,3,4,-</sub> |  | 2.7<br><sub>-,-,1,1,-</sub> |  | 0.8<br><sub>-,-,0,0,-</sub> |  | 0.6 | 0.1 | 1.4 | 13.1 |
| Jericho Sims (MIL) | 58% | 16.5<br><sub>3,21,-,-,20</sub> | 3.4<br><sub>0,4,-,-,6</sub> |  | 4.5<br><sub>0,7,-,-,8</sub> |  | 1.3<br><sub>0,3,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.3 | 0.9 | 9.1 |
| Cormac Ryan (MIL) | 67% | 12.6<br><sub>-,7,-,14,1</sub> | 5.2<br><sub>-,7,-,5,0</sub> |  | 1.5<br><sub>-,0,-,2,0</sub> |  | 0.9<br><sub>-,0,-,1,0</sub> |  | 0.7<br><sub>-,2,-,1,0</sub> |  | 0.5 | 0.1 | 0.7 | 7.7 |
| Kam Jones (MIL) | 52% | 10.0<br><sub>-,-,-,-,1</sub> | 2.7<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 1.8<br><sub>-,-,-,-,1</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 5.6 |
| Bogoljub Markovic (MIL) | 48% | 8.8<br><sub>-,-,-,-,1</sub> | 12.6<br><sub>-,-,-,-,0</sub> |  | 2.3<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.3 | 0.4 | 15.2 |
| Jaden McDaniels (MIN) | 91% | 34.4<br><sub>30,39,39,39,32</sub> | 17.9<br><sub>11,21,15,24,13</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 6.6<br><sub>4,13,5,8,4</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 3.8<br><sub>4,7,4,4,0</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.4 | 0.9 | 1.9 | 28.3 |
| Ayo Dosunmu (MIN) | 99% | 33.9<br><sub>36,36,42,39,24</sub> | 18.6<br><sub>23,18,28,16,7</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>2,4,10,4,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 3.9<br><sub>8,2,3,4,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>4,2,1,2,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.3 | 0.4 | 1.9 | 26.8 |
| LaMelo Ball (MIN) | 99% | 32.7<br><sub>-,30,39,32,35</sub> | 23.4<br><sub>-,29,22,28,39</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>-,4,5,3,4</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 7.3<br><sub>-,7,17,8,7</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 4.1<br><sub>-,7,5,2,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.3 | 0.3 | 2.8 | 35.6 |
| Jonathan Kuminga (MIN) | 98% | 32.6<br><sub>35,29,34,37,29</sub> | 15.9<br><sub>25,7,18,20,7</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>6,3,5,7,6</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>2,1,2,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>5,1,3,3,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.6 | 1.8 | 24.4 |
| Rudy Gobert (MIN) | 93% | 32.1<br><sub>35,36,18,40,36</sub> | 10.7<br><sub>12,9,5,13,13</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 11.2<br><sub>9,12,5,10,14</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>6,2,3,1,6</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.2 | 24.3 |
| Trey Lyles (MIN) | 99% | 22.4<br><sub>29,18,26,17,22</sub> | 7.9<br><sub>2,11,21,2,7</sub> |  | 5.3<br><sub>6,4,7,4,5</sub> |  | 1.4<br><sub>0,0,2,4,1</sub> |  | 1.2<br><sub>0,2,4,0,1</sub> |  | 0.6 | 0.4 | 0.7 | 14.7 |
| Bones Hyland (MIN) | 100% | 22.2<br><sub>34,25,-,19,-</sub> | 14.7<br><sub>28,20,-,8,-</sub> |  | 2.6<br><sub>5,8,-,0,-</sub> |  | 4.1<br><sub>6,5,-,7,-</sub> |  | 2.8<br><sub>7,4,-,1,-</sub> |  | 0.9 | 0.3 | 1.5 | 21.5 |
| Jaylen Clark (MIN) | 88% | 16.5<br><sub>-,-,17,11,17</sub> | 5.3<br><sub>-,-,5,5,4</sub> |  | 2.2<br><sub>-,-,0,4,0</sub> |  | 1.1<br><sub>-,-,3,0,1</sub> |  | 0.6<br><sub>-,-,1,0,0</sub> |  | 0.9 | 0.2 | 0.4 | 8.6 |
| Zyon Pullin (MIN) | 91% | 15.3<br><sub>25,15,18,3,19</sub> | 6.2<br><sub>25,4,2,0,7</sub> |  | 1.9<br><sub>1,1,2,0,1</sub> |  | 2.3<br><sub>4,3,2,1,4</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 10.4 |
| Cody Williams (MIN) | 38% | 6.8<br><sub>2,-,-,-,-</sub> | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 1.8 |
| Rocco Zikarsky (MIN) | 23% | 6.4<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.5 | 0.4 | 4.6 |
| Johni Broome (MIN) | 72% | 6.3<br><sub>13,4,5,3,2</sub> | 2.5<br><sub>5,0,2,0,0</sub> |  | 1.7<br><sub>3,0,3,1,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.3 | 4.5 |

</details>

<details><summary>if Terrence Shannon Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brayden Burries (MIL) | 99% | 32.7<br><sub>25,27,38,33,33</sub> | 16.3<br><sub>21,18,16,4,18</sub> |  | 6.5<br><sub>6,3,8,6,5</sub> |  | 4.3<br><sub>4,6,4,4,1</sub> |  | 1.6<br><sub>3,1,1,0,3</sub> |  | 1.4 | 0.2 | 2.1 | 27.1 |
| Ryan Rollins (MIL) | 99% | 31.8<br><sub>32,23,33,29,33</sub> | 17.5<br><sub>24,16,19,24,20</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>3,3,5,7,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.7<br><sub>4,4,7,5,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,1,3,4,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.6 | 0.4 | 3.3 | 28.0 |
| Kyle Kuzma (MIL) | 99% | 30.7<br><sub>-,-,34,26,-</sub> | 15.2<br><sub>-,-,17,7,-</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>-,-,5,4,-</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>-,-,5,4,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>-,-,1,1,-</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.7 | 0.6 | 2.2 | 23.5 |
| Kel'el Ware (MIL) | 99% | 29.9<br><sub>32,28,36,32,25</sub> | 14.2<br><sub>12,7,27,20,12</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 9.0<br><sub>8,9,8,6,10</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>3,3,1,2,2</sub> |  | 1.1<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 1.4 | 1.8 | 25.3 |
| Pete Nance (MIL) | 98% | 27.2<br><sub>26,30,16,20,30</sub> | 7.5<br><sub>3,7,2,4,5</sub> |  | 3.8<br><sub>1,5,2,1,3</sub> |  | 1.9<br><sub>2,0,1,1,2</sub> |  | 1.0<br><sub>1,2,0,0,0</sub> |  | 0.6 | 0.5 | 1.0 | 13.2 |
| AJ Green (MIL) | 96% | 26.2<br><sub>22,16,21,19,31</sub> | 9.7<br><sub>10,8,6,1,15</sub> |  | 2.8<br><sub>2,5,1,4,4</sub> |  | 1.9<br><sub>1,1,3,1,1</sub> |  | 1.9<br><sub>2,2,2,0,5</sub> |  | 0.6 | 0.1 | 1.0 | 14.3 |
| Ousmane Dieng (MIL) | 91% | 25.3<br><sub>16,27,18,24,27</sub> | 9.4<br><sub>4,12,2,9,12</sub> |  | 4.0<br><sub>2,5,1,7,4</sub> |  | 4.0<br><sub>4,4,2,7,6</sub> |  | 1.0<br><sub>0,2,0,1,0</sub> |  | 0.7 | 0.5 | 1.9 | 17.4 |
| Gary Trent Jr. (MIL) | 67% | 22.3<br><sub>-,12,25,28,19</sub> | 10.4<br><sub>-,12,16,26,9</sub> |  | 1.5<br><sub>-,0,1,1,1</sub> |  | 1.1<br><sub>-,2,2,0,1</sub> |  | 1.7<br><sub>-,3,3,6,1</sub> |  | 0.8 | 0.1 | 0.9 | 13.0 |
| Kasparas Jakucionis (MIL) | 66% | 17.7<br><sub>-,-,19,14,-</sub> | 7.8<br><sub>-,-,8,1,-</sub> |  | 2.6<br><sub>-,-,3,4,-</sub> |  | 2.7<br><sub>-,-,1,1,-</sub> |  | 0.8<br><sub>-,-,0,0,-</sub> |  | 0.6 | 0.1 | 1.4 | 13.1 |
| Jericho Sims (MIL) | 58% | 16.6<br><sub>3,21,-,-,20</sub> | 3.4<br><sub>0,4,-,-,6</sub> |  | 4.5<br><sub>0,7,-,-,8</sub> |  | 1.3<br><sub>0,3,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.4 | 0.2 | 0.9 | 9.1 |
| Cormac Ryan (MIL) | 67% | 12.6<br><sub>-,7,-,14,1</sub> | 5.2<br><sub>-,7,-,5,0</sub> |  | 1.6<br><sub>-,0,-,2,0</sub> |  | 0.9<br><sub>-,0,-,1,0</sub> |  | 0.7<br><sub>-,2,-,1,0</sub> |  | 0.5 | 0.1 | 0.8 | 7.7 |
| Kam Jones (MIL) | 52% | 10.0<br><sub>-,-,-,-,1</sub> | 2.7<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 1.8<br><sub>-,-,-,-,1</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 5.6 |
| Bogoljub Markovic (MIL) | 48% | 8.8<br><sub>-,-,-,-,1</sub> | 12.6<br><sub>-,-,-,-,0</sub> |  | 2.2<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.3 | 0.4 | 15.3 |
| Jaden McDaniels (MIN) | 91% | 34.2<br><sub>30,39,39,39,32</sub> | 17.9<br><sub>11,21,15,24,13</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 6.5<br><sub>4,13,5,8,4</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 3.9<br><sub>4,7,4,4,0</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.4 | 0.9 | 2.0 | 28.4 |
| Ayo Dosunmu (MIN) | 99% | 33.5<br><sub>36,36,42,39,24</sub> | 18.4<br><sub>23,18,28,16,7</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>2,4,10,4,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.0<br><sub>8,2,3,4,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>4,2,1,2,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.2 | 0.4 | 1.9 | 26.6 |
| LaMelo Ball (MIN) | 99% | 32.3<br><sub>-,30,39,32,35</sub> | 23.3<br><sub>-,29,22,28,39</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>-,4,5,3,4</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 7.3<br><sub>-,7,17,8,7</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 4.2<br><sub>-,7,5,2,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.3 | 0.3 | 2.9 | 35.5 |
| Jonathan Kuminga (MIN) | 98% | 32.2<br><sub>35,29,34,37,29</sub> | 15.8<br><sub>25,7,18,20,7</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>6,3,5,7,6</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>2,1,2,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>5,1,3,3,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.6 | 1.8 | 24.2 |
| Rudy Gobert (MIN) | 93% | 31.7<br><sub>35,36,18,40,36</sub> | 10.9<br><sub>12,9,5,13,13</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 11.0<br><sub>9,12,5,10,14</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>6,2,3,1,6</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.2 | 24.5 |
| Terrence Shannon Jr. (MIN) | 100% | 26.7<br><sub>-,-,-,-,24</sub> | 15.3<br><sub>-,-,-,-,16</sub> | 11.5 · – | 3.1<br><sub>-,-,-,-,1</sub> | 2.5 | 3.1<br><sub>-,-,-,-,2</sub> |  | 1.5<br><sub>-,-,-,-,1</sub> | 1.5 | 0.8 | 0.1 | 1.5 | 21.5 |
| Trey Lyles (MIN) | 99% | 22.5<br><sub>29,18,26,17,22</sub> | 8.2<br><sub>2,11,21,2,7</sub> |  | 5.4<br><sub>6,4,7,4,5</sub> |  | 1.4<br><sub>0,0,2,4,1</sub> |  | 1.3<br><sub>0,2,4,0,1</sub> |  | 0.6 | 0.4 | 0.7 | 15.0 |
| Jaylen Clark (MIN) | 88% | 16.3<br><sub>-,-,17,11,17</sub> | 5.4<br><sub>-,-,5,5,4</sub> |  | 2.2<br><sub>-,-,0,4,0</sub> |  | 1.1<br><sub>-,-,3,0,1</sub> |  | 0.6<br><sub>-,-,1,0,0</sub> |  | 0.9 | 0.2 | 0.4 | 8.7 |
| Zyon Pullin (MIN) | 91% | 15.2<br><sub>25,15,18,3,19</sub> | 6.2<br><sub>25,4,2,0,7</sub> |  | 1.9<br><sub>1,1,2,0,1</sub> |  | 2.3<br><sub>4,3,2,1,4</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 10.5 |
| Cody Williams (MIN) | 38% | 6.5<br><sub>2,-,-,-,-</sub> | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 1.7 |
| Johni Broome (MIN) | 72% | 6.2<br><sub>13,4,5,3,2</sub> | 2.4<br><sub>5,0,2,0,0</sub> |  | 1.7<br><sub>3,0,3,1,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.3 | 4.4 |
| Rocco Zikarsky (MIN) | 23% | 6.1<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.5 | 0.3 | 4.4 |

</details>

<details><summary>if Nate Ament plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brayden Burries (MIL) | 99% | 31.1<br><sub>25,27,38,33,33</sub> | 15.3<br><sub>21,18,16,4,18</sub> |  | 6.2<br><sub>6,3,8,6,5</sub> |  | 4.0<br><sub>4,6,4,4,1</sub> |  | 1.5<br><sub>3,1,1,0,3</sub> |  | 1.3 | 0.2 | 1.9 | 25.6 |
| Ryan Rollins (MIL) | 99% | 30.9<br><sub>32,23,33,29,33</sub> | 17.1<br><sub>24,16,19,24,20</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>3,3,5,7,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.6<br><sub>4,4,7,5,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>1,1,3,4,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.5 | 0.4 | 3.1 | 27.3 |
| Kyle Kuzma (MIL) | 99% | 29.5<br><sub>-,-,34,26,-</sub> | 14.1<br><sub>-,-,17,7,-</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 4.8<br><sub>-,-,5,4,-</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>-,-,5,4,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>-,-,1,1,-</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.7 | 0.5 | 2.0 | 21.8 |
| Kel'el Ware (MIL) | 99% | 28.8<br><sub>32,28,36,32,25</sub> | 13.8<br><sub>12,7,27,20,12</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 8.8<br><sub>8,9,8,6,10</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>3,3,1,2,2</sub> |  | 1.1<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 1.4 | 1.6 | 24.5 |
| Pete Nance (MIL) | 98% | 25.8<br><sub>26,30,16,20,30</sub> | 7.0<br><sub>3,7,2,4,5</sub> |  | 3.7<br><sub>1,5,2,1,3</sub> |  | 1.7<br><sub>2,0,1,1,2</sub> |  | 1.0<br><sub>1,2,0,0,0</sub> |  | 0.5 | 0.5 | 0.9 | 12.4 |
| AJ Green (MIL) | 96% | 24.2<br><sub>22,16,21,19,31</sub> | 8.8<br><sub>10,8,6,1,15</sub> |  | 2.6<br><sub>2,5,1,4,4</sub> |  | 1.7<br><sub>1,1,3,1,1</sub> |  | 1.7<br><sub>2,2,2,0,5</sub> |  | 0.5 | 0.1 | 0.9 | 13.1 |
| Ousmane Dieng (MIL) | 91% | 23.3<br><sub>16,27,18,24,27</sub> | 8.8<br><sub>4,12,2,9,12</sub> |  | 3.7<br><sub>2,5,1,7,4</sub> |  | 3.7<br><sub>4,4,2,7,6</sub> |  | 0.9<br><sub>0,2,0,1,0</sub> |  | 0.7 | 0.4 | 1.8 | 16.2 |
| Nate Ament (MIL) | 100% | 21.6<br><sub>32,-,-,-,19</sub> | 7.4<br><sub>19,-,-,-,4</sub> |  | 3.3<br><sub>4,-,-,-,1</sub> |  | 1.0<br><sub>0,-,-,-,4</sub> |  | 0.7<br><sub>3,-,-,-,0</sub> |  | 0.6 | 0.3 | 1.2 | 11.8 |
| Gary Trent Jr. (MIL) | 67% | 20.4<br><sub>-,12,25,28,19</sub> | 9.4<br><sub>-,12,16,26,9</sub> |  | 1.4<br><sub>-,0,1,1,1</sub> |  | 1.0<br><sub>-,2,2,0,1</sub> |  | 1.5<br><sub>-,3,3,6,1</sub> |  | 0.7 | 0.1 | 0.8 | 11.8 |
| Kasparas Jakucionis (MIL) | 66% | 15.5<br><sub>-,-,19,14,-</sub> | 6.8<br><sub>-,-,8,1,-</sub> |  | 2.3<br><sub>-,-,3,4,-</sub> |  | 2.4<br><sub>-,-,1,1,-</sub> |  | 0.7<br><sub>-,-,0,0,-</sub> |  | 0.5 | 0.1 | 1.3 | 11.6 |
| Jericho Sims (MIL) | 58% | 15.0<br><sub>3,21,-,-,20</sub> | 3.1<br><sub>0,4,-,-,6</sub> |  | 4.0<br><sub>0,7,-,-,8</sub> |  | 1.2<br><sub>0,3,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.2 | 0.8 | 8.4 |
| Cormac Ryan (MIL) | 67% | 11.4<br><sub>-,7,-,14,1</sub> | 5.0<br><sub>-,7,-,5,0</sub> |  | 1.4<br><sub>-,0,-,2,0</sub> |  | 0.9<br><sub>-,0,-,1,0</sub> |  | 0.6<br><sub>-,2,-,1,0</sub> |  | 0.5 | 0.1 | 0.7 | 7.2 |
| Kam Jones (MIL) | 52% | 8.3<br><sub>-,-,-,-,1</sub> | 2.4<br><sub>-,-,-,-,2</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 1.5<br><sub>-,-,-,-,1</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.6 | 4.9 |
| Bogoljub Markovic (MIL) | 48% | 6.7<br><sub>-,-,-,-,1</sub> | 9.7<br><sub>-,-,-,-,0</sub> |  | 1.7<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 11.7 |
| Jaden McDaniels (MIN) | 91% | 36.1<br><sub>30,39,39,39,32</sub> | 19.6<br><sub>11,21,15,24,13</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 6.9<br><sub>4,13,5,8,4</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 4.2<br><sub>4,7,4,4,0</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.4 | 0.9 | 2.2 | 30.7 |
| Ayo Dosunmu (MIN) | 99% | 35.7<br><sub>36,36,42,39,24</sub> | 20.8<br><sub>23,18,28,16,7</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>2,4,10,4,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.5<br><sub>8,2,3,4,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>4,2,1,2,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.4 | 0.4 | 2.2 | 29.8 |
| LaMelo Ball (MIN) | 99% | 34.6<br><sub>-,30,39,32,35</sub> | 26.6<br><sub>-,29,22,28,39</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>-,4,5,3,4</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 8.2<br><sub>-,7,17,8,7</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 4.6<br><sub>-,7,5,2,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.5 | 0.3 | 3.2 | 40.0 |
| Jonathan Kuminga (MIN) | 98% | 34.2<br><sub>35,29,34,37,29</sub> | 17.8<br><sub>25,7,18,20,7</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>6,3,5,7,6</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>2,1,2,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>5,1,3,3,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.6 | 2.0 | 26.8 |
| Rudy Gobert (MIN) | 93% | 33.6<br><sub>35,36,18,40,36</sub> | 11.4<br><sub>12,9,5,13,13</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 11.7<br><sub>9,12,5,10,14</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>6,2,3,1,6</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.2 | 1.2 | 25.8 |
| Trey Lyles (MIN) | 99% | 25.0<br><sub>29,18,26,17,22</sub> | 9.2<br><sub>2,11,21,2,7</sub> |  | 6.0<br><sub>6,4,7,4,5</sub> |  | 1.6<br><sub>0,0,2,4,1</sub> |  | 1.5<br><sub>0,2,4,0,1</sub> |  | 0.7 | 0.4 | 0.8 | 16.7 |
| Jaylen Clark (MIN) | 88% | 19.8<br><sub>-,-,17,11,17</sub> | 6.5<br><sub>-,-,5,5,4</sub> |  | 2.7<br><sub>-,-,0,4,0</sub> |  | 1.3<br><sub>-,-,3,0,1</sub> |  | 0.8<br><sub>-,-,1,0,0</sub> |  | 1.1 | 0.2 | 0.5 | 10.4 |
| Zyon Pullin (MIN) | 91% | 18.0<br><sub>25,15,18,3,19</sub> | 7.2<br><sub>25,4,2,0,7</sub> |  | 2.2<br><sub>1,1,2,0,1</sub> |  | 2.8<br><sub>4,3,2,1,4</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.2 | 0.8 | 12.2 |
| Cody Williams (MIN) | 38% | 8.6<br><sub>2,-,-,-,-</sub> | 0.9<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 2.2 |
| Johni Broome (MIN) | 72% | 7.8<br><sub>13,4,5,3,2</sub> | 2.6<br><sub>5,0,2,0,0</sub> |  | 2.2<br><sub>3,0,3,1,1</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 5.2 |
| Rocco Zikarsky (MIN) | 23% | 7.5<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.7 | 0.4 | 5.2 |

</details>


### OKC @ NOP
Out: Bennedict Mathurin (NOP), Jaron Pierre Jr. (NOP), Alex Caruso (OKC), Chet Holmgren (OKC), Ajay Mitchell (OKC), Cason Wallace (OKC), Jalen Williams (OKC)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.2–113.1 | OKC 62% | 1.62 / 2.62 | NOP +4.5 | 230.5 | NOP -1.5 covers 35%; o227.5 55% |
| Expected (weighted by chance each plays) | 117.8–113.5 | OKC 62% | 1.60 / 2.66 | NOP +4.5 | 231.5 | NOP -1.5 covers 35%; o227.5 58% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaylin Williams (OKC) | Day-To-Day | 70% | 16.0 | 4.8 | 4.5 | 1.6 | 0.7 | 0.5 | 0.4 | 0.6 | 10.9 | small |
| Karlo Matkovic (NOP) | Questionable | 55% | 8.7 | 3.3 | 2.1 | 0.5 | 0.3 | 0.2 | 0.4 | 0.4 | 5.8 | small |

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 35.6<br><sub>36,30,35,38,36</sub> | 34.9<br><sub>32,27,20,34,31</sub> | 31.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>1,5,2,6,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 6.8<br><sub>4,5,4,6,4</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>0,2,2,0,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.3 | 0.9 | 2.8 | 45.9 |
| Jared McCain | 99% | 31.6<br><sub>30,29,31,30,31</sub> | 19.4<br><sub>17,16,23,25,15</sub> |  | 3.3<br><sub>2,1,1,2,4</sub> |  | 2.2<br><sub>3,1,5,1,2</sub> |  | 2.9<br><sub>4,2,4,5,2</sub> |  | 0.8 | 0.2 | 1.6 | 24.9 |
| Isaiah Hartenstein | 80% | 30.3<br><sub>-,-,30,30,34</sub> | 10.8<br><sub>-,-,11,10,19</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 12.3<br><sub>-,-,5,16,12</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>-,-,4,3,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.1<br><sub>-,-,1,0,2</sub> |  | 1.1 | 1.0 | 1.9 | 26.8 |
| Kenrich Williams | 99% | 28.4<br><sub>25,29,30,28,26</sub> | 11.8<br><sub>6,6,12,14,14</sub> |  | 5.0<br><sub>6,3,4,2,2</sub> |  | 2.2<br><sub>2,3,3,2,0</sub> |  | 1.8<br><sub>1,0,1,2,2</sub> |  | 1.0 | 0.3 | 0.9 | 18.9 |
| Aday Mara | 88% | 28.4<br><sub>33,31,26,25,30</sub> | 13.2<br><sub>17,21,6,12,16</sub> |  | 9.5<br><sub>12,8,4,7,7</sub> |  | 2.4<br><sub>4,2,1,2,6</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 2.1 | 1.8 | 25.1 |
| Bennett Stirtz | 99% | 27.4<br><sub>24,24,26,29,25</sub> | 11.2<br><sub>11,6,7,13,5</sub> |  | 2.8<br><sub>3,3,3,2,2</sub> |  | 2.5<br><sub>1,4,0,5,3</sub> |  | 2.1<br><sub>3,2,1,3,1</sub> |  | 0.9 | 0.3 | 0.8 | 16.4 |
| Nique Clifford | 91% | 19.9<br><sub>3,23,8,24,20</sub> | 6.6<br><sub>0,11,0,9,12</sub> |  | 3.1<br><sub>0,7,2,3,1</sub> |  | 1.4<br><sub>0,1,0,0,2</sub> |  | 0.6<br><sub>0,1,0,1,2</sub> |  | 0.7 | 0.2 | 0.8 | 11.2 |
| Nikola Topic | 91% | 18.1<br><sub>9,14,22,18,17</sub> | 6.3<br><sub>4,6,15,3,5</sub> |  | 2.2<br><sub>1,3,2,2,2</sub> |  | 3.1<br><sub>0,2,1,3,3</sub> |  | 0.4<br><sub>0,0,1,0,1</sub> |  | 0.7 | 0.1 | 1.7 | 11.6 |
| Josh Dix | 72% | 16.7<br><sub>-,3,-,14,16</sub> | 3.5<br><sub>-,0,-,0,0</sub> |  | 2.1<br><sub>-,0,-,1,5</sub> |  | 1.1<br><sub>-,0,-,0,2</sub> |  | 0.4<br><sub>-,0,-,0,0</sub> |  | 0.6 | 0.2 | 0.5 | 6.7 |
| Micah Peavy | 98% | 15.5<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 3.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.5 | 7.7 |
| Brooks Barnhizer | 76% | 9.2<br><sub>-,3,1,6,4</sub> | 2.6<br><sub>-,0,0,0,0</sub> |  | 2.4<br><sub>-,1,0,3,1</sub> |  | 0.6<br><sub>-,0,0,1,0</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.3 | 5.6 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 97% | 33.8<br><sub>34,36,36,40,29</sub> | 21.1<br><sub>24,28,20,17,8</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>5,5,6,4,3</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>3,2,3,3,0</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 0.5<br><sub>2,0,0,1,0</sub> |  | 1.1 | 0.9 | 2.5 | 30.6 |
| Michael Porter Jr. | 98% | 32.9<br><sub>33,31,31,30,31</sub> | 18.7<br><sub>13,15,24,12,11</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>2,5,6,11,10</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>1,1,3,3,4</sub> |  | 2.8<br><sub>3,3,4,0,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.4 | 1.9 | 28.0 |
| Jeremiah Fears | 99% | 31.8<br><sub>30,29,34,37,36</sub> | 14.8<br><sub>14,12,8,12,16</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>1,5,7,3,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.1<br><sub>5,5,5,2,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>2,1,0,2,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.2 | 0.5 | 2.6 | 24.2 |
| Jalen Green | 99% | 30.3<br><sub>30,29,34,32,34</sub> | 15.1<br><sub>21,18,23,15,16</sub> | 17.5 · –<br><sub>o 44% · u 56%</sub> | 4.0<br><sub>6,2,5,5,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 3.5<br><sub>4,6,4,5,5</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>0,3,2,3,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.4 | 2.1 | 22.6 |
| Saddiq Bey | 99% | 25.3<br><sub>23,24,23,17,26</sub> | 12.8<br><sub>5,15,16,8,13</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>3,5,3,2,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,1,2,0,1</sub> |  | 1.8<br><sub>1,2,2,1,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.2 | 0.9 | 18.8 |
| Derik Queen | 99% | 19.9<br><sub>24,18,16,24,16</sub> | 10.1<br><sub>14,6,4,8,2</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 6.4<br><sub>7,5,5,10,4</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>3,1,2,1,3</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.9 | 2.0 | 18.6 |
| Yves Missi | 99% | 19.8<br><sub>17,20,19,19,23</sub> | 5.8<br><sub>6,4,9,9,7</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>8,1,4,9,6</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>1,0,3,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.1 | 0.9 | 13.8 |
| Herbert Jones | 99% | 16.8<br><sub>18,29,22,9,12</sub> | 4.8<br><sub>0,9,3,0,3</sub> |  | 1.8<br><sub>1,3,0,0,1</sub> |  | 1.2<br><sub>1,0,0,1,2</sub> |  | 0.6<br><sub>0,1,1,0,1</sub> |  | 0.8 | 0.3 | 0.8 | 7.8 |
| Trendon Watford | 97% | 15.9<br><sub>16,15,13,-,20</sub> | 5.5<br><sub>4,6,4,-,12</sub> |  | 3.2<br><sub>4,3,1,-,3</sub> |  | 1.3<br><sub>2,1,0,-,0</sub> |  | 0.4<br><sub>0,2,1,-,2</sub> |  | 0.5 | 0.4 | 1.0 | 10.0 |
| Bryce McGowens | 88% | 15.3<br><sub>17,7,-,23,14</sub> | 6.2<br><sub>2,0,-,13,2</sub> |  | 1.8<br><sub>1,1,-,3,3</sub> |  | 1.1<br><sub>0,2,-,3,1</sub> |  | 0.6<br><sub>0,0,-,1,0</sub> |  | 0.6 | 0.2 | 0.5 | 9.1 |
| DeAndre Jordan | 35% | 9.4<br><sub>-,-,7,-,-</sub> | 2.3<br><sub>-,-,1,-,-</sub> |  | 3.7<br><sub>-,-,1,-,-</sub> |  | 0.6<br><sub>-,-,1,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 6.5 |
| Terance Mann | 52% | 7.9<br><sub>-,-,6,10,-</sub> | 2.3<br><sub>-,-,0,2,-</sub> |  | 1.0<br><sub>-,-,0,1,-</sub> |  | 0.7<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.0 |

</details>


### IND @ PHX
Out: Dillon Brooks (PHX), Mark Williams (PHX), Tyrese Haliburton (IND), Quenton Jackson (IND), Ben Sheppard (IND)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.5–112.2 | IND 45% | 2.20 / 1.83 | PHX -1.5 | 222.5 | PHX -3.5 covers 45%; o225.5 44% |
| Expected (weighted by chance each plays) | 110.5–113.4 | IND 43% | 2.32 / 1.76 | PHX -3.5 | 223.5 | PHX -3.5 covers 49%; o225.5 45% |
| if Ivica Zubac plays | 111.8–110.7 | IND 53% | 1.88 / 2.14 | PHX +1.5 | 222.5 | PHX -3.5 covers 38%; o225.5 43% |
| if Collin Gillespie plays | 109.8–114.1 | IND 38% | 2.62 / 1.62 | PHX -4.5 | 223.5 | PHX -3.5 covers 53%; o225.5 46% |
| if Miles Bridges plays | 109.7–114.8 | IND 36% | 2.77 / 1.57 | PHX -5.5 | 224.5 | PHX -3.5 covers 55%; o225.5 47% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ivica Zubac (IND) | Questionable | 55% | 28.2 | 13.7 | 11.0 | 2.1 | 0.0 | 0.5 | 0.6 | 1.8 | 26.8 | full tables below |
| Collin Gillespie (PHX) | Questionable | 55% | 28.0 | 12.8 | 4.0 | 4.2 | 2.3 | 1.2 | 0.2 | 1.5 | 20.9 | full tables below |
| Johnny Furphy (IND) | Questionable | 55% | 15.4 | 4.3 | 3.7 | 1.2 | 0.3 | 0.6 | 0.2 | 0.8 | 9.2 | small |
| Miles Bridges (PHX) | Questionable | 55% | 33.9 | 18.9 | 7.2 | 3.2 | 2.1 | 0.9 | 0.5 | 1.4 | 29.2 | full tables below |

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 98% | 35.1<br><sub>38,29,37,33,37</sub> | 17.1<br><sub>11,8,10,21,12</sub> | 13.5 · –<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>3,2,5,5,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 8.7<br><sub>10,6,9,10,9</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>3,0,2,3,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.2 | 3.3 | 29.1 |
| Pascal Siakam | 99% | 34.5<br><sub>30,23,36,36,36</sub> | 24.6<br><sub>19,14,18,24,22</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>5,2,1,5,5</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>3,2,3,3,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>2,1,1,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.4 | 2.4 | 34.5 |
| Aaron Nesmith | 96% | 33.4<br><sub>34,23,33,31,33</sub> | 16.7<br><sub>32,13,22,16,23</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>6,1,2,4,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>3,2,1,2,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>6,3,3,3,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.4 | 1.9 | 24.2 |
| Kelly Oubre Jr. | 98% | 32.1<br><sub>31,30,24,26,29</sub> | 15.4<br><sub>8,33,9,12,11</sub> |  | 4.6<br><sub>4,2,3,1,3</sub> |  | 1.7<br><sub>2,1,0,2,0</sub> |  | 1.8<br><sub>2,8,0,1,1</sub> |  | 1.1 | 0.7 | 1.6 | 21.8 |
| Obi Toppin | 98% | 22.9<br><sub>18,24,21,17,20</sub> | 11.4<br><sub>9,15,9,16,12</sub> |  | 4.5<br><sub>4,4,1,7,5</sub> |  | 2.1<br><sub>3,2,2,2,3</sub> |  | 1.6<br><sub>1,3,3,4,2</sub> |  | 0.7 | 0.2 | 1.3 | 17.9 |
| Blake Wesley | 67% | 20.4<br><sub>-,-,-,16,19</sub> | 6.5<br><sub>-,-,-,7,3</sub> |  | 2.8<br><sub>-,-,-,1,3</sub> |  | 3.2<br><sub>-,-,-,1,6</sub> |  | 0.6<br><sub>-,-,-,1,1</sub> |  | 1.0 | 0.3 | 1.4 | 12.5 |
| Jalen Slawson | 98% | 19.7<br><sub>14,21,27,13,16</sub> | 5.6<br><sub>5,5,8,0,6</sub> |  | 4.2<br><sub>2,7,9,2,2</sub> |  | 2.1<br><sub>0,4,4,1,2</sub> |  | 0.5<br><sub>1,1,1,0,2</sub> |  | 1.0 | 0.7 | 1.0 | 11.9 |
| T.J. McConnell | 40% | 19.6<br><sub>18,16,16,16,-</sub> | 9.9<br><sub>8,8,6,13,-</sub> |  | 2.8<br><sub>3,3,1,2,-</sub> |  | 5.4<br><sub>2,7,3,6,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 1.2 | 0.2 | 1.6 | 18.1 |
| Braden Smith | 40% | 17.9<br><sub>9,-,6,-,-</sub> | 5.4<br><sub>2,-,0,-,-</sub> |  | 2.2<br><sub>3,-,1,-,-</sub> |  | 3.6<br><sub>1,-,1,-,-</sub> |  | 0.5<br><sub>0,-,0,-,-</sub> |  | 0.9 | 0.3 | 1.2 | 11.2 |
| Jay Huff | 72% | 17.1<br><sub>2,10,10,-,10</sub> | 7.5<br><sub>0,5,0,-,0</sub> |  | 3.4<br><sub>0,3,1,-,2</sub> |  | 1.1<br><sub>0,0,1,-,0</sub> |  | 0.9<br><sub>0,0,0,-,0</sub> |  | 0.4 | 1.0 | 0.8 | 11.9 |
| Kobe Brown | 52% | 16.4<br><sub>-,-,1,-,-</sub> | 5.8<br><sub>-,-,2,-,-</sub> |  | 3.0<br><sub>-,-,1,-,-</sub> |  | 1.4<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.2 | 0.9 | 10.2 |
| Jarace Walker | 52% | 16.1<br><sub>-,10,1,-,-</sub> | 6.7<br><sub>-,6,0,-,-</sub> |  | 3.7<br><sub>-,2,0,-,-</sub> |  | 1.6<br><sub>-,2,0,-,-</sub> |  | 0.7<br><sub>-,0,0,-,-</sub> |  | 0.5 | 0.2 | 1.0 | 11.9 |
| Larry Nance Jr. | 80% | 14.3<br><sub>10,10,-,16,5</sub> | 4.7<br><sub>0,2,-,7,7</sub> |  | 3.0<br><sub>0,1,-,3,1</sub> |  | 0.9<br><sub>2,1,-,2,0</sub> |  | 0.5<br><sub>0,0,-,1,1</sub> |  | 0.7 | 0.2 | 0.6 | 8.6 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 37.2<br><sub>33,36,36,39,37</sub> | 31.8<br><sub>33,40,34,35,40</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>1,4,7,9,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 6.2<br><sub>2,4,6,5,7</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.3<br><sub>4,2,6,1,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.3 | 3.3 | 41.8 |
| Dejounte Murray | 99% | 31.5<br><sub>18,25,27,32,31</sub> | 18.1<br><sub>11,7,9,15,18</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>2,4,4,3,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 5.4<br><sub>1,1,3,5,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>1,1,1,1,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.4 | 0.3 | 2.7 | 28.7 |
| Oso Ighodaro | 99% | 28.6<br><sub>21,25,16,25,23</sub> | 7.7<br><sub>4,4,2,6,4</sub> |  | 7.1<br><sub>7,4,3,7,9</sub> |  | 3.5<br><sub>2,5,0,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.5 | 18.3 |
| Jordan Goodwin | 99% | 28.5<br><sub>17,30,24,20,24</sub> | 11.3<br><sub>0,6,6,12,9</sub> |  | 5.8<br><sub>3,8,3,2,6</sub> |  | 3.3<br><sub>3,7,1,2,2</sub> |  | 1.8<br><sub>0,2,0,4,2</sub> |  | 1.5 | 0.3 | 0.9 | 20.4 |
| Khaman Maluach | 99% | 27.0<br><sub>24,21,31,22,23</sub> | 10.2<br><sub>12,15,14,4,2</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 9.2<br><sub>10,7,12,6,7</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>3,0,1,1,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.5 | 1.5 | 20.6 |
| Ryan Dunn | 99% | 26.3<br><sub>24,16,24,20,18</sub> | 7.0<br><sub>4,2,5,2,4</sub> | 4.5 · –<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>3,4,7,6,1</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>0,2,1,2,0</sub> |  | 0.8<br><sub>0,0,1,0,0</sub> |  | 1.0 | 0.6 | 0.8 | 14.4 |
| Luke Kennard | 99% | 23.5<br><sub>-,-,-,14,18</sub> | 9.3<br><sub>-,-,-,2,12</sub> |  | 2.6<br><sub>-,-,-,2,2</sub> |  | 2.1<br><sub>-,-,-,0,2</sub> |  | 1.4<br><sub>-,-,-,0,2</sub> |  | 0.7 | 0.1 | 0.7 | 14.1 |
| Rasheer Fleming | 88% | 20.4<br><sub>3,2,18,14,13</sub> | 7.2<br><sub>0,0,7,5,1</sub> |  | 3.9<br><sub>0,0,4,4,5</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 0.9<br><sub>0,0,1,1,0</sub> |  | 0.7 | 0.6 | 0.8 | 11.8 |
| Jamaree Bouyea | 88% | 19.8<br><sub>3,23,21,16,15</sub> | 8.1<br><sub>0,6,10,5,6</sub> |  | 2.5<br><sub>1,5,1,0,1</sub> |  | 3.2<br><sub>2,4,5,0,4</sub> |  | 0.4<br><sub>0,0,1,1,0</sub> |  | 0.8 | 0.4 | 0.9 | 13.8 |
| Drew Timme | 80% | 11.8<br><sub>3,-,-,-,-</sub> | 4.1<br><sub>0,-,-,-,-</sub> |  | 2.2<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 7.2 |
| Pat Spencer | 48% | 9.5<br><sub>-,2,-,-,-</sub> | 3.2<br><sub>-,0,-,-,-</sub> |  | 1.3<br><sub>-,1,-,-,-</sub> |  | 1.5<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 6.0 |
| Duop Reath | 47% | 8.7<br><sub>-,2,-,-,-</sub> | 3.3<br><sub>-,0,-,-,-</sub> |  | 1.9<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 5.5 |

</details>

<details><summary>if Ivica Zubac plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard (IND) | 98% | 34.5<br><sub>38,29,37,33,37</sub> | 15.6<br><sub>11,8,10,21,12</sub> | 13.5 · –<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>3,2,5,5,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 8.6<br><sub>10,6,9,10,9</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>3,0,2,3,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.2 | 2.9 | 27.4 |
| Pascal Siakam (IND) | 99% | 33.4<br><sub>30,23,36,36,36</sub> | 22.6<br><sub>19,14,18,24,22</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>5,2,1,5,5</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>3,2,3,3,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>2,1,1,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.4 | 2.1 | 32.0 |
| Aaron Nesmith (IND) | 96% | 32.4<br><sub>34,23,33,31,33</sub> | 15.4<br><sub>32,13,22,16,23</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>6,1,2,4,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>3,2,1,2,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>6,3,3,3,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.4 | 1.7 | 22.5 |
| Kelly Oubre Jr. (IND) | 98% | 29.8<br><sub>31,30,24,26,29</sub> | 14.3<br><sub>8,33,9,12,11</sub> |  | 4.1<br><sub>4,2,3,1,3</sub> |  | 1.6<br><sub>2,1,0,2,0</sub> |  | 1.7<br><sub>2,8,0,1,1</sub> |  | 1.1 | 0.7 | 1.3 | 19.9 |
| Ivica Zubac (IND) | 100% | 28.2<br><sub>36,24,28,29,25</sub> | 13.7<br><sub>28,7,16,16,8</sub> | 13.5 · – | 11.0<br><sub>16,8,10,13,9</sub> | 10.5 | 2.1<br><sub>3,2,2,1,0</sub> | 2.5 | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.6 | 1.8 | 26.8 |
| Obi Toppin (IND) | 98% | 21.2<br><sub>18,24,21,17,20</sub> | 10.9<br><sub>9,15,9,16,12</sub> |  | 4.2<br><sub>4,4,1,7,5</sub> |  | 1.9<br><sub>3,2,2,2,3</sub> |  | 1.4<br><sub>1,3,3,4,2</sub> |  | 0.7 | 0.2 | 1.2 | 17.0 |
| Blake Wesley (IND) | 67% | 17.1<br><sub>-,-,-,16,19</sub> | 5.3<br><sub>-,-,-,7,3</sub> |  | 2.2<br><sub>-,-,-,1,3</sub> |  | 2.7<br><sub>-,-,-,1,6</sub> |  | 0.5<br><sub>-,-,-,1,1</sub> |  | 0.8 | 0.2 | 1.2 | 10.2 |
| Jalen Slawson (IND) | 98% | 16.7<br><sub>14,21,27,13,16</sub> | 4.7<br><sub>5,5,8,0,6</sub> |  | 3.6<br><sub>2,7,9,2,2</sub> |  | 1.7<br><sub>0,4,4,1,2</sub> |  | 0.4<br><sub>1,1,1,0,2</sub> |  | 0.8 | 0.6 | 0.9 | 10.0 |
| T.J. McConnell (IND) | 40% | 16.0<br><sub>18,16,16,16,-</sub> | 8.0<br><sub>8,8,6,13,-</sub> |  | 2.1<br><sub>3,3,1,2,-</sub> |  | 4.7<br><sub>2,7,3,6,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.9 | 0.2 | 1.3 | 14.8 |
| Braden Smith (IND) | 40% | 13.7<br><sub>9,-,6,-,-</sub> | 4.0<br><sub>2,-,0,-,-</sub> |  | 1.6<br><sub>3,-,1,-,-</sub> |  | 2.9<br><sub>1,-,1,-,-</sub> |  | 0.3<br><sub>0,-,0,-,-</sub> |  | 0.7 | 0.2 | 1.0 | 8.5 |
| Kobe Brown (IND) | 52% | 13.0<br><sub>-,-,1,-,-</sub> | 4.4<br><sub>-,-,2,-,-</sub> |  | 2.4<br><sub>-,-,1,-,-</sub> |  | 1.1<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.1 | 0.7 | 7.9 |
| Jay Huff (IND) | 72% | 13.0<br><sub>2,10,10,-,10</sub> | 5.7<br><sub>0,5,0,-,0</sub> |  | 2.5<br><sub>0,3,1,-,2</sub> |  | 0.8<br><sub>0,0,1,-,0</sub> |  | 0.6<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.7 | 0.6 | 9.1 |
| Jarace Walker (IND) | 52% | 12.7<br><sub>-,10,1,-,-</sub> | 5.0<br><sub>-,6,0,-,-</sub> |  | 2.8<br><sub>-,2,0,-,-</sub> |  | 1.3<br><sub>-,2,0,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 0.5 | 0.2 | 0.8 | 9.2 |
| Larry Nance Jr. (IND) | 80% | 12.1<br><sub>10,10,-,16,5</sub> | 4.1<br><sub>0,2,-,7,7</sub> |  | 2.5<br><sub>0,1,-,3,1</sub> |  | 0.8<br><sub>2,1,-,2,0</sub> |  | 0.4<br><sub>0,0,-,1,1</sub> |  | 0.6 | 0.2 | 0.5 | 7.3 |
| Devin Booker (PHX) | 99% | 37.2<br><sub>33,36,36,39,37</sub> | 31.4<br><sub>33,40,34,35,40</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>1,4,7,9,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 6.1<br><sub>2,4,6,5,7</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.3<br><sub>4,2,6,1,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.3 | 3.3 | 41.4 |
| Dejounte Murray (PHX) | 99% | 31.4<br><sub>18,25,27,32,31</sub> | 17.9<br><sub>11,7,9,15,18</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>2,4,4,3,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 5.4<br><sub>1,1,3,5,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>1,1,1,1,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.4 | 0.3 | 2.7 | 28.5 |
| Oso Ighodaro (PHX) | 99% | 28.6<br><sub>21,25,16,25,23</sub> | 7.7<br><sub>4,4,2,6,4</sub> |  | 7.1<br><sub>7,4,3,7,9</sub> |  | 3.5<br><sub>2,5,0,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.5 | 18.3 |
| Jordan Goodwin (PHX) | 99% | 28.5<br><sub>17,30,24,20,24</sub> | 11.2<br><sub>0,6,6,12,9</sub> |  | 5.9<br><sub>3,8,3,2,6</sub> |  | 3.3<br><sub>3,7,1,2,2</sub> |  | 1.8<br><sub>0,2,0,4,2</sub> |  | 1.5 | 0.3 | 0.9 | 20.4 |
| Khaman Maluach (PHX) | 99% | 27.1<br><sub>24,21,31,22,23</sub> | 10.2<br><sub>12,15,14,4,2</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 9.2<br><sub>10,7,12,6,7</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>3,0,1,1,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.5 | 1.5 | 20.5 |
| Ryan Dunn (PHX) | 99% | 26.4<br><sub>24,16,24,20,18</sub> | 6.9<br><sub>4,2,5,2,4</sub> | 4.5 · –<br><sub>o 51% · u 49%</sub> | 5.9<br><sub>3,4,7,6,1</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>0,2,1,2,0</sub> |  | 0.8<br><sub>0,0,1,0,0</sub> |  | 1.0 | 0.6 | 0.8 | 14.4 |
| Luke Kennard (PHX) | 99% | 23.4<br><sub>-,-,-,14,18</sub> | 9.2<br><sub>-,-,-,2,12</sub> |  | 2.6<br><sub>-,-,-,2,2</sub> |  | 2.1<br><sub>-,-,-,0,2</sub> |  | 1.3<br><sub>-,-,-,0,2</sub> |  | 0.7 | 0.1 | 0.7 | 14.0 |
| Rasheer Fleming (PHX) | 88% | 20.3<br><sub>3,2,18,14,13</sub> | 7.2<br><sub>0,0,7,5,1</sub> |  | 3.9<br><sub>0,0,4,4,5</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 0.9<br><sub>0,0,1,1,0</sub> |  | 0.7 | 0.6 | 0.8 | 11.8 |
| Jamaree Bouyea (PHX) | 88% | 19.7<br><sub>3,23,21,16,15</sub> | 7.9<br><sub>0,6,10,5,6</sub> |  | 2.5<br><sub>1,5,1,0,1</sub> |  | 3.2<br><sub>2,4,5,0,4</sub> |  | 0.4<br><sub>0,0,1,1,0</sub> |  | 0.9 | 0.4 | 0.9 | 13.6 |
| Drew Timme (PHX) | 80% | 11.9<br><sub>3,-,-,-,-</sub> | 4.1<br><sub>0,-,-,-,-</sub> |  | 2.2<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 7.3 |
| Pat Spencer (PHX) | 48% | 9.6<br><sub>-,2,-,-,-</sub> | 3.2<br><sub>-,0,-,-,-</sub> |  | 1.3<br><sub>-,1,-,-,-</sub> |  | 1.5<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 6.0 |
| Duop Reath (PHX) | 47% | 8.8<br><sub>-,2,-,-,-</sub> | 3.3<br><sub>-,0,-,-,-</sub> |  | 1.9<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 5.6 |

</details>

<details><summary>if Miles Bridges plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard (IND) | 98% | 35.2<br><sub>38,29,37,33,37</sub> | 16.9<br><sub>11,8,10,21,12</sub> | 13.5 · –<br><sub>o 54% · u 46%</sub> | 3.4<br><sub>3,2,5,5,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 8.7<br><sub>10,6,9,10,9</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>3,0,2,3,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.2 | 3.3 | 28.9 |
| Pascal Siakam (IND) | 99% | 34.5<br><sub>30,23,36,36,36</sub> | 24.4<br><sub>19,14,18,24,22</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>5,2,1,5,5</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>3,2,3,3,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>2,1,1,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.4 | 2.4 | 34.2 |
| Aaron Nesmith (IND) | 96% | 33.3<br><sub>34,23,33,31,33</sub> | 16.6<br><sub>32,13,22,16,23</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>6,1,2,4,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>3,2,1,2,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>6,3,3,3,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.4 | 1.9 | 24.2 |
| Kelly Oubre Jr. (IND) | 98% | 32.1<br><sub>31,30,24,26,29</sub> | 15.3<br><sub>8,33,9,12,11</sub> |  | 4.6<br><sub>4,2,3,1,3</sub> |  | 1.8<br><sub>2,1,0,2,0</sub> |  | 1.8<br><sub>2,8,0,1,1</sub> |  | 1.1 | 0.7 | 1.6 | 21.7 |
| Obi Toppin (IND) | 98% | 22.8<br><sub>18,24,21,17,20</sub> | 11.3<br><sub>9,15,9,16,12</sub> |  | 4.5<br><sub>4,4,1,7,5</sub> |  | 2.1<br><sub>3,2,2,2,3</sub> |  | 1.5<br><sub>1,3,3,4,2</sub> |  | 0.7 | 0.2 | 1.3 | 17.8 |
| Blake Wesley (IND) | 67% | 20.5<br><sub>-,-,-,16,19</sub> | 6.5<br><sub>-,-,-,7,3</sub> |  | 2.8<br><sub>-,-,-,1,3</sub> |  | 3.2<br><sub>-,-,-,1,6</sub> |  | 0.6<br><sub>-,-,-,1,1</sub> |  | 1.0 | 0.3 | 1.4 | 12.5 |
| T.J. McConnell (IND) | 40% | 19.7<br><sub>18,16,16,16,-</sub> | 10.0<br><sub>8,8,6,13,-</sub> |  | 2.7<br><sub>3,3,1,2,-</sub> |  | 5.4<br><sub>2,7,3,6,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 1.2 | 0.2 | 1.6 | 18.1 |
| Jalen Slawson (IND) | 98% | 19.7<br><sub>14,21,27,13,16</sub> | 5.6<br><sub>5,5,8,0,6</sub> |  | 4.2<br><sub>2,7,9,2,2</sub> |  | 2.2<br><sub>0,4,4,1,2</sub> |  | 0.5<br><sub>1,1,1,0,2</sub> |  | 1.0 | 0.7 | 1.0 | 11.9 |
| Braden Smith (IND) | 40% | 17.8<br><sub>9,-,6,-,-</sub> | 5.2<br><sub>2,-,0,-,-</sub> |  | 2.2<br><sub>3,-,1,-,-</sub> |  | 3.5<br><sub>1,-,1,-,-</sub> |  | 0.5<br><sub>0,-,0,-,-</sub> |  | 0.9 | 0.3 | 1.2 | 10.9 |
| Jay Huff (IND) | 72% | 17.1<br><sub>2,10,10,-,10</sub> | 7.5<br><sub>0,5,0,-,0</sub> |  | 3.4<br><sub>0,3,1,-,2</sub> |  | 1.1<br><sub>0,0,1,-,0</sub> |  | 0.9<br><sub>0,0,0,-,0</sub> |  | 0.4 | 0.9 | 0.8 | 11.9 |
| Kobe Brown (IND) | 52% | 16.5<br><sub>-,-,1,-,-</sub> | 5.9<br><sub>-,-,2,-,-</sub> |  | 3.1<br><sub>-,-,1,-,-</sub> |  | 1.4<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.2 | 0.9 | 10.3 |
| Jarace Walker (IND) | 52% | 16.2<br><sub>-,10,1,-,-</sub> | 6.6<br><sub>-,6,0,-,-</sub> |  | 3.6<br><sub>-,2,0,-,-</sub> |  | 1.6<br><sub>-,2,0,-,-</sub> |  | 0.7<br><sub>-,0,0,-,-</sub> |  | 0.6 | 0.2 | 1.0 | 11.9 |
| Larry Nance Jr. (IND) | 80% | 14.2<br><sub>10,10,-,16,5</sub> | 4.7<br><sub>0,2,-,7,7</sub> |  | 2.9<br><sub>0,1,-,3,1</sub> |  | 0.9<br><sub>2,1,-,2,0</sub> |  | 0.5<br><sub>0,0,-,1,1</sub> |  | 0.7 | 0.2 | 0.6 | 8.6 |
| Devin Booker (PHX) | 99% | 37.5<br><sub>33,36,36,39,37</sub> | 32.0<br><sub>33,40,34,35,40</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>1,4,7,9,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 6.2<br><sub>2,4,6,5,7</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.4<br><sub>4,2,6,1,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.3 | 3.1 | 42.1 |
| Miles Bridges (PHX) | 100% | 33.9<br><sub>33,25,34,38,38</sub> | 18.9<br><sub>19,12,26,19,23</sub> | 16.5 · – | 7.2<br><sub>8,5,5,6,4</sub> | 6.5 | 3.2<br><sub>2,3,2,1,1</sub> | 2.5 | 2.1<br><sub>2,3,3,2,3</sub> | 1.5 | 0.9 | 0.5 | 1.4 | 29.2 |
| Dejounte Murray (PHX) | 99% | 30.5<br><sub>18,25,27,32,31</sub> | 16.5<br><sub>11,7,9,15,18</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>2,4,4,3,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 5.0<br><sub>1,1,3,5,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>1,1,1,1,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.4 | 0.3 | 2.5 | 26.5 |
| Jordan Goodwin (PHX) | 99% | 24.9<br><sub>17,30,24,20,24</sub> | 9.3<br><sub>0,6,6,12,9</sub> |  | 5.1<br><sub>3,8,3,2,6</sub> |  | 2.8<br><sub>3,7,1,2,2</sub> |  | 1.4<br><sub>0,2,0,4,2</sub> |  | 1.3 | 0.3 | 0.9 | 17.2 |
| Oso Ighodaro (PHX) | 99% | 24.8<br><sub>21,25,16,25,23</sub> | 6.3<br><sub>4,4,2,6,4</sub> |  | 6.3<br><sub>7,4,3,7,9</sub> |  | 3.0<br><sub>2,5,0,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.0 | 1.2 | 15.5 |
| Khaman Maluach (PHX) | 99% | 24.4<br><sub>24,21,31,22,23</sub> | 8.9<br><sub>12,15,14,4,2</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 8.2<br><sub>10,7,12,6,7</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.0<br><sub>3,0,1,1,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.4 | 1.3 | 18.1 |
| Ryan Dunn (PHX) | 99% | 21.3<br><sub>24,16,24,20,18</sub> | 5.2<br><sub>4,2,5,2,4</sub> | 4.5 · –<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>3,4,7,6,1</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>0,2,1,2,0</sub> |  | 0.5<br><sub>0,0,1,0,0</sub> |  | 0.8 | 0.5 | 0.6 | 11.4 |
| Luke Kennard (PHX) | 99% | 19.4<br><sub>-,-,-,14,18</sub> | 7.3<br><sub>-,-,-,2,12</sub> |  | 2.1<br><sub>-,-,-,2,2</sub> |  | 1.7<br><sub>-,-,-,0,2</sub> |  | 1.0<br><sub>-,-,-,0,2</sub> |  | 0.6 | 0.1 | 0.6 | 11.1 |
| Jamaree Bouyea (PHX) | 88% | 16.1<br><sub>3,23,21,16,15</sub> | 6.3<br><sub>0,6,10,5,6</sub> |  | 2.0<br><sub>1,5,1,0,1</sub> |  | 2.6<br><sub>2,4,5,0,4</sub> |  | 0.3<br><sub>0,0,1,1,0</sub> |  | 0.7 | 0.3 | 0.8 | 11.0 |
| Rasheer Fleming (PHX) | 88% | 14.4<br><sub>3,2,18,14,13</sub> | 5.0<br><sub>0,0,7,5,1</sub> |  | 2.8<br><sub>0,0,4,4,5</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>0,0,1,1,0</sub> |  | 0.5 | 0.5 | 0.6 | 8.3 |
| Pat Spencer (PHX) | 48% | 7.6<br><sub>-,2,-,-,-</sub> | 2.6<br><sub>-,0,-,-,-</sub> |  | 1.0<br><sub>-,1,-,-,-</sub> |  | 1.2<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 4.8 |
| Drew Timme (PHX) | 80% | 7.4<br><sub>3,-,-,-,-</sub> | 2.6<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.6 |
| Duop Reath (PHX) | 47% | 6.9<br><sub>-,2,-,-,-</sub> | 2.7<br><sub>-,0,-,-,-</sub> |  | 1.6<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.6 |

</details>

<details><summary>if Collin Gillespie plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard (IND) | 98% | 35.2<br><sub>38,29,37,33,37</sub> | 16.9<br><sub>11,8,10,21,12</sub> | 13.5 · –<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>3,2,5,5,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 8.7<br><sub>10,6,9,10,9</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>3,0,2,3,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.2 | 3.3 | 28.9 |
| Pascal Siakam (IND) | 99% | 34.5<br><sub>30,23,36,36,36</sub> | 24.4<br><sub>19,14,18,24,22</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>5,2,1,5,5</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>3,2,3,3,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>2,1,1,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.4 | 2.4 | 34.2 |
| Aaron Nesmith (IND) | 96% | 33.3<br><sub>34,23,33,31,33</sub> | 16.6<br><sub>32,13,22,16,23</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>6,1,2,4,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>3,2,1,2,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>6,3,3,3,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.4 | 1.9 | 24.1 |
| Kelly Oubre Jr. (IND) | 98% | 32.0<br><sub>31,30,24,26,29</sub> | 15.3<br><sub>8,33,9,12,11</sub> |  | 4.6<br><sub>4,2,3,1,3</sub> |  | 1.8<br><sub>2,1,0,2,0</sub> |  | 1.8<br><sub>2,8,0,1,1</sub> |  | 1.1 | 0.7 | 1.6 | 21.6 |
| Obi Toppin (IND) | 98% | 22.8<br><sub>18,24,21,17,20</sub> | 11.3<br><sub>9,15,9,16,12</sub> |  | 4.5<br><sub>4,4,1,7,5</sub> |  | 2.0<br><sub>3,2,2,2,3</sub> |  | 1.5<br><sub>1,3,3,4,2</sub> |  | 0.7 | 0.2 | 1.3 | 17.9 |
| Blake Wesley (IND) | 67% | 20.5<br><sub>-,-,-,16,19</sub> | 6.5<br><sub>-,-,-,7,3</sub> |  | 2.8<br><sub>-,-,-,1,3</sub> |  | 3.2<br><sub>-,-,-,1,6</sub> |  | 0.6<br><sub>-,-,-,1,1</sub> |  | 1.0 | 0.3 | 1.4 | 12.5 |
| Jalen Slawson (IND) | 98% | 19.7<br><sub>14,21,27,13,16</sub> | 5.6<br><sub>5,5,8,0,6</sub> |  | 4.2<br><sub>2,7,9,2,2</sub> |  | 2.2<br><sub>0,4,4,1,2</sub> |  | 0.5<br><sub>1,1,1,0,2</sub> |  | 1.0 | 0.7 | 1.0 | 12.0 |
| T.J. McConnell (IND) | 40% | 19.6<br><sub>18,16,16,16,-</sub> | 9.9<br><sub>8,8,6,13,-</sub> |  | 2.7<br><sub>3,3,1,2,-</sub> |  | 5.3<br><sub>2,7,3,6,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 1.2 | 0.2 | 1.6 | 17.9 |
| Braden Smith (IND) | 40% | 17.8<br><sub>9,-,6,-,-</sub> | 5.3<br><sub>2,-,0,-,-</sub> |  | 2.2<br><sub>3,-,1,-,-</sub> |  | 3.5<br><sub>1,-,1,-,-</sub> |  | 0.5<br><sub>0,-,0,-,-</sub> |  | 0.9 | 0.3 | 1.2 | 11.0 |
| Jay Huff (IND) | 72% | 17.2<br><sub>2,10,10,-,10</sub> | 7.5<br><sub>0,5,0,-,0</sub> |  | 3.4<br><sub>0,3,1,-,2</sub> |  | 1.1<br><sub>0,0,1,-,0</sub> |  | 0.9<br><sub>0,0,0,-,0</sub> |  | 0.4 | 0.9 | 0.8 | 11.9 |
| Kobe Brown (IND) | 52% | 16.5<br><sub>-,-,1,-,-</sub> | 5.8<br><sub>-,-,2,-,-</sub> |  | 3.1<br><sub>-,-,1,-,-</sub> |  | 1.4<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.2 | 0.9 | 10.3 |
| Jarace Walker (IND) | 52% | 16.2<br><sub>-,10,1,-,-</sub> | 6.6<br><sub>-,6,0,-,-</sub> |  | 3.6<br><sub>-,2,0,-,-</sub> |  | 1.6<br><sub>-,2,0,-,-</sub> |  | 0.7<br><sub>-,0,0,-,-</sub> |  | 0.6 | 0.2 | 1.0 | 11.9 |
| Larry Nance Jr. (IND) | 80% | 14.2<br><sub>10,10,-,16,5</sub> | 4.7<br><sub>0,2,-,7,7</sub> |  | 3.0<br><sub>0,1,-,3,1</sub> |  | 0.9<br><sub>2,1,-,2,0</sub> |  | 0.5<br><sub>0,0,-,1,1</sub> |  | 0.7 | 0.2 | 0.6 | 8.5 |
| Devin Booker (PHX) | 99% | 37.2<br><sub>33,36,36,39,37</sub> | 32.0<br><sub>33,40,34,35,40</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>1,4,7,9,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 6.1<br><sub>2,4,6,5,7</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.3<br><sub>4,2,6,1,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.3 | 3.0 | 42.0 |
| Dejounte Murray (PHX) | 99% | 30.3<br><sub>18,25,27,32,31</sub> | 17.0<br><sub>11,7,9,15,18</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>2,4,4,3,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 4.9<br><sub>1,1,3,5,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>1,1,1,1,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.4 | 0.3 | 2.5 | 26.9 |
| Collin Gillespie (PHX) | 100% | 28.0<br><sub>32,-,-,-,-</sub> | 12.8<br><sub>25,-,-,-,-</sub> | 10.5 · – | 4.0<br><sub>4,-,-,-,-</sub> |  | 4.2<br><sub>4,-,-,-,-</sub> | 3.5 | 2.3<br><sub>7,-,-,-,-</sub> | 2.5 | 1.2 | 0.2 | 1.5 | 20.9 |
| Oso Ighodaro (PHX) | 99% | 25.2<br><sub>21,25,16,25,23</sub> | 6.7<br><sub>4,4,2,6,4</sub> |  | 6.4<br><sub>7,4,3,7,9</sub> |  | 2.9<br><sub>2,5,0,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.0 | 1.3 | 16.0 |
| Khaman Maluach (PHX) | 99% | 24.6<br><sub>24,21,31,22,23</sub> | 9.4<br><sub>12,15,14,4,2</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 8.3<br><sub>10,7,12,6,7</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.0<br><sub>3,0,1,1,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.4 | 1.3 | 18.7 |
| Jordan Goodwin (PHX) | 99% | 24.3<br><sub>17,30,24,20,24</sub> | 9.4<br><sub>0,6,6,12,9</sub> |  | 5.0<br><sub>3,8,3,2,6</sub> |  | 2.6<br><sub>3,7,1,2,2</sub> |  | 1.4<br><sub>0,2,0,4,2</sub> |  | 1.2 | 0.3 | 0.8 | 17.1 |
| Ryan Dunn (PHX) | 99% | 22.4<br><sub>24,16,24,20,18</sub> | 5.7<br><sub>4,2,5,2,4</sub> | 4.5 · –<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>3,4,7,6,1</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>0,2,1,2,0</sub> |  | 0.6<br><sub>0,0,1,0,0</sub> |  | 0.9 | 0.5 | 0.7 | 12.2 |
| Luke Kennard (PHX) | 99% | 18.6<br><sub>-,-,-,14,18</sub> | 7.2<br><sub>-,-,-,2,12</sub> |  | 2.1<br><sub>-,-,-,2,2</sub> |  | 1.6<br><sub>-,-,-,0,2</sub> |  | 1.0<br><sub>-,-,-,0,2</sub> |  | 0.6 | 0.1 | 0.6 | 10.9 |
| Rasheer Fleming (PHX) | 88% | 15.8<br><sub>3,2,18,14,13</sub> | 5.5<br><sub>0,0,7,5,1</sub> |  | 3.0<br><sub>0,0,4,4,5</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.7<br><sub>0,0,1,1,0</sub> |  | 0.5 | 0.5 | 0.7 | 9.1 |
| Jamaree Bouyea (PHX) | 88% | 14.8<br><sub>3,23,21,16,15</sub> | 5.9<br><sub>0,6,10,5,6</sub> |  | 1.9<br><sub>1,5,1,0,1</sub> |  | 2.3<br><sub>2,4,5,0,4</sub> |  | 0.3<br><sub>0,0,1,1,0</sub> |  | 0.6 | 0.3 | 0.8 | 10.1 |
| Drew Timme (PHX) | 80% | 8.6<br><sub>3,-,-,-,-</sub> | 3.2<br><sub>0,-,-,-,-</sub> |  | 1.6<br><sub>0,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.5 |
| Duop Reath (PHX) | 47% | 7.2<br><sub>-,2,-,-,-</sub> | 2.9<br><sub>-,0,-,-,-</sub> |  | 1.6<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.8 |
| Pat Spencer (PHX) | 48% | 7.1<br><sub>-,2,-,-,-</sub> | 2.5<br><sub>-,0,-,-,-</sub> |  | 1.0<br><sub>-,1,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.7 |

</details>


### DEN @ LAL
Out: Trevon Brazile (DEN), Cam Whitmore (DEN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rui Hachimura 3PM under 1.5 | DEN @ LAL | draftkings | 2.41 | 2.40 | 1.93 | 51.8% | 38.8% | 41.7% | +0.5% | +24.8% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.5–117.8 | DEN 33% | 3.04 / 1.49 | LAL -6.5 | 229.5 | LAL -4.5 covers 55%; o232.5 43% |
| Expected (weighted by chance each plays) | 111.5–117.9 | DEN 33% | 3.07 / 1.48 | LAL -6.5 | 229.5 | LAL -4.5 covers 56%; o232.5 43% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Adou Thiero (LAL) | Questionable | 55% | 6.6 | 2.3 | 1.4 | 0.5 | 0.0 | 0.3 | 0.3 | 0.4 | 4.1 | small |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 32.6<br><sub>32,33,39,39,26</sub> | 20.1<br><sub>31,20,33,29,15</sub> | 24.5 · –<br><sub>o 44% · u 56%</sub> | 3.7<br><sub>5,2,5,7,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 5.8<br><sub>4,2,10,10,5</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 2.4<br><sub>5,2,4,3,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.6 | 2.3 | 29.6 |
| Nikola Jokic | 99% | 32.6<br><sub>30,34,39,37,29</sub> | 20.8<br><sub>19,30,29,18,13</sub> | 23.5 · –<br><sub>o 46% · u 54%</sub> | 9.3<br><sub>5,5,11,4,8</sub> | 10.5<br><sub>o 45% · u 55%</sub> | 8.3<br><sub>10,6,9,7,12</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 1.2<br><sub>0,1,2,1,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.5 | 0.6 | 3.5 | 38.4 |
| Christian Braun | 99% | 27.6<br><sub>29,32,33,33,19</sub> | 9.9<br><sub>19,9,6,9,4</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>2,7,3,5,4</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 2.3<br><sub>2,1,3,4,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0<br><sub>3,1,0,2,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.3 | 1.0 | 15.9 |
| Rui Hachimura | 99% | 26.1<br><sub>-,-,-,33,22</sub> | 11.5<br><sub>-,-,-,9,23</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>-,-,-,6,4</sub> | 5.5<br><sub>o 40% · u 60%</sub> | 1.2<br><sub>-,-,-,0,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.6<br><sub>-,-,-,1,4</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.7 | 0.3 | 1.0 | 17.3 |
| Cameron Johnson | 99% | 24.9<br><sub>23,26,27,29,20</sub> | 10.4<br><sub>13,9,8,14,12</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>5,3,3,5,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>8,2,1,0,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.6<br><sub>2,1,2,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.2 | 0.9 | 15.4 |
| Derrick Jones Jr. | 99% | 20.5<br><sub>-,-,-,21,18</sub> | 7.5<br><sub>-,-,-,12,9</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>-,-,-,3,11</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>-,-,-,1,0</sub> |  | 0.8<br><sub>-,-,-,2,1</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.8 | 0.6 | 0.9 | 11.8 |
| DeMar DeRozan | 98% | 17.8<br><sub>21,22,21,13,17</sub> | 8.7<br><sub>9,17,12,4,9</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>1,4,4,4,4</sub> |  | 2.2<br><sub>4,1,4,1,2</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.6 | 0.2 | 1.0 | 12.8 |
| Kris Dunn | 99% | 17.2<br><sub>-,-,-,16,20</sub> | 4.4<br><sub>-,-,-,5,4</sub> |  | 2.5<br><sub>-,-,-,1,3</sub> |  | 2.7<br><sub>-,-,-,2,7</sub> |  | 0.4<br><sub>-,-,-,1,1</sub> |  | 1.3 | 0.2 | 1.0 | 9.6 |
| Marvin Bagley III | 99% | 14.0<br><sub>15,14,20,11,19</sub> | 7.0<br><sub>8,10,6,6,13</sub> |  | 3.8<br><sub>2,1,5,2,6</sub> |  | 0.6<br><sub>0,2,0,0,1</sub> |  | 0.3<br><sub>0,2,0,0,0</sub> |  | 0.4 | 0.4 | 0.7 | 11.3 |
| Julian Strawther | 93% | 13.9<br><sub>16,16,22,9,17</sub> | 6.6<br><sub>17,10,10,0,13</sub> |  | 1.8<br><sub>5,1,1,2,3</sub> |  | 1.2<br><sub>1,4,2,1,1</sub> |  | 0.8<br><sub>2,0,2,0,1</sub> |  | 0.4 | 0.1 | 0.8 | 9.7 |
| Spencer Jones | 80% | 10.9<br><sub>-,-,-,-,9</sub> | 2.6<br><sub>-,-,-,-,6</sub> |  | 1.4<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,2</sub> |  | 0.2 | 0.2 | 0.5 | 4.5 |
| Ryan Nembhard | 76% | 9.0<br><sub>16,15,9,-,9</sub> | 2.8<br><sub>5,5,0,-,2</sub> |  | 0.9<br><sub>0,2,2,-,0</sub> |  | 1.9<br><sub>3,3,2,-,4</sub> |  | 0.1<br><sub>1,1,0,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 5.7 |
| Bryce Hopkins | 52% | 7.2<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.8 |
| Alpha Diallo | 52% | 6.3<br><sub>3,-,-,-,9</sub> | 2.1<br><sub>0,-,-,-,3</sub> |  | 1.1<br><sub>1,-,-,-,2</sub> |  | 0.4<br><sub>0,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 3.6 |
| Tyus Jones | 52% | 6.1<br><sub>3,-,-,-,5</sub> | 1.6<br><sub>0,-,-,-,0</sub> |  | 0.6<br><sub>0,-,-,-,2</sub> |  | 1.1<br><sub>0,-,-,-,1</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.2 |
| DaRon Holmes II | 52% | 5.7<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.4 | 4.0 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 99% | 37.4<br><sub>-,35,37,-,36</sub> | 33.4<br><sub>-,42,42,-,39</sub> | 34.5 · –<br><sub>o 46% · u 54%</sub> | 7.3<br><sub>-,4,7,-,6</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 8.4<br><sub>-,4,11,-,7</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>-,8,6,-,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.8 | 0.5 | 4.2 | 49.1 |
| Austin Reaves | 99% | 36.9<br><sub>36,39,38,36,37</sub> | 23.3<br><sub>31,35,35,27,16</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>3,10,7,4,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>10,4,8,8,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>1,5,6,4,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.4 | 2.8 | 33.8 |
| Walker Kessler | 99% | 31.9<br><sub>34,34,30,35,34</sub> | 11.6<br><sub>10,7,12,12,17</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 11.8<br><sub>10,12,8,13,20</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>2,4,3,0,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.0 | 1.5 | 25.6 |
| Jake LaRavia | 99% | 27.4<br><sub>29,28,34,37,33</sub> | 8.0<br><sub>15,6,11,13,9</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>8,4,2,2,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>3,4,3,1,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.9<br><sub>2,0,2,2,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.3 | 0.5 | 1.0 | 14.4 |
| Quentin Grimes | 99% | 26.8<br><sub>40,32,31,37,20</sub> | 11.3<br><sub>19,14,9,25,3</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>8,4,2,3,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>5,1,3,7,0</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>5,3,3,2,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.3 | 1.3 | 17.1 |
| Ziaire Williams | 99% | 20.0<br><sub>17,13,20,32,23</sub> | 7.3<br><sub>4,3,3,14,5</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>3,3,1,6,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>3,0,0,3,1</sub> |  | 1.1<br><sub>0,1,1,3,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.2 | 0.6 | 10.9 |
| Matisse Thybulle | 99% | 19.2<br><sub>27,25,6,-,23</sub> | 5.3<br><sub>9,0,0,-,3</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,4,0,-,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0<br><sub>0,2,0,-,3</sub> |  | 0.8<br><sub>1,0,0,-,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.7 | 0.6 | 0.6 | 8.6 |
| Collin Sexton | 99% | 14.4<br><sub>18,11,17,23,12</sub> | 7.8<br><sub>9,6,8,14,10</sub> |  | 1.6<br><sub>1,1,3,2,1</sub> |  | 1.8<br><sub>4,1,2,4,1</sub> |  | 0.8<br><sub>3,0,1,0,2</sub> |  | 0.5 | 0.1 | 1.1 | 11.3 |
| Sandro Mamukelashvili | 99% | 14.1<br><sub>22,17,9,19,11</sub> | 6.0<br><sub>9,4,0,6,5</sub> |  | 2.9<br><sub>3,0,2,6,2</sub> |  | 1.0<br><sub>1,3,1,2,0</sub> |  | 0.7<br><sub>0,0,0,0,1</sub> |  | 0.5 | 0.3 | 0.5 | 9.9 |
| Jarred Vanderbilt | 67% | 8.8<br><sub>4,-,-,11,11</sub> | 2.1<br><sub>2,-,-,0,2</sub> |  | 2.7<br><sub>3,-,-,5,4</sub> |  | 0.7<br><sub>0,-,-,1,1</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.6 | 0.1 | 0.3 | 5.5 |
| Arthur Kaluma | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 6.0 |
| Carson Cooper | 35% | 6.9<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.2 |
| Kevon Looney | 8% | 6.7<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.5 |
| Cameron Carr | 38% | 6.0<br><sub>-,-,-,8,-</sub> | 2.7<br><sub>-,-,-,3,-</sub> |  | 0.9<br><sub>-,-,-,2,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,1,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.9 |
| Jaden Hardy | 8% | 6.0<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.2 |
| Chris Manon | 52% | 5.3<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.0 |
| Bronny James | 30% | 5.2<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 2.3 |

</details>


### DAL @ SAC
Out: Keegan Murray (SAC), Ben Simmons (SAC), Kyrie Irving (DAL), Dereck Lively II (DAL), P.J. Washington (DAL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 118.2–109.5 | DAL 73% | 1.37 / 3.73 | SAC +8.5 | 227.5 | SAC +7.5 covers 47%; o227.5 50% |
| Expected (weighted by chance each plays) | 117.6–110.0 | DAL 70% | 1.43 / 3.33 | SAC +7.5 | 227.5 | SAC +7.5 covers 49%; o227.5 50% |
| if Domantas Sabonis plays | 117.1–110.4 | DAL 68% | 1.46 / 3.16 | SAC +6.5 | 227.5 | SAC +7.5 covers 52%; o227.5 50% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Leaky Black (SAC) | Doubtful | 20% | 19.5 | 4.1 | 3.3 | 1.3 | 0.5 | 1.1 | 0.6 | 0.5 | 8.7 | small |
| Domantas Sabonis (SAC) | Questionable | 55% | 31.7 | 14.8 | 13.2 | 4.7 | 0.3 | 0.8 | 0.4 | 2.6 | 32.7 | full tables below |
| Daeqwon Plowden (SAC) | Questionable | 55% | 13.7 | 5.2 | 1.6 | 0.7 | 0.7 | 0.4 | 0.2 | 0.5 | 7.5 | small |

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 36.3<br><sub>38,41,39,33,37</sub> | 30.1<br><sub>35,35,19,48,29</sub> | 28.5 · –<br><sub>o 51% · u 49%</sub> | 7.0<br><sub>7,7,13,7,8</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 8.0<br><sub>11,13,13,8,7</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>2,1,1,2,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.9 | 1.2 | 3.5 | 45.1 |
| Daniel Gafford | 99% | 29.0<br><sub>29,30,27,20,33</sub> | 13.5<br><sub>16,9,18,7,13</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 8.2<br><sub>11,7,8,5,13</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>1,3,0,0,6</sub> |  | 0.4<br><sub>1,0,0,1,1</sub> |  | 1.1 | 1.8 | 1.4 | 23.8 |
| Zaccharie Risacher | 99% | 27.8<br><sub>28,26,22,33,29</sub> | 11.0<br><sub>18,13,12,15,20</sub> | 11.5 · –<br><sub>o 45% · u 55%</sub> | 4.4<br><sub>2,3,3,5,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>0,1,1,2,2</sub> |  | 1.1<br><sub>2,1,2,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.0 | 1.0 | 1.0 | 16.8 |
| Caleb Martin | 99% | 27.0<br><sub>28,36,24,28,26</sub> | 8.5<br><sub>4,11,2,7,16</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>2,4,3,3,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>4,2,3,5,4</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.1<br><sub>0,2,0,1,4</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.2 | 0.5 | 0.9 | 15.0 |
| Morez Johnson Jr. | 99% | 26.4<br><sub>22,30,8,35,31</sub> | 10.1<br><sub>2,12,3,14,16</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>8,9,2,9,13</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>1,1,1,5,2</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.7 | 1.4 | 18.6 |
| Santi Aldama | 99% | 22.9<br><sub>15,15,39,25,19</sub> | 10.6<br><sub>3,10,23,7,6</sub> |  | 4.8<br><sub>1,1,9,8,3</sub> |  | 2.2<br><sub>3,0,5,4,3</sub> |  | 1.2<br><sub>0,1,3,1,0</sub> |  | 0.7 | 0.5 | 1.0 | 17.6 |
| Naji Marshall | 99% | 22.9<br><sub>19,29,25,23,12</sub> | 11.4<br><sub>3,24,15,10,3</sub> |  | 3.0<br><sub>3,0,4,5,0</sub> |  | 2.6<br><sub>2,1,1,2,1</sub> |  | 0.8<br><sub>0,3,1,0,1</sub> |  | 1.2 | 0.1 | 1.4 | 16.9 |
| Max Christie | 99% | 22.0<br><sub>12,4,12,12,30</sub> | 9.6<br><sub>6,0,3,3,22</sub> |  | 2.4<br><sub>1,1,1,2,2</sub> |  | 1.3<br><sub>0,0,0,0,3</sub> |  | 1.6<br><sub>2,0,1,0,6</sub> |  | 0.6 | 0.3 | 0.9 | 13.3 |
| Walter Clayton Jr. | 99% | 19.1<br><sub>21,9,15,19,17</sub> | 8.4<br><sub>16,5,11,14,3</sub> |  | 2.1<br><sub>2,0,1,0,1</sub> |  | 3.0<br><sub>1,2,4,2,5</sub> |  | 1.2<br><sub>2,1,3,2,1</sub> |  | 0.6 | 0.2 | 1.5 | 13.5 |
| Marcus Sasser | 52% | 10.2<br><sub>1,-,9,2,-</sub> | 4.0<br><sub>0,-,0,0,-</sub> |  | 0.9<br><sub>0,-,0,0,-</sub> |  | 1.2<br><sub>0,-,0,0,-</sub> |  | 0.5<br><sub>0,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.1 |
| Moussa Cisse | 67% | 10.0<br><sub>1,-,19,10,5</sub> | 3.3<br><sub>2,-,2,3,0</sub> |  | 4.0<br><sub>0,-,9,6,5</sub> |  | 0.3<br><sub>0,-,0,1,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.3 | 0.8 | 0.5 | 7.6 |
| Sergio de Larrea | 52% | 9.9<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.4 |
| Tobi Lawal | 52% | 7.1<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.9<br><sub>38,34,37,33,29</sub> | 24.9<br><sub>36,10,20,25,17</sub> | 24.5 · –<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>5,3,3,3,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 7.8<br><sub>5,7,11,13,6</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>7,0,1,2,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.3 | 3.5 | 36.5 |
| De'Andre Hunter | 98% | 36.7<br><sub>34,33,36,38,27</sub> | 16.9<br><sub>14,14,12,18,18</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>2,7,6,4,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>1,1,3,3,1</sub> |  | 2.3<br><sub>3,4,2,3,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.3 | 2.3 | 24.9 |
| Zach LaVine | 96% | 32.6<br><sub>32,29,27,34,18</sub> | 20.6<br><sub>20,14,24,19,7</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>8,3,2,4,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>3,2,0,3,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 3.1<br><sub>3,4,5,3,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.3 | 2.1 | 27.2 |
| Precious Achiuwa | 99% | 30.8<br><sub>25,17,37,34,24</sub> | 12.8<br><sub>8,12,21,8,7</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 7.9<br><sub>6,8,11,5,2</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>0,1,2,1,3</sub> |  | 0.5<br><sub>0,0,1,0,1</sub> |  | 1.1 | 1.0 | 1.4 | 22.5 |
| Maxime Raynaud | 98% | 23.1<br><sub>24,23,11,12,21</sub> | 10.6<br><sub>16,10,6,4,9</sub> |  | 6.6<br><sub>6,9,4,4,7</sub> |  | 1.8<br><sub>5,0,2,1,4</sub> |  | 0.4<br><sub>2,0,0,0,0</sub> |  | 0.5 | 0.5 | 1.3 | 19.1 |
| Emanuel Sharp | 99% | 22.1<br><sub>19,19,13,13,26</sub> | 6.8<br><sub>2,7,3,2,3</sub> |  | 2.3<br><sub>1,1,4,2,2</sub> |  | 1.3<br><sub>1,1,0,2,1</sub> |  | 1.1<br><sub>0,1,1,0,0</sub> |  | 0.9 | 0.4 | 0.9 | 10.4 |
| Malik Monk | 88% | 18.7<br><sub>8,19,11,10,19</sub> | 9.9<br><sub>0,12,7,6,12</sub> |  | 1.8<br><sub>0,2,2,0,1</sub> |  | 3.3<br><sub>0,2,3,0,4</sub> |  | 1.3<br><sub>0,1,1,2,1</sub> |  | 0.6 | 0.3 | 1.4 | 15.0 |
| Gabe Vincent | 96% | 17.6<br><sub>15,16,11,13,15</sub> | 6.5<br><sub>0,8,0,5,8</sub> |  | 1.4<br><sub>4,0,0,2,1</sub> |  | 1.8<br><sub>1,2,2,1,1</sub> |  | 1.0<br><sub>0,1,0,1,1</sub> |  | 0.6 | 0.2 | 0.8 | 9.7 |
| Jonathan Mogbo | 52% | 17.3<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.5 | 0.7 | 8.0 |
| Dylan Cardwell | 80% | 15.2<br><sub>5,4,-,5,15</sub> | 4.2<br><sub>2,0,-,0,10</sub> |  | 5.5<br><sub>0,1,-,4,9</sub> |  | 0.9<br><sub>0,0,-,0,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.5 | 1.0 | 0.7 | 10.6 |
| Alex Karaban | 52% | 13.4<br><sub>-,3,-,-,-</sub> | 1.6<br><sub>-,0,-,-,-</sub> |  | 2.1<br><sub>-,1,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.6 | 0.2 | 0.6 | 4.3 |
| Sean Pedulla | 16% | 8.5<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.8 |

</details>

<details><summary>if Domantas Sabonis plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 36.3<br><sub>38,41,39,33,37</sub> | 29.7<br><sub>35,35,19,48,29</sub> | 28.5 · –<br><sub>o 51% · u 49%</sub> | 7.0<br><sub>7,7,13,7,8</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 7.9<br><sub>11,13,13,8,7</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>2,1,1,2,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.9 | 1.2 | 3.5 | 44.7 |
| Daniel Gafford (DAL) | 99% | 29.0<br><sub>29,30,27,20,33</sub> | 13.4<br><sub>16,9,18,7,13</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 8.2<br><sub>11,7,8,5,13</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>1,3,0,0,6</sub> |  | 0.4<br><sub>1,0,0,1,1</sub> |  | 1.1 | 1.8 | 1.5 | 23.8 |
| Zaccharie Risacher (DAL) | 99% | 27.8<br><sub>28,26,22,33,29</sub> | 11.0<br><sub>18,13,12,15,20</sub> | 11.5 · –<br><sub>o 45% · u 55%</sub> | 4.4<br><sub>2,3,3,5,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>0,1,1,2,2</sub> |  | 1.1<br><sub>2,1,2,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.0 | 1.0 | 1.0 | 16.8 |
| Caleb Martin (DAL) | 99% | 27.0<br><sub>28,36,24,28,26</sub> | 8.4<br><sub>4,11,2,7,16</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>2,4,3,3,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>4,2,3,5,4</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.1<br><sub>0,2,0,1,4</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.2 | 0.5 | 1.0 | 15.0 |
| Morez Johnson Jr. (DAL) | 99% | 26.4<br><sub>22,30,8,35,31</sub> | 10.1<br><sub>2,12,3,14,16</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>8,9,2,9,13</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>1,1,1,5,2</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.6 | 1.4 | 18.6 |
| Santi Aldama (DAL) | 99% | 22.9<br><sub>15,15,39,25,19</sub> | 10.5<br><sub>3,10,23,7,6</sub> |  | 4.8<br><sub>1,1,9,8,3</sub> |  | 2.1<br><sub>3,0,5,4,3</sub> |  | 1.2<br><sub>0,1,3,1,0</sub> |  | 0.7 | 0.5 | 1.0 | 17.4 |
| Naji Marshall (DAL) | 99% | 22.9<br><sub>19,29,25,23,12</sub> | 11.4<br><sub>3,24,15,10,3</sub> |  | 2.9<br><sub>3,0,4,5,0</sub> |  | 2.6<br><sub>2,1,1,2,1</sub> |  | 0.8<br><sub>0,3,1,0,1</sub> |  | 1.2 | 0.1 | 1.4 | 16.9 |
| Max Christie (DAL) | 99% | 21.9<br><sub>12,4,12,12,30</sub> | 9.4<br><sub>6,0,3,3,22</sub> |  | 2.4<br><sub>1,1,1,2,2</sub> |  | 1.3<br><sub>0,0,0,0,3</sub> |  | 1.6<br><sub>2,0,1,0,6</sub> |  | 0.6 | 0.3 | 0.9 | 13.2 |
| Walter Clayton Jr. (DAL) | 99% | 19.1<br><sub>21,9,15,19,17</sub> | 8.3<br><sub>16,5,11,14,3</sub> |  | 2.1<br><sub>2,0,1,0,1</sub> |  | 3.0<br><sub>1,2,4,2,5</sub> |  | 1.2<br><sub>2,1,3,2,1</sub> |  | 0.6 | 0.2 | 1.4 | 13.4 |
| Sergio de Larrea (DAL) | 52% | 10.1<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.4 |
| Marcus Sasser (DAL) | 52% | 10.1<br><sub>1,-,9,2,-</sub> | 4.0<br><sub>0,-,0,0,-</sub> |  | 0.9<br><sub>0,-,0,0,-</sub> |  | 1.2<br><sub>0,-,0,0,-</sub> |  | 0.4<br><sub>0,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.0 |
| Moussa Cisse (DAL) | 67% | 9.9<br><sub>1,-,19,10,5</sub> | 3.3<br><sub>2,-,2,3,0</sub> |  | 4.0<br><sub>0,-,9,6,5</sub> |  | 0.3<br><sub>0,-,0,1,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.3 | 0.8 | 0.5 | 7.6 |
| Tobi Lawal (DAL) | 52% | 7.1<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |
| Darius Acuff Jr. (SAC) | 99% | 37.1<br><sub>38,34,37,33,29</sub> | 23.1<br><sub>36,10,20,25,17</sub> | 24.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>5,3,3,3,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 7.9<br><sub>5,7,11,13,6</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>7,0,1,2,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.3 | 3.4 | 34.7 |
| De'Andre Hunter (SAC) | 98% | 35.6<br><sub>34,33,36,38,27</sub> | 15.8<br><sub>14,14,12,18,18</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>2,7,6,4,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>1,1,3,3,1</sub> |  | 2.3<br><sub>3,4,2,3,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.3 | 2.0 | 23.2 |
| Zach LaVine (SAC) | 96% | 31.9<br><sub>32,29,27,34,18</sub> | 18.8<br><sub>20,14,24,19,7</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>8,3,2,4,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>3,2,0,3,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.8<br><sub>3,4,5,3,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.8 | 0.3 | 2.0 | 25.0 |
| Domantas Sabonis (SAC) | 100% | 31.7<br><sub>19,21,37,36,22</sub> | 14.8<br><sub>6,12,22,20,9</sub> | 13.5 · – | 13.2<br><sub>7,10,19,15,9</sub> | 11.5 | 4.7<br><sub>1,2,3,3,2</sub> | 3.5 | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.4 | 2.6 | 32.7 |
| Precious Achiuwa (SAC) | 99% | 28.2<br><sub>25,17,37,34,24</sub> | 11.4<br><sub>8,12,21,8,7</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 7.2<br><sub>6,8,11,5,2</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>0,1,2,1,3</sub> |  | 0.4<br><sub>0,0,1,0,1</sub> |  | 1.0 | 0.9 | 1.2 | 20.2 |
| Maxime Raynaud (SAC) | 98% | 19.8<br><sub>24,23,11,12,21</sub> | 9.3<br><sub>16,10,6,4,9</sub> |  | 5.8<br><sub>6,9,4,4,7</sub> |  | 1.6<br><sub>5,0,2,1,4</sub> |  | 0.3<br><sub>2,0,0,0,0</sub> |  | 0.4 | 0.4 | 1.1 | 16.6 |
| Emanuel Sharp (SAC) | 99% | 18.7<br><sub>19,19,13,13,26</sub> | 5.6<br><sub>2,7,3,2,3</sub> |  | 1.8<br><sub>1,1,4,2,2</sub> |  | 1.0<br><sub>1,1,0,2,1</sub> |  | 0.8<br><sub>0,1,1,0,0</sub> |  | 0.8 | 0.3 | 0.7 | 8.4 |
| Malik Monk (SAC) | 88% | 16.0<br><sub>8,19,11,10,19</sub> | 8.3<br><sub>0,12,7,6,12</sub> |  | 1.5<br><sub>0,2,2,0,1</sub> |  | 2.7<br><sub>0,2,3,0,4</sub> |  | 1.1<br><sub>0,1,1,2,1</sub> |  | 0.5 | 0.2 | 1.3 | 12.6 |
| Gabe Vincent (SAC) | 96% | 14.1<br><sub>15,16,11,13,15</sub> | 5.0<br><sub>0,8,0,5,8</sub> |  | 1.1<br><sub>4,0,0,2,1</sub> |  | 1.4<br><sub>1,2,2,1,1</sub> |  | 0.7<br><sub>0,1,0,1,1</sub> |  | 0.5 | 0.1 | 0.7 | 7.6 |
| Dylan Cardwell (SAC) | 80% | 13.0<br><sub>5,4,-,5,15</sub> | 3.7<br><sub>2,0,-,0,10</sub> |  | 4.7<br><sub>0,1,-,4,9</sub> |  | 0.8<br><sub>0,0,-,0,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.9 | 0.6 | 9.1 |
| Jonathan Mogbo (SAC) | 52% | 12.4<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.3 | 0.5 | 6.0 |
| Alex Karaban (SAC) | 52% | 8.8<br><sub>-,3,-,-,-</sub> | 1.0<br><sub>-,0,-,-,-</sub> |  | 1.3<br><sub>-,1,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 2.7 |
| Sean Pedulla (SAC) | 16% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |

</details>


### GSW @ LAC
Out: Bradley Beal (LAC), Isaiah Jackson (LAC), Keaton Wagler (LAC), Jimmy Butler III (GSW), Draymond Green (GSW), De'Anthony Melton (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.1–110.6 | GSW 49% | 2.05 / 1.95 | LAC +0.5 | 220.5 | LAC +4.5 covers 63%; o228.5 33% |
| Expected (weighted by chance each plays) | 112.8–111.1 | GSW 55% | 1.82 / 2.22 | LAC +2.5 | 223.5 | LAC +4.5 covers 57%; o228.5 40% |
| if Stephen Curry plays | 113.5–111.4 | GSW 56% | 1.78 / 2.29 | LAC +2.5 | 224.5 | LAC +4.5 covers 56%; o228.5 42% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephen Curry (GSW) | Day-To-Day | 70% | 32.1 | 26.5 | 4.1 | 5.8 | 4.5 | 1.0 | 0.3 | 2.8 | 36.5 | full tables below |
| Al Horford (GSW) | Day-To-Day | 70% | 18.4 | 5.8 | 4.0 | 2.2 | 0.9 | 0.4 | 0.8 | 0.6 | 12.0 | small |

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 99% | 34.3<br><sub>30,31,37,34,33</sub> | 19.6<br><sub>4,26,14,15,29</sub> | 14.5 · –<br><sub>o 53% · u 47%</sub> | 5.2<br><sub>6,4,6,5,4</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 5.5<br><sub>5,4,4,3,11</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.5<br><sub>1,2,2,3,7</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.2 | 2.3 | 30.4 |
| Yaxel Lendeborg | 99% | 33.4<br><sub>33,29,29,34,33</sub> | 19.6<br><sub>12,15,6,26,13</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 6.8<br><sub>8,5,2,6,4</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 5.2<br><sub>3,4,6,4,6</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>2,1,0,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.6 | 3.1 | 31.6 |
| Gui Santos | 99% | 27.5<br><sub>22,25,27,24,27</sub> | 12.3<br><sub>6,16,12,2,18</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>2,2,4,5,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>3,2,2,3,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>0,2,0,0,4</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.9 | 0.3 | 1.7 | 20.7 |
| Charles Bassey | 99% | 27.1<br><sub>15,19,24,29,30</sub> | 12.6<br><sub>5,4,8,13,13</sub> |  | 9.9<br><sub>2,6,4,13,13</sub> |  | 2.0<br><sub>1,2,4,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.1 | 1.7 | 24.5 |
| Will Richard | 86% | 26.0<br><sub>-,21,13,16,25</sub> | 8.3<br><sub>-,6,12,3,15</sub> |  | 3.4<br><sub>-,3,1,6,2</sub> |  | 1.7<br><sub>-,0,1,0,1</sub> |  | 1.1<br><sub>-,0,4,1,1</sub> |  | 1.2 | 0.2 | 1.1 | 13.3 |
| Brandon Williams | 98% | 22.9<br><sub>15,17,18,19,16</sub> | 13.9<br><sub>22,11,12,11,4</sub> |  | 2.8<br><sub>1,3,0,3,1</sub> |  | 3.5<br><sub>0,1,2,2,3</sub> |  | 1.0<br><sub>3,1,0,0,0</sub> |  | 0.9 | 0.4 | 2.0 | 20.2 |
| Georges Niang | 99% | 22.4<br><sub>16,14,14,17,15</sub> | 9.1<br><sub>7,2,2,2,11</sub> |  | 3.1<br><sub>1,3,1,1,2</sub> |  | 1.8<br><sub>2,0,3,3,3</sub> |  | 1.4<br><sub>1,0,0,0,1</sub> |  | 0.5 | 0.2 | 1.1 | 14.0 |
| Gary Payton II | 98% | 21.3<br><sub>14,17,24,19,13</sub> | 8.4<br><sub>4,4,18,11,4</sub> |  | 3.9<br><sub>1,4,3,7,3</sub> |  | 1.9<br><sub>3,1,3,5,1</sub> |  | 0.7<br><sub>0,0,2,1,0</sub> |  | 1.3 | 0.3 | 1.1 | 14.2 |
| LJ Cryer | 52% | 18.6<br><sub>-,15,-,-,15</sub> | 8.4<br><sub>-,10,-,-,5</sub> |  | 1.6<br><sub>-,4,-,-,2</sub> |  | 1.7<br><sub>-,0,-,-,1</sub> |  | 1.6<br><sub>-,2,-,-,1</sub> |  | 0.4 | 0.1 | 0.9 | 11.8 |
| Graham Ike | 64% | 16.9<br><sub>-,6,-,-,18</sub> | 6.4<br><sub>-,1,-,-,4</sub> |  | 3.6<br><sub>-,1,-,-,2</sub> |  | 2.2<br><sub>-,2,-,-,4</sub> |  | 0.4<br><sub>-,0,-,-,0</sub> |  | 0.7 | 0.6 | 0.8 | 12.2 |
| Malevy Leons | 52% | 14.5<br><sub>-,7,-,-,14</sub> | 4.1<br><sub>-,6,-,-,2</sub> |  | 2.8<br><sub>-,0,-,-,3</sub> |  | 1.0<br><sub>-,1,-,-,0</sub> |  | 0.2<br><sub>-,1,-,-,0</sub> |  | 0.6 | 0.6 | 0.7 | 7.9 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland | 99% | 33.5<br><sub>38,23,27,37,-</sub> | 20.5<br><sub>28,10,16,18,-</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>4,1,2,3,-</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 8.0<br><sub>7,6,7,13,-</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>1,2,2,1,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.2 | 3.5 | 31.0 |
| Brandon Ingram | 98% | 30.4<br><sub>41,26,9,30,24</sub> | 18.6<br><sub>22,12,5,22,6</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>6,4,4,3,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 3.9<br><sub>6,1,3,2,0</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>1,1,0,3,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.6 | 2.6 | 27.3 |
| Max Strus | 99% | 28.5<br><sub>24,20,26,36,20</sub> | 10.1<br><sub>3,3,8,25,5</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>9,3,2,5,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>1,0,2,2,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>1,1,2,7,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.7 | 0.1 | 1.4 | 17.5 |
| Aaron Gordon | 99% | 28.1<br><sub>-,-,-,-,23</sub> | 12.3<br><sub>-,-,-,-,13</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 5.4<br><sub>-,-,-,-,7</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>-,-,-,-,0</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.9 | 0.5 | 1.3 | 20.4 |
| Brook Lopez | 99% | 26.1<br><sub>27,22,18,28,20</sub> | 12.8<br><sub>0,7,9,21,12</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>2,3,2,8,0</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>2,0,2,1,1</sub> |  | 1.7<br><sub>0,1,3,3,4</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7 | 1.0 | 1.2 | 19.6 |
| Kobe Sanders | 96% | 23.3<br><sub>14,24,26,29,19</sub> | 8.4<br><sub>6,9,6,9,4</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>3,3,2,0,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>1,2,0,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.2<br><sub>2,3,0,1,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.2 | 1.2 | 12.9 |
| Baba Miller | 80% | 22.7<br><sub>-,16,31,26,23</sub> | 9.9<br><sub>-,4,7,15,7</sub> |  | 3.9<br><sub>-,2,5,9,5</sub> |  | 2.5<br><sub>-,1,3,3,4</sub> |  | 0.6<br><sub>-,0,1,0,0</sub> |  | 0.8 | 0.6 | 1.4 | 16.3 |
| Yanic Konan Niederhauser | 91% | 19.5<br><sub>-,-,20,-,20</sub> | 7.2<br><sub>-,-,9,-,10</sub> |  | 4.8<br><sub>-,-,7,-,6</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,1</sub> |  | 0.5 | 1.0 | 1.3 | 12.7 |
| Gradey Dick | 67% | 18.2<br><sub>-,9,18,17,19</sub> | 7.7<br><sub>-,9,5,5,2</sub> |  | 3.3<br><sub>-,2,0,6,11</sub> |  | 1.1<br><sub>-,0,0,2,3</sub> |  | 0.8<br><sub>-,1,1,1,0</sub> |  | 0.7 | 0.1 | 0.8 | 12.1 |
| Jalen Pickett | 48% | 17.2<br><sub>-,-,12,-,23</sub> | 6.1<br><sub>-,-,8,-,5</sub> |  | 2.0<br><sub>-,-,1,-,0</sub> |  | 3.0<br><sub>-,-,3,-,5</sub> |  | 0.8<br><sub>-,-,2,-,1</sub> |  | 0.4 | 0.1 | 1.0 | 11.1 |
| Cam Christie | 58% | 11.6<br><sub>-,-,15,-,9</sub> | 4.7<br><sub>-,-,7,-,11</sub> |  | 1.7<br><sub>-,-,1,-,3</sub> |  | 0.9<br><sub>-,-,2,-,1</sub> |  | 0.5<br><sub>-,-,1,-,3</sub> |  | 0.5 | 0.1 | 0.7 | 7.2 |
| Nick Martinelli | 63% | 11.6<br><sub>-,3,11,-,9</sub> | 4.5<br><sub>-,0,4,-,6</sub> |  | 2.8<br><sub>-,1,5,-,1</sub> |  | 1.0<br><sub>-,0,3,-,0</sub> |  | 0.3<br><sub>-,0,0,-,0</sub> |  | 0.4 | 0.2 | 0.6 | 8.3 |
| Zeke Nnaji | 47% | 10.9<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.5 | 0.5 | 6.7 |

</details>

<details><summary>if Stephen Curry plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 34.7<br><sub>30,31,37,34,33</sub> | 16.6<br><sub>4,26,14,15,29</sub> | 14.5 · –<br><sub>o 53% · u 47%</sub> | 5.2<br><sub>6,4,6,5,4</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>5,4,4,3,11</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>1,2,2,3,7</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.2 | 2.0 | 26.8 |
| Yaxel Lendeborg (GSW) | 99% | 33.4<br><sub>33,29,29,34,33</sub> | 17.8<br><sub>12,15,6,26,13</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 7.0<br><sub>8,5,2,6,4</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 5.1<br><sub>3,4,6,4,6</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>2,1,0,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.7 | 2.7 | 29.9 |
| Stephen Curry (GSW) | 100% | 32.1<br><sub>33,-,34,31,-</sub> | 26.5<br><sub>40,-,19,31,-</sub> | 25.5 · – | 4.1<br><sub>4,-,7,2,-</sub> | 3.5 | 5.8<br><sub>3,-,7,6,-</sub> | 4.5 | 4.5<br><sub>8,-,2,6,-</sub> | 3.5 | 1.0 | 0.3 | 2.8 | 36.5 |
| Gui Santos (GSW) | 99% | 26.4<br><sub>22,25,27,24,27</sub> | 10.4<br><sub>6,16,12,2,18</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>2,2,4,5,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>3,2,2,3,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>0,2,0,0,4</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.9 | 0.3 | 1.5 | 18.3 |
| Charles Bassey (GSW) | 99% | 26.0<br><sub>15,19,24,29,30</sub> | 11.0<br><sub>5,4,8,13,13</sub> |  | 9.4<br><sub>2,6,4,13,13</sub> |  | 1.9<br><sub>1,2,4,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.1 | 1.5 | 22.4 |
| Will Richard (GSW) | 86% | 20.8<br><sub>-,21,13,16,25</sub> | 5.8<br><sub>-,6,12,3,15</sub> |  | 2.7<br><sub>-,3,1,6,2</sub> |  | 1.3<br><sub>-,0,1,0,1</sub> |  | 0.8<br><sub>-,0,4,1,1</sub> |  | 1.0 | 0.2 | 0.8 | 9.8 |
| Brandon Williams (GSW) | 98% | 18.7<br><sub>15,17,18,19,16</sub> | 10.5<br><sub>22,11,12,11,4</sub> |  | 2.2<br><sub>1,3,0,3,1</sub> |  | 2.7<br><sub>0,1,2,2,3</sub> |  | 0.8<br><sub>3,1,0,0,0</sub> |  | 0.7 | 0.3 | 1.5 | 15.5 |
| Georges Niang (GSW) | 99% | 18.0<br><sub>16,14,14,17,15</sub> | 6.7<br><sub>7,2,2,2,11</sub> |  | 2.5<br><sub>1,3,1,1,2</sub> |  | 1.4<br><sub>2,0,3,3,3</sub> |  | 1.0<br><sub>1,0,0,0,1</sub> |  | 0.4 | 0.1 | 0.8 | 10.6 |
| Gary Payton II (GSW) | 98% | 17.8<br><sub>14,17,24,19,13</sub> | 6.3<br><sub>4,4,18,11,4</sub> |  | 3.2<br><sub>1,4,3,7,3</sub> |  | 1.6<br><sub>3,1,3,5,1</sub> |  | 0.5<br><sub>0,0,2,1,0</sub> |  | 1.0 | 0.3 | 0.9 | 11.1 |
| LJ Cryer (GSW) | 52% | 14.2<br><sub>-,15,-,-,15</sub> | 6.1<br><sub>-,10,-,-,5</sub> |  | 1.3<br><sub>-,4,-,-,2</sub> |  | 1.4<br><sub>-,0,-,-,1</sub> |  | 1.0<br><sub>-,2,-,-,1</sub> |  | 0.3 | 0.1 | 0.6 | 8.7 |
| Graham Ike (GSW) | 64% | 14.1<br><sub>-,6,-,-,18</sub> | 5.0<br><sub>-,1,-,-,4</sub> |  | 3.1<br><sub>-,1,-,-,2</sub> |  | 1.9<br><sub>-,2,-,-,4</sub> |  | 0.3<br><sub>-,0,-,-,0</sub> |  | 0.6 | 0.5 | 0.7 | 10.0 |
| Malevy Leons (GSW) | 52% | 11.5<br><sub>-,7,-,-,14</sub> | 3.2<br><sub>-,6,-,-,2</sub> |  | 2.3<br><sub>-,0,-,-,3</sub> |  | 0.8<br><sub>-,1,-,-,0</sub> |  | 0.1<br><sub>-,1,-,-,0</sub> |  | 0.5 | 0.5 | 0.5 | 6.3 |
| Darius Garland (LAC) | 99% | 33.5<br><sub>38,23,27,37,-</sub> | 20.5<br><sub>28,10,16,18,-</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>4,1,2,3,-</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 7.9<br><sub>7,6,7,13,-</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>1,2,2,1,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.2 | 3.5 | 31.0 |
| Brandon Ingram (LAC) | 98% | 30.4<br><sub>41,26,9,30,24</sub> | 18.6<br><sub>22,12,5,22,6</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>6,4,4,3,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 3.9<br><sub>6,1,3,2,0</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>1,1,0,3,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.6 | 2.6 | 27.4 |
| Max Strus (LAC) | 99% | 28.5<br><sub>24,20,26,36,20</sub> | 10.1<br><sub>3,3,8,25,5</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>9,3,2,5,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>1,0,2,2,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>1,1,2,7,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.7 | 0.1 | 1.4 | 17.6 |
| Aaron Gordon (LAC) | 99% | 28.1<br><sub>-,-,-,-,23</sub> | 12.3<br><sub>-,-,-,-,13</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 5.4<br><sub>-,-,-,-,7</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>-,-,-,-,0</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.9 | 0.5 | 1.3 | 20.4 |
| Brook Lopez (LAC) | 99% | 26.1<br><sub>27,22,18,28,20</sub> | 12.9<br><sub>0,7,9,21,12</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>2,3,2,8,0</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>2,0,2,1,1</sub> |  | 1.7<br><sub>0,1,3,3,4</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7 | 1.0 | 1.2 | 19.7 |
| Kobe Sanders (LAC) | 96% | 23.1<br><sub>14,24,26,29,19</sub> | 8.5<br><sub>6,9,6,9,4</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>3,3,2,0,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>1,2,0,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.2<br><sub>2,3,0,1,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.2 | 1.2 | 12.9 |
| Baba Miller (LAC) | 80% | 22.6<br><sub>-,16,31,26,23</sub> | 10.0<br><sub>-,4,7,15,7</sub> |  | 3.9<br><sub>-,2,5,9,5</sub> |  | 2.5<br><sub>-,1,3,3,4</sub> |  | 0.6<br><sub>-,0,1,0,0</sub> |  | 0.8 | 0.6 | 1.4 | 16.4 |
| Yanic Konan Niederhauser (LAC) | 91% | 19.6<br><sub>-,-,20,-,20</sub> | 7.2<br><sub>-,-,9,-,10</sub> |  | 4.9<br><sub>-,-,7,-,6</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,1</sub> |  | 0.5 | 1.0 | 1.3 | 12.7 |
| Gradey Dick (LAC) | 67% | 18.2<br><sub>-,9,18,17,19</sub> | 7.7<br><sub>-,9,5,5,2</sub> |  | 3.3<br><sub>-,2,0,6,11</sub> |  | 1.1<br><sub>-,0,0,2,3</sub> |  | 0.8<br><sub>-,1,1,1,0</sub> |  | 0.7 | 0.1 | 0.9 | 12.1 |
| Jalen Pickett (LAC) | 48% | 17.3<br><sub>-,-,12,-,23</sub> | 6.2<br><sub>-,-,8,-,5</sub> |  | 2.1<br><sub>-,-,1,-,0</sub> |  | 3.0<br><sub>-,-,3,-,5</sub> |  | 0.8<br><sub>-,-,2,-,1</sub> |  | 0.4 | 0.1 | 1.0 | 11.3 |
| Cam Christie (LAC) | 58% | 11.7<br><sub>-,-,15,-,9</sub> | 4.7<br><sub>-,-,7,-,11</sub> |  | 1.6<br><sub>-,-,1,-,3</sub> |  | 0.9<br><sub>-,-,2,-,1</sub> |  | 0.5<br><sub>-,-,1,-,3</sub> |  | 0.5 | 0.1 | 0.6 | 7.3 |
| Nick Martinelli (LAC) | 63% | 11.5<br><sub>-,3,11,-,9</sub> | 4.5<br><sub>-,0,4,-,6</sub> |  | 2.8<br><sub>-,1,5,-,1</sub> |  | 1.0<br><sub>-,0,3,-,0</sub> |  | 0.3<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.6 | 8.3 |
| Zeke Nnaji (LAC) | 47% | 10.9<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.5 | 0.6 | 6.7 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-23/`._
