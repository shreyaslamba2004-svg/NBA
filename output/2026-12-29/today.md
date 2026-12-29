# NBA model · Tue 29 Dec 2026 (US date)

Updated **Tue 29 Dec, 09:39 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-29/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| SAS @ MEM | player points | Stephon Castle projected 21.9 pts vs DraftKings line 16.5 | minutes 34 vs 32 this season; scoring 0.64/min vs 0.55 this season, 0.55 last season; teammates out: Fox, Johnson (~53 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brayden Burries AST over 3.5 (4+) | MIL @ OKC | draftkings | 3.19 | 3.03 | 2.28 | 43.8% | 29.3% | 33.0% | +5.3% | +39.8% | 0.6% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander AST over 9.5 (10+) | MIL @ OKC | draftkings | 13.80 | 11.17 | 6.55 | 15.3% | 6.8% | 8.9% | +23.4% | +110.6% | 0.5% |
| Bennett Stirtz PRA over 24.5 (25+) | MIL @ OKC | draftkings | 12.80 | 10.44 | 6.17 | 16.2% | 7.3% | 9.6% | +22.7% | +107.5% | 0.5% |
| Ja Morant PRA over 44.5 (45+) | BKN @ POR | draftkings | 20.60 | 17.24 | 10.57 | 9.5% | 4.5% | 5.8% | +19.4% | +95.0% | 0.2% |
| Bennett Stirtz REB over 5.5 (6+) | MIL @ OKC | draftkings | 18.60 | 15.90 | 10.02 | 10.0% | 5.0% | 6.3% | +17.0% | +85.6% | 0.2% |
| Darius Acuff Jr. AST over 11.5 (12+) | PHI @ SAC | draftkings | 11.60 | 10.00 | 6.40 | 15.6% | 8.1% | 10.0% | +16.0% | +81.3% | 0.4% |
| Brayden Burries AST over 5.5 (6+) | MIL @ OKC | draftkings | 11.40 | 9.93 | 6.44 | 15.5% | 8.2% | 10.1% | +14.8% | +77.0% | 0.4% |
| Darius Acuff Jr. AST over 13.5 (14+) | PHI @ SAC | draftkings | 27.00 | 23.64 | 15.46 | 6.5% | 3.5% | 4.2% | +14.2% | +74.7% | 0.1% |
| Bennett Stirtz AST over 5.5 (6+) | MIL @ OKC | draftkings | 16.00 | 14.04 | 9.24 | 10.8% | 5.8% | 7.1% | +13.8% | +73.1% | 0.2% |
| Kevin Durant PRA over 44.5 (45+) | HOU @ LAL | draftkings | 17.00 | 14.95 | 9.83 | 10.2% | 5.5% | 6.7% | +13.8% | +73.0% | 0.2% |
| Zuby Ejiofor REB over 11.5 (12+) | CHI @ ATL | draftkings | 29.00 | 25.64 | 17.04 | 5.9% | 3.2% | 3.9% | +13.1% | +70.2% | 0.1% |
| Darius Acuff Jr. PRA over 54.5 (55+) | PHI @ SAC | draftkings | 22.00 | 19.46 | 12.93 | 7.7% | 4.2% | 5.1% | +13.1% | +70.1% | 0.2% |
| Kevin Durant PA over 39.5 (40+) | HOU @ LAL | draftkings | 18.20 | 16.16 | 10.80 | 9.3% | 5.1% | 6.2% | +12.7% | +68.5% | 0.2% |
| Kel'el Ware AST over 3.5 (4+) | MIL @ OKC | draftkings | 9.60 | 8.58 | 5.79 | 17.3% | 9.7% | 11.7% | +12.0% | +65.8% | 0.4% |
| Bennett Stirtz PRA over 29.5 (30+) | MIL @ OKC | draftkings | 26.00 | 23.31 | 15.86 | 6.3% | 3.6% | 4.3% | +11.5% | +63.9% | 0.1% |
| Shai Gilgeous-Alexander AST over 7.5 (8+) | MIL @ OKC | draftkings | 4.74 | 4.27 | 2.92 | 34.3% | 19.7% | 23.4% | +11.1% | +62.5% | 0.7% |
| Domantas Sabonis AST over 7.5 (8+) | PHI @ SAC | draftkings | 13.60 | 12.30 | 8.48 | 11.8% | 6.9% | 8.1% | +10.6% | +60.3% | 0.2% |
| Deni Avdija AST over 9.5 (10+) | BKN @ POR | draftkings | 10.10 | 9.18 | 6.39 | 15.7% | 9.2% | 10.9% | +10.0% | +58.1% | 0.3% |
| Zach LaVine AST over 5.5 (6+) | PHI @ SAC | draftkings | 16.60 | 15.11 | 10.52 | 9.5% | 5.6% | 6.6% | +9.9% | +57.8% | 0.2% |
| Kevin Durant PRA over 39.5 (40+) | HOU @ LAL | draftkings | 8.20 | 7.46 | 5.20 | 19.2% | 11.4% | 13.4% | +9.9% | +57.6% | 0.3% |
| Ryan Kalkbrenner REB over 9.5 (10+) | ORL @ CHA | draftkings | 11.80 | 10.78 | 7.56 | 13.2% | 7.9% | 9.3% | +9.5% | +56.1% | 0.2% |
| Kevin Durant PA over 34.5 (35+) | HOU @ LAL | draftkings | 8.40 | 7.69 | 5.42 | 18.5% | 11.1% | 13.0% | +9.2% | +55.1% | 0.3% |
| Darius Acuff Jr. AST over 9.5 (10+) | PHI @ SAC | draftkings | 4.86 | 4.47 | 3.17 | 31.5% | 19.2% | 22.4% | +8.8% | +53.3% | 0.6% |
| Ja Morant PTS over 34.5 (35+) | BKN @ POR | draftkings | 27.00 | 24.88 | 17.69 | 5.7% | 3.5% | 4.0% | +8.6% | +52.6% | 0.1% |
| Kevin Durant AST over 7.5 (8+) | HOU @ LAL | draftkings | 18.20 | 16.86 | 12.12 | 8.2% | 5.1% | 5.9% | +8.0% | +50.2% | 0.1% |
| Kevin Durant PR over 39.5 (40+) | HOU @ LAL | draftkings | 14.60 | 13.53 | 9.73 | 10.3% | 6.4% | 7.4% | +8.0% | +50.1% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. AST over 8.5 (9+) | PHI @ SAC | draftkings | 3.28 | 3.12 | 2.36 | 42.4% | 28.5% | 32.0% | +5.1% | +39.0% | 0.6% |

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Zuby Ejiofor REB over 5.5 (6+) | CHI @ ATL | draftkings | 2.64 | Corey Kispert | 63.0% | 54.4% | +7.5% |
| Zuby Ejiofor PR over 14.5 (15+) | CHI @ ATL | draftkings | 2.47 | Corey Kispert | 69.5% | 56.7% | +6.1% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bennett Stirtz PRA over 14.5 (15+) | MIL @ OKC | draftkings | 2.21 | 2.06 | 1.50 | 66.9% | 42.3% | 48.6% | +7.4% | +47.8% | 1.5% |
| AJ Green 3PM under 2.5 | MIL @ OKC | draftkings | 1.88 | 1.78 | 1.33 | 75.2% | 49.8% | 56.3% | +5.7% | +41.2% | 1.6% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| CHI @ ATL | Wed 30 Dec 11:00 | 114.8–114.1 | CHI 52% | 1.93 / 2.08 | ATL +1.5 | 228.5 | ATL -5.5 covers 34%; o232.5 42% |
| ORL @ CHA | Wed 30 Dec 11:00 | 106.1–109.1 | ORL 42% | 2.40 / 1.71 | CHA -3.5 | 215.5 | CHA -1.5 covers 55%; o204.5 71% |
| LAC @ IND | Wed 30 Dec 11:00 | 106.1–113.8 | LAC 29% | 3.42 / 1.41 | IND -7.5 | 219.5 | IND -6.5 covers 54%; o224.5 40% |
| MIA @ DAL | Wed 30 Dec 12:00 | 118.7–117.6 | MIA 53% | 1.89 / 2.12 | DAL +1.5 | 236.5 | DAL +1.5 covers 50%; o232.5 58% |
| SAS @ MEM | Wed 30 Dec 12:00 | 109.8–108.9 | SAS 53% | 1.90 / 2.11 | MEM +1.5 | 218.5 | MEM +4.5 covers 60%; o217.5 52% |
| MIL @ OKC | Wed 30 Dec 12:00 | 102.5–117.6 | MIL 14% | 6.91 / 1.17 | OKC -15.5 | 220.5 | OKC -12.5 covers 57%; o224.5 40% |
| BKN @ POR | Wed 30 Dec 14:00 | 109.1–111.8 | BKN 42% | 2.36 / 1.73 | POR -2.5 | 220.5 | POR -6.5 covers 40%; o221.5 48% |
| PHI @ SAC | Wed 30 Dec 14:00 | 112.9–109.0 | PHI 61% | 1.64 / 2.56 | SAC +4.5 | 221.5 | SAC +8.5 covers 63%; o227.5 38% |
| HOU @ LAL | Wed 30 Dec 14:30 | 112.6–109.2 | HOU 60% | 1.68 / 2.47 | LAL +3.5 | 221.5 | LAL +3.5 covers 49%; o225.5 42% |

### CHI @ ATL
Out: Mouhamed Gueye (ATL), Jalen Johnson (ATL), Asa Newell (ATL), Aaron Wiggins (ATL), Tobe Awaka (CHI), Jaylin Sellers (CHI), Jalen Smith (CHI)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 114.8–114.1 | CHI 52% | 1.93 / 2.08 | ATL +1.5 | 228.5 | ATL -5.5 covers 34%; o232.5 42% |
| Expected (weighted by chance each plays) | 114.3–114.5 | CHI 50% | 2.00 / 2.00 | ATL +0.5 | 229.5 | ATL -5.5 covers 35%; o232.5 42% |
| if Nic Claxton plays | 114.8–113.7 | CHI 53% | 1.88 / 2.14 | ATL +1.5 | 228.5 | ATL -5.5 covers 32%; o232.5 41% |
| if CJ McCollum plays | 114.8–114.1 | CHI 52% | 1.93 / 2.08 | ATL +1.5 | 228.5 | ATL -5.5 covers 34%; o232.5 42% |
| if Corey Kispert plays | 114.3–115.5 | CHI 47% | 2.14 / 1.88 | ATL -1.5 | 229.5 | ATL -5.5 covers 38%; o232.5 44% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nic Claxton (CHI) | Questionable | 55% | 22.9 | 9.0 | 6.2 | 1.9 | 0.0 | 0.6 | 0.9 | 1.1 | 17.1 | full tables below |
| Rafael Castro (ATL) | Questionable | 55% | 8.4 | 3.0 | 2.1 | 0.6 | 0.1 | 0.5 | 0.2 | 0.5 | 5.7 | small |
| CJ McCollum (ATL) | Questionable | 55% | 24.9 | 14.6 | 2.8 | 3.4 | 1.7 | 1.0 | 0.5 | 1.9 | 20.9 | full tables below |
| Corey Kispert (ATL) | Questionable | 55% | 22.6 | 11.9 | 3.3 | 1.8 | 1.8 | 0.4 | 0.2 | 0.9 | 16.9 | full tables below |

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell | 99% | 30.5<br><sub>31,26,36,23,31</sub> | 21.1<br><sub>24,16,40,12,21</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>1,4,2,0,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>1,0,3,4,0</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 2.2<br><sub>4,2,3,2,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.2 | 2.1 | 26.2 |
| Josh Giddey | 99% | 30.0<br><sub>33,24,35,23,32</sub> | 12.1<br><sub>13,2,14,5,11</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>10,4,10,7,8</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 8.6<br><sub>10,6,14,7,9</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>1,0,2,1,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.6 | 2.7 | 28.0 |
| Matas Buzelis | 99% | 28.4<br><sub>25,25,31,22,27</sub> | 15.3<br><sub>12,19,14,12,15</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 5.2<br><sub>2,3,8,4,7</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>1,0,4,2,6</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.0<br><sub>3,3,2,2,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.7 | 1.4 | 2.2 | 22.6 |
| Isaac Okoro | 99% | 26.5<br><sub>35,24,25,21,27</sub> | 8.4<br><sub>14,2,3,12,3</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>1,4,3,1,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>5,0,1,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>3,0,1,2,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.8 | 0.4 | 0.9 | 13.0 |
| Caleb Wilson | 98% | 24.7<br><sub>-,-,-,-,22</sub> | 13.6<br><sub>-,-,-,-,8</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 4.9<br><sub>-,-,-,-,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.7 | 2.0 | 20.1 |
| Tre Jones | 99% | 21.3<br><sub>19,21,20,22,24</sub> | 13.0<br><sub>15,23,12,15,15</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>3,1,5,2,5</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>4,5,4,6,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.4<br><sub>0,1,1,0,0</sub> |  | 0.9 | 0.2 | 1.5 | 20.5 |
| Buddy Hield | 98% | 17.1<br><sub>20,18,13,20,17</sub> | 8.4<br><sub>7,3,0,25,8</sub> |  | 2.6<br><sub>4,4,2,4,1</sub> |  | 1.7<br><sub>4,3,2,3,1</sub> |  | 1.4<br><sub>1,1,0,7,2</sub> |  | 0.7 | 0.2 | 0.9 | 12.6 |
| Patrick Williams | 98% | 16.4<br><sub>25,27,18,-,-</sub> | 5.5<br><sub>5,8,9,-,-</sub> |  | 2.4<br><sub>3,6,4,-,-</sub> |  | 1.1<br><sub>3,5,0,-,-</sub> |  | 0.7<br><sub>1,2,3,-,-</sub> |  | 0.6 | 0.4 | 0.8 | 9.1 |
| Zach Collins | 71% | 12.6<br><sub>-,16,5,21,12</sub> | 4.8<br><sub>-,6,2,11,0</sub> |  | 3.2<br><sub>-,1,2,3,5</sub> |  | 1.3<br><sub>-,0,0,3,3</sub> |  | 0.4<br><sub>-,2,0,3,0</sub> |  | 0.4 | 0.3 | 0.7 | 9.3 |
| Noa Essengue | 99% | 12.5<br><sub>-,-,14,-,12</sub> | 5.5<br><sub>-,-,9,-,7</sub> |  | 2.5<br><sub>-,-,5,-,2</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.5<br><sub>-,-,1,-,0</sub> |  | 0.5 | 0.2 | 0.7 | 8.7 |
| Leonard Miller | 58% | 11.9<br><sub>-,21,9,20,-</sub> | 5.6<br><sub>-,15,2,14,-</sub> |  | 3.1<br><sub>-,4,2,7,-</sub> |  | 0.7<br><sub>-,2,1,0,-</sub> |  | 0.4<br><sub>-,1,0,1,-</sub> |  | 0.3 | 0.3 | 0.6 | 9.4 |
| Jordan Hawkins | 91% | 10.1<br><sub>4,10,-,7,-</sub> | 4.5<br><sub>0,4,-,7,-</sub> |  | 1.2<br><sub>1,0,-,2,-</sub> |  | 0.8<br><sub>0,1,-,2,-</sub> |  | 0.5<br><sub>0,0,-,1,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.5 |
| Dailyn Swain | 52% | 7.0<br><sub>-,8,-,8,-</sub> | 2.9<br><sub>-,3,-,2,-</sub> |  | 0.8<br><sub>-,0,-,0,-</sub> |  | 1.1<br><sub>-,1,-,2,-</sub> |  | 0.1<br><sub>-,0,-,0,-</sub> |  | 0.3 | 0.1 | 0.6 | 4.8 |
| Drew Peterson | 64% | 6.5<br><sub>-,-,-,7,-</sub> | 1.9<br><sub>-,-,-,2,-</sub> |  | 1.3<br><sub>-,-,-,3,-</sub> |  | 0.4<br><sub>-,-,-,3,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.6 |

</details>

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels | 99% | 34.9<br><sub>33,34,31,35,26</sub> | 12.6<br><sub>8,6,2,22,13</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 8.7<br><sub>9,6,6,14,8</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 6.5<br><sub>7,7,6,4,3</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 0.5<br><sub>0,0,0,2,1</sub> | 0.5<br><sub>o 39% · u 61%</sub> | 3.0 | 0.5 | 1.8 | 27.8 |
| Nickeil Alexander-Walker | 99% | 34.7<br><sub>32,36,32,31,26</sub> | 23.4<br><sub>24,22,19,12,7</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>7,3,2,4,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.9<br><sub>6,2,5,4,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>3,3,1,1,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.3 | 0.7 | 2.4 | 30.9 |
| Onyeka Okongwu | 99% | 33.1<br><sub>26,36,26,33,25</sub> | 20.2<br><sub>9,28,21,29,12</sub> | 15.5 · –<br><sub>o 54% · u 46%</sub> | 8.4<br><sub>8,10,5,8,9</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>3,5,2,3,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>1,6,3,3,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.1 | 1.1 | 1.7 | 32.0 |
| Kingston Flemings | 96% | 33.1<br><sub>33,36,26,35,30</sub> | 13.1<br><sub>12,14,11,12,13</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>2,6,2,1,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>6,8,5,8,5</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 0.7<br><sub>2,0,0,0,0</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.3 | 2.8 | 24.0 |
| Luguentz Dort | 99% | 31.5<br><sub>30,33,29,33,23</sub> | 13.4<br><sub>6,15,27,19,2</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>4,5,9,2,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>0,2,4,0,1</sub> |  | 1.9<br><sub>2,3,4,4,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.3 | 1.2 | 19.3 |
| Zuby Ejiofor | 98% | 27.8<br><sub>18,18,21,20,29</sub> | 11.7<br><sub>8,12,13,6,10</sub> | 7.5 · –<br><sub>o 56% · u 44%</sub> | 6.8<br><sub>3,1,9,3,10</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,0,0,3,1</sub> |  | 1.2<br><sub>1,2,2,0,1</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.7 | 1.1 | 20.3 |
| Jalen Wilson | 52% | 20.7<br><sub>6,-,4,-,26</sub> | 9.4<br><sub>3,-,0,-,16</sub> |  | 3.4<br><sub>1,-,0,-,6</sub> |  | 1.3<br><sub>0,-,0,-,1</sub> |  | 1.0<br><sub>1,-,0,-,2</sub> |  | 0.6 | 0.1 | 0.9 | 14.1 |
| Jock Landale | 88% | 19.4<br><sub>22,12,21,15,19</sub> | 9.1<br><sub>9,0,11,5,11</sub> |  | 5.2<br><sub>5,3,6,3,6</sub> |  | 1.8<br><sub>4,2,2,1,2</sub> |  | 0.7<br><sub>0,0,0,0,1</sub> |  | 0.5 | 0.6 | 0.9 | 16.0 |
| RayJ Dennis | 72% | 18.7<br><sub>9,11,22,13,23</sub> | 7.8<br><sub>5,2,9,2,9</sub> |  | 2.7<br><sub>0,0,4,2,5</sub> |  | 3.1<br><sub>1,0,5,2,2</sub> |  | 0.8<br><sub>1,0,0,0,1</sub> |  | 0.7 | 0.2 | 1.1 | 13.6 |
| Dorian Finney-Smith | 58% | 12.9<br><sub>-,4,-,8,9</sub> | 2.9<br><sub>-,2,-,0,0</sub> |  | 1.8<br><sub>-,1,-,0,0</sub> |  | 0.8<br><sub>-,0,-,0,1</sub> |  | 0.3<br><sub>-,0,-,0,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.5 |

</details>

<details><summary>if Nic Claxton plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels (ATL) | 99% | 34.9<br><sub>33,34,31,35,26</sub> | 12.6<br><sub>8,6,2,22,13</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 8.7<br><sub>9,6,6,14,8</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 6.5<br><sub>7,7,6,4,3</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 0.5<br><sub>0,0,0,2,1</sub> | 0.5<br><sub>o 39% · u 61%</sub> | 3.0 | 0.5 | 1.8 | 27.8 |
| Nickeil Alexander-Walker (ATL) | 99% | 34.7<br><sub>32,36,32,31,26</sub> | 23.4<br><sub>24,22,19,12,7</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>7,3,2,4,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 4.0<br><sub>6,2,5,4,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>3,3,1,1,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.3 | 0.7 | 2.4 | 30.8 |
| Kingston Flemings (ATL) | 96% | 33.2<br><sub>33,36,26,35,30</sub> | 13.1<br><sub>12,14,11,12,13</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>2,6,2,1,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>6,8,5,8,5</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 0.7<br><sub>2,0,0,0,0</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.3 | 2.8 | 24.0 |
| Onyeka Okongwu (ATL) | 99% | 33.1<br><sub>26,36,26,33,25</sub> | 20.2<br><sub>9,28,21,29,12</sub> | 15.5 · –<br><sub>o 54% · u 46%</sub> | 8.4<br><sub>8,10,5,8,9</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 3.4<br><sub>3,5,2,3,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>1,6,3,3,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.1 | 1.1 | 1.7 | 32.0 |
| Luguentz Dort (ATL) | 99% | 31.5<br><sub>30,33,29,33,23</sub> | 13.3<br><sub>6,15,27,19,2</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>4,5,9,2,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>0,2,4,0,1</sub> |  | 1.9<br><sub>2,3,4,4,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.4 | 1.2 | 19.2 |
| Zuby Ejiofor (ATL) | 98% | 27.8<br><sub>18,18,21,20,29</sub> | 11.7<br><sub>8,12,13,6,10</sub> | 7.5 · –<br><sub>o 56% · u 44%</sub> | 6.8<br><sub>3,1,9,3,10</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,0,0,3,1</sub> |  | 1.2<br><sub>1,2,2,0,1</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.7 | 1.1 | 20.3 |
| Jalen Wilson (ATL) | 52% | 20.7<br><sub>6,-,4,-,26</sub> | 9.4<br><sub>3,-,0,-,16</sub> |  | 3.3<br><sub>1,-,0,-,6</sub> |  | 1.3<br><sub>0,-,0,-,1</sub> |  | 1.0<br><sub>1,-,0,-,2</sub> |  | 0.6 | 0.1 | 0.9 | 14.0 |
| Jock Landale (ATL) | 88% | 19.4<br><sub>22,12,21,15,19</sub> | 9.0<br><sub>9,0,11,5,11</sub> |  | 5.2<br><sub>5,3,6,3,6</sub> |  | 1.8<br><sub>4,2,2,1,2</sub> |  | 0.7<br><sub>0,0,0,0,1</sub> |  | 0.5 | 0.6 | 0.9 | 15.9 |
| RayJ Dennis (ATL) | 72% | 18.7<br><sub>9,11,22,13,23</sub> | 7.9<br><sub>5,2,9,2,9</sub> |  | 2.7<br><sub>0,0,4,2,5</sub> |  | 3.1<br><sub>1,0,5,2,2</sub> |  | 0.8<br><sub>1,0,0,0,1</sub> |  | 0.7 | 0.2 | 1.1 | 13.7 |
| Dorian Finney-Smith (ATL) | 58% | 12.8<br><sub>-,4,-,8,9</sub> | 2.9<br><sub>-,2,-,0,0</sub> |  | 1.8<br><sub>-,1,-,0,0</sub> |  | 0.8<br><sub>-,0,-,0,1</sub> |  | 0.3<br><sub>-,0,-,0,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.5 |
| Norman Powell (CHI) | 99% | 28.7<br><sub>31,26,36,23,31</sub> | 19.9<br><sub>24,16,40,12,21</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>1,4,2,0,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>1,0,3,4,0</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 2.1<br><sub>4,2,3,2,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.2 | 2.1 | 24.8 |
| Josh Giddey (CHI) | 99% | 27.9<br><sub>33,24,35,23,32</sub> | 11.0<br><sub>13,2,14,5,11</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>10,4,10,7,8</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 7.8<br><sub>10,6,14,7,9</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 1.2<br><sub>1,0,2,1,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.5 | 2.7 | 25.7 |
| Matas Buzelis (CHI) | 99% | 26.1<br><sub>25,25,31,22,27</sub> | 14.1<br><sub>12,19,14,12,15</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>2,3,8,4,7</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>1,0,4,2,6</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.8<br><sub>3,3,2,2,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.6 | 1.1 | 2.0 | 20.7 |
| Isaac Okoro (CHI) | 99% | 24.2<br><sub>35,24,25,21,27</sub> | 7.5<br><sub>14,2,3,12,3</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>1,4,3,1,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>5,0,1,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9<br><sub>3,0,1,2,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.4 | 0.8 | 11.6 |
| Caleb Wilson (CHI) | 98% | 23.2<br><sub>-,-,-,-,22</sub> | 12.7<br><sub>-,-,-,-,8</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 4.5<br><sub>-,-,-,-,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.7 | 2.0 | 18.8 |
| Nic Claxton (CHI) | 100% | 22.9<br><sub>20,22,32,20,35</sub> | 9.0<br><sub>8,6,17,9,18</sub> | 9.5 · – | 6.2<br><sub>4,4,9,9,15</sub> | 7.5 | 1.9<br><sub>1,1,3,3,1</sub> | 1.5 | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 1.1 | 17.1 |
| Tre Jones (CHI) | 99% | 19.8<br><sub>19,21,20,22,24</sub> | 12.1<br><sub>15,23,12,15,15</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>3,1,5,2,5</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 4.4<br><sub>4,5,4,6,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.3<br><sub>0,1,1,0,0</sub> |  | 0.9 | 0.2 | 1.4 | 19.0 |
| Buddy Hield (CHI) | 98% | 16.1<br><sub>20,18,13,20,17</sub> | 8.1<br><sub>7,3,0,25,8</sub> |  | 2.4<br><sub>4,4,2,4,1</sub> |  | 1.5<br><sub>4,3,2,3,1</sub> |  | 1.4<br><sub>1,1,0,7,2</sub> |  | 0.7 | 0.2 | 0.9 | 12.1 |
| Patrick Williams (CHI) | 98% | 14.6<br><sub>25,27,18,-,-</sub> | 4.8<br><sub>5,8,9,-,-</sub> |  | 2.1<br><sub>3,6,4,-,-</sub> |  | 1.0<br><sub>3,5,0,-,-</sub> |  | 0.6<br><sub>1,2,3,-,-</sub> |  | 0.6 | 0.3 | 0.8 | 7.9 |
| Zach Collins (CHI) | 71% | 11.7<br><sub>-,16,5,21,12</sub> | 4.7<br><sub>-,6,2,11,0</sub> |  | 2.9<br><sub>-,1,2,3,5</sub> |  | 1.2<br><sub>-,0,0,3,3</sub> |  | 0.4<br><sub>-,2,0,3,0</sub> |  | 0.3 | 0.3 | 0.7 | 8.9 |
| Noa Essengue (CHI) | 99% | 11.4<br><sub>-,-,14,-,12</sub> | 4.9<br><sub>-,-,9,-,7</sub> |  | 2.4<br><sub>-,-,5,-,2</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.5<br><sub>-,-,1,-,0</sub> |  | 0.5 | 0.2 | 0.6 | 7.8 |
| Leonard Miller (CHI) | 58% | 9.8<br><sub>-,21,9,20,-</sub> | 4.8<br><sub>-,15,2,14,-</sub> |  | 2.5<br><sub>-,4,2,7,-</sub> |  | 0.6<br><sub>-,2,1,0,-</sub> |  | 0.3<br><sub>-,1,0,1,-</sub> |  | 0.3 | 0.3 | 0.5 | 8.0 |
| Jordan Hawkins (CHI) | 91% | 8.1<br><sub>4,10,-,7,-</sub> | 3.7<br><sub>0,4,-,7,-</sub> |  | 0.9<br><sub>1,0,-,2,-</sub> |  | 0.6<br><sub>0,1,-,2,-</sub> |  | 0.4<br><sub>0,0,-,1,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.3 |
| Dailyn Swain (CHI) | 52% | 6.4<br><sub>-,8,-,8,-</sub> | 2.8<br><sub>-,3,-,2,-</sub> |  | 0.8<br><sub>-,0,-,0,-</sub> |  | 1.1<br><sub>-,1,-,2,-</sub> |  | 0.1<br><sub>-,0,-,0,-</sub> |  | 0.3 | 0.1 | 0.6 | 4.6 |
| Drew Peterson (CHI) | 64% | 6.1<br><sub>-,-,-,7,-</sub> | 1.9<br><sub>-,-,-,2,-</sub> |  | 1.2<br><sub>-,-,-,3,-</sub> |  | 0.4<br><sub>-,-,-,3,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.5 |

</details>

<details><summary>if Corey Kispert plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels (ATL) | 99% | 34.4<br><sub>33,34,31,35,26</sub> | 11.9<br><sub>8,6,2,22,13</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 8.6<br><sub>9,6,6,14,8</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 6.6<br><sub>7,7,6,4,3</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 0.5<br><sub>0,0,0,2,1</sub> | 0.5<br><sub>o 39% · u 61%</sub> | 3.0 | 0.5 | 1.6 | 27.1 |
| Nickeil Alexander-Walker (ATL) | 99% | 33.9<br><sub>32,36,32,31,26</sub> | 22.6<br><sub>24,22,19,12,7</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>7,3,2,4,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.8<br><sub>6,2,5,4,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>3,3,1,1,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.7 | 2.3 | 29.8 |
| Onyeka Okongwu (ATL) | 99% | 32.5<br><sub>26,36,26,33,25</sub> | 18.8<br><sub>9,28,21,29,12</sub> | 15.5 · –<br><sub>o 54% · u 46%</sub> | 8.3<br><sub>8,10,5,8,9</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>3,5,2,3,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>1,6,3,3,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.1 | 1.1 | 1.6 | 30.3 |
| Kingston Flemings (ATL) | 96% | 32.3<br><sub>33,36,26,35,30</sub> | 12.4<br><sub>12,14,11,12,13</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>2,6,2,1,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 7.0<br><sub>6,8,5,8,5</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 0.6<br><sub>2,0,0,0,0</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.3 | 2.6 | 23.1 |
| Luguentz Dort (ATL) | 99% | 29.7<br><sub>30,33,29,33,23</sub> | 12.2<br><sub>6,15,27,19,2</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>4,5,9,2,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>0,2,4,0,1</sub> |  | 1.8<br><sub>2,3,4,4,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.3 | 1.1 | 17.8 |
| Zuby Ejiofor (ATL) | 98% | 24.5<br><sub>18,18,21,20,29</sub> | 10.2<br><sub>8,12,13,6,10</sub> | 7.5 · –<br><sub>o 56% · u 44%</sub> | 6.1<br><sub>3,1,9,3,10</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>1,0,0,3,1</sub> |  | 1.0<br><sub>1,2,2,0,1</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.7 | 0.7 | 1.0 | 17.9 |
| Corey Kispert (ATL) | 100% | 22.6<br><sub>31,21,29,18,-</sub> | 11.9<br><sub>15,9,16,0,-</sub> |  | 3.3<br><sub>3,2,5,2,-</sub> |  | 1.8<br><sub>5,2,0,2,-</sub> |  | 1.8<br><sub>2,1,4,0,-</sub> |  | 0.4 | 0.2 | 0.9 | 16.9 |
| Jalen Wilson (ATL) | 52% | 18.0<br><sub>6,-,4,-,26</sub> | 8.1<br><sub>3,-,0,-,16</sub> |  | 2.9<br><sub>1,-,0,-,6</sub> |  | 1.1<br><sub>0,-,0,-,1</sub> |  | 0.8<br><sub>1,-,0,-,2</sub> |  | 0.5 | 0.1 | 0.8 | 12.1 |
| Jock Landale (ATL) | 88% | 17.7<br><sub>22,12,21,15,19</sub> | 8.3<br><sub>9,0,11,5,11</sub> |  | 4.8<br><sub>5,3,6,3,6</sub> |  | 1.5<br><sub>4,2,2,1,2</sub> |  | 0.6<br><sub>0,0,0,0,1</sub> |  | 0.4 | 0.6 | 0.8 | 14.6 |
| RayJ Dennis (ATL) | 72% | 16.0<br><sub>9,11,22,13,23</sub> | 6.4<br><sub>5,2,9,2,9</sub> |  | 2.4<br><sub>0,0,4,2,5</sub> |  | 2.6<br><sub>1,0,5,2,2</sub> |  | 0.6<br><sub>1,0,0,0,1</sub> |  | 0.6 | 0.2 | 1.0 | 11.3 |
| Dorian Finney-Smith (ATL) | 58% | 9.4<br><sub>-,4,-,8,9</sub> | 2.2<br><sub>-,2,-,0,0</sub> |  | 1.4<br><sub>-,1,-,0,0</sub> |  | 0.6<br><sub>-,0,-,0,1</sub> |  | 0.2<br><sub>-,0,-,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Norman Powell (CHI) | 99% | 30.5<br><sub>31,26,36,23,31</sub> | 20.9<br><sub>24,16,40,12,21</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>1,4,2,0,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>1,0,3,4,0</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 2.2<br><sub>4,2,3,2,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.3 | 2.1 | 26.1 |
| Josh Giddey (CHI) | 99% | 30.0<br><sub>33,24,35,23,32</sub> | 12.1<br><sub>13,2,14,5,11</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>10,4,10,7,8</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 8.6<br><sub>10,6,14,7,9</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>1,0,2,1,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.6 | 2.7 | 28.0 |
| Matas Buzelis (CHI) | 99% | 28.3<br><sub>25,25,31,22,27</sub> | 15.3<br><sub>12,19,14,12,15</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 5.2<br><sub>2,3,8,4,7</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>1,0,4,2,6</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.0<br><sub>3,3,2,2,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.7 | 1.4 | 2.1 | 22.5 |
| Isaac Okoro (CHI) | 99% | 26.5<br><sub>35,24,25,21,27</sub> | 8.4<br><sub>14,2,3,12,3</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>1,4,3,1,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>5,0,1,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>3,0,1,2,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.8 | 0.4 | 0.9 | 13.0 |
| Caleb Wilson (CHI) | 98% | 24.7<br><sub>-,-,-,-,22</sub> | 13.6<br><sub>-,-,-,-,8</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 4.9<br><sub>-,-,-,-,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.7 | 2.0 | 20.1 |
| Tre Jones (CHI) | 99% | 21.4<br><sub>19,21,20,22,24</sub> | 13.1<br><sub>15,23,12,15,15</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>3,1,5,2,5</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 4.8<br><sub>4,5,4,6,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.4<br><sub>0,1,1,0,0</sub> |  | 0.9 | 0.2 | 1.5 | 20.6 |
| Buddy Hield (CHI) | 98% | 17.2<br><sub>20,18,13,20,17</sub> | 8.4<br><sub>7,3,0,25,8</sub> |  | 2.6<br><sub>4,4,2,4,1</sub> |  | 1.6<br><sub>4,3,2,3,1</sub> |  | 1.4<br><sub>1,1,0,7,2</sub> |  | 0.7 | 0.2 | 0.9 | 12.6 |
| Patrick Williams (CHI) | 98% | 16.4<br><sub>25,27,18,-,-</sub> | 5.5<br><sub>5,8,9,-,-</sub> |  | 2.4<br><sub>3,6,4,-,-</sub> |  | 1.1<br><sub>3,5,0,-,-</sub> |  | 0.7<br><sub>1,2,3,-,-</sub> |  | 0.6 | 0.4 | 0.8 | 9.1 |
| Noa Essengue (CHI) | 99% | 12.6<br><sub>-,-,14,-,12</sub> | 5.5<br><sub>-,-,9,-,7</sub> |  | 2.6<br><sub>-,-,5,-,2</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.5<br><sub>-,-,1,-,0</sub> |  | 0.5 | 0.2 | 0.7 | 8.7 |
| Zach Collins (CHI) | 71% | 12.5<br><sub>-,16,5,21,12</sub> | 4.7<br><sub>-,6,2,11,0</sub> |  | 3.2<br><sub>-,1,2,3,5</sub> |  | 1.3<br><sub>-,0,0,3,3</sub> |  | 0.4<br><sub>-,2,0,3,0</sub> |  | 0.4 | 0.3 | 0.7 | 9.2 |
| Leonard Miller (CHI) | 58% | 11.7<br><sub>-,21,9,20,-</sub> | 5.6<br><sub>-,15,2,14,-</sub> |  | 3.1<br><sub>-,4,2,7,-</sub> |  | 0.7<br><sub>-,2,1,0,-</sub> |  | 0.4<br><sub>-,1,0,1,-</sub> |  | 0.3 | 0.3 | 0.6 | 9.3 |
| Jordan Hawkins (CHI) | 91% | 10.2<br><sub>4,10,-,7,-</sub> | 4.6<br><sub>0,4,-,7,-</sub> |  | 1.1<br><sub>1,0,-,2,-</sub> |  | 0.8<br><sub>0,1,-,2,-</sub> |  | 0.5<br><sub>0,0,-,1,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.5 |
| Dailyn Swain (CHI) | 52% | 6.9<br><sub>-,8,-,8,-</sub> | 2.9<br><sub>-,3,-,2,-</sub> |  | 0.8<br><sub>-,0,-,0,-</sub> |  | 1.1<br><sub>-,1,-,2,-</sub> |  | 0.1<br><sub>-,0,-,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.8 |
| Drew Peterson (CHI) | 64% | 6.6<br><sub>-,-,-,7,-</sub> | 1.9<br><sub>-,-,-,2,-</sub> |  | 1.3<br><sub>-,-,-,3,-</sub> |  | 0.4<br><sub>-,-,-,3,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.7 |

</details>

<details><summary>if CJ McCollum plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels (ATL) | 99% | 34.9<br><sub>33,34,31,35,26</sub> | 11.8<br><sub>8,6,2,22,13</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 8.7<br><sub>9,6,6,14,8</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 6.5<br><sub>7,7,6,4,3</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 0.5<br><sub>0,0,0,2,1</sub> | 0.5<br><sub>o 39% · u 61%</sub> | 3.0 | 0.5 | 1.8 | 27.0 |
| Nickeil Alexander-Walker (ATL) | 99% | 34.6<br><sub>32,36,32,31,26</sub> | 21.9<br><sub>24,22,19,12,7</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>7,3,2,4,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 4.0<br><sub>6,2,5,4,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>3,3,1,1,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.7 | 2.4 | 29.4 |
| Onyeka Okongwu (ATL) | 99% | 33.2<br><sub>26,36,26,33,25</sub> | 19.0<br><sub>9,28,21,29,12</sub> | 15.5 · –<br><sub>o 54% · u 46%</sub> | 8.5<br><sub>8,10,5,8,9</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>3,5,2,3,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>1,6,3,3,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.1 | 1.1 | 1.6 | 30.8 |
| Kingston Flemings (ATL) | 96% | 33.1<br><sub>33,36,26,35,30</sub> | 12.3<br><sub>12,14,11,12,13</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>2,6,2,1,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>6,8,5,8,5</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 0.7<br><sub>2,0,0,0,0</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.3 | 2.8 | 23.2 |
| Luguentz Dort (ATL) | 99% | 31.5<br><sub>30,33,29,33,23</sub> | 12.5<br><sub>6,15,27,19,2</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>4,5,9,2,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>0,2,4,0,1</sub> |  | 1.9<br><sub>2,3,4,4,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.4 | 1.2 | 18.4 |
| Zuby Ejiofor (ATL) | 98% | 27.8<br><sub>18,18,21,20,29</sub> | 11.0<br><sub>8,12,13,6,10</sub> | 7.5 · –<br><sub>o 56% · u 44%</sub> | 6.8<br><sub>3,1,9,3,10</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,0,0,3,1</sub> |  | 1.2<br><sub>1,2,2,0,1</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.7 | 1.1 | 19.6 |
| CJ McCollum (ATL) | 100% | 24.9<br><sub>-,-,-,-,-</sub> | 14.6<br><sub>-,-,-,-,-</sub> | 11.5 · – | 2.8<br><sub>-,-,-,-,-</sub> |  | 3.4<br><sub>-,-,-,-,-</sub> | 2.5 | 1.7<br><sub>-,-,-,-,-</sub> | 1.5 | 1.0 | 0.5 | 1.9 | 20.9 |
| Jalen Wilson (ATL) | 52% | 20.8<br><sub>6,-,4,-,26</sub> | 8.9<br><sub>3,-,0,-,16</sub> |  | 3.4<br><sub>1,-,0,-,6</sub> |  | 1.3<br><sub>0,-,0,-,1</sub> |  | 1.0<br><sub>1,-,0,-,2</sub> |  | 0.6 | 0.1 | 0.9 | 13.6 |
| Jock Landale (ATL) | 88% | 19.4<br><sub>22,12,21,15,19</sub> | 8.5<br><sub>9,0,11,5,11</sub> |  | 5.2<br><sub>5,3,6,3,6</sub> |  | 1.8<br><sub>4,2,2,1,2</sub> |  | 0.7<br><sub>0,0,0,0,1</sub> |  | 0.5 | 0.6 | 0.9 | 15.4 |
| RayJ Dennis (ATL) | 72% | 18.8<br><sub>9,11,22,13,23</sub> | 7.4<br><sub>5,2,9,2,9</sub> |  | 2.7<br><sub>0,0,4,2,5</sub> |  | 3.1<br><sub>1,0,5,2,2</sub> |  | 0.8<br><sub>1,0,0,0,1</sub> |  | 0.7 | 0.2 | 1.1 | 13.2 |
| Dorian Finney-Smith (ATL) | 58% | 12.7<br><sub>-,4,-,8,9</sub> | 2.7<br><sub>-,2,-,0,0</sub> |  | 1.8<br><sub>-,1,-,0,0</sub> |  | 0.8<br><sub>-,0,-,0,1</sub> |  | 0.3<br><sub>-,0,-,0,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.3 |
| Norman Powell (CHI) | 99% | 30.4<br><sub>31,26,36,23,31</sub> | 21.0<br><sub>24,16,40,12,21</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>1,4,2,0,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>1,0,3,4,0</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 2.2<br><sub>4,2,3,2,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.3 | 2.1 | 26.1 |
| Josh Giddey (CHI) | 99% | 30.1<br><sub>33,24,35,23,32</sub> | 12.0<br><sub>13,2,14,5,11</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>10,4,10,7,8</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 8.6<br><sub>10,6,14,7,9</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>1,0,2,1,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.6 | 2.7 | 28.0 |
| Matas Buzelis (CHI) | 99% | 28.3<br><sub>25,25,31,22,27</sub> | 15.2<br><sub>12,19,14,12,15</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 5.2<br><sub>2,3,8,4,7</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>1,0,4,2,6</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.0<br><sub>3,3,2,2,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.7 | 1.4 | 2.1 | 22.5 |
| Isaac Okoro (CHI) | 99% | 26.5<br><sub>35,24,25,21,27</sub> | 8.4<br><sub>14,2,3,12,3</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>1,4,3,1,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>5,0,1,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>3,0,1,2,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.8 | 0.4 | 0.9 | 13.0 |
| Caleb Wilson (CHI) | 98% | 24.7<br><sub>-,-,-,-,22</sub> | 13.6<br><sub>-,-,-,-,8</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 4.9<br><sub>-,-,-,-,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.7 | 2.0 | 20.2 |
| Tre Jones (CHI) | 99% | 21.3<br><sub>19,21,20,22,24</sub> | 13.0<br><sub>15,23,12,15,15</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>3,1,5,2,5</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>4,5,4,6,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.4<br><sub>0,1,1,0,0</sub> |  | 0.9 | 0.2 | 1.5 | 20.4 |
| Buddy Hield (CHI) | 98% | 17.2<br><sub>20,18,13,20,17</sub> | 8.4<br><sub>7,3,0,25,8</sub> |  | 2.6<br><sub>4,4,2,4,1</sub> |  | 1.6<br><sub>4,3,2,3,1</sub> |  | 1.4<br><sub>1,1,0,7,2</sub> |  | 0.7 | 0.2 | 0.9 | 12.6 |
| Patrick Williams (CHI) | 98% | 16.5<br><sub>25,27,18,-,-</sub> | 5.5<br><sub>5,8,9,-,-</sub> |  | 2.4<br><sub>3,6,4,-,-</sub> |  | 1.1<br><sub>3,5,0,-,-</sub> |  | 0.7<br><sub>1,2,3,-,-</sub> |  | 0.6 | 0.4 | 0.8 | 9.1 |
| Noa Essengue (CHI) | 99% | 12.6<br><sub>-,-,14,-,12</sub> | 5.5<br><sub>-,-,9,-,7</sub> |  | 2.6<br><sub>-,-,5,-,2</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.5<br><sub>-,-,1,-,0</sub> |  | 0.5 | 0.2 | 0.7 | 8.7 |
| Zach Collins (CHI) | 71% | 12.5<br><sub>-,16,5,21,12</sub> | 4.8<br><sub>-,6,2,11,0</sub> |  | 3.2<br><sub>-,1,2,3,5</sub> |  | 1.2<br><sub>-,0,0,3,3</sub> |  | 0.4<br><sub>-,2,0,3,0</sub> |  | 0.4 | 0.3 | 0.7 | 9.2 |
| Leonard Miller (CHI) | 58% | 11.9<br><sub>-,21,9,20,-</sub> | 5.7<br><sub>-,15,2,14,-</sub> |  | 3.1<br><sub>-,4,2,7,-</sub> |  | 0.7<br><sub>-,2,1,0,-</sub> |  | 0.4<br><sub>-,1,0,1,-</sub> |  | 0.3 | 0.3 | 0.6 | 9.5 |
| Jordan Hawkins (CHI) | 91% | 10.1<br><sub>4,10,-,7,-</sub> | 4.6<br><sub>0,4,-,7,-</sub> |  | 1.2<br><sub>1,0,-,2,-</sub> |  | 0.8<br><sub>0,1,-,2,-</sub> |  | 0.5<br><sub>0,0,-,1,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.5 |
| Dailyn Swain (CHI) | 52% | 6.9<br><sub>-,8,-,8,-</sub> | 2.9<br><sub>-,3,-,2,-</sub> |  | 0.8<br><sub>-,0,-,0,-</sub> |  | 1.1<br><sub>-,1,-,2,-</sub> |  | 0.1<br><sub>-,0,-,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.8 |
| Drew Peterson (CHI) | 64% | 6.6<br><sub>-,-,-,7,-</sub> | 1.9<br><sub>-,-,-,2,-</sub> |  | 1.3<br><sub>-,-,-,3,-</sub> |  | 0.4<br><sub>-,-,-,3,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.7 |

</details>


### ORL @ CHA
Out: Kon Knueppel (CHA), Coby White (CHA), Paolo Banchero (ORL), Goga Bitadze (ORL), Jonathan Isaac (ORL), Noah Penda (ORL), Franz Wagner (ORL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Vucevic REB under 6.5 | ORL @ CHA | draftkings | 2.01 | 2.01 | 1.68 | 59.6% | 46.5% | 49.8% | +0.2% | +19.7% | 0.0% |
| Grayson Allen 3PM under 2.5 | ORL @ CHA | draftkings | 2.02 | 2.02 | 1.69 | 59.2% | 46.3% | 49.6% | +0.1% | +19.5% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.1–109.1 | ORL 42% | 2.40 / 1.71 | CHA -3.5 | 215.5 | CHA -1.5 covers 55%; o204.5 71% |
| Expected (weighted by chance each plays) | 106.4–109.0 | ORL 43% | 2.33 / 1.75 | CHA -2.5 | 215.5 | CHA -1.5 covers 54%; o204.5 72% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jase Richardson (ORL) | Questionable | 55% | 10.1 | 3.5 | 1.1 | 1.1 | 0.2 | 0.5 | 0.1 | 0.4 | 5.7 | small |

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Desmond Bane | 99% | 35.7<br><sub>35,27,39,38,29</sub> | 20.7<br><sub>22,30,28,29,19</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>2,2,3,2,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>4,2,4,6,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>5,7,4,3,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.4 | 1.9 | 28.1 |
| Anthony Black | 99% | 33.9<br><sub>26,28,34,37,36</sub> | 14.8<br><sub>4,11,19,18,20</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>5,5,3,7,7</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>4,4,3,6,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>0,1,3,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.6 | 0.7 | 2.4 | 24.3 |
| Tristan da Silva | 98% | 32.9<br><sub>36,31,39,35,28</sub> | 14.0<br><sub>17,13,10,17,16</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>4,4,6,3,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>2,2,3,0,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>3,3,2,3,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.2 | 1.3 | 19.7 |
| Wendell Carter Jr. | 99% | 32.4<br><sub>35,26,35,36,28</sub> | 11.5<br><sub>7,15,10,7,13</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 7.5<br><sub>10,7,3,12,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>2,2,2,4,6</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.0<br><sub>1,0,1,1,2</sub> |  | 0.7 | 0.7 | 1.3 | 21.1 |
| Jalen Suggs | 99% | 31.9<br><sub>32,25,35,33,31</sub> | 15.9<br><sub>21,22,15,8,9</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>9,2,7,7,2</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 5.2<br><sub>3,11,9,3,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>2,2,3,1,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.6 | 0.5 | 2.9 | 26.1 |
| Nikola Vucevic | 96% | 24.8<br><sub>31,26,25,28,26</sub> | 9.2<br><sub>3,18,16,7,2</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>9,7,8,12,7</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>6,3,1,4,4</sub> | 2.5<br><sub>o 42% · u 57%</sub> | 1.0<br><sub>1,2,3,1,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.5 | 0.5 | 0.8 | 17.9 |
| Kevin Porter Jr. | 96% | 20.2<br><sub>23,19,15,5,24</sub> | 11.1<br><sub>13,12,10,3,27</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>4,3,2,2,8</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.2<br><sub>1,2,3,0,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.8<br><sub>0,1,0,1,4</sub> |  | 1.1 | 0.2 | 1.7 | 17.7 |
| Jamal Cain | 76% | 15.1<br><sub>-,6,1,11,16</sub> | 5.0<br><sub>-,5,0,5,4</sub> |  | 2.8<br><sub>-,5,1,5,1</sub> |  | 0.6<br><sub>-,0,0,1,0</sub> |  | 0.5<br><sub>-,1,0,1,0</sub> |  | 0.4 | 0.2 | 0.6 | 8.5 |
| Jevon Carter | 88% | 13.5<br><sub>-,17,4,17,11</sub> | 4.3<br><sub>-,0,0,0,0</sub> |  | 1.2<br><sub>-,4,0,1,1</sub> |  | 1.3<br><sub>-,1,2,0,1</sub> |  | 0.6<br><sub>-,0,0,0,0</sub> |  | 0.6 | 0.1 | 0.4 | 6.8 |
| Colin Castleton | 58% | 11.3<br><sub>-,17,12,-,5</sub> | 3.3<br><sub>-,2,6,-,0</sub> |  | 2.8<br><sub>-,3,6,-,0</sub> |  | 0.6<br><sub>-,1,1,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.2 | 0.3 | 0.5 | 6.7 |
| Alex Morales | 58% | 8.8<br><sub>-,6,1,-,5</sub> | 2.1<br><sub>-,5,0,-,3</sub> |  | 1.3<br><sub>-,0,0,-,1</sub> |  | 0.7<br><sub>-,1,0,-,0</sub> |  | 0.1<br><sub>-,0,0,-,1</sub> |  | 0.3 | 0.1 | 0.3 | 4.1 |

</details>

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 92% | 33.4<br><sub>43,37,36,34,-</sub> | 18.6<br><sub>28,17,23,31,-</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 8.0<br><sub>8,16,9,10,-</sub> | 8.5<br><sub>o 43% · u 57%</sub> | 2.9<br><sub>3,3,4,3,-</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>2,2,6,3,-</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9 | 1.0 | 2.7 | 29.4 |
| Brandon Miller | 99% | 32.1<br><sub>38,31,39,36,36</sub> | 21.4<br><sub>18,14,35,19,33</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>2,5,3,5,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>4,3,3,7,4</sub> | 2.5<br><sub>o 62% · u 38%</sub> | 2.8<br><sub>2,2,4,2,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.6 | 2.2 | 29.5 |
| Grayson Allen | 99% | 28.5<br><sub>39,36,8,-,34</sub> | 13.5<br><sub>8,22,0,-,24</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>4,6,1,-,6</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 3.0<br><sub>2,4,1,-,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>0,5,0,-,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.3 | 1.5 | 19.6 |
| Dennis Schroder | 96% | 26.4<br><sub>16,18,26,33,34</sub> | 10.1<br><sub>2,6,19,20,17</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>0,6,3,2,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>4,3,4,5,7</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.0<br><sub>0,0,3,3,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.7 | 0.2 | 1.9 | 17.3 |
| Moussa Diabate | 90% | 24.8<br><sub>36,21,-,-,-</sub> | 8.3<br><sub>5,3,-,-,-</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 7.9<br><sub>9,7,-,-,-</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>4,4,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.8 | 0.9 | 1.2 | 18.2 |
| Grant Williams | 98% | 22.6<br><sub>13,11,26,24,31</sub> | 8.8<br><sub>5,0,20,3,19</sub> | 6.5 · –<br><sub>o 55% · u 45%</sub> | 3.1<br><sub>1,1,1,3,6</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.4<br><sub>0,0,1,1,0</sub> |  | 1.4<br><sub>1,0,3,1,4</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.5 | 0.9 | 13.2 |
| Ryan Kalkbrenner | 99% | 22.3<br><sub>17,26,31,26,28</sub> | 6.3<br><sub>4,10,7,3,6</sub> | 4.5 · –<br><sub>o 53% · u 47%</sub> | 6.0<br><sub>6,7,9,5,4</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>0,2,6,4,1</sub> |  | 0.0<br><sub>0,0,0,1,0</sub> |  | 0.5 | 1.3 | 1.0 | 14.0 |
| Christian Anderson | 99% | 19.9<br><sub>14,18,23,26,20</sub> | 7.8<br><sub>2,7,2,6,7</sub> |  | 2.1<br><sub>3,4,2,1,1</sub> |  | 3.0<br><sub>1,2,6,1,6</sub> |  | 1.2<br><sub>0,2,0,2,1</sub> |  | 0.5 | 0.2 | 1.2 | 12.8 |
| Sion James | 80% | 15.4<br><sub>-,-,9,20,15</sub> | 4.6<br><sub>-,-,4,15,8</sub> |  | 2.3<br><sub>-,-,1,2,2</sub> |  | 1.5<br><sub>-,-,3,1,1</sub> |  | 0.5<br><sub>-,-,0,3,2</sub> |  | 0.5 | 0.1 | 0.6 | 8.4 |
| Hannes Steinbach | 67% | 14.6<br><sub>-,-,14,16,19</sub> | 4.9<br><sub>-,-,6,6,4</sub> |  | 4.6<br><sub>-,-,4,5,7</sub> |  | 0.8<br><sub>-,-,1,0,2</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.2 | 0.5 | 0.6 | 10.3 |
| Tidjane Salaun | 91% | 14.0<br><sub>12,15,15,12,16</sub> | 5.7<br><sub>6,10,6,0,11</sub> |  | 3.0<br><sub>2,2,2,4,5</sub> |  | 0.7<br><sub>1,0,0,2,0</sub> |  | 0.8<br><sub>2,2,2,0,3</sub> |  | 0.4 | 0.3 | 0.5 | 9.3 |
| Royce O'Neale | 52% | 11.4<br><sub>-,-,-,14,6</sub> | 3.5<br><sub>-,-,-,8,0</sub> |  | 1.7<br><sub>-,-,-,0,0</sub> |  | 0.7<br><sub>-,-,-,1,0</sub> |  | 0.5<br><sub>-,-,-,2,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.8 |
| Michael Ajayi | 16% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Kylan Boswell | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| PJ Hall | 23% | 6.6<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.5 | 5.0 |
| Liam McNeeley | 38% | 5.8<br><sub>-,-,1,-,-</sub> | 2.2<br><sub>-,-,0,-,-</sub> |  | 1.1<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.7 |

</details>


### LAC @ IND
Out: Tyrese Haliburton (IND), Quenton Jackson (IND), Ben Sheppard (IND), Bradley Beal (LAC)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.1–113.8 | LAC 29% | 3.42 / 1.41 | IND -7.5 | 219.5 | IND -6.5 covers 54%; o224.5 40% |
| Expected (weighted by chance each plays) | 107.2–115.3 | LAC 29% | 3.47 / 1.40 | IND -7.5 | 222.5 | IND -6.5 covers 54%; o224.5 45% |
| if Darius Garland plays | 108.0–114.5 | LAC 32% | 3.12 / 1.47 | IND -6.5 | 222.5 | IND -6.5 covers 50%; o224.5 45% |
| if Pascal Siakam plays | 105.9–115.6 | LAC 25% | 4.05 / 1.33 | IND -9.5 | 221.5 | IND -6.5 covers 59%; o224.5 43% |
| if Baba Miller plays | 107.0–114.1 | LAC 31% | 3.26 / 1.44 | IND -7.5 | 220.5 | IND -6.5 covers 52%; o224.5 42% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland (LAC) | Questionable | 55% | 29.4 | 17.6 | 2.3 | 6.2 | 2.1 | 1.0 | 0.2 | 3.0 | 26.1 | full tables below |
| Pascal Siakam (IND) | Questionable | 55% | 31.2 | 22.0 | 5.7 | 4.0 | 1.7 | 0.9 | 0.4 | 1.9 | 31.7 | full tables below |
| Baba Miller (LAC) | Questionable | 55% | 25.5 | 10.7 | 4.8 | 2.6 | 0.6 | 0.9 | 0.8 | 1.6 | 18.1 | full tables below |
| Isaiah Jackson (LAC) | Questionable | 55% | 14.7 | 6.0 | 4.4 | 1.2 | 0.1 | 0.8 | 0.8 | 0.8 | 11.6 | small |

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Max Strus | 99% | 32.7<br><sub>36,20,37,20,33</sub> | 11.8<br><sub>25,5,18,5,11</sub> |  | 5.8<br><sub>5,4,12,3,9</sub> |  | 3.4<br><sub>2,1,4,2,4</sub> |  | 2.1<br><sub>7,1,4,0,1</sub> |  | 1.0 | 0.2 | 1.6 | 21.0 |
| Brandon Ingram | 98% | 32.4<br><sub>30,24,36,29,-</sub> | 19.3<br><sub>22,6,11,19,-</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 4.9<br><sub>3,3,3,1,-</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>2,0,6,0,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>3,1,1,2,-</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.6 | 3.0 | 28.2 |
| Aaron Gordon | 99% | 30.4<br><sub>-,23,32,22,30</sub> | 14.0<br><sub>-,13,19,10,13</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>-,7,4,6,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>-,1,5,3,7</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>-,0,2,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.8 | 0.5 | 1.7 | 23.7 |
| Brook Lopez | 99% | 29.1<br><sub>28,20,22,22,35</sub> | 13.7<br><sub>21,12,18,14,21</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>8,0,7,2,9</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>1,1,3,0,2</sub> |  | 1.9<br><sub>3,4,5,1,6</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.8 | 1.3 | 1.2 | 21.4 |
| Kobe Sanders | 96% | 27.9<br><sub>29,19,26,18,29</sub> | 10.3<br><sub>9,4,16,4,15</sub> |  | 3.1<br><sub>0,1,4,2,1</sub> |  | 2.1<br><sub>2,2,0,2,1</sub> |  | 1.5<br><sub>1,0,4,1,5</sub> |  | 1.0 | 0.3 | 1.4 | 15.6 |
| Keaton Wagler | 99% | 27.3<br><sub>28,31,-,17,24</sub> | 14.0<br><sub>9,7,-,7,19</sub> |  | 4.0<br><sub>3,5,-,4,5</sub> |  | 3.1<br><sub>2,2,-,1,5</sub> |  | 1.6<br><sub>1,0,-,0,4</sub> |  | 0.8 | 0.2 | 2.0 | 21.1 |
| Jalen Pickett | 66% | 23.1<br><sub>-,23,17,25,21</sub> | 8.0<br><sub>-,5,6,7,6</sub> |  | 2.8<br><sub>-,0,0,3,3</sub> |  | 4.1<br><sub>-,5,5,7,3</sub> |  | 1.0<br><sub>-,1,0,2,0</sub> |  | 0.7 | 0.2 | 1.2 | 14.8 |
| Cam Christie | 76% | 21.8<br><sub>-,9,6,9,30</sub> | 7.6<br><sub>-,11,0,2,7</sub> |  | 2.8<br><sub>-,3,0,1,2</sub> |  | 1.8<br><sub>-,1,1,1,3</sub> |  | 0.8<br><sub>-,3,0,0,1</sub> |  | 0.8 | 0.2 | 1.0 | 12.2 |
| Gradey Dick | 86% | 21.6<br><sub>17,19,13,20,21</sub> | 9.1<br><sub>5,2,5,7,14</sub> |  | 4.1<br><sub>6,11,3,6,4</sub> |  | 1.4<br><sub>2,3,3,2,0</sub> |  | 0.9<br><sub>1,0,1,0,2</sub> |  | 0.8 | 0.2 | 1.0 | 14.6 |
| Yanic Konan Niederhauser | 93% | 17.3<br><sub>-,20,15,14,13</sub> | 6.8<br><sub>-,10,8,7,9</sub> |  | 4.8<br><sub>-,6,5,5,2</sub> |  | 0.8<br><sub>-,0,0,2,0</sub> |  | 0.2<br><sub>-,1,0,0,0</sub> |  | 0.4 | 0.8 | 1.2 | 12.3 |
| Zeke Nnaji | 48% | 12.7<br><sub>-,-,-,7,-</sub> | 4.5<br><sub>-,-,-,2,-</sub> |  | 2.9<br><sub>-,-,-,3,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.6 | 0.6 | 8.1 |

</details>

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 98% | 32.5<br><sub>33,37,27,31,26</sub> | 15.1<br><sub>21,12,4,10,2</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>5,2,5,4,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 8.4<br><sub>10,9,9,6,7</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>3,2,0,1,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.1 | 2.7 | 26.6 |
| Aaron Nesmith | 98% | 31.5<br><sub>31,33,26,34,-</sub> | 17.2<br><sub>16,23,24,18,-</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>4,4,3,1,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>2,5,2,3,-</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>3,4,3,4,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.4 | 1.8 | 24.3 |
| Kelly Oubre Jr. | 98% | 29.4<br><sub>26,29,26,30,29</sub> | 14.8<br><sub>12,11,6,18,14</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 4.6<br><sub>1,3,7,8,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>2,0,0,0,0</sub> |  | 1.8<br><sub>1,1,1,2,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.7 | 1.3 | 20.7 |
| Ivica Zubac | 98% | 28.5<br><sub>29,25,27,34,25</sub> | 14.5<br><sub>16,8,13,14,13</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 11.3<br><sub>13,9,8,14,11</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>1,0,1,2,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 1.8 | 28.0 |
| Obi Toppin | 98% | 22.1<br><sub>17,20,23,17,23</sub> | 13.1<br><sub>16,12,25,6,13</sub> |  | 4.6<br><sub>7,5,5,2,4</sub> |  | 2.1<br><sub>2,3,0,1,2</sub> |  | 1.7<br><sub>4,2,5,1,3</sub> |  | 0.6 | 0.2 | 1.2 | 19.8 |
| Jalen Slawson | 98% | 18.0<br><sub>13,16,8,7,21</sub> | 5.8<br><sub>0,6,0,3,11</sub> |  | 4.2<br><sub>2,2,1,3,5</sub> |  | 2.1<br><sub>1,2,0,0,3</sub> |  | 0.5<br><sub>0,2,0,1,2</sub> |  | 1.0 | 0.7 | 1.0 | 12.1 |
| Blake Wesley | 86% | 17.5<br><sub>16,19,27,14,19</sub> | 5.1<br><sub>7,3,2,5,2</sub> |  | 2.0<br><sub>1,3,5,0,1</sub> |  | 2.5<br><sub>1,6,6,0,1</sub> |  | 0.4<br><sub>1,1,0,1,0</sub> |  | 0.8 | 0.2 | 1.1 | 9.6 |
| Braden Smith | 80% | 17.3<br><sub>-,-,-,-,21</sub> | 5.1<br><sub>-,-,-,-,4</sub> |  | 2.1<br><sub>-,-,-,-,2</sub> |  | 3.5<br><sub>-,-,-,-,3</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.8 | 0.2 | 1.3 | 10.6 |
| Jarace Walker | 32% | 16.5<br><sub>-,-,4,-,23</sub> | 7.6<br><sub>-,-,3,-,13</sub> |  | 3.9<br><sub>-,-,1,-,4</sub> |  | 2.0<br><sub>-,-,0,-,4</sub> |  | 0.8<br><sub>-,-,1,-,2</sub> |  | 0.6 | 0.2 | 1.1 | 13.5 |
| T.J. McConnell | 88% | 16.3<br><sub>16,-,21,17,10</sub> | 8.7<br><sub>13,-,6,10,2</sub> |  | 2.4<br><sub>2,-,4,3,3</sub> |  | 5.1<br><sub>6,-,8,4,5</sub> |  | 0.2<br><sub>0,-,0,0,0</sub> |  | 1.0 | 0.2 | 1.4 | 16.2 |
| Jay Huff | 67% | 15.4<br><sub>-,10,5,-,23</sub> | 7.8<br><sub>-,0,2,-,21</sub> |  | 3.0<br><sub>-,2,1,-,3</sub> |  | 1.0<br><sub>-,0,0,-,1</sub> |  | 0.9<br><sub>-,0,0,-,3</sub> |  | 0.3 | 0.8 | 0.8 | 11.8 |
| Kobe Brown | 58% | 13.9<br><sub>-,-,-,-,15</sub> | 5.1<br><sub>-,-,-,-,5</sub> |  | 2.7<br><sub>-,-,-,-,5</sub> |  | 1.2<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.8 | 9.0 |
| Larry Nance Jr. | 88% | 13.5<br><sub>16,5,11,12,6</sub> | 4.9<br><sub>7,7,4,5,2</sub> |  | 2.8<br><sub>3,1,0,3,1</sub> |  | 0.9<br><sub>2,0,0,0,0</sub> |  | 0.5<br><sub>1,1,0,1,0</sub> |  | 0.6 | 0.2 | 0.6 | 8.7 |
| Johnny Furphy | 98% | 12.3<br><sub>7,10,10,12,-</sub> | 4.0<br><sub>0,4,2,9,-</sub> |  | 3.0<br><sub>3,2,1,5,-</sub> |  | 0.9<br><sub>0,1,0,0,-</sub> |  | 0.3<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.2 | 0.7 | 7.9 |

</details>

<details><summary>if Pascal Siakam plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Pascal Siakam (IND) | 100% | 31.2<br><sub>36,36,25,34,-</sub> | 22.0<br><sub>24,22,20,20,-</sub> | 22.5 · – | 5.7<br><sub>5,5,8,5,-</sub> | 5.5 | 4.0<br><sub>3,2,1,8,-</sub> | 3.5 | 1.7<br><sub>2,2,1,2,-</sub> | 1.5 | 0.9 | 0.4 | 1.9 | 31.7 |
| Andrew Nembhard (IND) | 98% | 30.5<br><sub>33,37,27,31,26</sub> | 12.6<br><sub>21,12,4,10,2</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>5,2,5,4,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 7.8<br><sub>10,9,9,6,7</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>3,2,0,1,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.1 | 2.3 | 23.2 |
| Aaron Nesmith (IND) | 98% | 29.7<br><sub>31,33,26,34,-</sub> | 14.9<br><sub>16,23,24,18,-</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>4,4,3,1,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>2,5,2,3,-</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>3,4,3,4,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.4 | 1.5 | 21.3 |
| Kelly Oubre Jr. (IND) | 98% | 27.0<br><sub>26,29,26,30,29</sub> | 12.8<br><sub>12,11,6,18,14</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 4.1<br><sub>1,3,7,8,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>2,0,0,0,0</sub> |  | 1.6<br><sub>1,1,1,2,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.6 | 1.0 | 18.1 |
| Ivica Zubac (IND) | 98% | 26.2<br><sub>29,25,27,34,25</sub> | 12.6<br><sub>16,8,13,14,13</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 10.4<br><sub>13,9,8,14,11</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>1,0,1,2,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 1.6 | 25.0 |
| Obi Toppin (IND) | 98% | 19.4<br><sub>17,20,23,17,23</sub> | 11.2<br><sub>16,12,25,6,13</sub> |  | 4.1<br><sub>7,5,5,2,4</sub> |  | 1.8<br><sub>2,3,0,1,2</sub> |  | 1.5<br><sub>4,2,5,1,3</sub> |  | 0.5 | 0.2 | 1.0 | 17.0 |
| Blake Wesley (IND) | 86% | 15.2<br><sub>16,19,27,14,19</sub> | 4.2<br><sub>7,3,2,5,2</sub> |  | 1.8<br><sub>1,3,5,0,1</sub> |  | 2.1<br><sub>1,6,6,0,1</sub> |  | 0.3<br><sub>1,1,0,1,0</sub> |  | 0.7 | 0.2 | 0.9 | 8.1 |
| Braden Smith (IND) | 80% | 14.7<br><sub>-,-,-,-,21</sub> | 4.2<br><sub>-,-,-,-,4</sub> |  | 1.7<br><sub>-,-,-,-,2</sub> |  | 2.9<br><sub>-,-,-,-,3</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.7 | 0.2 | 1.0 | 8.9 |
| T.J. McConnell (IND) | 88% | 14.5<br><sub>16,-,21,17,10</sub> | 7.5<br><sub>13,-,6,10,2</sub> |  | 2.1<br><sub>2,-,4,3,3</sub> |  | 4.6<br><sub>6,-,8,4,5</sub> |  | 0.1<br><sub>0,-,0,0,0</sub> |  | 0.9 | 0.2 | 1.1 | 14.2 |
| Jalen Slawson (IND) | 98% | 14.5<br><sub>13,16,8,7,21</sub> | 4.6<br><sub>0,6,0,3,11</sub> |  | 3.4<br><sub>2,2,1,3,5</sub> |  | 1.7<br><sub>1,2,0,0,3</sub> |  | 0.4<br><sub>0,2,0,1,2</sub> |  | 0.8 | 0.6 | 0.7 | 9.7 |
| Jay Huff (IND) | 67% | 13.5<br><sub>-,10,5,-,23</sub> | 6.8<br><sub>-,0,2,-,21</sub> |  | 2.6<br><sub>-,2,1,-,3</sub> |  | 0.9<br><sub>-,0,0,-,1</sub> |  | 0.8<br><sub>-,0,0,-,3</sub> |  | 0.3 | 0.8 | 0.7 | 10.3 |
| Jarace Walker (IND) | 32% | 13.0<br><sub>-,-,4,-,23</sub> | 5.7<br><sub>-,-,3,-,13</sub> |  | 3.0<br><sub>-,-,1,-,4</sub> |  | 1.6<br><sub>-,-,0,-,4</sub> |  | 0.6<br><sub>-,-,1,-,2</sub> |  | 0.5 | 0.2 | 0.8 | 10.3 |
| Kobe Brown (IND) | 58% | 11.4<br><sub>-,-,-,-,15</sub> | 4.3<br><sub>-,-,-,-,5</sub> |  | 2.2<br><sub>-,-,-,-,5</sub> |  | 1.0<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.6 | 7.5 |
| Larry Nance Jr. (IND) | 88% | 9.5<br><sub>16,5,11,12,6</sub> | 3.5<br><sub>7,7,4,5,2</sub> |  | 2.0<br><sub>3,1,0,3,1</sub> |  | 0.7<br><sub>2,0,0,0,0</sub> |  | 0.3<br><sub>1,1,0,1,0</sub> |  | 0.4 | 0.1 | 0.5 | 6.2 |
| Johnny Furphy (IND) | 98% | 8.4<br><sub>7,10,10,12,-</sub> | 2.7<br><sub>0,4,2,9,-</sub> |  | 2.1<br><sub>3,2,1,5,-</sub> |  | 0.6<br><sub>0,1,0,0,-</sub> |  | 0.1<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.4 |
| Max Strus (LAC) | 99% | 32.6<br><sub>36,20,37,20,33</sub> | 11.8<br><sub>25,5,18,5,11</sub> |  | 5.8<br><sub>5,4,12,3,9</sub> |  | 3.4<br><sub>2,1,4,2,4</sub> |  | 2.0<br><sub>7,1,4,0,1</sub> |  | 0.9 | 0.2 | 1.6 | 20.9 |
| Brandon Ingram (LAC) | 98% | 32.5<br><sub>30,24,36,29,-</sub> | 19.4<br><sub>22,6,11,19,-</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 4.9<br><sub>3,3,3,1,-</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>2,0,6,0,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>3,1,1,2,-</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.6 | 3.0 | 28.3 |
| Aaron Gordon (LAC) | 99% | 30.5<br><sub>-,23,32,22,30</sub> | 14.1<br><sub>-,13,19,10,13</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>-,7,4,6,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>-,1,5,3,7</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>-,0,2,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.7 | 0.5 | 1.7 | 23.8 |
| Brook Lopez (LAC) | 99% | 29.2<br><sub>28,20,22,22,35</sub> | 13.7<br><sub>21,12,18,14,21</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>8,0,7,2,9</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>1,1,3,0,2</sub> |  | 1.9<br><sub>3,4,5,1,6</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.8 | 1.3 | 1.2 | 21.4 |
| Kobe Sanders (LAC) | 96% | 27.9<br><sub>29,19,26,18,29</sub> | 10.3<br><sub>9,4,16,4,15</sub> |  | 3.2<br><sub>0,1,4,2,1</sub> |  | 2.1<br><sub>2,2,0,2,1</sub> |  | 1.5<br><sub>1,0,4,1,5</sub> |  | 1.0 | 0.3 | 1.4 | 15.6 |
| Keaton Wagler (LAC) | 99% | 27.2<br><sub>28,31,-,17,24</sub> | 13.8<br><sub>9,7,-,7,19</sub> |  | 4.0<br><sub>3,5,-,4,5</sub> |  | 3.1<br><sub>2,2,-,1,5</sub> |  | 1.6<br><sub>1,0,-,0,4</sub> |  | 0.8 | 0.2 | 2.0 | 20.9 |
| Jalen Pickett (LAC) | 66% | 23.0<br><sub>-,23,17,25,21</sub> | 7.9<br><sub>-,5,6,7,6</sub> |  | 2.8<br><sub>-,0,0,3,3</sub> |  | 4.1<br><sub>-,5,5,7,3</sub> |  | 1.0<br><sub>-,1,0,2,0</sub> |  | 0.6 | 0.2 | 1.2 | 14.8 |
| Cam Christie (LAC) | 76% | 21.9<br><sub>-,9,6,9,30</sub> | 7.7<br><sub>-,11,0,2,7</sub> |  | 2.8<br><sub>-,3,0,1,2</sub> |  | 1.8<br><sub>-,1,1,1,3</sub> |  | 0.8<br><sub>-,3,0,0,1</sub> |  | 0.8 | 0.2 | 1.0 | 12.3 |
| Gradey Dick (LAC) | 86% | 21.7<br><sub>17,19,13,20,21</sub> | 9.1<br><sub>5,2,5,7,14</sub> |  | 4.1<br><sub>6,11,3,6,4</sub> |  | 1.4<br><sub>2,3,3,2,0</sub> |  | 0.9<br><sub>1,0,1,0,2</sub> |  | 0.8 | 0.2 | 1.0 | 14.6 |
| Yanic Konan Niederhauser (LAC) | 93% | 17.3<br><sub>-,20,15,14,13</sub> | 6.8<br><sub>-,10,8,7,9</sub> |  | 4.8<br><sub>-,6,5,5,2</sub> |  | 0.8<br><sub>-,0,0,2,0</sub> |  | 0.2<br><sub>-,1,0,0,0</sub> |  | 0.4 | 0.8 | 1.2 | 12.3 |
| Zeke Nnaji (LAC) | 48% | 12.4<br><sub>-,-,-,7,-</sub> | 4.4<br><sub>-,-,-,2,-</sub> |  | 2.8<br><sub>-,-,-,3,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.6 | 0.6 | 7.8 |

</details>

<details><summary>if Darius Garland plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard (IND) | 98% | 32.5<br><sub>33,37,27,31,26</sub> | 15.2<br><sub>21,12,4,10,2</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>5,2,5,4,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 8.4<br><sub>10,9,9,6,7</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>3,2,0,1,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.1 | 2.6 | 26.6 |
| Aaron Nesmith (IND) | 98% | 31.6<br><sub>31,33,26,34,-</sub> | 17.3<br><sub>16,23,24,18,-</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>4,4,3,1,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>2,5,2,3,-</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>3,4,3,4,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.4 | 1.8 | 24.3 |
| Kelly Oubre Jr. (IND) | 98% | 29.4<br><sub>26,29,26,30,29</sub> | 14.9<br><sub>12,11,6,18,14</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 4.6<br><sub>1,3,7,8,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>2,0,0,0,0</sub> |  | 1.7<br><sub>1,1,1,2,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.7 | 1.3 | 20.8 |
| Ivica Zubac (IND) | 98% | 28.6<br><sub>29,25,27,34,25</sub> | 14.5<br><sub>16,8,13,14,13</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 11.4<br><sub>13,9,8,14,11</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>1,0,1,2,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 1.8 | 28.1 |
| Obi Toppin (IND) | 98% | 22.1<br><sub>17,20,23,17,23</sub> | 13.1<br><sub>16,12,25,6,13</sub> |  | 4.5<br><sub>7,5,5,2,4</sub> |  | 2.1<br><sub>2,3,0,1,2</sub> |  | 1.7<br><sub>4,2,5,1,3</sub> |  | 0.6 | 0.2 | 1.2 | 19.7 |
| Jalen Slawson (IND) | 98% | 18.0<br><sub>13,16,8,7,21</sub> | 5.8<br><sub>0,6,0,3,11</sub> |  | 4.2<br><sub>2,2,1,3,5</sub> |  | 2.1<br><sub>1,2,0,0,3</sub> |  | 0.5<br><sub>0,2,0,1,2</sub> |  | 1.0 | 0.7 | 1.0 | 12.1 |
| Blake Wesley (IND) | 86% | 17.5<br><sub>16,19,27,14,19</sub> | 5.1<br><sub>7,3,2,5,2</sub> |  | 2.0<br><sub>1,3,5,0,1</sub> |  | 2.5<br><sub>1,6,6,0,1</sub> |  | 0.4<br><sub>1,1,0,1,0</sub> |  | 0.8 | 0.2 | 1.1 | 9.6 |
| Braden Smith (IND) | 80% | 17.2<br><sub>-,-,-,-,21</sub> | 5.1<br><sub>-,-,-,-,4</sub> |  | 2.0<br><sub>-,-,-,-,2</sub> |  | 3.4<br><sub>-,-,-,-,3</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.8 | 0.2 | 1.3 | 10.6 |
| Jarace Walker (IND) | 32% | 16.5<br><sub>-,-,4,-,23</sub> | 7.6<br><sub>-,-,3,-,13</sub> |  | 3.9<br><sub>-,-,1,-,4</sub> |  | 2.1<br><sub>-,-,0,-,4</sub> |  | 0.9<br><sub>-,-,1,-,2</sub> |  | 0.6 | 0.2 | 1.2 | 13.6 |
| T.J. McConnell (IND) | 88% | 16.2<br><sub>16,-,21,17,10</sub> | 8.7<br><sub>13,-,6,10,2</sub> |  | 2.4<br><sub>2,-,4,3,3</sub> |  | 5.0<br><sub>6,-,8,4,5</sub> |  | 0.1<br><sub>0,-,0,0,0</sub> |  | 1.0 | 0.2 | 1.4 | 16.1 |
| Jay Huff (IND) | 67% | 15.4<br><sub>-,10,5,-,23</sub> | 7.9<br><sub>-,0,2,-,21</sub> |  | 3.0<br><sub>-,2,1,-,3</sub> |  | 1.0<br><sub>-,0,0,-,1</sub> |  | 0.9<br><sub>-,0,0,-,3</sub> |  | 0.3 | 0.8 | 0.8 | 11.8 |
| Kobe Brown (IND) | 58% | 13.8<br><sub>-,-,-,-,15</sub> | 5.1<br><sub>-,-,-,-,5</sub> |  | 2.7<br><sub>-,-,-,-,5</sub> |  | 1.2<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.7 | 9.0 |
| Larry Nance Jr. (IND) | 88% | 13.3<br><sub>16,5,11,12,6</sub> | 4.9<br><sub>7,7,4,5,2</sub> |  | 2.8<br><sub>3,1,0,3,1</sub> |  | 0.9<br><sub>2,0,0,0,0</sub> |  | 0.5<br><sub>1,1,0,1,0</sub> |  | 0.6 | 0.2 | 0.6 | 8.6 |
| Johnny Furphy (IND) | 98% | 12.3<br><sub>7,10,10,12,-</sub> | 4.1<br><sub>0,4,2,9,-</sub> |  | 3.0<br><sub>3,2,1,5,-</sub> |  | 0.9<br><sub>0,1,0,0,-</sub> |  | 0.3<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.2 | 0.7 | 7.9 |
| Brandon Ingram (LAC) | 98% | 31.2<br><sub>30,24,36,29,-</sub> | 17.5<br><sub>22,6,11,19,-</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 4.8<br><sub>3,3,3,1,-</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>2,0,6,0,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>3,1,1,2,-</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.6 | 2.7 | 25.7 |
| Max Strus (LAC) | 99% | 29.5<br><sub>36,20,37,20,33</sub> | 10.0<br><sub>25,5,18,5,11</sub> |  | 5.3<br><sub>5,4,12,3,9</sub> |  | 2.8<br><sub>2,1,4,2,4</sub> |  | 1.8<br><sub>7,1,4,0,1</sub> |  | 0.9 | 0.2 | 1.3 | 18.1 |
| Darius Garland (LAC) | 100% | 29.4<br><sub>37,-,8,-,-</sub> | 17.6<br><sub>18,-,2,-,-</sub> | 18.5 · – | 2.3<br><sub>3,-,0,-,-</sub> |  | 6.2<br><sub>13,-,2,-,-</sub> | 6.5 | 2.1<br><sub>1,-,0,-,-</sub> | 2.5 | 1.0 | 0.2 | 3.0 | 26.1 |
| Aaron Gordon (LAC) | 99% | 29.4<br><sub>-,23,32,22,30</sub> | 12.4<br><sub>-,13,19,10,13</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>-,7,4,6,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>-,1,5,3,7</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>-,0,2,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.7 | 0.5 | 1.5 | 21.6 |
| Brook Lopez (LAC) | 99% | 27.8<br><sub>28,20,22,22,35</sub> | 12.8<br><sub>21,12,18,14,21</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>8,0,7,2,9</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>1,1,3,0,2</sub> |  | 1.8<br><sub>3,4,5,1,6</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7 | 1.3 | 1.1 | 19.9 |
| Kobe Sanders (LAC) | 96% | 23.7<br><sub>29,19,26,18,29</sub> | 8.2<br><sub>9,4,16,4,15</sub> |  | 2.7<br><sub>0,1,4,2,1</sub> |  | 1.7<br><sub>2,2,0,2,1</sub> |  | 1.2<br><sub>1,0,4,1,5</sub> |  | 0.9 | 0.2 | 1.0 | 12.6 |
| Keaton Wagler (LAC) | 99% | 23.0<br><sub>28,31,-,17,24</sub> | 11.6<br><sub>9,7,-,7,19</sub> |  | 3.5<br><sub>3,5,-,4,5</sub> |  | 2.3<br><sub>2,2,-,1,5</sub> |  | 1.3<br><sub>1,0,-,0,4</sub> |  | 0.7 | 0.2 | 1.5 | 17.3 |
| Jalen Pickett (LAC) | 66% | 18.7<br><sub>-,23,17,25,21</sub> | 6.2<br><sub>-,5,6,7,6</sub> |  | 2.3<br><sub>-,0,0,3,3</sub> |  | 3.2<br><sub>-,5,5,7,3</sub> |  | 0.8<br><sub>-,1,0,2,0</sub> |  | 0.5 | 0.2 | 0.9 | 11.6 |
| Gradey Dick (LAC) | 86% | 17.6<br><sub>17,19,13,20,21</sub> | 7.0<br><sub>5,2,5,7,14</sub> |  | 3.4<br><sub>6,11,3,6,4</sub> |  | 1.0<br><sub>2,3,3,2,0</sub> |  | 0.7<br><sub>1,0,1,0,2</sub> |  | 0.7 | 0.1 | 0.8 | 11.5 |
| Cam Christie (LAC) | 76% | 16.7<br><sub>-,9,6,9,30</sub> | 5.9<br><sub>-,11,0,2,7</sub> |  | 2.2<br><sub>-,3,0,1,2</sub> |  | 1.3<br><sub>-,1,1,1,3</sub> |  | 0.6<br><sub>-,3,0,0,1</sub> |  | 0.7 | 0.1 | 0.7 | 9.4 |
| Yanic Konan Niederhauser (LAC) | 93% | 14.8<br><sub>-,20,15,14,13</sub> | 5.7<br><sub>-,10,8,7,9</sub> |  | 4.1<br><sub>-,6,5,5,2</sub> |  | 0.6<br><sub>-,0,0,2,0</sub> |  | 0.1<br><sub>-,1,0,0,0</sub> |  | 0.3 | 0.8 | 1.0 | 10.4 |
| Zeke Nnaji (LAC) | 48% | 8.7<br><sub>-,-,-,7,-</sub> | 3.2<br><sub>-,-,-,2,-</sub> |  | 2.0<br><sub>-,-,-,3,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.4 | 0.3 | 5.6 |

</details>

<details><summary>if Baba Miller plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard (IND) | 98% | 32.6<br><sub>33,37,27,31,26</sub> | 15.1<br><sub>21,12,4,10,2</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>5,2,5,4,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 8.4<br><sub>10,9,9,6,7</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>3,2,0,1,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.1 | 2.6 | 26.7 |
| Aaron Nesmith (IND) | 98% | 31.6<br><sub>31,33,26,34,-</sub> | 17.2<br><sub>16,23,24,18,-</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>4,4,3,1,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>2,5,2,3,-</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>3,4,3,4,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.4 | 1.8 | 24.2 |
| Kelly Oubre Jr. (IND) | 98% | 29.4<br><sub>26,29,26,30,29</sub> | 14.9<br><sub>12,11,6,18,14</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 4.5<br><sub>1,3,7,8,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>2,0,0,0,0</sub> |  | 1.7<br><sub>1,1,1,2,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.7 | 1.3 | 20.8 |
| Ivica Zubac (IND) | 98% | 28.6<br><sub>29,25,27,34,25</sub> | 14.6<br><sub>16,8,13,14,13</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 11.4<br><sub>13,9,8,14,11</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>1,0,1,2,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 1.8 | 28.2 |
| Obi Toppin (IND) | 98% | 22.2<br><sub>17,20,23,17,23</sub> | 13.1<br><sub>16,12,25,6,13</sub> |  | 4.6<br><sub>7,5,5,2,4</sub> |  | 2.1<br><sub>2,3,0,1,2</sub> |  | 1.7<br><sub>4,2,5,1,3</sub> |  | 0.6 | 0.2 | 1.2 | 19.9 |
| Jalen Slawson (IND) | 98% | 18.1<br><sub>13,16,8,7,21</sub> | 5.8<br><sub>0,6,0,3,11</sub> |  | 4.2<br><sub>2,2,1,3,5</sub> |  | 2.1<br><sub>1,2,0,0,3</sub> |  | 0.5<br><sub>0,2,0,1,2</sub> |  | 1.0 | 0.7 | 1.0 | 12.1 |
| Blake Wesley (IND) | 86% | 17.4<br><sub>16,19,27,14,19</sub> | 5.1<br><sub>7,3,2,5,2</sub> |  | 2.0<br><sub>1,3,5,0,1</sub> |  | 2.5<br><sub>1,6,6,0,1</sub> |  | 0.4<br><sub>1,1,0,1,0</sub> |  | 0.8 | 0.2 | 1.1 | 9.6 |
| Braden Smith (IND) | 80% | 17.2<br><sub>-,-,-,-,21</sub> | 5.1<br><sub>-,-,-,-,4</sub> |  | 2.0<br><sub>-,-,-,-,2</sub> |  | 3.4<br><sub>-,-,-,-,3</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.8 | 0.2 | 1.3 | 10.5 |
| Jarace Walker (IND) | 32% | 16.4<br><sub>-,-,4,-,23</sub> | 7.5<br><sub>-,-,3,-,13</sub> |  | 3.9<br><sub>-,-,1,-,4</sub> |  | 2.0<br><sub>-,-,0,-,4</sub> |  | 0.9<br><sub>-,-,1,-,2</sub> |  | 0.6 | 0.3 | 1.1 | 13.5 |
| T.J. McConnell (IND) | 88% | 16.2<br><sub>16,-,21,17,10</sub> | 8.7<br><sub>13,-,6,10,2</sub> |  | 2.4<br><sub>2,-,4,3,3</sub> |  | 5.1<br><sub>6,-,8,4,5</sub> |  | 0.2<br><sub>0,-,0,0,0</sub> |  | 1.0 | 0.2 | 1.4 | 16.1 |
| Jay Huff (IND) | 67% | 15.4<br><sub>-,10,5,-,23</sub> | 7.9<br><sub>-,0,2,-,21</sub> |  | 2.9<br><sub>-,2,1,-,3</sub> |  | 1.0<br><sub>-,0,0,-,1</sub> |  | 0.9<br><sub>-,0,0,-,3</sub> |  | 0.3 | 0.9 | 0.8 | 11.9 |
| Kobe Brown (IND) | 58% | 13.9<br><sub>-,-,-,-,15</sub> | 5.1<br><sub>-,-,-,-,5</sub> |  | 2.7<br><sub>-,-,-,-,5</sub> |  | 1.2<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.8 | 9.0 |
| Larry Nance Jr. (IND) | 88% | 13.4<br><sub>16,5,11,12,6</sub> | 4.9<br><sub>7,7,4,5,2</sub> |  | 2.9<br><sub>3,1,0,3,1</sub> |  | 0.9<br><sub>2,0,0,0,0</sub> |  | 0.5<br><sub>1,1,0,1,0</sub> |  | 0.6 | 0.2 | 0.6 | 8.7 |
| Johnny Furphy (IND) | 98% | 12.3<br><sub>7,10,10,12,-</sub> | 4.0<br><sub>0,4,2,9,-</sub> |  | 3.0<br><sub>3,2,1,5,-</sub> |  | 0.9<br><sub>0,1,0,0,-</sub> |  | 0.3<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.2 | 0.7 | 7.8 |
| Brandon Ingram (LAC) | 98% | 30.8<br><sub>30,24,36,29,-</sub> | 17.9<br><sub>22,6,11,19,-</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>3,3,3,1,-</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>2,0,6,0,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>3,1,1,2,-</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.6 | 2.8 | 26.1 |
| Max Strus (LAC) | 99% | 30.7<br><sub>36,20,37,20,33</sub> | 10.8<br><sub>25,5,18,5,11</sub> |  | 5.5<br><sub>5,4,12,3,9</sub> |  | 3.2<br><sub>2,1,4,2,4</sub> |  | 1.9<br><sub>7,1,4,0,1</sub> |  | 0.9 | 0.2 | 1.5 | 19.5 |
| Aaron Gordon (LAC) | 99% | 29.3<br><sub>-,23,32,22,30</sub> | 13.0<br><sub>-,13,19,10,13</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>-,7,4,6,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>-,1,5,3,7</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0<br><sub>-,0,2,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.7 | 0.5 | 1.6 | 22.1 |
| Brook Lopez (LAC) | 99% | 27.9<br><sub>28,20,22,22,35</sub> | 13.4<br><sub>21,12,18,14,21</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>8,0,7,2,9</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>1,1,3,0,2</sub> |  | 1.8<br><sub>3,4,5,1,6</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7 | 1.3 | 1.2 | 20.7 |
| Kobe Sanders (LAC) | 96% | 25.6<br><sub>29,19,26,18,29</sub> | 9.1<br><sub>9,4,16,4,15</sub> |  | 2.9<br><sub>0,1,4,2,1</sub> |  | 1.9<br><sub>2,2,0,2,1</sub> |  | 1.3<br><sub>1,0,4,1,5</sub> |  | 0.9 | 0.3 | 1.2 | 13.9 |
| Baba Miller (LAC) | 100% | 25.5<br><sub>26,23,27,30,-</sub> | 10.7<br><sub>15,7,11,10,-</sub> | 10.5 · – | 4.8<br><sub>9,5,6,10,-</sub> | 5.5 | 2.6<br><sub>3,4,3,0,-</sub> |  | 0.6<br><sub>0,0,1,1,-</sub> |  | 0.9 | 0.8 | 1.6 | 18.1 |
| Keaton Wagler (LAC) | 99% | 24.3<br><sub>28,31,-,17,24</sub> | 12.2<br><sub>9,7,-,7,19</sub> |  | 3.6<br><sub>3,5,-,4,5</sub> |  | 2.7<br><sub>2,2,-,1,5</sub> |  | 1.4<br><sub>1,0,-,0,4</sub> |  | 0.7 | 0.2 | 1.6 | 18.5 |
| Jalen Pickett (LAC) | 66% | 20.6<br><sub>-,23,17,25,21</sub> | 7.0<br><sub>-,5,6,7,6</sub> |  | 2.5<br><sub>-,0,0,3,3</sub> |  | 3.8<br><sub>-,5,5,7,3</sub> |  | 0.9<br><sub>-,1,0,2,0</sub> |  | 0.6 | 0.2 | 1.1 | 13.3 |
| Gradey Dick (LAC) | 86% | 19.5<br><sub>17,19,13,20,21</sub> | 8.1<br><sub>5,2,5,7,14</sub> |  | 3.7<br><sub>6,11,3,6,4</sub> |  | 1.3<br><sub>2,3,3,2,0</sub> |  | 0.8<br><sub>1,0,1,0,2</sub> |  | 0.7 | 0.1 | 0.9 | 13.0 |
| Cam Christie (LAC) | 76% | 18.7<br><sub>-,9,6,9,30</sub> | 6.6<br><sub>-,11,0,2,7</sub> |  | 2.4<br><sub>-,3,0,1,2</sub> |  | 1.6<br><sub>-,1,1,1,3</sub> |  | 0.7<br><sub>-,3,0,0,1</sub> |  | 0.7 | 0.2 | 0.8 | 10.6 |
| Yanic Konan Niederhauser (LAC) | 93% | 15.4<br><sub>-,20,15,14,13</sub> | 6.0<br><sub>-,10,8,7,9</sub> |  | 4.2<br><sub>-,6,5,5,2</sub> |  | 0.7<br><sub>-,0,0,2,0</sub> |  | 0.1<br><sub>-,1,0,0,0</sub> |  | 0.4 | 0.8 | 1.1 | 10.9 |
| Zeke Nnaji (LAC) | 48% | 9.6<br><sub>-,-,-,7,-</sub> | 3.6<br><sub>-,-,-,2,-</sub> |  | 2.2<br><sub>-,-,-,3,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.4 | 0.4 | 6.3 |

</details>


### MIA @ DAL
Out: Kyrie Irving (DAL), Dereck Lively II (DAL), P.J. Washington (DAL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naji Marshall RA over 4.5 (5+) | MIA @ DAL | draftkings | 2.05 | 2.03 | 1.69 | 59.3% | 45.7% | 49.2% | +0.8% | +21.6% | 0.2% |

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bam Adebayo | 99% | 34.9<br><sub>34,36,28,22,36</sub> | 20.4<br><sub>30,24,4,10,26</sub> | 18.5 · –<br><sub>o 53% · u 47%</sub> | 9.3<br><sub>15,8,6,7,10</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>2,0,7,2,6</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.3<br><sub>2,0,0,0,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.3 | 0.7 | 1.8 | 33.2 |
| Davion Mitchell | 91% | 34.2<br><sub>32,33,32,20,37</sub> | 13.3<br><sub>9,14,12,4,11</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>4,3,2,3,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 8.3<br><sub>9,9,9,2,6</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>0,1,1,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.3 | 2.2 | 24.5 |
| Giannis Antetokounmpo | 96% | 33.5<br><sub>33,29,25,28,35</sub> | 27.0<br><sub>33,24,28,21,27</sub> | 25.5 · –<br><sub>o 50% · u 50%</sub> | 11.9<br><sub>10,9,9,7,10</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>6,4,3,1,5</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>1,1,2,2,3</sub> |  | 1.1 | 1.2 | 3.0 | 44.2 |
| Pelle Larsson | 98% | 26.2<br><sub>30,33,24,18,25</sub> | 10.8<br><sub>8,20,11,4,13</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>4,10,0,1,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 2.7<br><sub>0,2,4,0,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.0<br><sub>1,2,2,0,1</sub> |  | 0.9 | 0.2 | 1.5 | 16.7 |
| Klay Thompson | 98% | 23.1<br><sub>27,30,23,19,22</sub> | 12.1<br><sub>11,18,14,2,16</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>2,1,3,2,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.7<br><sub>1,2,1,2,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>3,4,3,0,3</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 0.6 | 0.5 | 0.9 | 15.8 |
| Andrew Wiggins | 86% | 20.4<br><sub>-,18,14,27,24</sub> | 8.0<br><sub>-,5,7,9,8</sub> |  | 2.4<br><sub>-,1,1,3,2</sub> |  | 1.3<br><sub>-,3,1,0,0</sub> |  | 1.0<br><sub>-,1,1,1,2</sub> |  | 0.6 | 0.5 | 0.9 | 11.8 |
| Ryan Conwell | 99% | 19.8<br><sub>24,15,13,18,26</sub> | 7.7<br><sub>3,3,8,3,9</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>0,1,1,2,1</sub> |  | 1.5<br><sub>0,4,0,4,2</sub> |  | 1.3<br><sub>1,1,2,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.1 | 0.9 | 10.9 |
| Bobby Portis | 99% | 14.0<br><sub>19,19,16,20,12</sub> | 6.3<br><sub>6,8,2,8,11</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.7<br><sub>9,4,4,2,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 0.8<br><sub>1,1,1,2,1</sub> |  | 0.8<br><sub>1,2,0,2,3</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.4 | 0.2 | 0.5 | 10.8 |
| Nikola Jovic | 93% | 13.1<br><sub>25,22,17,18,12</sub> | 5.0<br><sub>15,10,4,5,2</sub> |  | 2.2<br><sub>4,2,2,0,2</sub> |  | 1.6<br><sub>5,4,0,2,3</sub> |  | 0.6<br><sub>3,2,1,1,0</sub> |  | 0.4 | 0.3 | 0.7 | 8.8 |
| Dru Smith | 67% | 11.5<br><sub>-,-,7,24,10</sub> | 3.2<br><sub>-,-,0,7,0</sub> |  | 1.6<br><sub>-,-,0,4,2</sub> |  | 2.1<br><sub>-,-,2,4,6</sub> |  | 0.2<br><sub>-,-,0,1,0</sub> |  | 0.9 | 0.2 | 0.6 | 6.9 |
| Tim Hardaway Jr. | 52% | 9.4<br><sub>16,-,10,10,-</sub> | 4.6<br><sub>4,-,13,6,-</sub> |  | 1.1<br><sub>2,-,2,0,-</sub> |  | 0.5<br><sub>1,-,1,0,-</sub> |  | 0.6<br><sub>0,-,3,2,-</sub> |  | 0.2 | 0.1 | 0.3 | 6.2 |
| Myron Gardner | 63% | 7.7<br><sub>-,5,16,8,-</sub> | 2.6<br><sub>-,2,5,6,-</sub> |  | 1.6<br><sub>-,2,2,1,-</sub> |  | 0.6<br><sub>-,0,1,0,-</sub> |  | 0.2<br><sub>-,0,1,2,-</sub> |  | 0.3 | 0.2 | 0.4 | 4.8 |
| Simone Fontecchio | 52% | 7.1<br><sub>-,-,7,4,-</sub> | 3.5<br><sub>-,-,0,0,-</sub> |  | 1.2<br><sub>-,-,2,1,-</sub> |  | 0.5<br><sub>-,-,0,0,-</sub> |  | 0.4<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.2 |
| Keshad Johnson | 52% | 6.0<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.6 |
| Nick Richards | 52% | 5.8<br><sub>-,-,7,4,-</sub> | 2.8<br><sub>-,-,2,0,-</sub> |  | 2.0<br><sub>-,-,2,1,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.1 | 0.2 | 0.4 | 5.1 |

</details>

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 37.6<br><sub>39,33,37,38,40</sub> | 31.9<br><sub>19,48,29,39,41</sub> | 31.5 · –<br><sub>o 47% · u 53%</sub> | 7.8<br><sub>13,7,8,7,7</sub> | 6.5<br><sub>o 58% · u 42%</sub> | 9.6<br><sub>13,8,7,15,15</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>1,2,3,2,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.7 | 1.2 | 3.8 | 49.2 |
| Daniel Gafford | 99% | 31.0<br><sub>27,20,33,34,34</sub> | 13.6<br><sub>18,7,13,12,11</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 9.1<br><sub>8,5,13,7,7</sub> | 7.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>0,0,6,5,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.4<br><sub>0,1,1,0,0</sub> |  | 1.0 | 1.5 | 1.6 | 25.2 |
| Caleb Martin | 99% | 30.4<br><sub>24,28,26,28,34</sub> | 10.6<br><sub>2,7,16,26,13</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>3,3,1,6,4</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 3.2<br><sub>3,5,4,0,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.4<br><sub>0,1,4,4,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.3 | 0.5 | 1.2 | 18.4 |
| Morez Johnson Jr. | 99% | 29.2<br><sub>8,35,31,33,30</sub> | 11.0<br><sub>3,14,16,14,8</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 7.1<br><sub>2,9,13,5,10</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>1,5,2,2,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.5 | 1.5 | 20.7 |
| Zaccharie Risacher | 99% | 27.3<br><sub>22,33,29,35,20</sub> | 11.3<br><sub>12,15,20,14,3</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>3,5,2,7,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>1,2,2,0,1</sub> |  | 1.2<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.7 | 1.0 | 17.3 |
| Santi Aldama | 99% | 24.1<br><sub>39,25,19,24,26</sub> | 11.2<br><sub>23,7,6,2,18</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 5.3<br><sub>9,8,3,5,3</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>5,4,3,2,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.4<br><sub>3,1,0,0,3</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.5 | 1.2 | 18.8 |
| Max Christie | 99% | 22.3<br><sub>12,12,30,23,22</sub> | 9.7<br><sub>3,3,22,9,11</sub> |  | 2.7<br><sub>1,2,2,2,3</sub> |  | 1.2<br><sub>0,0,3,0,0</sub> |  | 1.6<br><sub>1,0,6,3,3</sub> |  | 0.5 | 0.3 | 0.9 | 13.6 |
| Naji Marshall | 84% | 21.4<br><sub>25,23,12,-,15</sub> | 11.0<br><sub>15,10,3,-,10</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>4,5,0,-,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>1,2,1,-,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.8<br><sub>1,0,1,-,1</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.1 | 1.3 | 16.4 |
| Walter Clayton Jr. | 99% | 16.0<br><sub>15,19,17,10,8</sub> | 6.8<br><sub>11,14,3,0,0</sub> |  | 1.9<br><sub>1,0,1,0,0</sub> |  | 2.8<br><sub>4,2,5,2,2</sub> |  | 0.9<br><sub>3,2,1,0,0</sub> |  | 0.5 | 0.1 | 1.2 | 11.5 |
| Sergio de Larrea | 64% | 11.2<br><sub>-,-,-,9,9</sub> | 4.0<br><sub>-,-,-,1,2</sub> |  | 2.2<br><sub>-,-,-,3,2</sub> |  | 1.1<br><sub>-,-,-,1,2</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 7.3 |
| Marcus Sasser | 52% | 9.0<br><sub>9,2,-,2,-</sub> | 3.4<br><sub>0,0,-,0,-</sub> |  | 0.8<br><sub>0,0,-,0,-</sub> |  | 1.1<br><sub>0,0,-,0,-</sub> |  | 0.4<br><sub>0,0,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.3 |
| Tarik Biberovic | 38% | 8.5<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.7 |
| Moussa Cisse | 80% | 7.7<br><sub>19,10,5,4,2</sub> | 2.4<br><sub>2,3,0,0,0</sub> |  | 3.0<br><sub>9,6,5,0,0</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.5 | 0.4 | 5.6 |

</details>


### SAS @ MEM
Out: GG Jackson (MEM), Ty Jerome (MEM), De'Aaron Fox (SAS), Keldon Johnson (SAS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cameron Boozer PTS under 13.5 | SAS @ MEM | draftkings | 1.83 | 1.83 | 1.52 | 65.7% | 51.0% | 54.7% | +0.4% | +20.4% | 0.1% |
| Cameron Boozer PA under 17.5 | SAS @ MEM | draftkings | 1.83 | 1.83 | 1.53 | 65.3% | 51.2% | 54.8% | +0.1% | +19.3% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.8–108.9 | SAS 53% | 1.90 / 2.11 | MEM +1.5 | 218.5 | MEM +4.5 covers 60%; o217.5 52% |
| Expected (weighted by chance each plays) | 110.7–108.5 | SAS 55% | 1.82 / 2.23 | MEM +2.5 | 219.5 | MEM +4.5 covers 56%; o217.5 54% |
| if Kris Murray plays | 109.3–109.6 | SAS 49% | 2.04 / 1.96 | MEM +0.5 | 218.5 | MEM +4.5 covers 63%; o217.5 53% |
| if Victor Wembanyama plays | 111.7–107.4 | SAS 62% | 1.61 / 2.64 | MEM +4.5 | 219.5 | MEM +4.5 covers 50%; o217.5 53% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kris Murray (MEM) | Questionable | 55% | 21.5 | 4.8 | 3.4 | 1.6 | 0.5 | 0.8 | 0.3 | 0.7 | 9.8 | full tables below |
| Victor Wembanyama (SAS) | Questionable | 55% | 33.5 | 29.7 | 12.6 | 3.1 | 2.1 | 1.3 | 3.3 | 2.8 | 45.4 | full tables below |
| Jordan McLaughlin (SAS) | Questionable | 55% | 12.7 | 3.3 | 1.8 | 1.7 | 0.2 | 0.9 | 0.2 | 0.6 | 6.8 | small |
| Lawson Lovering (MEM) | Day-To-Day | 70% | 6.4 | 1.6 | 1.6 | 0.4 | 0.0 | 0.2 | 0.2 | 0.4 | 3.5 | small |

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Vassell | 99% | 34.4<br><sub>31,-,32,37,27</sub> | 15.7<br><sub>21,-,5,15,11</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>6,-,2,7,7</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 3.4<br><sub>5,-,3,1,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>3,-,1,3,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.6 | 1.1 | 23.7 |
| Stephon Castle | 99% | 34.3<br><sub>32,31,33,35,28</sub> | 21.9<br><sub>16,25,14,4,24</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 5.3<br><sub>4,3,1,3,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 7.8<br><sub>9,6,7,7,4</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>2,4,3,1,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3 | 0.5 | 3.4 | 35.0 |
| Dylan Harper | 99% | 32.7<br><sub>34,32,35,35,28</sub> | 22.4<br><sub>13,30,21,4,26</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>7,5,8,3,4</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 5.7<br><sub>7,7,2,9,8</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>0,2,1,0,4</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.2 | 2.5 | 33.4 |
| Julian Champagnie | 99% | 32.5<br><sub>33,35,32,35,23</sub> | 11.7<br><sub>24,8,11,7,11</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>9,7,7,5,8</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>1,4,2,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>4,2,2,2,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.6 | 0.9 | 20.0 |
| Tobias Harris | 98% | 26.7<br><sub>-,26,23,22,28</sub> | 12.9<br><sub>-,16,5,8,11</sub> |  | 6.2<br><sub>-,3,8,8,7</sub> |  | 2.1<br><sub>-,2,4,1,3</sub> |  | 1.1<br><sub>-,3,0,1,2</sub> |  | 1.1 | 0.6 | 1.4 | 21.1 |
| Carter Bryant | 99% | 25.1<br><sub>30,27,17,16,25</sub> | 8.4<br><sub>5,19,8,5,21</sub> |  | 4.4<br><sub>7,8,1,4,3</sub> |  | 1.6<br><sub>2,1,0,0,2</sub> |  | 1.3<br><sub>1,4,1,1,4</sub> |  | 0.9 | 0.6 | 1.0 | 14.4 |
| Harrison Barnes | 72% | 17.2<br><sub>20,6,3,-,18</sub> | 5.6<br><sub>3,0,0,-,6</sub> |  | 2.1<br><sub>1,0,1,-,1</sub> |  | 1.1<br><sub>1,0,0,-,2</sub> |  | 0.7<br><sub>1,0,0,-,2</sub> |  | 0.4 | 0.2 | 0.5 | 8.8 |
| Luke Kornet | 99% | 16.7<br><sub>13,22,4,13,22</sub> | 4.1<br><sub>0,6,0,4,2</sub> |  | 4.3<br><sub>3,5,1,3,6</sub> |  | 1.2<br><sub>0,3,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.7 | 0.5 | 9.7 |
| Ja'Kobi Gillespie | 91% | 16.2<br><sub>4,15,13,11,18</sub> | 4.8<br><sub>0,2,2,5,7</sub> |  | 1.7<br><sub>0,1,0,0,5</sub> |  | 1.6<br><sub>0,1,2,0,4</sub> |  | 0.6<br><sub>0,0,0,1,1</sub> |  | 0.7 | 0.1 | 0.5 | 8.1 |
| Tarris Reed Jr. | 76% | 14.8<br><sub>1,21,10,-,17</sub> | 4.5<br><sub>0,6,3,-,7</sub> |  | 5.4<br><sub>1,9,1,-,9</sub> |  | 0.7<br><sub>0,2,0,-,2</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.4 | 0.8 | 0.9 | 10.6 |
| David Jones Garcia | 63% | 8.4<br><sub>1,10,-,-,7</sub> | 3.4<br><sub>0,2,-,-,6</sub> |  | 1.8<br><sub>0,4,-,-,1</sub> |  | 1.2<br><sub>0,3,-,-,1</sub> |  | 0.2<br><sub>0,0,-,-,1</sub> |  | 0.3 | 0.2 | 0.6 | 6.4 |
| Maliq Brown | 36% | 7.5<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 2.6 |

</details>

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer | 99% | 32.7<br><sub>36,34,32,31,35</sub> | 15.8<br><sub>11,14,21,20,15</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>6,3,2,4,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 7.0<br><sub>7,7,11,11,4</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>1,3,4,3,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.2 | 1.9 | 26.6 |
| Cedric Coward | 99% | 32.3<br><sub>36,31,25,28,33</sub> | 18.0<br><sub>31,18,24,15,16</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 7.7<br><sub>6,9,3,6,5</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>3,6,2,6,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>7,4,5,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.4 | 2.4 | 29.0 |
| Cameron Boozer | 99% | 25.7<br><sub>-,20,21,20,27</sub> | 12.3<br><sub>-,11,9,11,14</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 6.8<br><sub>-,6,5,6,2</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.8<br><sub>-,2,6,1,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>-,0,0,1,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.6 | 0.5 | 2.0 | 22.8 |
| Jaylen Wells | 99% | 24.0<br><sub>23,11,27,25,22</sub> | 8.6<br><sub>6,7,14,4,8</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>5,2,2,5,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.2<br><sub>0,0,2,2,3</sub> |  | 1.3<br><sub>1,1,1,0,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.6 | 0.1 | 0.6 | 13.1 |
| Jerami Grant | 99% | 22.5<br><sub>20,26,20,19,23</sub> | 10.0<br><sub>9,9,19,7,0</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>2,4,4,4,2</sub> |  | 1.3<br><sub>0,2,1,2,0</sub> |  | 1.3<br><sub>1,3,5,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.6 | 0.5 | 0.9 | 13.7 |
| Zach Edey | 98% | 21.1<br><sub>25,15,22,17,23</sub> | 8.9<br><sub>6,11,9,9,12</sub> | 7.5 · –<br><sub>o 55% · u 45%</sub> | 7.6<br><sub>8,8,5,4,11</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 1.0<br><sub>3,1,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.1 | 1.1 | 17.4 |
| Scotty Pippen Jr. | 98% | 18.3<br><sub>15,17,22,23,19</sub> | 8.6<br><sub>5,0,20,18,4</sub> |  | 2.5<br><sub>2,3,3,3,1</sub> |  | 2.4<br><sub>0,2,4,1,2</sub> |  | 0.8<br><sub>1,0,2,2,0</sub> |  | 1.0 | 0.2 | 1.4 | 13.4 |
| Isaiah Stewart | 99% | 18.2<br><sub>22,21,12,12,23</sub> | 8.7<br><sub>14,12,9,4,12</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 4.5<br><sub>5,5,5,1,9</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.6<br><sub>0,0,0,0,1</sub> |  | 0.6<br><sub>0,0,1,0,1</sub> | 0.5<br><sub>o 50% · u 50%</sub> | 0.4 | 0.9 | 0.8 | 13.8 |
| Taylor Hendricks | 99% | 17.1<br><sub>11,12,15,19,15</sub> | 7.2<br><sub>2,3,10,23,9</sub> |  | 3.4<br><sub>1,2,4,4,3</sub> |  | 0.7<br><sub>0,1,0,1,0</sub> |  | 0.7<br><sub>0,0,2,0,2</sub> |  | 0.5 | 0.3 | 0.7 | 11.3 |
| Javon Small | 99% | 15.3<br><sub>12,14,16,19,13</sub> | 6.7<br><sub>4,10,0,5,8</sub> |  | 2.3<br><sub>2,4,2,2,0</sub> |  | 2.8<br><sub>1,1,3,4,4</sub> |  | 0.8<br><sub>0,2,0,1,0</sub> |  | 0.5 | 0.1 | 0.9 | 11.9 |
| Jahmai Mashack | 93% | 11.2<br><sub>11,-,-,-,6</sub> | 2.3<br><sub>0,-,-,-,0</sub> |  | 1.5<br><sub>1,-,-,-,1</sub> |  | 1.1<br><sub>2,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.5 | 0.2 | 0.6 | 4.9 |
| Olivier-Maxence Prosper | 63% | 9.9<br><sub>-,12,5,4,-</sub> | 4.2<br><sub>-,0,0,2,-</sub> |  | 1.9<br><sub>-,1,0,0,-</sub> |  | 0.5<br><sub>-,1,0,0,-</sub> |  | 0.3<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.5 |

</details>

<details><summary>if Kris Murray plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward (MEM) | 99% | 29.7<br><sub>36,31,25,28,33</sub> | 17.2<br><sub>31,18,24,15,16</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>6,9,3,6,5</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>3,6,2,6,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>7,4,5,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.4 | 2.2 | 27.5 |
| Cam Spencer (MEM) | 99% | 29.7<br><sub>36,34,32,31,35</sub> | 15.1<br><sub>11,14,21,20,15</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>6,3,2,4,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 6.6<br><sub>7,7,11,11,4</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>1,3,4,3,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.2 | 1.8 | 25.0 |
| Cameron Boozer (MEM) | 99% | 24.3<br><sub>-,20,21,20,27</sub> | 11.9<br><sub>-,11,9,11,14</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 6.4<br><sub>-,6,5,6,2</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.6<br><sub>-,2,6,1,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.0<br><sub>-,0,0,1,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.6 | 0.4 | 1.9 | 21.9 |
| Jaylen Wells (MEM) | 99% | 22.3<br><sub>23,11,27,25,22</sub> | 8.1<br><sub>6,7,14,4,8</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>5,2,2,5,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.1<br><sub>0,0,2,2,3</sub> |  | 1.1<br><sub>1,1,1,0,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.6 | 0.1 | 0.6 | 12.2 |
| Kris Murray (MEM) | 100% | 21.5<br><sub>31,28,22,24,-</sub> | 4.8<br><sub>8,7,6,4,-</sub> |  | 3.4<br><sub>6,7,1,3,-</sub> |  | 1.6<br><sub>1,6,2,3,-</sub> |  | 0.5<br><sub>2,1,2,0,-</sub> |  | 0.8 | 0.3 | 0.7 | 9.8 |
| Jerami Grant (MEM) | 99% | 20.9<br><sub>20,26,20,19,23</sub> | 9.4<br><sub>9,9,19,7,0</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>2,4,4,4,2</sub> |  | 1.2<br><sub>0,2,1,2,0</sub> |  | 1.1<br><sub>1,3,5,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.5 | 0.4 | 0.9 | 12.9 |
| Zach Edey (MEM) | 98% | 19.7<br><sub>25,15,22,17,23</sub> | 8.5<br><sub>6,11,9,9,12</sub> | 7.5 · –<br><sub>o 55% · u 45%</sub> | 7.1<br><sub>8,8,5,4,11</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 0.9<br><sub>3,1,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.9 | 1.1 | 16.5 |
| Scotty Pippen Jr. (MEM) | 98% | 17.1<br><sub>15,17,22,23,19</sub> | 8.5<br><sub>5,0,20,18,4</sub> |  | 2.3<br><sub>2,3,3,3,1</sub> |  | 2.4<br><sub>0,2,4,1,2</sub> |  | 0.8<br><sub>1,0,2,2,0</sub> |  | 0.9 | 0.2 | 1.3 | 13.2 |
| Isaiah Stewart (MEM) | 99% | 16.9<br><sub>22,21,12,12,23</sub> | 8.4<br><sub>14,12,9,4,12</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>5,5,5,1,9</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.6<br><sub>0,0,0,0,1</sub> |  | 0.6<br><sub>0,0,1,0,1</sub> | 0.5<br><sub>o 50% · u 50%</sub> | 0.4 | 0.8 | 0.8 | 13.2 |
| Taylor Hendricks (MEM) | 99% | 15.7<br><sub>11,12,15,19,15</sub> | 6.8<br><sub>2,3,10,23,9</sub> |  | 3.1<br><sub>1,2,4,4,3</sub> |  | 0.7<br><sub>0,1,0,1,0</sub> |  | 0.7<br><sub>0,0,2,0,2</sub> |  | 0.5 | 0.3 | 0.7 | 10.6 |
| Javon Small (MEM) | 99% | 14.9<br><sub>12,14,16,19,13</sub> | 7.0<br><sub>4,10,0,5,8</sub> |  | 2.3<br><sub>2,4,2,2,0</sub> |  | 2.9<br><sub>1,1,3,4,4</sub> |  | 0.7<br><sub>0,2,0,1,0</sub> |  | 0.5 | 0.1 | 0.9 | 12.2 |
| Jahmai Mashack (MEM) | 93% | 9.2<br><sub>11,-,-,-,6</sub> | 2.0<br><sub>0,-,-,-,0</sub> |  | 1.3<br><sub>1,-,-,-,1</sub> |  | 0.9<br><sub>2,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.5 | 0.2 | 0.5 | 4.3 |
| Olivier-Maxence Prosper (MEM) | 63% | 7.4<br><sub>-,12,5,4,-</sub> | 3.4<br><sub>-,0,0,2,-</sub> |  | 1.4<br><sub>-,1,0,0,-</sub> |  | 0.4<br><sub>-,1,0,0,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.1 |
| Devin Vassell (SAS) | 99% | 34.4<br><sub>31,-,32,37,27</sub> | 15.8<br><sub>21,-,5,15,11</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>6,-,2,7,7</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 3.4<br><sub>5,-,3,1,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>3,-,1,3,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.6 | 1.1 | 23.8 |
| Stephon Castle (SAS) | 99% | 34.2<br><sub>32,31,33,35,28</sub> | 21.7<br><sub>16,25,14,4,24</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 5.3<br><sub>4,3,1,3,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 7.8<br><sub>9,6,7,7,4</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>2,4,3,1,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3 | 0.5 | 3.4 | 34.8 |
| Dylan Harper (SAS) | 99% | 32.7<br><sub>34,32,35,35,28</sub> | 22.2<br><sub>13,30,21,4,26</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>7,5,8,3,4</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 5.7<br><sub>7,7,2,9,8</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>0,2,1,0,4</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.2 | 2.5 | 33.2 |
| Julian Champagnie (SAS) | 99% | 32.5<br><sub>33,35,32,35,23</sub> | 11.7<br><sub>24,8,11,7,11</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>9,7,7,5,8</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>1,4,2,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>4,2,2,2,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.6 | 0.9 | 20.0 |
| Tobias Harris (SAS) | 98% | 26.8<br><sub>-,26,23,22,28</sub> | 12.9<br><sub>-,16,5,8,11</sub> |  | 6.2<br><sub>-,3,8,8,7</sub> |  | 2.1<br><sub>-,2,4,1,3</sub> |  | 1.2<br><sub>-,3,0,1,2</sub> |  | 1.1 | 0.6 | 1.4 | 21.2 |
| Carter Bryant (SAS) | 99% | 25.0<br><sub>30,27,17,16,25</sub> | 8.4<br><sub>5,19,8,5,21</sub> |  | 4.4<br><sub>7,8,1,4,3</sub> |  | 1.6<br><sub>2,1,0,0,2</sub> |  | 1.3<br><sub>1,4,1,1,4</sub> |  | 0.9 | 0.6 | 1.0 | 14.4 |
| Harrison Barnes (SAS) | 72% | 17.3<br><sub>20,6,3,-,18</sub> | 5.6<br><sub>3,0,0,-,6</sub> |  | 2.0<br><sub>1,0,1,-,1</sub> |  | 1.1<br><sub>1,0,0,-,2</sub> |  | 0.7<br><sub>1,0,0,-,2</sub> |  | 0.4 | 0.2 | 0.5 | 8.8 |
| Luke Kornet (SAS) | 99% | 16.9<br><sub>13,22,4,13,22</sub> | 4.1<br><sub>0,6,0,4,2</sub> |  | 4.3<br><sub>3,5,1,3,6</sub> |  | 1.2<br><sub>0,3,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.7 | 0.5 | 9.8 |
| Ja'Kobi Gillespie (SAS) | 91% | 16.3<br><sub>4,15,13,11,18</sub> | 4.8<br><sub>0,2,2,5,7</sub> |  | 1.7<br><sub>0,1,0,0,5</sub> |  | 1.6<br><sub>0,1,2,0,4</sub> |  | 0.6<br><sub>0,0,0,1,1</sub> |  | 0.7 | 0.1 | 0.5 | 8.1 |
| Tarris Reed Jr. (SAS) | 76% | 14.7<br><sub>1,21,10,-,17</sub> | 4.4<br><sub>0,6,3,-,7</sub> |  | 5.4<br><sub>1,9,1,-,9</sub> |  | 0.7<br><sub>0,2,0,-,2</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.4 | 0.8 | 0.9 | 10.5 |
| David Jones Garcia (SAS) | 63% | 8.3<br><sub>1,10,-,-,7</sub> | 3.4<br><sub>0,2,-,-,6</sub> |  | 1.7<br><sub>0,4,-,-,1</sub> |  | 1.2<br><sub>0,3,-,-,1</sub> |  | 0.2<br><sub>0,0,-,-,1</sub> |  | 0.4 | 0.2 | 0.6 | 6.3 |
| Maliq Brown (SAS) | 36% | 7.4<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 2.6 |

</details>

<details><summary>if Victor Wembanyama plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer (MEM) | 99% | 32.7<br><sub>36,34,32,31,35</sub> | 15.8<br><sub>11,14,21,20,15</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>6,3,2,4,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 7.0<br><sub>7,7,11,11,4</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>1,3,4,3,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.2 | 1.9 | 26.5 |
| Cedric Coward (MEM) | 99% | 32.3<br><sub>36,31,25,28,33</sub> | 17.8<br><sub>31,18,24,15,16</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 7.7<br><sub>6,9,3,6,5</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>3,6,2,6,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>7,4,5,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.4 | 2.4 | 28.8 |
| Cameron Boozer (MEM) | 99% | 25.7<br><sub>-,20,21,20,27</sub> | 12.2<br><sub>-,11,9,11,14</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 6.8<br><sub>-,6,5,6,2</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.8<br><sub>-,2,6,1,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>-,0,0,1,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.6 | 0.5 | 2.0 | 22.7 |
| Jaylen Wells (MEM) | 99% | 24.1<br><sub>23,11,27,25,22</sub> | 8.6<br><sub>6,7,14,4,8</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>5,2,2,5,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.2<br><sub>0,0,2,2,3</sub> |  | 1.2<br><sub>1,1,1,0,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.6 | 0.1 | 0.6 | 13.0 |
| Jerami Grant (MEM) | 99% | 22.5<br><sub>20,26,20,19,23</sub> | 9.9<br><sub>9,9,19,7,0</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>2,4,4,4,2</sub> |  | 1.3<br><sub>0,2,1,2,0</sub> |  | 1.2<br><sub>1,3,5,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.6 | 0.5 | 0.9 | 13.6 |
| Zach Edey (MEM) | 98% | 21.0<br><sub>25,15,22,17,23</sub> | 8.8<br><sub>6,11,9,9,12</sub> | 7.5 · –<br><sub>o 55% · u 45%</sub> | 7.5<br><sub>8,8,5,4,11</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 1.0<br><sub>3,1,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.1 | 1.0 | 17.3 |
| Scotty Pippen Jr. (MEM) | 98% | 18.2<br><sub>15,17,22,23,19</sub> | 8.5<br><sub>5,0,20,18,4</sub> |  | 2.5<br><sub>2,3,3,3,1</sub> |  | 2.4<br><sub>0,2,4,1,2</sub> |  | 0.8<br><sub>1,0,2,2,0</sub> |  | 1.0 | 0.2 | 1.4 | 13.4 |
| Isaiah Stewart (MEM) | 99% | 18.1<br><sub>22,21,12,12,23</sub> | 8.6<br><sub>14,12,9,4,12</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>5,5,5,1,9</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.6<br><sub>0,0,0,0,1</sub> |  | 0.6<br><sub>0,0,1,0,1</sub> | 0.5<br><sub>o 50% · u 50%</sub> | 0.3 | 0.9 | 0.8 | 13.6 |
| Taylor Hendricks (MEM) | 99% | 17.1<br><sub>11,12,15,19,15</sub> | 7.1<br><sub>2,3,10,23,9</sub> |  | 3.4<br><sub>1,2,4,4,3</sub> |  | 0.7<br><sub>0,1,0,1,0</sub> |  | 0.7<br><sub>0,0,2,0,2</sub> |  | 0.5 | 0.3 | 0.7 | 11.2 |
| Javon Small (MEM) | 99% | 15.3<br><sub>12,14,16,19,13</sub> | 6.7<br><sub>4,10,0,5,8</sub> |  | 2.3<br><sub>2,4,2,2,0</sub> |  | 2.8<br><sub>1,1,3,4,4</sub> |  | 0.8<br><sub>0,2,0,1,0</sub> |  | 0.5 | 0.1 | 0.9 | 11.9 |
| Jahmai Mashack (MEM) | 93% | 11.3<br><sub>11,-,-,-,6</sub> | 2.3<br><sub>0,-,-,-,0</sub> |  | 1.5<br><sub>1,-,-,-,1</sub> |  | 1.1<br><sub>2,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.5 | 0.2 | 0.5 | 4.9 |
| Olivier-Maxence Prosper (MEM) | 63% | 10.0<br><sub>-,12,5,4,-</sub> | 4.2<br><sub>-,0,0,2,-</sub> |  | 1.9<br><sub>-,1,0,0,-</sub> |  | 0.5<br><sub>-,1,0,0,-</sub> |  | 0.3<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.5 |
| Victor Wembanyama (SAS) | 100% | 33.5<br><sub>35,-,34,35,-</sub> | 29.7<br><sub>27,-,25,41,-</sub> | 29.5 · – | 12.6<br><sub>12,-,16,13,-</sub> | 11.5 | 3.1<br><sub>1,-,0,0,-</sub> | 2.5 | 2.1<br><sub>0,-,1,2,-</sub> | 1.5 | 1.3 | 3.3 | 2.8 | 45.4 |
| Stephon Castle (SAS) | 99% | 32.8<br><sub>32,31,33,35,28</sub> | 17.9<br><sub>16,25,14,4,24</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 4.8<br><sub>4,3,1,3,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 7.3<br><sub>9,6,7,7,4</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>2,4,3,1,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 0.4 | 3.0 | 30.0 |
| Devin Vassell (SAS) | 99% | 32.5<br><sub>31,-,32,37,27</sub> | 12.2<br><sub>21,-,5,15,11</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>6,-,2,7,7</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 3.0<br><sub>5,-,3,1,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>3,-,1,3,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.5 | 0.9 | 19.3 |
| Dylan Harper (SAS) | 99% | 31.4<br><sub>34,32,35,35,28</sub> | 18.5<br><sub>13,30,21,4,26</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>7,5,8,3,4</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 5.4<br><sub>7,7,2,9,8</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>0,2,1,0,4</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.2 | 2.0 | 28.7 |
| Julian Champagnie (SAS) | 99% | 30.1<br><sub>33,35,32,35,23</sub> | 9.3<br><sub>24,8,11,7,11</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>9,7,7,5,8</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>1,4,2,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>4,2,2,2,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.6 | 0.8 | 16.6 |
| Tobias Harris (SAS) | 98% | 23.4<br><sub>-,26,23,22,28</sub> | 9.6<br><sub>-,16,5,8,11</sub> |  | 5.3<br><sub>-,3,8,8,7</sub> |  | 1.7<br><sub>-,2,4,1,3</sub> |  | 0.9<br><sub>-,3,0,1,2</sub> |  | 1.0 | 0.6 | 1.1 | 16.6 |
| Carter Bryant (SAS) | 99% | 19.6<br><sub>30,27,17,16,25</sub> | 5.9<br><sub>5,19,8,5,21</sub> |  | 3.3<br><sub>7,8,1,4,3</sub> |  | 1.1<br><sub>2,1,0,0,2</sub> |  | 0.9<br><sub>1,4,1,1,4</sub> |  | 0.7 | 0.5 | 0.7 | 10.3 |
| Luke Kornet (SAS) | 99% | 14.7<br><sub>13,22,4,13,22</sub> | 3.3<br><sub>0,6,0,4,2</sub> |  | 3.7<br><sub>3,5,1,3,6</sub> |  | 1.1<br><sub>0,3,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.6 | 0.4 | 8.1 |
| Ja'Kobi Gillespie (SAS) | 91% | 13.1<br><sub>4,15,13,11,18</sub> | 3.7<br><sub>0,2,2,5,7</sub> |  | 1.3<br><sub>0,1,0,0,5</sub> |  | 1.4<br><sub>0,1,2,0,4</sub> |  | 0.4<br><sub>0,0,0,1,1</sub> |  | 0.6 | 0.1 | 0.5 | 6.3 |
| Harrison Barnes (SAS) | 72% | 12.6<br><sub>20,6,3,-,18</sub> | 3.7<br><sub>3,0,0,-,6</sub> |  | 1.5<br><sub>1,0,1,-,1</sub> |  | 0.8<br><sub>1,0,0,-,2</sub> |  | 0.4<br><sub>1,0,0,-,2</sub> |  | 0.3 | 0.1 | 0.4 | 5.9 |
| Tarris Reed Jr. (SAS) | 76% | 11.7<br><sub>1,21,10,-,17</sub> | 3.4<br><sub>0,6,3,-,7</sub> |  | 4.2<br><sub>1,9,1,-,9</sub> |  | 0.6<br><sub>0,2,0,-,2</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.6 | 0.8 | 8.1 |
| Maliq Brown (SAS) | 36% | 6.5<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.4 | 2.4 |
| David Jones Garcia (SAS) | 63% | 6.1<br><sub>1,10,-,-,7</sub> | 2.6<br><sub>0,2,-,-,6</sub> |  | 1.4<br><sub>0,4,-,-,1</sub> |  | 0.9<br><sub>0,3,-,-,1</sub> |  | 0.1<br><sub>0,0,-,-,1</sub> |  | 0.3 | 0.1 | 0.4 | 4.8 |

</details>


### MIL @ OKC
Out: Chet Holmgren (OKC), Ajay Mitchell (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Jaylin Williams (OKC), Jaime Jaquez Jr. (MIL), Kam Jones (MIL), Kyle Kuzma (MIL), Myles Turner (MIL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bennett Stirtz AST over 2.5 (3+) | MIL @ OKC | draftkings | 2.25 | 2.21 | 1.78 | 56.1% | 41.6% | 45.3% | +2.0% | +26.3% | 0.4% |
| Brayden Burries AST over 2.5 (3+) | MIL @ OKC | draftkings | 1.91 | 1.89 | 1.56 | 63.9% | 48.9% | 52.8% | +0.8% | +22.0% | 0.2% |
| Brayden Burries RA over 7.5 (8+) | MIL @ OKC | draftkings | 1.85 | 1.85 | 1.54 | 64.8% | 50.5% | 54.2% | +0.5% | +20.2% | 0.1% |
| Shai Gilgeous-Alexander RA over 9.5 (10+) | MIL @ OKC | draftkings | 1.92 | 1.91 | 1.59 | 62.8% | 48.8% | 52.4% | +0.4% | +20.3% | 0.1% |

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 84% | 31.7<br><sub>-,-,-,-,30</sub> | 18.3<br><sub>-,-,-,-,13</sub> | 19.5 · –<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>-,-,-,-,7</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>-,-,-,-,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.7 | 0.2 | 2.9 | 27.4 |
| Ryan Rollins | 99% | 29.3<br><sub>33,29,33,37,25</sub> | 15.2<br><sub>19,24,20,21,6</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>5,7,3,5,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.3<br><sub>7,5,6,4,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>3,4,2,2,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.2 | 0.3 | 2.8 | 24.6 |
| Kel'el Ware | 99% | 29.0<br><sub>36,32,25,33,31</sub> | 14.4<br><sub>27,20,12,19,16</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 10.0<br><sub>8,6,10,19,11</sub> | 9.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>1,2,2,2,2</sub> |  | 1.1<br><sub>1,2,1,1,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 1.0 | 1.8 | 26.4 |
| Brayden Burries | 99% | 28.5<br><sub>38,33,33,36,24</sub> | 14.0<br><sub>16,4,18,15,16</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>8,6,5,7,2</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 3.4<br><sub>4,4,1,2,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>1,0,3,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.2 | 1.9 | 23.2 |
| AJ Green | 98% | 24.0<br><sub>21,19,31,32,29</sub> | 9.1<br><sub>6,1,15,12,6</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>1,4,4,5,1</sub> |  | 1.6<br><sub>3,1,1,2,0</sub> |  | 1.8<br><sub>2,0,5,3,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.4 | 0.1 | 0.9 | 13.2 |
| Pete Nance | 98% | 21.6<br><sub>16,20,30,26,16</sub> | 6.5<br><sub>2,4,5,4,3</sub> |  | 3.1<br><sub>2,1,3,3,1</sub> |  | 1.6<br><sub>1,1,2,1,0</sub> |  | 0.9<br><sub>0,0,0,1,1</sub> |  | 0.4 | 0.3 | 0.9 | 11.2 |
| Ousmane Dieng | 93% | 20.7<br><sub>18,24,27,23,-</sub> | 7.6<br><sub>2,9,12,0,-</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>1,7,4,1,-</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.6<br><sub>2,7,6,4,-</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 0.9<br><sub>0,1,0,0,-</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.6 | 0.3 | 1.6 | 14.5 |
| Nate Ament | 99% | 20.6<br><sub>-,-,19,-,18</sub> | 7.4<br><sub>-,-,4,-,9</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>-,-,1,-,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.1<br><sub>-,-,4,-,0</sub> |  | 0.8<br><sub>-,-,0,-,1</sub> |  | 0.5 | 0.3 | 1.1 | 11.8 |
| Kasparas Jakucionis | 63% | 17.8<br><sub>19,14,-,-,26</sub> | 7.9<br><sub>8,1,-,-,16</sub> |  | 2.6<br><sub>3,4,-,-,4</sub> |  | 3.2<br><sub>1,1,-,-,6</sub> |  | 0.8<br><sub>0,0,-,-,1</sub> |  | 0.7 | 0.1 | 1.5 | 13.6 |
| Jericho Sims | 67% | 14.3<br><sub>-,-,20,14,16</sub> | 3.0<br><sub>-,-,6,2,5</sub> |  | 4.0<br><sub>-,-,8,1,1</sub> |  | 1.2<br><sub>-,-,0,2,1</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.2 | 0.9 | 8.2 |
| Bogoljub Markovic | 58% | 12.9<br><sub>-,-,1,7,17</sub> | 3.2<br><sub>-,-,0,0,2</sub> |  | 3.0<br><sub>-,-,1,1,4</sub> |  | 0.8<br><sub>-,-,0,0,2</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 7.0 |
| Caris LeVert | 58% | 12.8<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.3 | 0.7 | 7.0 |
| Cormac Ryan | 64% | 9.5<br><sub>-,14,1,-,5</sub> | 4.5<br><sub>-,5,0,-,0</sub> |  | 1.1<br><sub>-,2,0,-,0</sub> |  | 0.8<br><sub>-,1,0,-,2</sub> |  | 0.5<br><sub>-,1,0,-,0</sub> |  | 0.3 | 0.1 | 0.6 | 6.5 |

</details>

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 34.6<br><sub>38,36,35,38,-</sub> | 32.6<br><sub>34,31,20,38,-</sub> | 31.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>6,2,4,4,-</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 6.5<br><sub>6,4,4,7,-</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>0,1,3,2,-</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 1.0 | 2.4 | 43.6 |
| Jared McCain | 99% | 30.8<br><sub>30,31,34,34,31</sub> | 18.9<br><sub>25,15,22,31,29</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>2,4,5,5,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.4<br><sub>1,2,3,1,5</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 3.2<br><sub>5,2,4,5,5</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.2 | 1.4 | 24.7 |
| Isaiah Hartenstein | 67% | 28.5<br><sub>30,34,32,32,-</sub> | 10.4<br><sub>10,19,13,8,-</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 11.6<br><sub>16,12,11,9,-</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>3,2,6,2,-</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 0.3<br><sub>0,2,1,2,-</sub> |  | 1.1 | 0.8 | 1.5 | 26.0 |
| Bennett Stirtz | 99% | 27.3<br><sub>29,25,24,18,36</sub> | 12.0<br><sub>13,5,10,2,19</sub> | 8.5 · –<br><sub>o 56% · u 44%</sub> | 3.0<br><sub>2,2,5,1,5</sub> |  | 3.0<br><sub>5,3,3,2,8</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>3,1,2,0,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.2 | 0.6 | 18.0 |
| Aday Mara | 91% | 26.9<br><sub>25,30,31,25,29</sub> | 13.4<br><sub>12,16,25,13,13</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 8.9<br><sub>7,7,7,10,6</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.7<br><sub>2,6,7,0,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.1<br><sub>0,0,0,0,1</sub> |  | 0.7 | 1.7 | 1.5 | 25.0 |
| Kenrich Williams | 99% | 26.8<br><sub>28,26,32,28,24</sub> | 10.6<br><sub>14,14,10,2,10</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>2,2,8,6,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>2,0,5,3,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.6<br><sub>2,2,2,0,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.2 | 0.7 | 18.1 |
| Alex Caruso | 52% | 23.7<br><sub>-,-,-,30,-</sub> | 10.3<br><sub>-,-,-,7,-</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>-,-,-,2,-</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>-,-,-,5,-</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>-,-,-,0,-</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.6 | 1.2 | 17.1 |
| Micah Peavy | 98% | 19.6<br><sub>-,-,4,16,31</sub> | 4.8<br><sub>-,-,0,7,8</sub> |  | 4.2<br><sub>-,-,1,2,7</sub> |  | 0.9<br><sub>-,-,0,1,2</sub> |  | 0.5<br><sub>-,-,0,2,0</sub> |  | 0.7 | 0.3 | 0.5 | 9.9 |
| Josh Dix | 67% | 18.3<br><sub>14,16,11,-,26</sub> | 4.3<br><sub>0,0,0,-,8</sub> |  | 2.5<br><sub>1,5,0,-,6</sub> |  | 1.3<br><sub>0,2,1,-,1</sub> |  | 0.5<br><sub>0,0,0,-,2</sub> |  | 0.6 | 0.2 | 0.6 | 8.1 |
| Nikola Topic | 93% | 17.8<br><sub>18,17,13,12,22</sub> | 6.9<br><sub>3,5,2,6,20</sub> |  | 2.5<br><sub>2,2,4,2,3</sub> |  | 3.2<br><sub>3,3,2,4,1</sub> |  | 0.6<br><sub>0,1,0,0,5</sub> |  | 0.7 | 0.1 | 1.6 | 12.7 |
| Nique Clifford | 93% | 17.1<br><sub>24,20,23,7,18</sub> | 5.2<br><sub>9,12,6,0,2</sub> |  | 2.9<br><sub>3,1,2,1,4</sub> |  | 1.1<br><sub>0,2,1,1,0</sub> |  | 0.5<br><sub>1,2,0,0,0</sub> |  | 0.6 | 0.2 | 0.7 | 9.3 |
| Brooks Barnhizer | 63% | 12.5<br><sub>6,4,-,-,23</sub> | 3.7<br><sub>0,0,-,-,10</sub> |  | 2.9<br><sub>3,1,-,-,1</sub> |  | 0.9<br><sub>1,0,-,-,1</sub> |  | 0.2<br><sub>0,0,-,-,1</sub> |  | 0.5 | 0.2 | 0.5 | 7.5 |

</details>


### BKN @ POR
Out: Vit Krejci (POR), Shaedon Sharpe (POR), Chris Youngblood (POR), Chaney Johnson (BKN), Drake Powell (BKN), Ben Saraf (BKN), Nolan Traore (BKN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Mikel Brown Jr. PRA under 23.5 | BKN @ POR | draftkings | 1.92 | 1.91 | 1.60 | 62.7% | 48.7% | 52.3% | +0.3% | +20.2% | 0.1% |
| Mikel Brown Jr. PR under 19.5 | BKN @ POR | draftkings | 1.88 | 1.88 | 1.57 | 63.7% | 49.6% | 53.2% | +0.3% | +20.1% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.1–111.8 | BKN 42% | 2.36 / 1.73 | POR -2.5 | 220.5 | POR -6.5 covers 40%; o221.5 48% |
| Expected (weighted by chance each plays) | 108.7–112.4 | BKN 40% | 2.50 / 1.66 | POR -3.5 | 220.5 | POR -6.5 covers 42%; o221.5 48% |
| if Damian Lillard plays | 109.1–111.8 | BKN 42% | 2.36 / 1.73 | POR -2.5 | 220.5 | POR -6.5 covers 40%; o221.5 48% |
| if Donovan Clingan plays | 108.5–113.4 | BKN 36% | 2.76 / 1.57 | POR -5.5 | 221.5 | POR -6.5 covers 46%; o221.5 50% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| John Tonje (POR) | Questionable | 55% | 6.6 | 3.0 | 1.6 | 0.6 | 0.3 | 0.3 | 0.1 | 0.4 | 5.2 | small |
| Damian Lillard (POR) | Questionable | 55% | 26.3 | 15.5 | 2.9 | 4.3 | 2.2 | 0.9 | 0.2 | 1.9 | 22.7 | full tables below |
| Donovan Clingan (POR) | Questionable | 55% | 25.5 | 10.8 | 9.9 | 1.7 | 0.6 | 0.7 | 1.9 | 1.2 | 22.5 | full tables below |

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 33.3<br><sub>38,22,39,39,30</sub> | 21.0<br><sub>15,10,19,33,23</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 6.5<br><sub>8,5,14,9,7</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>8,1,5,3,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>2,1,0,3,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.2 | 3.0 | 31.5 |
| Trey Murphy III | 99% | 31.6<br><sub>33,-,35,35,26</sub> | 15.6<br><sub>22,-,13,27,9</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>0,-,7,5,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.4<br><sub>2,-,1,3,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>5,-,3,4,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.5 | 0.5 | 1.4 | 22.2 |
| Mikel Brown Jr. | 99% | 28.8<br><sub>32,-,36,31,28</sub> | 15.3<br><sub>20,-,12,23,10</sub> | 17.5 · –<br><sub>o 43% · u 57%</sub> | 2.7<br><sub>8,-,1,6,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>4,-,5,4,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>4,-,2,5,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.1 | 2.3 | 21.9 |
| Day'Ron Sharpe | 99% | 26.2<br><sub>27,-,24,29,28</sub> | 10.3<br><sub>11,-,7,6,11</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 8.4<br><sub>6,-,7,8,8</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>2,-,2,5,6</sub> | 3.5<br><sub>o 42% · u 57%</sub> | 0.3<br><sub>1,-,0,0,1</sub> |  | 1.6 | 1.0 | 1.5 | 22.3 |
| Danny Wolf | 98% | 23.0<br><sub>21,25,22,29,24</sub> | 8.2<br><sub>5,8,7,0,8</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>3,10,4,4,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,3,0,2,4</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1<br><sub>1,2,1,0,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.7 | 0.5 | 1.1 | 15.3 |
| Egor Demin | 99% | 20.0<br><sub>25,30,21,17,19</sub> | 9.3<br><sub>17,19,11,9,9</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>6,2,2,0,2</sub> |  | 2.3<br><sub>4,2,0,2,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>5,3,3,1,3</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.3 | 1.5 | 13.6 |
| Noah Clowney | 99% | 16.7<br><sub>9,24,4,9,22</sub> | 5.9<br><sub>0,7,0,0,10</sub> |  | 2.7<br><sub>1,4,3,0,6</sub> |  | 0.9<br><sub>0,4,0,0,0</sub> |  | 0.7<br><sub>0,1,0,0,2</sub> |  | 0.6 | 0.5 | 0.7 | 9.4 |
| Tyler Bilodeau | 67% | 15.7<br><sub>-,32,17,23,16</sub> | 5.5<br><sub>-,19,6,9,8</sub> |  | 2.7<br><sub>-,6,3,5,2</sub> |  | 0.8<br><sub>-,4,0,1,0</sub> |  | 0.8<br><sub>-,4,2,2,2</sub> |  | 0.4 | 0.3 | 0.7 | 9.0 |
| Keon Ellis | 67% | 15.1<br><sub>18,22,-,-,14</sub> | 4.2<br><sub>3,13,-,-,6</sub> |  | 1.6<br><sub>0,2,-,-,3</sub> |  | 0.9<br><sub>0,0,-,-,1</sub> |  | 0.4<br><sub>0,1,-,-,1</sub> |  | 0.9 | 0.4 | 0.5 | 6.8 |
| Grant Nelson | 98% | 13.1<br><sub>9,24,13,15,12</sub> | 2.9<br><sub>4,4,3,1,2</sub> |  | 2.7<br><sub>1,2,2,6,1</sub> |  | 2.0<br><sub>1,7,2,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.7 | 0.6 | 7.6 |
| Jordan Poole | 98% | 11.4<br><sub>16,18,9,4,5</sub> | 6.0<br><sub>3,17,5,2,0</sub> |  | 1.1<br><sub>1,3,1,0,0</sub> |  | 1.2<br><sub>1,2,2,0,0</sub> |  | 0.7<br><sub>1,2,1,0,0</sub> |  | 0.5 | 0.2 | 0.8 | 8.3 |
| Moritz Wagner | 98% | 11.2<br><sub>13,17,11,4,8</sub> | 6.0<br><sub>5,9,4,0,3</sub> |  | 2.6<br><sub>6,5,2,1,1</sub> |  | 1.1<br><sub>4,3,2,2,0</sub> |  | 0.5<br><sub>0,2,0,0,1</sub> |  | 0.5 | 0.2 | 0.7 | 9.7 |
| Joshua Jefferson | 88% | 7.5<br><sub>-,26,8,5,5</sub> | 2.3<br><sub>-,6,3,3,0</sub> |  | 1.7<br><sub>-,9,1,1,2</sub> |  | 0.4<br><sub>-,1,1,0,1</sub> |  | 0.2<br><sub>-,1,1,1,0</sub> |  | 0.4 | 0.2 | 0.3 | 4.4 |
| Josh Minott | 38% | 7.2<br><sub>-,-,-,-,5</sub> | 3.5<br><sub>-,-,-,-,7</sub> |  | 1.2<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,2</sub> |  | 0.5 | 0.2 | 0.4 | 5.0 |

</details>

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Toumani Camara | 99% | 35.5<br><sub>39,31,41,35,37</sub> | 15.9<br><sub>23,13,25,16,24</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>3,5,7,7,11</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>2,1,2,2,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.7<br><sub>7,3,6,2,6</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.3 | 0.6 | 1.5 | 23.4 |
| Deni Avdija | 98% | 35.4<br><sub>40,32,44,34,35</sub> | 24.5<br><sub>16,12,27,9,13</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 7.6<br><sub>12,6,12,6,9</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>9,6,9,4,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>2,0,1,0,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.7 | 3.9 | 38.9 |
| Ja Morant | 84% | 33.7<br><sub>39,17,-,36,39</sub> | 21.8<br><sub>31,11,-,35,12</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>3,1,-,8,3</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 7.3<br><sub>7,5,-,9,6</sub> | 5.5<br><sub>o 59% · u 41%</sub> | 1.7<br><sub>4,1,-,3,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.3 | 3.3 | 32.8 |
| Jrue Holiday | 86% | 31.5<br><sub>34,28,36,29,29</sub> | 14.8<br><sub>9,14,15,13,15</sub> |  | 4.2<br><sub>9,3,2,4,2</sub> |  | 5.4<br><sub>6,6,5,4,4</sub> |  | 2.3<br><sub>1,3,2,2,3</sub> |  | 1.4 | 0.3 | 2.4 | 24.4 |
| Scoot Henderson | 99% | 28.4<br><sub>29,32,37,25,18</sub> | 13.6<br><sub>18,11,7,9,14</sub> |  | 2.9<br><sub>3,3,4,3,1</sub> |  | 3.0<br><sub>3,0,4,0,1</sub> |  | 1.9<br><sub>2,3,1,2,2</sub> |  | 1.0 | 0.3 | 1.9 | 19.5 |
| Sidy Cissoko | 99% | 24.8<br><sub>14,24,27,12,22</sub> | 6.7<br><sub>2,1,11,0,2</sub> |  | 3.2<br><sub>2,1,1,2,2</sub> |  | 1.7<br><sub>1,2,2,1,2</sub> |  | 0.9<br><sub>0,0,3,0,0</sub> |  | 0.9 | 0.4 | 0.9 | 11.6 |
| Robert Williams III | 72% | 17.8<br><sub>21,9,19,17,-</sub> | 5.7<br><sub>10,4,3,6,-</sub> |  | 7.1<br><sub>10,3,8,10,-</sub> |  | 0.9<br><sub>2,0,0,1,-</sub> |  | 0.1<br><sub>0,0,0,0,-</sub> |  | 0.6 | 1.3 | 0.8 | 13.7 |
| Gary Trent Jr. | 67% | 17.2<br><sub>-,-,-,11,16</sub> | 7.0<br><sub>-,-,-,0,3</sub> |  | 1.2<br><sub>-,-,-,2,1</sub> |  | 0.9<br><sub>-,-,-,0,1</sub> |  | 1.1<br><sub>-,-,-,0,1</sub> |  | 0.7 | 0.1 | 0.5 | 9.1 |
| Jayson Kent | 93% | 15.2<br><sub>18,21,16,14,8</sub> | 5.3<br><sub>6,4,0,3,0</sub> |  | 2.2<br><sub>4,3,2,1,3</sub> |  | 0.4<br><sub>0,0,1,0,0</sub> |  | 0.8<br><sub>2,0,0,1,0</sub> |  | 0.5 | 0.1 | 0.5 | 7.9 |
| Micah Potter | 64% | 13.2<br><sub>-,6,15,-,10</sub> | 4.9<br><sub>-,4,7,-,2</sub> |  | 3.6<br><sub>-,2,3,-,4</sub> |  | 0.7<br><sub>-,0,0,-,1</sub> |  | 0.5<br><sub>-,0,2,-,0</sub> |  | 0.3 | 0.3 | 0.6 | 9.3 |
| Branden Carlson | 43% | 9.3<br><sub>-,11,-,-,-</sub> | 2.6<br><sub>-,4,-,-,-</sub> |  | 2.3<br><sub>-,2,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.4 | 0.4 | 5.3 |
| Yang Hansen | 63% | 8.7<br><sub>-,6,-,3,7</sub> | 2.9<br><sub>-,4,-,0,2</sub> |  | 2.1<br><sub>-,2,-,0,1</sub> |  | 0.7<br><sub>-,2,-,1,0</sub> |  | 0.1<br><sub>-,0,-,0,0</sub> |  | 0.2 | 0.3 | 0.5 | 5.7 |

</details>

<details><summary>if Donovan Clingan plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle (BKN) | 99% | 33.3<br><sub>38,22,39,39,30</sub> | 21.1<br><sub>15,10,19,33,23</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 6.5<br><sub>8,5,14,9,7</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>8,1,5,3,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>2,1,0,3,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.2 | 3.0 | 31.6 |
| Trey Murphy III (BKN) | 99% | 31.6<br><sub>33,-,35,35,26</sub> | 15.6<br><sub>22,-,13,27,9</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>0,-,7,5,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.4<br><sub>2,-,1,3,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>5,-,3,4,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.5 | 0.5 | 1.4 | 22.3 |
| Mikel Brown Jr. (BKN) | 99% | 28.9<br><sub>32,-,36,31,28</sub> | 15.2<br><sub>20,-,12,23,10</sub> | 17.5 · –<br><sub>o 43% · u 57%</sub> | 2.7<br><sub>8,-,1,6,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>4,-,5,4,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>4,-,2,5,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.1 | 2.3 | 21.8 |
| Day'Ron Sharpe (BKN) | 99% | 26.1<br><sub>27,-,24,29,28</sub> | 10.2<br><sub>11,-,7,6,11</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 8.4<br><sub>6,-,7,8,8</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>2,-,2,5,6</sub> | 3.5<br><sub>o 42% · u 57%</sub> | 0.3<br><sub>1,-,0,0,1</sub> |  | 1.6 | 1.0 | 1.5 | 22.2 |
| Danny Wolf (BKN) | 98% | 23.1<br><sub>21,25,22,29,24</sub> | 8.3<br><sub>5,8,7,0,8</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>3,10,4,4,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,3,0,2,4</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1<br><sub>1,2,1,0,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.7 | 0.5 | 1.1 | 15.4 |
| Egor Demin (BKN) | 99% | 20.0<br><sub>25,30,21,17,19</sub> | 9.2<br><sub>17,19,11,9,9</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>6,2,2,0,2</sub> |  | 2.3<br><sub>4,2,0,2,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>5,3,3,1,3</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.3 | 1.5 | 13.6 |
| Noah Clowney (BKN) | 99% | 16.7<br><sub>9,24,4,9,22</sub> | 5.9<br><sub>0,7,0,0,10</sub> |  | 2.7<br><sub>1,4,3,0,6</sub> |  | 0.8<br><sub>0,4,0,0,0</sub> |  | 0.7<br><sub>0,1,0,0,2</sub> |  | 0.6 | 0.5 | 0.7 | 9.4 |
| Tyler Bilodeau (BKN) | 67% | 15.5<br><sub>-,32,17,23,16</sub> | 5.4<br><sub>-,19,6,9,8</sub> |  | 2.7<br><sub>-,6,3,5,2</sub> |  | 0.8<br><sub>-,4,0,1,0</sub> |  | 0.7<br><sub>-,4,2,2,2</sub> |  | 0.4 | 0.3 | 0.7 | 8.8 |
| Keon Ellis (BKN) | 67% | 15.0<br><sub>18,22,-,-,14</sub> | 4.1<br><sub>3,13,-,-,6</sub> |  | 1.6<br><sub>0,2,-,-,3</sub> |  | 0.9<br><sub>0,0,-,-,1</sub> |  | 0.4<br><sub>0,1,-,-,1</sub> |  | 0.9 | 0.4 | 0.5 | 6.6 |
| Grant Nelson (BKN) | 98% | 13.2<br><sub>9,24,13,15,12</sub> | 2.9<br><sub>4,4,3,1,2</sub> |  | 2.7<br><sub>1,2,2,6,1</sub> |  | 2.0<br><sub>1,7,2,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.7 | 0.6 | 7.6 |
| Jordan Poole (BKN) | 98% | 11.3<br><sub>16,18,9,4,5</sub> | 6.0<br><sub>3,17,5,2,0</sub> |  | 1.1<br><sub>1,3,1,0,0</sub> |  | 1.2<br><sub>1,2,2,0,0</sub> |  | 0.7<br><sub>1,2,1,0,0</sub> |  | 0.5 | 0.2 | 0.8 | 8.2 |
| Moritz Wagner (BKN) | 98% | 11.2<br><sub>13,17,11,4,8</sub> | 6.0<br><sub>5,9,4,0,3</sub> |  | 2.6<br><sub>6,5,2,1,1</sub> |  | 1.0<br><sub>4,3,2,2,0</sub> |  | 0.5<br><sub>0,2,0,0,1</sub> |  | 0.5 | 0.2 | 0.7 | 9.7 |
| Joshua Jefferson (BKN) | 88% | 7.5<br><sub>-,26,8,5,5</sub> | 2.3<br><sub>-,6,3,3,0</sub> |  | 1.7<br><sub>-,9,1,1,2</sub> |  | 0.4<br><sub>-,1,1,0,1</sub> |  | 0.2<br><sub>-,1,1,1,0</sub> |  | 0.4 | 0.2 | 0.3 | 4.3 |
| Josh Minott (BKN) | 38% | 7.2<br><sub>-,-,-,-,5</sub> | 3.5<br><sub>-,-,-,-,7</sub> |  | 1.2<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,2</sub> |  | 0.5 | 0.2 | 0.4 | 5.0 |
| Toumani Camara (POR) | 99% | 33.8<br><sub>39,31,41,35,37</sub> | 14.5<br><sub>23,13,25,16,24</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>3,5,7,7,11</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>2,1,2,2,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.5<br><sub>7,3,6,2,6</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.5 | 1.4 | 21.6 |
| Deni Avdija (POR) | 98% | 33.4<br><sub>40,32,44,34,35</sub> | 23.2<br><sub>16,12,27,9,13</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>12,6,12,6,9</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>9,6,9,4,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>2,0,1,0,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.6 | 3.6 | 36.9 |
| Ja Morant (POR) | 84% | 31.2<br><sub>39,17,-,36,39</sub> | 20.4<br><sub>31,11,-,35,12</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>3,1,-,8,3</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 7.0<br><sub>7,5,-,9,6</sub> | 5.5<br><sub>o 59% · u 41%</sub> | 1.5<br><sub>4,1,-,3,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.2 | 3.0 | 30.9 |
| Jrue Holiday (POR) | 86% | 29.3<br><sub>34,28,36,29,29</sub> | 13.9<br><sub>9,14,15,13,15</sub> |  | 3.9<br><sub>9,3,2,4,2</sub> |  | 5.1<br><sub>6,6,5,4,4</sub> |  | 2.1<br><sub>1,3,2,2,3</sub> |  | 1.4 | 0.2 | 2.3 | 22.8 |
| Scoot Henderson (POR) | 99% | 25.6<br><sub>29,32,37,25,18</sub> | 12.1<br><sub>18,11,7,9,14</sub> |  | 2.6<br><sub>3,3,4,3,1</sub> |  | 2.8<br><sub>3,0,4,0,1</sub> |  | 1.6<br><sub>2,3,1,2,2</sub> |  | 0.9 | 0.2 | 1.7 | 17.4 |
| Donovan Clingan (POR) | 100% | 25.5<br><sub>31,21,31,24,18</sub> | 10.8<br><sub>4,13,9,22,10</sub> | 10.5 · – | 9.9<br><sub>10,8,6,14,10</sub> | 10.5 | 1.7<br><sub>1,0,1,1,0</sub> |  | 0.6<br><sub>0,0,1,0,1</sub> | 0.5 | 0.7 | 1.9 | 1.2 | 22.5 |
| Sidy Cissoko (POR) | 99% | 21.9<br><sub>14,24,27,12,22</sub> | 6.0<br><sub>2,1,11,0,2</sub> |  | 2.7<br><sub>2,1,1,2,2</sub> |  | 1.6<br><sub>1,2,2,1,2</sub> |  | 0.8<br><sub>0,0,3,0,0</sub> |  | 0.8 | 0.3 | 0.8 | 10.4 |
| Gary Trent Jr. (POR) | 67% | 15.5<br><sub>-,-,-,11,16</sub> | 6.7<br><sub>-,-,-,0,3</sub> |  | 1.1<br><sub>-,-,-,2,1</sub> |  | 0.7<br><sub>-,-,-,0,1</sub> |  | 1.0<br><sub>-,-,-,0,1</sub> |  | 0.7 | 0.1 | 0.5 | 8.5 |
| Robert Williams III (POR) | 72% | 14.8<br><sub>21,9,19,17,-</sub> | 5.2<br><sub>10,4,3,6,-</sub> |  | 6.0<br><sub>10,3,8,10,-</sub> |  | 0.8<br><sub>2,0,0,1,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.5 | 1.1 | 0.7 | 11.9 |
| Jayson Kent (POR) | 93% | 12.9<br><sub>18,21,16,14,8</sub> | 4.6<br><sub>6,4,0,3,0</sub> |  | 1.8<br><sub>4,3,2,1,3</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.6<br><sub>2,0,0,1,0</sub> |  | 0.4 | 0.1 | 0.4 | 6.8 |
| Micah Potter (POR) | 64% | 9.6<br><sub>-,6,15,-,10</sub> | 3.8<br><sub>-,4,7,-,2</sub> |  | 2.6<br><sub>-,2,3,-,4</sub> |  | 0.6<br><sub>-,0,0,-,1</sub> |  | 0.4<br><sub>-,0,2,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 7.0 |
| Branden Carlson (POR) | 43% | 7.0<br><sub>-,11,-,-,-</sub> | 2.1<br><sub>-,4,-,-,-</sub> |  | 1.7<br><sub>-,2,-,-,-</sub> |  | 0.3<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.3 | 0.3 | 4.1 |
| Yang Hansen (POR) | 63% | 6.8<br><sub>-,6,-,3,7</sub> | 2.4<br><sub>-,4,-,0,2</sub> |  | 1.6<br><sub>-,2,-,0,1</sub> |  | 0.6<br><sub>-,2,-,1,0</sub> |  | 0.1<br><sub>-,0,-,0,0</sub> |  | 0.1 | 0.2 | 0.5 | 4.6 |

</details>

<details><summary>if Damian Lillard plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle (BKN) | 99% | 33.3<br><sub>38,22,39,39,30</sub> | 21.1<br><sub>15,10,19,33,23</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 6.5<br><sub>8,5,14,9,7</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>8,1,5,3,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>2,1,0,3,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.2 | 3.0 | 31.6 |
| Trey Murphy III (BKN) | 99% | 31.5<br><sub>33,-,35,35,26</sub> | 15.6<br><sub>22,-,13,27,9</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>0,-,7,5,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.4<br><sub>2,-,1,3,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>5,-,3,4,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.5 | 0.5 | 1.4 | 22.2 |
| Mikel Brown Jr. (BKN) | 99% | 28.9<br><sub>32,-,36,31,28</sub> | 15.3<br><sub>20,-,12,23,10</sub> | 17.5 · –<br><sub>o 43% · u 57%</sub> | 2.8<br><sub>8,-,1,6,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>4,-,5,4,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>4,-,2,5,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.1 | 2.4 | 21.9 |
| Day'Ron Sharpe (BKN) | 99% | 26.1<br><sub>27,-,24,29,28</sub> | 10.3<br><sub>11,-,7,6,11</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 8.4<br><sub>6,-,7,8,8</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>2,-,2,5,6</sub> | 3.5<br><sub>o 42% · u 57%</sub> | 0.3<br><sub>1,-,0,0,1</sub> |  | 1.6 | 1.0 | 1.5 | 22.2 |
| Danny Wolf (BKN) | 98% | 23.0<br><sub>21,25,22,29,24</sub> | 8.3<br><sub>5,8,7,0,8</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>3,10,4,4,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,3,0,2,4</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1<br><sub>1,2,1,0,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.7 | 0.5 | 1.1 | 15.4 |
| Egor Demin (BKN) | 99% | 20.1<br><sub>25,30,21,17,19</sub> | 9.3<br><sub>17,19,11,9,9</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>6,2,2,0,2</sub> |  | 2.3<br><sub>4,2,0,2,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>5,3,3,1,3</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.3 | 1.5 | 13.7 |
| Noah Clowney (BKN) | 99% | 16.6<br><sub>9,24,4,9,22</sub> | 5.8<br><sub>0,7,0,0,10</sub> |  | 2.7<br><sub>1,4,3,0,6</sub> |  | 0.9<br><sub>0,4,0,0,0</sub> |  | 0.7<br><sub>0,1,0,0,2</sub> |  | 0.6 | 0.5 | 0.7 | 9.4 |
| Tyler Bilodeau (BKN) | 67% | 15.5<br><sub>-,32,17,23,16</sub> | 5.4<br><sub>-,19,6,9,8</sub> |  | 2.7<br><sub>-,6,3,5,2</sub> |  | 0.8<br><sub>-,4,0,1,0</sub> |  | 0.7<br><sub>-,4,2,2,2</sub> |  | 0.4 | 0.3 | 0.7 | 8.9 |
| Keon Ellis (BKN) | 67% | 15.0<br><sub>18,22,-,-,14</sub> | 4.2<br><sub>3,13,-,-,6</sub> |  | 1.6<br><sub>0,2,-,-,3</sub> |  | 0.9<br><sub>0,0,-,-,1</sub> |  | 0.4<br><sub>0,1,-,-,1</sub> |  | 0.8 | 0.4 | 0.5 | 6.7 |
| Grant Nelson (BKN) | 98% | 13.1<br><sub>9,24,13,15,12</sub> | 2.9<br><sub>4,4,3,1,2</sub> |  | 2.7<br><sub>1,2,2,6,1</sub> |  | 2.0<br><sub>1,7,2,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.7 | 0.6 | 7.6 |
| Jordan Poole (BKN) | 98% | 11.3<br><sub>16,18,9,4,5</sub> | 6.0<br><sub>3,17,5,2,0</sub> |  | 1.1<br><sub>1,3,1,0,0</sub> |  | 1.2<br><sub>1,2,2,0,0</sub> |  | 0.7<br><sub>1,2,1,0,0</sub> |  | 0.5 | 0.2 | 0.8 | 8.2 |
| Moritz Wagner (BKN) | 98% | 11.2<br><sub>13,17,11,4,8</sub> | 6.0<br><sub>5,9,4,0,3</sub> |  | 2.6<br><sub>6,5,2,1,1</sub> |  | 1.1<br><sub>4,3,2,2,0</sub> |  | 0.5<br><sub>0,2,0,0,1</sub> |  | 0.5 | 0.2 | 0.7 | 9.7 |
| Joshua Jefferson (BKN) | 88% | 7.5<br><sub>-,26,8,5,5</sub> | 2.2<br><sub>-,6,3,3,0</sub> |  | 1.7<br><sub>-,9,1,1,2</sub> |  | 0.4<br><sub>-,1,1,0,1</sub> |  | 0.2<br><sub>-,1,1,1,0</sub> |  | 0.4 | 0.1 | 0.3 | 4.3 |
| Josh Minott (BKN) | 38% | 7.3<br><sub>-,-,-,-,5</sub> | 3.5<br><sub>-,-,-,-,7</sub> |  | 1.2<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,2</sub> |  | 0.5 | 0.2 | 0.4 | 5.1 |
| Toumani Camara (POR) | 99% | 35.5<br><sub>39,31,41,35,37</sub> | 14.9<br><sub>23,13,25,16,24</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>3,5,7,7,11</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>2,1,2,2,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.7<br><sub>7,3,6,2,6</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.3 | 0.6 | 1.5 | 22.3 |
| Deni Avdija (POR) | 98% | 35.4<br><sub>40,32,44,34,35</sub> | 22.9<br><sub>16,12,27,9,13</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 7.6<br><sub>12,6,12,6,9</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>9,6,9,4,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>2,0,1,0,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.7 | 3.9 | 37.3 |
| Ja Morant (POR) | 84% | 33.7<br><sub>39,17,-,36,39</sub> | 20.2<br><sub>31,11,-,35,12</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>3,1,-,8,3</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 7.3<br><sub>7,5,-,9,6</sub> | 5.5<br><sub>o 59% · u 41%</sub> | 1.7<br><sub>4,1,-,3,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.3 | 3.3 | 31.3 |
| Jrue Holiday (POR) | 86% | 31.4<br><sub>34,28,36,29,29</sub> | 13.8<br><sub>9,14,15,13,15</sub> |  | 4.2<br><sub>9,3,2,4,2</sub> |  | 5.4<br><sub>6,6,5,4,4</sub> |  | 2.2<br><sub>1,3,2,2,3</sub> |  | 1.5 | 0.2 | 2.4 | 23.5 |
| Scoot Henderson (POR) | 99% | 28.3<br><sub>29,32,37,25,18</sub> | 12.7<br><sub>18,11,7,9,14</sub> |  | 2.9<br><sub>3,3,4,3,1</sub> |  | 3.0<br><sub>3,0,4,0,1</sub> |  | 1.8<br><sub>2,3,1,2,2</sub> |  | 1.0 | 0.3 | 1.9 | 18.6 |
| Damian Lillard (POR) | 100% | 26.3<br><sub>-,-,-,-,-</sub> | 15.5<br><sub>-,-,-,-,-</sub> | 16.5 · – | 2.9<br><sub>-,-,-,-,-</sub> | 2.5 | 4.3<br><sub>-,-,-,-,-</sub> | 3.5 | 2.2<br><sub>-,-,-,-,-</sub> | 2.5 | 0.9 | 0.2 | 1.9 | 22.7 |
| Sidy Cissoko (POR) | 99% | 24.8<br><sub>14,24,27,12,22</sub> | 6.2<br><sub>2,1,11,0,2</sub> |  | 3.2<br><sub>2,1,1,2,2</sub> |  | 1.7<br><sub>1,2,2,1,2</sub> |  | 0.9<br><sub>0,0,3,0,0</sub> |  | 0.9 | 0.4 | 0.9 | 11.2 |
| Robert Williams III (POR) | 72% | 17.7<br><sub>21,9,19,17,-</sub> | 5.3<br><sub>10,4,3,6,-</sub> |  | 7.0<br><sub>10,3,8,10,-</sub> |  | 0.9<br><sub>2,0,0,1,-</sub> |  | 0.1<br><sub>0,0,0,0,-</sub> |  | 0.6 | 1.3 | 0.8 | 13.3 |
| Gary Trent Jr. (POR) | 67% | 17.3<br><sub>-,-,-,11,16</sub> | 6.6<br><sub>-,-,-,0,3</sub> |  | 1.2<br><sub>-,-,-,2,1</sub> |  | 0.9<br><sub>-,-,-,0,1</sub> |  | 1.1<br><sub>-,-,-,0,1</sub> |  | 0.7 | 0.1 | 0.5 | 8.7 |
| Jayson Kent (POR) | 93% | 15.2<br><sub>18,21,16,14,8</sub> | 5.0<br><sub>6,4,0,3,0</sub> |  | 2.2<br><sub>4,3,2,1,3</sub> |  | 0.4<br><sub>0,0,1,0,0</sub> |  | 0.7<br><sub>2,0,0,1,0</sub> |  | 0.5 | 0.1 | 0.5 | 7.6 |
| Micah Potter (POR) | 64% | 13.2<br><sub>-,6,15,-,10</sub> | 4.6<br><sub>-,4,7,-,2</sub> |  | 3.7<br><sub>-,2,3,-,4</sub> |  | 0.7<br><sub>-,0,0,-,1</sub> |  | 0.5<br><sub>-,0,2,-,0</sub> |  | 0.3 | 0.3 | 0.6 | 9.0 |
| Branden Carlson (POR) | 43% | 9.4<br><sub>-,11,-,-,-</sub> | 2.4<br><sub>-,4,-,-,-</sub> |  | 2.3<br><sub>-,2,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.4 | 0.4 | 5.1 |
| Yang Hansen (POR) | 63% | 8.7<br><sub>-,6,-,3,7</sub> | 2.8<br><sub>-,4,-,0,2</sub> |  | 2.0<br><sub>-,2,-,0,1</sub> |  | 0.7<br><sub>-,2,-,1,0</sub> |  | 0.1<br><sub>-,0,-,0,0</sub> |  | 0.2 | 0.3 | 0.5 | 5.5 |

</details>


### PHI @ SAC
Out: Leaky Black (SAC), Jonathan Mogbo (SAC), Keegan Murray (SAC), Ben Simmons (SAC), Ariel Hukporti (PHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zach LaVine AST over 2.5 (3+) | PHI @ SAC | draftkings | 2.27 | 2.22 | 1.81 | 55.4% | 41.5% | 45.1% | +2.3% | +25.7% | 0.5% |
| Darius Acuff Jr. RA over 10.5 (11+) | PHI @ SAC | draftkings | 2.09 | 2.05 | 1.67 | 59.8% | 44.8% | 48.7% | +1.7% | +25.0% | 0.4% |
| Zach LaVine RA over 5.5 (6+) | PHI @ SAC | draftkings | 1.86 | 1.85 | 1.55 | 64.4% | 50.3% | 53.9% | +0.4% | +19.9% | 0.1% |
| De'Andre Hunter RA over 6.5 (7+) | PHI @ SAC | draftkings | 2.05 | 2.04 | 1.70 | 58.7% | 45.6% | 49.0% | +0.4% | +20.3% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.9–109.0 | PHI 61% | 1.64 / 2.56 | SAC +4.5 | 221.5 | SAC +8.5 covers 63%; o227.5 38% |
| Expected (weighted by chance each plays) | 115.5–109.5 | PHI 67% | 1.49 / 3.04 | SAC +6.5 | 225.5 | SAC +8.5 covers 57%; o227.5 45% |
| if LeBron James plays | 115.5–110.2 | PHI 65% | 1.54 / 2.86 | SAC +5.5 | 225.5 | SAC +8.5 covers 59%; o227.5 47% |
| if Joel Embiid plays | 115.0–109.5 | PHI 65% | 1.53 / 2.90 | SAC +5.5 | 224.5 | SAC +8.5 covers 59%; o227.5 44% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| LeBron James (PHI) | Questionable | 55% | 32.4 | 19.2 | 6.3 | 6.5 | 1.7 | 1.1 | 0.5 | 2.5 | 32.1 | full tables below |
| Joel Embiid (PHI) | Questionable | 55% | 31.4 | 23.9 | 8.4 | 4.7 | 0.8 | 0.9 | 1.1 | 2.9 | 36.9 | full tables below |

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 98% | 36.7<br><sub>33,36,31,37,39</sub> | 29.2<br><sub>31,18,17,29,39</sub> | 23.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>2,1,6,4,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 6.5<br><sub>4,3,2,4,8</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.6<br><sub>5,1,0,2,7</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.6 | 2.4 | 39.5 |
| VJ Edgecombe | 99% | 35.6<br><sub>40,37,29,31,37</sub> | 16.8<br><sub>16,9,7,21,16</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.6<br><sub>5,7,1,6,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 5.6<br><sub>4,5,3,4,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>3,0,1,1,4</sub> |  | 1.7 | 0.5 | 1.8 | 27.9 |
| Jaylen Brown | 99% | 32.0<br><sub>25,32,31,26,31</sub> | 24.1<br><sub>6,25,20,12,12</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>3,3,5,3,8</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>2,2,6,3,1</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>0,1,2,0,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.4 | 2.8 | 34.3 |
| Dean Wade | 91% | 25.2<br><sub>23,21,23,22,21</sub> | 4.8<br><sub>3,6,6,5,5</sub> |  | 4.3<br><sub>5,1,5,4,3</sub> |  | 1.8<br><sub>4,1,2,3,0</sub> |  | 0.7<br><sub>1,2,2,1,1</sub> |  | 0.9 | 0.4 | 0.5 | 10.9 |
| Dominick Barlow | 91% | 24.0<br><sub>18,14,13,23,26</sub> | 8.1<br><sub>2,4,4,10,6</sub> |  | 4.9<br><sub>4,2,1,4,4</sub> |  | 1.1<br><sub>0,0,0,0,1</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.0 | 0.8 | 14.1 |
| Kentavious Caldwell-Pope | 99% | 22.9<br><sub>16,22,20,17,21</sub> | 6.2<br><sub>0,3,5,6,6</sub> |  | 2.4<br><sub>1,3,4,3,1</sub> |  | 1.6<br><sub>2,1,1,0,1</sub> |  | 0.8<br><sub>0,1,1,2,1</sub> |  | 1.0 | 0.3 | 0.6 | 10.3 |
| Anfernee Simons | 99% | 22.1<br><sub>12,14,26,18,20</sub> | 10.4<br><sub>2,5,12,9,17</sub> |  | 1.8<br><sub>1,0,2,1,4</sub> |  | 1.7<br><sub>0,0,2,4,1</sub> |  | 1.9<br><sub>0,1,2,3,5</sub> |  | 0.5 | 0.1 | 0.8 | 13.9 |
| Adem Bona | 99% | 17.9<br><sub>4,25,19,17,14</sub> | 4.6<br><sub>0,4,8,4,2</sub> |  | 4.8<br><sub>0,3,5,2,5</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 0.9 | 10.1 |
| Jabari Walker | 76% | 14.0<br><sub>-,6,20,5,-</sub> | 5.1<br><sub>-,1,9,0,-</sub> |  | 3.6<br><sub>-,1,1,3,-</sub> |  | 0.8<br><sub>-,0,0,1,-</sub> |  | 0.4<br><sub>-,0,2,0,-</sub> |  | 0.5 | 0.1 | 0.5 | 9.5 |
| Justin Edwards | 58% | 11.5<br><sub>-,-,7,4,-</sub> | 4.7<br><sub>-,-,5,0,-</sub> |  | 1.5<br><sub>-,-,2,1,-</sub> |  | 0.8<br><sub>-,-,1,0,-</sub> |  | 0.6<br><sub>-,-,1,0,-</sub> |  | 0.5 | 0.1 | 0.4 | 6.9 |
| Tacko Fall | 63% | 8.7<br><sub>-,-,8,4,-</sub> | 3.0<br><sub>-,-,2,6,-</sub> |  | 2.5<br><sub>-,-,0,3,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.8 | 0.5 | 5.9 |
| Rayan Rupert | 58% | 8.6<br><sub>-,-,5,-,-</sub> | 3.2<br><sub>-,-,2,-,-</sub> |  | 1.9<br><sub>-,-,1,-,-</sub> |  | 0.7<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 5.8 |
| Labaron Philon Jr. | 58% | 8.5<br><sub>-,-,7,4,-</sub> | 3.6<br><sub>-,-,0,0,-</sub> |  | 1.0<br><sub>-,-,0,0,-</sub> |  | 1.1<br><sub>-,-,2,1,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.7 |
| Caleb Love | 63% | 6.8<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.0 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.1<br><sub>37,33,29,42,36</sub> | 25.3<br><sub>20,25,17,28,37</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>3,3,1,3,0</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 8.2<br><sub>11,13,6,11,5</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 3.0<br><sub>1,2,2,6,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.3 | 3.4 | 37.1 |
| De'Andre Hunter | 98% | 34.5<br><sub>36,38,27,25,36</sub> | 14.6<br><sub>12,18,18,5,9</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>6,4,5,3,7</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>3,3,1,1,4</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>2,3,2,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.3 | 1.7 | 22.1 |
| Zach LaVine | 96% | 33.2<br><sub>27,34,18,33,36</sub> | 18.8<br><sub>24,19,7,25,19</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>2,4,1,2,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>0,3,2,3,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>5,3,1,3,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.3 | 2.1 | 25.6 |
| Domantas Sabonis | 99% | 31.9<br><sub>37,36,22,36,29</sub> | 15.1<br><sub>22,20,9,14,25</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 12.6<br><sub>19,15,9,7,12</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>3,3,2,2,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.3<br><sub>0,0,0,0,2</sub> |  | 0.6 | 0.4 | 2.6 | 32.2 |
| Precious Achiuwa | 99% | 31.0<br><sub>37,34,24,42,33</sub> | 12.3<br><sub>21,8,7,18,8</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 7.4<br><sub>11,5,2,7,5</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>2,1,3,1,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.4<br><sub>1,0,1,0,0</sub> |  | 0.9 | 0.9 | 1.4 | 21.5 |
| Maxime Raynaud | 98% | 18.7<br><sub>11,12,21,12,18</sub> | 8.1<br><sub>6,4,9,4,6</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>4,4,7,1,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>2,1,4,2,3</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.3 | 1.0 | 15.0 |
| Emanuel Sharp | 99% | 16.0<br><sub>13,13,26,14,13</sub> | 4.7<br><sub>3,2,3,5,0</sub> |  | 1.4<br><sub>4,2,2,1,0</sub> |  | 0.8<br><sub>0,2,1,0,0</sub> |  | 0.6<br><sub>1,0,0,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 7.0 |
| Malik Monk | 91% | 15.5<br><sub>11,10,19,18,13</sub> | 7.7<br><sub>7,6,12,9,7</sub> |  | 1.6<br><sub>2,0,1,0,2</sub> |  | 2.5<br><sub>3,0,4,3,1</sub> |  | 1.0<br><sub>1,2,1,1,1</sub> |  | 0.4 | 0.2 | 1.2 | 11.8 |
| Daeqwon Plowden | 80% | 13.1<br><sub>-,2,10,13,14</sub> | 4.5<br><sub>-,0,1,3,3</sub> |  | 1.7<br><sub>-,0,2,2,5</sub> |  | 0.7<br><sub>-,0,1,1,1</sub> |  | 0.6<br><sub>-,0,0,1,1</sub> |  | 0.4 | 0.1 | 0.5 | 7.0 |
| Gabe Vincent | 96% | 12.6<br><sub>11,13,15,5,12</sub> | 4.0<br><sub>0,5,8,0,3</sub> |  | 1.2<br><sub>0,2,1,0,2</sub> |  | 1.2<br><sub>2,1,1,1,2</sub> |  | 0.5<br><sub>0,1,1,0,1</sub> |  | 0.4 | 0.1 | 0.6 | 6.4 |
| Dylan Cardwell | 67% | 10.9<br><sub>-,5,15,-,1</sub> | 2.8<br><sub>-,0,10,-,0</sub> |  | 4.1<br><sub>-,4,9,-,0</sub> |  | 0.7<br><sub>-,0,0,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.7 | 0.5 | 7.6 |
| Alex Karaban | 38% | 8.7<br><sub>-,-,-,-,-</sub> | 1.1<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 2.8 |

</details>

<details><summary>if Joel Embiid plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey (PHI) | 98% | 34.8<br><sub>33,36,31,37,39</sub> | 24.7<br><sub>31,18,17,29,39</sub> | 23.5 · –<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>2,1,6,4,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 5.5<br><sub>4,3,2,4,8</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.5<br><sub>5,1,0,2,7</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.6 | 1.9 | 33.7 |
| VJ Edgecombe (PHI) | 99% | 33.7<br><sub>40,37,29,31,37</sub> | 13.9<br><sub>16,9,7,21,16</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>5,7,1,6,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.8<br><sub>4,5,3,4,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>3,0,1,1,4</sub> |  | 1.5 | 0.5 | 1.4 | 23.8 |
| Joel Embiid (PHI) | 100% | 31.4<br><sub>31,-,-,-,31</sub> | 23.9<br><sub>30,-,-,-,16</sub> | 22.5 · – | 8.4<br><sub>3,-,-,-,10</sub> | 8.5 | 4.7<br><sub>1,-,-,-,4</sub> | 3.5 | 0.8<br><sub>1,-,-,-,1</sub> |  | 0.9 | 1.1 | 2.9 | 36.9 |
| Jaylen Brown (PHI) | 99% | 30.3<br><sub>25,32,31,26,31</sub> | 20.5<br><sub>6,25,20,12,12</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>3,3,5,3,8</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>2,2,6,3,1</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>0,1,2,0,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.4 | 2.4 | 29.3 |
| Dean Wade (PHI) | 91% | 22.2<br><sub>23,21,23,22,21</sub> | 4.0<br><sub>3,6,6,5,5</sub> |  | 3.6<br><sub>5,1,5,4,3</sub> |  | 1.5<br><sub>4,1,2,3,0</sub> |  | 0.6<br><sub>1,2,2,1,1</sub> |  | 0.8 | 0.4 | 0.5 | 9.1 |
| Dominick Barlow (PHI) | 91% | 20.7<br><sub>18,14,13,23,26</sub> | 6.9<br><sub>2,4,4,10,6</sub> |  | 4.2<br><sub>4,2,1,4,4</sub> |  | 0.9<br><sub>0,0,0,0,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.8 | 0.7 | 11.9 |
| Kentavious Caldwell-Pope (PHI) | 99% | 20.5<br><sub>16,22,20,17,21</sub> | 5.0<br><sub>0,3,5,6,6</sub> |  | 2.0<br><sub>1,3,4,3,1</sub> |  | 1.4<br><sub>2,1,1,0,1</sub> |  | 0.7<br><sub>0,1,1,2,1</sub> |  | 0.9 | 0.3 | 0.6 | 8.4 |
| Anfernee Simons (PHI) | 99% | 19.6<br><sub>12,14,26,18,20</sub> | 8.5<br><sub>2,5,12,9,17</sub> |  | 1.6<br><sub>1,0,2,1,4</sub> |  | 1.5<br><sub>0,0,2,4,1</sub> |  | 1.5<br><sub>0,1,2,3,5</sub> |  | 0.5 | 0.1 | 0.6 | 11.6 |
| Adem Bona (PHI) | 99% | 14.3<br><sub>4,25,19,17,14</sub> | 3.8<br><sub>0,4,8,4,2</sub> |  | 3.9<br><sub>0,3,5,2,5</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.6 | 8.2 |
| Jabari Walker (PHI) | 76% | 9.8<br><sub>-,6,20,5,-</sub> | 3.5<br><sub>-,1,9,0,-</sub> |  | 2.5<br><sub>-,1,1,3,-</sub> |  | 0.6<br><sub>-,0,0,1,-</sub> |  | 0.2<br><sub>-,0,2,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.6 |
| Justin Edwards (PHI) | 58% | 7.9<br><sub>-,-,7,4,-</sub> | 3.2<br><sub>-,-,5,0,-</sub> |  | 1.0<br><sub>-,-,2,1,-</sub> |  | 0.5<br><sub>-,-,1,0,-</sub> |  | 0.3<br><sub>-,-,1,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.7 |
| Rayan Rupert (PHI) | 58% | 7.0<br><sub>-,-,5,-,-</sub> | 2.7<br><sub>-,-,2,-,-</sub> |  | 1.5<br><sub>-,-,1,-,-</sub> |  | 0.6<br><sub>-,-,1,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.8 |
| Labaron Philon Jr. (PHI) | 58% | 6.4<br><sub>-,-,7,4,-</sub> | 2.7<br><sub>-,-,0,0,-</sub> |  | 0.7<br><sub>-,-,0,0,-</sub> |  | 0.9<br><sub>-,-,2,1,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.3 |
| Tacko Fall (PHI) | 63% | 6.2<br><sub>-,-,8,4,-</sub> | 2.3<br><sub>-,-,2,6,-</sub> |  | 1.9<br><sub>-,-,0,3,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.6 | 0.4 | 4.4 |
| Caleb Love (PHI) | 63% | 5.9<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.7 |
| Darius Acuff Jr. (SAC) | 99% | 37.1<br><sub>37,33,29,42,36</sub> | 25.3<br><sub>20,25,17,28,37</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>3,3,1,3,0</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 8.1<br><sub>11,13,6,11,5</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 3.0<br><sub>1,2,2,6,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.4 | 3.5 | 37.1 |
| De'Andre Hunter (SAC) | 98% | 34.5<br><sub>36,38,27,25,36</sub> | 14.6<br><sub>12,18,18,5,9</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>6,4,5,3,7</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>3,3,1,1,4</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>2,3,2,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.3 | 1.7 | 22.1 |
| Zach LaVine (SAC) | 96% | 33.1<br><sub>27,34,18,33,36</sub> | 18.8<br><sub>24,19,7,25,19</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>2,4,1,2,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>0,3,2,3,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>5,3,1,3,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.3 | 2.1 | 25.6 |
| Domantas Sabonis (SAC) | 99% | 31.9<br><sub>37,36,22,36,29</sub> | 15.1<br><sub>22,20,9,14,25</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 12.5<br><sub>19,15,9,7,12</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>3,3,2,2,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.3<br><sub>0,0,0,0,2</sub> |  | 0.6 | 0.3 | 2.5 | 32.3 |
| Precious Achiuwa (SAC) | 99% | 31.0<br><sub>37,34,24,42,33</sub> | 12.3<br><sub>21,8,7,18,8</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 7.4<br><sub>11,5,2,7,5</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>2,1,3,1,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.4<br><sub>1,0,1,0,0</sub> |  | 0.9 | 0.9 | 1.4 | 21.5 |
| Maxime Raynaud (SAC) | 98% | 18.7<br><sub>11,12,21,12,18</sub> | 8.1<br><sub>6,4,9,4,6</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>4,4,7,1,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>2,1,4,2,3</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.4 | 1.0 | 15.0 |
| Emanuel Sharp (SAC) | 99% | 16.0<br><sub>13,13,26,14,13</sub> | 4.7<br><sub>3,2,3,5,0</sub> |  | 1.5<br><sub>4,2,2,1,0</sub> |  | 0.9<br><sub>0,2,1,0,0</sub> |  | 0.6<br><sub>1,0,0,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 7.0 |
| Malik Monk (SAC) | 91% | 15.4<br><sub>11,10,19,18,13</sub> | 7.6<br><sub>7,6,12,9,7</sub> |  | 1.6<br><sub>2,0,1,0,2</sub> |  | 2.5<br><sub>3,0,4,3,1</sub> |  | 1.0<br><sub>1,2,1,1,1</sub> |  | 0.4 | 0.2 | 1.2 | 11.8 |
| Daeqwon Plowden (SAC) | 80% | 13.1<br><sub>-,2,10,13,14</sub> | 4.5<br><sub>-,0,1,3,3</sub> |  | 1.8<br><sub>-,0,2,2,5</sub> |  | 0.7<br><sub>-,0,1,1,1</sub> |  | 0.6<br><sub>-,0,0,1,1</sub> |  | 0.4 | 0.1 | 0.5 | 7.0 |
| Gabe Vincent (SAC) | 96% | 12.6<br><sub>11,13,15,5,12</sub> | 4.0<br><sub>0,5,8,0,3</sub> |  | 1.1<br><sub>0,2,1,0,2</sub> |  | 1.2<br><sub>2,1,1,1,2</sub> |  | 0.5<br><sub>0,1,1,0,1</sub> |  | 0.4 | 0.1 | 0.6 | 6.3 |
| Dylan Cardwell (SAC) | 67% | 10.9<br><sub>-,5,15,-,1</sub> | 2.9<br><sub>-,0,10,-,0</sub> |  | 4.1<br><sub>-,4,9,-,0</sub> |  | 0.7<br><sub>-,0,0,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.7 | 0.5 | 7.6 |
| Alex Karaban (SAC) | 38% | 8.8<br><sub>-,-,-,-,-</sub> | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 2.9 |

</details>

<details><summary>if LeBron James plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey (PHI) | 98% | 34.6<br><sub>33,36,31,37,39</sub> | 25.5<br><sub>31,18,17,29,39</sub> | 23.5 · –<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>2,1,6,4,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 5.2<br><sub>4,3,2,4,8</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.5<br><sub>5,1,0,2,7</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.6 | 1.9 | 34.1 |
| VJ Edgecombe (PHI) | 99% | 33.5<br><sub>40,37,29,31,37</sub> | 14.7<br><sub>16,9,7,21,16</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>5,7,1,6,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>4,5,3,4,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>3,0,1,1,4</sub> |  | 1.5 | 0.5 | 1.5 | 24.3 |
| LeBron James (PHI) | 100% | 32.4<br><sub>38,34,-,32,-</sub> | 19.2<br><sub>21,21,-,24,-</sub> | 18.5 · – | 6.3<br><sub>7,5,-,12,-</sub> | 6.5 | 6.5<br><sub>6,9,-,6,-</sub> | 5.5 | 1.7<br><sub>3,5,-,2,-</sub> | 1.5 | 1.1 | 0.5 | 2.5 | 32.1 |
| Jaylen Brown (PHI) | 99% | 30.3<br><sub>25,32,31,26,31</sub> | 21.2<br><sub>6,25,20,12,12</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>3,3,5,3,8</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>2,2,6,3,1</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>0,1,2,0,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.4 | 2.4 | 29.9 |
| Dean Wade (PHI) | 91% | 21.6<br><sub>23,21,23,22,21</sub> | 4.1<br><sub>3,6,6,5,5</sub> |  | 3.6<br><sub>5,1,5,4,3</sub> |  | 1.4<br><sub>4,1,2,3,0</sub> |  | 0.6<br><sub>1,2,2,1,1</sub> |  | 0.8 | 0.4 | 0.4 | 9.1 |
| Kentavious Caldwell-Pope (PHI) | 99% | 20.5<br><sub>16,22,20,17,21</sub> | 5.2<br><sub>0,3,5,6,6</sub> |  | 2.0<br><sub>1,3,4,3,1</sub> |  | 1.3<br><sub>2,1,1,0,1</sub> |  | 0.7<br><sub>0,1,1,2,1</sub> |  | 0.9 | 0.2 | 0.6 | 8.6 |
| Anfernee Simons (PHI) | 99% | 19.6<br><sub>12,14,26,18,20</sub> | 9.1<br><sub>2,5,12,9,17</sub> |  | 1.6<br><sub>1,0,2,1,4</sub> |  | 1.4<br><sub>0,0,2,4,1</sub> |  | 1.6<br><sub>0,1,2,3,5</sub> |  | 0.5 | 0.1 | 0.6 | 12.1 |
| Dominick Barlow (PHI) | 91% | 19.0<br><sub>18,14,13,23,26</sub> | 6.5<br><sub>2,4,4,10,6</sub> |  | 3.9<br><sub>4,2,1,4,4</sub> |  | 0.8<br><sub>0,0,0,0,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.8 | 0.6 | 11.1 |
| Adem Bona (PHI) | 99% | 15.4<br><sub>4,25,19,17,14</sub> | 4.2<br><sub>0,4,8,4,2</sub> |  | 4.1<br><sub>0,3,5,2,5</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 0.7 | 8.9 |
| Jabari Walker (PHI) | 76% | 8.9<br><sub>-,6,20,5,-</sub> | 3.2<br><sub>-,1,9,0,-</sub> |  | 2.3<br><sub>-,1,1,3,-</sub> |  | 0.5<br><sub>-,0,0,1,-</sub> |  | 0.2<br><sub>-,0,2,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 6.0 |
| Justin Edwards (PHI) | 58% | 7.5<br><sub>-,-,7,4,-</sub> | 3.1<br><sub>-,-,5,0,-</sub> |  | 0.9<br><sub>-,-,2,1,-</sub> |  | 0.5<br><sub>-,-,1,0,-</sub> |  | 0.3<br><sub>-,-,1,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.5 |
| Rayan Rupert (PHI) | 58% | 6.9<br><sub>-,-,5,-,-</sub> | 2.7<br><sub>-,-,2,-,-</sub> |  | 1.5<br><sub>-,-,1,-,-</sub> |  | 0.6<br><sub>-,-,1,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.8 |
| Tacko Fall (PHI) | 63% | 6.6<br><sub>-,-,8,4,-</sub> | 2.5<br><sub>-,-,2,6,-</sub> |  | 1.9<br><sub>-,-,0,3,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.6 | 0.4 | 4.7 |
| Labaron Philon Jr. (PHI) | 58% | 6.4<br><sub>-,-,7,4,-</sub> | 2.8<br><sub>-,-,0,0,-</sub> |  | 0.7<br><sub>-,-,0,0,-</sub> |  | 0.8<br><sub>-,-,2,1,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.4 |
| Caleb Love (PHI) | 63% | 5.9<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.7 |
| Darius Acuff Jr. (SAC) | 99% | 37.2<br><sub>37,33,29,42,36</sub> | 25.5<br><sub>20,25,17,28,37</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>3,3,1,3,0</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 8.2<br><sub>11,13,6,11,5</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 3.0<br><sub>1,2,2,6,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.4 | 3.5 | 37.2 |
| De'Andre Hunter (SAC) | 98% | 34.6<br><sub>36,38,27,25,36</sub> | 14.7<br><sub>12,18,18,5,9</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>6,4,5,3,7</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>3,3,1,1,4</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>2,3,2,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.3 | 1.7 | 22.2 |
| Zach LaVine (SAC) | 96% | 33.1<br><sub>27,34,18,33,36</sub> | 18.7<br><sub>24,19,7,25,19</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>2,4,1,2,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>0,3,2,3,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>5,3,1,3,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.3 | 2.1 | 25.5 |
| Domantas Sabonis (SAC) | 99% | 31.9<br><sub>37,36,22,36,29</sub> | 15.2<br><sub>22,20,9,14,25</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 12.5<br><sub>19,15,9,7,12</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>3,3,2,2,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.3<br><sub>0,0,0,0,2</sub> |  | 0.6 | 0.3 | 2.6 | 32.4 |
| Precious Achiuwa (SAC) | 99% | 31.0<br><sub>37,34,24,42,33</sub> | 12.3<br><sub>21,8,7,18,8</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 7.4<br><sub>11,5,2,7,5</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>2,1,3,1,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.4<br><sub>1,0,1,0,0</sub> |  | 0.9 | 0.9 | 1.4 | 21.5 |
| Maxime Raynaud (SAC) | 98% | 18.7<br><sub>11,12,21,12,18</sub> | 8.2<br><sub>6,4,9,4,6</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>4,4,7,1,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>2,1,4,2,3</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.4 | 1.0 | 15.1 |
| Emanuel Sharp (SAC) | 99% | 15.9<br><sub>13,13,26,14,13</sub> | 4.7<br><sub>3,2,3,5,0</sub> |  | 1.4<br><sub>4,2,2,1,0</sub> |  | 0.8<br><sub>0,2,1,0,0</sub> |  | 0.6<br><sub>1,0,0,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 6.9 |
| Malik Monk (SAC) | 91% | 15.5<br><sub>11,10,19,18,13</sub> | 7.7<br><sub>7,6,12,9,7</sub> |  | 1.6<br><sub>2,0,1,0,2</sub> |  | 2.6<br><sub>3,0,4,3,1</sub> |  | 1.0<br><sub>1,2,1,1,1</sub> |  | 0.4 | 0.2 | 1.2 | 11.9 |
| Daeqwon Plowden (SAC) | 80% | 13.1<br><sub>-,2,10,13,14</sub> | 4.6<br><sub>-,0,1,3,3</sub> |  | 1.8<br><sub>-,0,2,2,5</sub> |  | 0.7<br><sub>-,0,1,1,1</sub> |  | 0.6<br><sub>-,0,0,1,1</sub> |  | 0.4 | 0.1 | 0.5 | 7.0 |
| Gabe Vincent (SAC) | 96% | 12.5<br><sub>11,13,15,5,12</sub> | 4.0<br><sub>0,5,8,0,3</sub> |  | 1.1<br><sub>0,2,1,0,2</sub> |  | 1.2<br><sub>2,1,1,1,2</sub> |  | 0.5<br><sub>0,1,1,0,1</sub> |  | 0.4 | 0.1 | 0.6 | 6.3 |
| Dylan Cardwell (SAC) | 67% | 11.1<br><sub>-,5,15,-,1</sub> | 3.0<br><sub>-,0,10,-,0</sub> |  | 4.2<br><sub>-,4,9,-,0</sub> |  | 0.7<br><sub>-,0,0,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.7 | 0.5 | 7.8 |
| Alex Karaban (SAC) | 38% | 8.8<br><sub>-,-,-,-,-</sub> | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 2.9 |

</details>


### HOU @ LAL
**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Amen Thompson RA over 9.5 (10+) | HOU @ LAL | draftkings | 1.97 | 1.97 | 1.65 | 60.7% | 47.5% | 50.9% | +0.2% | +19.6% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.6–109.2 | HOU 60% | 1.68 / 2.47 | LAL +3.5 | 221.5 | LAL +3.5 covers 49%; o225.5 42% |
| Expected (weighted by chance each plays) | 112.2–110.5 | HOU 55% | 1.83 / 2.20 | LAL +1.5 | 222.5 | LAL +3.5 covers 54%; o225.5 44% |
| if Luka Doncic plays | 111.8–111.3 | HOU 52% | 1.94 / 2.06 | LAL +0.5 | 223.5 | LAL +3.5 covers 58%; o225.5 45% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic (LAL) | Questionable | 55% | 35.2 | 31.2 | 6.1 | 7.4 | 4.1 | 1.7 | 0.5 | 4.3 | 44.7 | full tables below |

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Alperen Sengun | 91% | 36.3<br><sub>26,34,36,32,40</sub> | 22.7<br><sub>15,25,26,27,36</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 9.6<br><sub>6,5,10,11,18</sub> | 8.5<br><sub>o 56% · u 44%</sub> | 7.0<br><sub>5,7,7,7,4</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 0.8<br><sub>0,1,2,1,1</sub> | 0.5<br><sub>o 50% · u 50%</sub> | 1.3 | 0.8 | 3.3 | 39.4 |
| Kevin Durant | 99% | 36.1<br><sub>30,29,35,30,36</sub> | 22.2<br><sub>21,16,21,26,18</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>1,1,1,6,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>3,3,2,3,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>0,0,1,3,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.7 | 3.0 | 31.2 |
| Amen Thompson | 98% | 34.6<br><sub>21,32,31,30,32</sub> | 16.0<br><sub>10,16,4,20,11</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>4,5,8,4,10</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>5,4,1,3,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.7<br><sub>1,1,1,2,0</sub> |  | 1.3 | 0.6 | 2.1 | 26.8 |
| Fred VanVleet | 88% | 31.4<br><sub>24,27,34,24,31</sub> | 11.5<br><sub>11,9,22,2,8</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>3,3,3,3,0</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>5,7,3,2,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>3,1,6,0,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.5 | 0.4 | 1.4 | 20.0 |
| Jabari Smith Jr. | 99% | 30.4<br><sub>24,29,12,-,29</sub> | 13.2<br><sub>14,13,6,-,13</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>10,6,4,-,3</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>2,1,1,-,1</sub> |  | 1.8<br><sub>0,1,0,-,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.6 | 0.7 | 1.1 | 20.8 |
| Tari Eason | 99% | 24.7<br><sub>20,26,28,28,25</sub> | 10.0<br><sub>15,15,13,12,11</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>5,7,3,7,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>3,2,2,1,1</sub> |  | 1.1<br><sub>1,3,3,3,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.4 | 0.8 | 1.4 | 17.1 |
| Marcus Smart | 97% | 20.1<br><sub>19,23,21,29,16</sub> | 6.8<br><sub>7,22,4,16,0</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>1,0,6,5,1</sub> |  | 2.5<br><sub>5,3,2,3,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9<br><sub>2,4,0,4,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.9 | 0.3 | 1.4 | 11.4 |
| Reed Sheppard | 99% | 17.5<br><sub>21,21,20,17,16</sub> | 7.4<br><sub>13,12,6,3,4</sub> |  | 1.6<br><sub>3,1,2,2,1</sub> |  | 2.0<br><sub>4,1,3,3,0</sub> |  | 1.2<br><sub>2,1,2,1,0</sub> |  | 1.1 | 0.3 | 0.9 | 11.0 |
| Steven Adams | 64% | 11.5<br><sub>9,-,-,13,6</sub> | 3.0<br><sub>2,-,-,2,1</sub> |  | 4.3<br><sub>5,-,-,4,2</sub> |  | 0.6<br><sub>1,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.3 | 0.6 | 8.0 |
| Clint Capela | 52% | 8.9<br><sub>14,14,10,-,-</sub> | 2.5<br><sub>4,2,4,-,-</sub> |  | 3.3<br><sub>6,5,9,-,-</sub> |  | 0.5<br><sub>0,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.5 | 0.4 | 6.2 |
| Bogdan Bogdanovic | 76% | 8.2<br><sub>10,-,6,13,5</sub> | 2.9<br><sub>0,-,0,3,0</sub> |  | 0.9<br><sub>0,-,0,3,0</sub> |  | 0.8<br><sub>0,-,0,3,1</sub> |  | 0.3<br><sub>0,-,0,1,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.6 |
| Oscar Tshiebwe | 52% | 6.2<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>-,-,-,-,0</sub> |  | 2.6<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 5.5 |
| Isaiah Crawford | 67% | 5.8<br><sub>9,3,-,5,1</sub> | 1.8<br><sub>0,0,-,0,0</sub> |  | 1.3<br><sub>1,2,-,2,1</sub> |  | 0.3<br><sub>0,0,-,0,0</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.1 | 0.2 | 3.4 |
| Jae'Sean Tate | 76% | 5.7<br><sub>6,3,6,5,1</sub> | 2.1<br><sub>0,1,0,4,0</sub> |  | 1.4<br><sub>1,2,5,1,0</sub> |  | 0.4<br><sub>0,1,1,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 37.0<br><sub>36,37,27,34,36</sub> | 27.7<br><sub>27,16,18,25,40</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>4,2,3,7,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 6.4<br><sub>8,6,4,6,9</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>4,0,1,1,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.4 | 3.7 | 38.3 |
| Quentin Grimes | 99% | 33.1<br><sub>37,20,22,32,36</sub> | 16.2<br><sub>25,3,4,18,23</sub> |  | 3.3<br><sub>3,3,4,2,3</sub> |  | 3.7<br><sub>7,0,2,5,5</sub> |  | 2.1<br><sub>2,0,0,3,3</sub> |  | 0.9 | 0.3 | 2.1 | 23.1 |
| Walker Kessler | 99% | 32.5<br><sub>35,34,25,28,34</sub> | 11.6<br><sub>12,17,5,7,5</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 10.9<br><sub>13,20,4,15,11</sub> | 11.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>0,3,0,1,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.1 | 1.7 | 24.6 |
| Jake LaRavia | 99% | 27.0<br><sub>37,33,18,28,24</sub> | 8.1<br><sub>13,9,4,5,8</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>2,5,3,5,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>1,1,0,1,3</sub> |  | 0.9<br><sub>2,1,1,1,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.5 | 1.2 | 14.1 |
| Matisse Thybulle | 99% | 25.1<br><sub>-,23,16,27,29</sub> | 7.4<br><sub>-,3,0,13,4</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>-,1,4,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>-,3,0,0,2</sub> |  | 1.1<br><sub>-,1,0,3,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 2.5 | 0.7 | 1.0 | 11.2 |
| Ziaire Williams | 99% | 20.1<br><sub>32,23,18,19,18</sub> | 8.0<br><sub>14,5,16,4,10</sub> |  | 2.5<br><sub>6,3,1,2,4</sub> |  | 1.1<br><sub>3,1,0,0,2</sub> |  | 1.1<br><sub>3,1,2,0,2</sub> |  | 0.9 | 0.2 | 0.8 | 11.5 |
| Collin Sexton | 99% | 20.0<br><sub>23,12,13,20,20</sub> | 13.0<br><sub>14,10,10,14,11</sub> |  | 2.0<br><sub>2,1,0,4,1</sub> |  | 2.6<br><sub>4,1,1,5,1</sub> |  | 1.2<br><sub>0,2,2,2,1</sub> |  | 0.7 | 0.2 | 1.8 | 17.6 |
| Sandro Mamukelashvili | 99% | 16.7<br><sub>19,11,16,13,16</sub> | 7.5<br><sub>6,5,7,7,6</sub> |  | 3.4<br><sub>6,2,6,1,4</sub> |  | 1.2<br><sub>2,0,0,0,3</sub> |  | 0.8<br><sub>0,1,2,1,0</sub> |  | 0.6 | 0.3 | 0.7 | 12.0 |
| Carson Cooper | 48% | 11.4<br><sub>-,-,-,-,14</sub> | 2.8<br><sub>-,-,-,-,0</sub> |  | 3.2<br><sub>-,-,-,-,5</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.3 | 0.6 | 7.1 |
| Adou Thiero | 88% | 11.4<br><sub>-,-,16,9,12</sub> | 3.5<br><sub>-,-,3,0,3</sub> |  | 2.2<br><sub>-,-,6,1,3</sub> |  | 0.6<br><sub>-,-,1,0,0</sub> |  | 0.1<br><sub>-,-,0,0,1</sub> |  | 0.5 | 0.4 | 0.6 | 6.3 |
| Jarred Vanderbilt | 64% | 10.3<br><sub>11,11,11,14,-</sub> | 2.3<br><sub>0,2,0,2,-</sub> |  | 3.1<br><sub>5,4,6,6,-</sub> |  | 0.7<br><sub>1,1,2,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.7 | 0.1 | 0.4 | 6.2 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Jaden Hardy | 47% | 7.9<br><sub>-,-,6,6,-</sub> | 4.3<br><sub>-,-,6,0,-</sub> |  | 0.7<br><sub>-,-,0,0,-</sub> |  | 0.8<br><sub>-,-,2,1,-</sub> |  | 0.6<br><sub>-,-,2,0,-</sub> |  | 0.2 | 0.1 | 0.6 | 5.8 |
| Kevon Looney | 30% | 7.4<br><sub>-,-,7,-,-</sub> | 1.4<br><sub>-,-,2,-,-</sub> |  | 2.4<br><sub>-,-,3,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.2 | 4.3 |
| Bronny James | 48% | 6.9<br><sub>-,-,9,6,-</sub> | 2.1<br><sub>-,-,0,7,-</sub> |  | 0.7<br><sub>-,-,0,1,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,1,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.1 |
| Chris Manon | 47% | 5.7<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.2 |

</details>

<details><summary>if Luka Doncic plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Alperen Sengun (HOU) | 91% | 36.3<br><sub>26,34,36,32,40</sub> | 22.5<br><sub>15,25,26,27,36</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 9.7<br><sub>6,5,10,11,18</sub> | 8.5<br><sub>o 56% · u 44%</sub> | 7.0<br><sub>5,7,7,7,4</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 0.8<br><sub>0,1,2,1,1</sub> | 0.5<br><sub>o 50% · u 50%</sub> | 1.3 | 0.8 | 3.3 | 39.2 |
| Kevin Durant (HOU) | 99% | 36.2<br><sub>30,29,35,30,36</sub> | 22.2<br><sub>21,16,21,26,18</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>1,1,1,6,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>3,3,2,3,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>0,0,1,3,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.7 | 3.0 | 31.3 |
| Amen Thompson (HOU) | 98% | 34.6<br><sub>21,32,31,30,32</sub> | 16.0<br><sub>10,16,4,20,11</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>4,5,8,4,10</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>5,4,1,3,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.7<br><sub>1,1,1,2,0</sub> |  | 1.3 | 0.6 | 2.0 | 26.9 |
| Fred VanVleet (HOU) | 88% | 31.4<br><sub>24,27,34,24,31</sub> | 11.5<br><sub>11,9,22,2,8</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>3,3,3,3,0</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>5,7,3,2,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>3,1,6,0,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.5 | 0.4 | 1.4 | 19.9 |
| Jabari Smith Jr. (HOU) | 99% | 30.5<br><sub>24,29,12,-,29</sub> | 13.2<br><sub>14,13,6,-,13</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>10,6,4,-,3</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>2,1,1,-,1</sub> |  | 1.8<br><sub>0,1,0,-,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.6 | 0.7 | 1.1 | 20.9 |
| Tari Eason (HOU) | 99% | 24.6<br><sub>20,26,28,28,25</sub> | 9.9<br><sub>15,15,13,12,11</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 5.6<br><sub>5,7,3,7,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>3,2,2,1,1</sub> |  | 1.1<br><sub>1,3,3,3,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.3 | 0.8 | 1.3 | 16.9 |
| Marcus Smart (HOU) | 97% | 20.0<br><sub>19,23,21,29,16</sub> | 6.7<br><sub>7,22,4,16,0</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>1,0,6,5,1</sub> |  | 2.5<br><sub>5,3,2,3,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9<br><sub>2,4,0,4,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.9 | 0.3 | 1.4 | 11.4 |
| Reed Sheppard (HOU) | 99% | 17.5<br><sub>21,21,20,17,16</sub> | 7.4<br><sub>13,12,6,3,4</sub> |  | 1.6<br><sub>3,1,2,2,1</sub> |  | 2.0<br><sub>4,1,3,3,0</sub> |  | 1.2<br><sub>2,1,2,1,0</sub> |  | 1.1 | 0.3 | 0.9 | 11.1 |
| Steven Adams (HOU) | 64% | 11.5<br><sub>9,-,-,13,6</sub> | 3.0<br><sub>2,-,-,2,1</sub> |  | 4.3<br><sub>5,-,-,4,2</sub> |  | 0.6<br><sub>1,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.3 | 0.6 | 8.0 |
| Clint Capela (HOU) | 52% | 9.0<br><sub>14,14,10,-,-</sub> | 2.5<br><sub>4,2,4,-,-</sub> |  | 3.3<br><sub>6,5,9,-,-</sub> |  | 0.5<br><sub>0,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.5 | 0.4 | 6.3 |
| Bogdan Bogdanovic (HOU) | 76% | 8.3<br><sub>10,-,6,13,5</sub> | 2.9<br><sub>0,-,0,3,0</sub> |  | 0.9<br><sub>0,-,0,3,0</sub> |  | 0.8<br><sub>0,-,0,3,1</sub> |  | 0.3<br><sub>0,-,0,1,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.7 |
| Oscar Tshiebwe (HOU) | 52% | 6.2<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>-,-,-,-,0</sub> |  | 2.5<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 5.4 |
| Isaiah Crawford (HOU) | 67% | 5.8<br><sub>9,3,-,5,1</sub> | 1.9<br><sub>0,0,-,0,0</sub> |  | 1.3<br><sub>1,2,-,2,1</sub> |  | 0.3<br><sub>0,0,-,0,0</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.1 | 0.2 | 3.4 |
| Jae'Sean Tate (HOU) | 76% | 5.7<br><sub>6,3,6,5,1</sub> | 2.1<br><sub>0,1,0,4,0</sub> |  | 1.4<br><sub>1,2,5,1,0</sub> |  | 0.4<br><sub>0,1,1,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |
| Luka Doncic (LAL) | 100% | 35.2<br><sub>-,36,24,-,-</sub> | 31.2<br><sub>-,39,24,-,-</sub> | 32.5 · – | 6.1<br><sub>-,6,2,-,-</sub> | 5.5 | 7.4<br><sub>-,7,8,-,-</sub> | 6.5 | 4.1<br><sub>-,5,4,-,-</sub> | 4.5 | 1.7 | 0.5 | 4.3 | 44.7 |
| Austin Reaves (LAL) | 99% | 35.1<br><sub>36,37,27,34,36</sub> | 22.5<br><sub>27,16,18,25,40</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>4,2,3,7,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.3<br><sub>8,6,4,6,9</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>4,0,1,1,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.4 | 3.0 | 31.8 |
| Walker Kessler (LAL) | 99% | 30.0<br><sub>35,34,25,28,34</sub> | 9.6<br><sub>12,17,5,7,5</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 10.3<br><sub>13,20,4,15,11</sub> | 11.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>0,3,0,1,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.1 | 1.4 | 21.7 |
| Quentin Grimes (LAL) | 99% | 28.5<br><sub>37,20,22,32,36</sub> | 11.8<br><sub>25,3,4,18,23</sub> |  | 2.8<br><sub>3,3,4,2,3</sub> |  | 2.7<br><sub>7,0,2,5,5</sub> |  | 1.7<br><sub>2,0,0,3,3</sub> |  | 0.7 | 0.3 | 1.5 | 17.2 |
| Jake LaRavia (LAL) | 99% | 24.5<br><sub>37,33,18,28,24</sub> | 6.6<br><sub>13,9,4,5,8</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>2,5,3,5,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>1,1,0,1,3</sub> |  | 0.8<br><sub>2,1,1,1,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.2 | 0.5 | 0.9 | 11.9 |
| Matisse Thybulle (LAL) | 99% | 20.2<br><sub>-,23,16,27,29</sub> | 5.2<br><sub>-,3,0,13,4</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>-,1,4,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9<br><sub>-,3,0,0,2</sub> |  | 0.8<br><sub>-,1,0,3,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.9 | 0.6 | 0.7 | 8.2 |
| Ziaire Williams (LAL) | 99% | 17.0<br><sub>32,23,18,19,18</sub> | 5.9<br><sub>14,5,16,4,10</sub> |  | 2.1<br><sub>6,3,1,2,4</sub> |  | 0.8<br><sub>3,1,0,0,2</sub> |  | 0.8<br><sub>3,1,2,0,2</sub> |  | 0.8 | 0.2 | 0.6 | 8.8 |
| Collin Sexton (LAL) | 99% | 15.7<br><sub>23,12,13,20,20</sub> | 8.8<br><sub>14,10,10,14,11</sub> |  | 1.6<br><sub>2,1,0,4,1</sub> |  | 1.8<br><sub>4,1,1,5,1</sub> |  | 0.9<br><sub>0,2,2,2,1</sub> |  | 0.6 | 0.1 | 1.3 | 12.2 |
| Sandro Mamukelashvili (LAL) | 99% | 14.9<br><sub>19,11,16,13,16</sub> | 5.9<br><sub>6,5,7,7,6</sub> |  | 3.1<br><sub>6,2,6,1,4</sub> |  | 1.0<br><sub>2,0,0,0,3</sub> |  | 0.6<br><sub>0,1,2,1,0</sub> |  | 0.5 | 0.3 | 0.5 | 10.0 |
| Carson Cooper (LAL) | 48% | 8.6<br><sub>-,-,-,-,14</sub> | 2.1<br><sub>-,-,-,-,0</sub> |  | 2.5<br><sub>-,-,-,-,5</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.5 | 5.4 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.8 |
| AK Okereke (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Adou Thiero (LAL) | 88% | 8.6<br><sub>-,-,16,9,12</sub> | 2.5<br><sub>-,-,3,0,3</sub> |  | 1.6<br><sub>-,-,6,1,3</sub> |  | 0.5<br><sub>-,-,1,0,0</sub> |  | 0.1<br><sub>-,-,0,0,1</sub> |  | 0.4 | 0.4 | 0.5 | 4.6 |
| Jarred Vanderbilt (LAL) | 64% | 7.8<br><sub>11,11,11,14,-</sub> | 1.6<br><sub>0,2,0,2,-</sub> |  | 2.4<br><sub>5,4,6,6,-</sub> |  | 0.6<br><sub>1,1,2,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.1 | 0.3 | 4.6 |
| Kevon Looney (LAL) | 30% | 6.4<br><sub>-,-,7,-,-</sub> | 1.2<br><sub>-,-,2,-,-</sub> |  | 2.2<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.9 |
| Jaden Hardy (LAL) | 47% | 6.2<br><sub>-,-,6,6,-</sub> | 3.6<br><sub>-,-,6,0,-</sub> |  | 0.5<br><sub>-,-,0,0,-</sub> |  | 0.6<br><sub>-,-,2,1,-</sub> |  | 0.4<br><sub>-,-,2,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.7 |
| Bronny James (LAL) | 48% | 5.6<br><sub>-,-,9,6,-</sub> | 1.8<br><sub>-,-,0,7,-</sub> |  | 0.6<br><sub>-,-,0,1,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,1,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.6 |
| Chris Manon (LAL) | 47% | 5.2<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.0 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-29/`._
