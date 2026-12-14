# NBA model · Mon 14 Dec 2026 (US date)

Updated **Tue 15 Dec, 03:34 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-14/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

2 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| TOR @ CHA | player minutes | Allen Graves projected 16 min; he's averaged 27 in his last 10 | minutes 16 vs 19 this season |
| MIN @ UTA | player points | Ayo Dosunmu projected 22.5 pts vs DraftKings line 16.5 | minutes 36 vs 33 this season; scoring 0.62/min vs 0.56 this season, 0.54 last season; teammates out: DiVincenzo, Edwards (~64 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Anthony Davis AST over 3.5 (4+) | WAS @ BOS | draftkings | 3.48 | 3.31 | 2.44 | 41.0% | 26.9% | 30.2% | +5.1% | +42.8% | 0.5% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant PTS over 34.5 (35+) | NYK @ HOU | draftkings | 24.00 | 21.23 | 13.57 | 7.4% | 3.9% | 4.7% | +13.2% | +76.9% | 0.1% |
| Anthony Davis AST over 5.5 (6+) | WAS @ BOS | draftkings | 13.60 | 12.06 | 7.78 | 12.9% | 6.9% | 8.3% | +12.7% | +74.9% | 0.2% |
| Devin Booker PA over 49.5 (50+) | ATL @ PHX | draftkings | 25.00 | 22.32 | 14.50 | 6.9% | 3.7% | 4.5% | +12.1% | +72.5% | 0.1% |
| Devin Booker AST over 9.5 (10+) | ATL @ PHX | draftkings | 15.60 | 13.97 | 9.12 | 11.0% | 6.0% | 7.2% | +11.8% | +71.0% | 0.2% |
| Devin Booker PA over 44.5 (45+) | ATL @ PHX | draftkings | 13.40 | 12.11 | 8.05 | 12.4% | 7.0% | 8.3% | +10.7% | +66.5% | 0.2% |
| Walker Kessler REB over 19.5 (20+) | NOP @ LAL | draftkings | 16.60 | 15.04 | 10.05 | 10.0% | 5.6% | 6.7% | +10.4% | +65.2% | 0.2% |
| Kevin Durant PTS over 29.5 (30+) | NYK @ HOU | draftkings | 10.00 | 9.17 | 6.26 | 16.0% | 9.3% | 10.9% | +9.1% | +59.7% | 0.2% |
| Bam Adebayo PRA over 44.5 (45+) | MIA @ CHI | draftkings | 9.90 | 9.07 | 6.20 | 16.1% | 9.4% | 11.0% | +9.1% | +59.7% | 0.3% |
| Kevin Durant PR over 39.5 (40+) | NYK @ HOU | draftkings | 18.20 | 16.75 | 11.54 | 8.7% | 5.1% | 6.0% | +8.6% | +57.7% | 0.1% |
| Devin Booker PTS over 44.5 (45+) | ATL @ PHX | draftkings | 31.00 | 28.57 | 19.73 | 5.1% | 3.0% | 3.5% | +8.5% | +57.2% | 0.1% |
| Wendell Carter Jr. AST over 3.5 (4+) | PHI @ ORL | draftkings | 6.91 | 6.38 | 4.41 | 22.7% | 13.5% | 15.7% | +8.4% | +56.6% | 0.4% |
| Bam Adebayo PRA over 49.5 (50+) | MIA @ CHI | draftkings | 19.60 | 18.08 | 12.53 | 8.0% | 4.8% | 5.5% | +8.3% | +56.4% | 0.1% |
| Walker Kessler REB over 17.5 (18+) | NOP @ LAL | draftkings | 8.70 | 8.05 | 5.61 | 17.8% | 10.7% | 12.4% | +8.0% | +55.2% | 0.3% |
| Devin Booker PTS over 39.5 (40+) | ATL @ PHX | draftkings | 15.80 | 14.64 | 10.22 | 9.8% | 5.9% | 6.8% | +7.9% | +54.6% | 0.1% |
| WAS to win | WAS @ BOS | tabtouch | 4.80 | 4.46 | 3.56 | 28.1% | 22.4% | 22.4% | +7.7% | +35.0% | 0.5% |
| Giannis Antetokounmpo PTS over 49.5 (50+) | MIA @ CHI | draftkings | 28.00 | 26.18 | 18.56 | 5.4% | 3.3% | 3.8% | +7.0% | +50.9% | 0.1% |
| Joel Embiid PRA over 49.5 (50+) | PHI @ ORL | draftkings | 13.80 | 12.94 | 9.25 | 10.8% | 6.8% | 7.7% | +6.6% | +49.3% | 0.1% |
| Giannis Antetokounmpo PTS over 44.5 (45+) | MIA @ CHI | draftkings | 14.80 | 13.89 | 9.95 | 10.1% | 6.3% | 7.2% | +6.5% | +48.7% | 0.1% |
| Anthony Davis REB over 15.5 (16+) | WAS @ BOS | draftkings | 8.50 | 7.99 | 5.72 | 17.5% | 11.0% | 12.5% | +6.5% | +48.5% | 0.2% |
| Giannis Antetokounmpo PA over 54.5 (55+) | MIA @ CHI | draftkings | 22.00 | 20.66 | 14.84 | 6.7% | 4.2% | 4.8% | +6.4% | +48.2% | 0.1% |
| Cooper Flagg PTS over 44.5 (45+) | MIL @ DAL | draftkings | 19.00 | 17.86 | 12.82 | 7.8% | 4.9% | 5.6% | +6.4% | +48.2% | 0.1% |
| Devin Booker AST over 7.5 (8+) | ATL @ PHX | draftkings | 5.40 | 5.09 | 3.67 | 27.2% | 17.3% | 19.7% | +6.1% | +47.1% | 0.4% |
| Alperen Sengun PTS over 34.5 (35+) | NYK @ HOU | draftkings | 22.00 | 20.79 | 15.06 | 6.6% | 4.2% | 4.8% | +5.9% | +46.1% | 0.1% |
| Giannis Antetokounmpo PA over 49.5 (50+) | MIA @ CHI | draftkings | 11.80 | 11.15 | 8.09 | 12.4% | 7.9% | 9.0% | +5.8% | +45.9% | 0.1% |
| Alperen Sengun PTS over 29.5 (30+) | NYK @ HOU | draftkings | 9.80 | 9.28 | 6.76 | 14.8% | 9.5% | 10.8% | +5.6% | +44.9% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Immanuel Quickley PTS under 16.5 | TOR @ CHA | draftkings | 1.96 | Collin Murray-Boyles | 68.3% | 76.2% | +5.6% |
| Immanuel Quickley PR under 20.5 | TOR @ CHA | draftkings | 1.93 | Collin Murray-Boyles | 67.9% | 77.0% | +5.3% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Marcus Smart 3PM under 1.5 | NYK @ HOU | draftkings | 1.84 | 1.74 | 1.26 | 79.4% | 50.8% | 57.6% | +5.9% | +46.2% | 1.8% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| TOR @ CHA | Tue 15 Dec 11:00 | 109.8–110.6 | TOR 48% | 2.09 / 1.92 | CHA -1.5 | 220.5 | CHA +1.5 covers 55%; o212.5 66% |
| BKN @ DET | Tue 15 Dec 11:00 | 105.0–110.8 | BKN 34% | 2.96 / 1.51 | DET -5.5 | 215.5 | DET -8.5 covers 43%; o213.5 55% |
| PHI @ ORL | Tue 15 Dec 11:00 | 108.2–109.6 | PHI 46% | 2.17 / 1.86 | ORL -1.5 | 217.5 | ORL +2.5 covers 60%; o210.5 65% |
| WAS @ BOS | Tue 15 Dec 11:30 | 104.7–110.9 | WAS 33% | 3.07 / 1.48 | BOS -6.5 | 215.5 | BOS -9.5 covers 41%; o214.5 52% |
| MIA @ CHI | Tue 15 Dec 12:00 | 121.3–117.8 | MIA 60% | 1.67 / 2.50 | CHI +3.5 | 238.5 | CHI +8.5 covers 64%; o233.5 61% |
| MIL @ DAL | Tue 15 Dec 12:00 | 110.8–117.7 | MIL 31% | 3.18 / 1.46 | DAL -6.5 | 228.5 | DAL -7.5 covers 48%; o231.5 44% |
| GSW @ MEM | Tue 15 Dec 12:00 | 110.1–113.4 | GSW 41% | 2.45 / 1.69 | MEM -3.5 | 223.5 | MEM +1.5 covers 62%; o223.5 50% |
| NYK @ HOU | Tue 15 Dec 12:30 | 107.4–109.9 | NYK 43% | 2.33 / 1.75 | HOU -2.5 | 217.5 | HOU -4.5 covers 45%; o212.5 60% |
| ATL @ PHX | Tue 15 Dec 13:00 | 114.9–113.5 | ATL 54% | 1.85 / 2.18 | PHX +1.5 | 228.5 | PHX -1.5 covers 43%; o223.5 60% |
| MIN @ UTA | Tue 15 Dec 13:00 | 117.4–114.1 | MIN 60% | 1.68 / 2.47 | UTA +3.5 | 231.5 | UTA +4.5 covers 53%; o224.5 64% |
| NOP @ LAL | Tue 15 Dec 14:00 | 111.4–119.9 | NOP 28% | 3.61 / 1.38 | LAL -8.5 | 231.5 | LAL -7.5 covers 53%; o228.5 56% |

### TOR @ CHA
Out: PJ Hall (CHA), Kon Knueppel (CHA), Liam McNeeley (CHA), Hannes Steinbach (CHA), Trayce Jackson-Davis (TOR)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Immanuel Quickley AST under 6.5 | TOR @ CHA | draftkings | 2.13 | 2.12 | 1.73 | 57.8% | 43.9% | 47.1% | +0.4% | +23.0% | 0.1% |
| Coby White PTS under 20.5 | TOR @ CHA | draftkings | 1.97 | 1.96 | 1.61 | 62.3% | 47.4% | 50.9% | +0.4% | +22.8% | 0.1% |
| Coby White PRA under 28.5 | TOR @ CHA | draftkings | 1.95 | 1.95 | 1.59 | 62.7% | 47.9% | 51.4% | +0.3% | +22.4% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.8–110.6 | TOR 48% | 2.09 / 1.92 | CHA -1.5 | 220.5 | CHA +1.5 covers 55%; o212.5 66% |
| Expected (weighted by chance each plays) | 110.2–110.2 | TOR 50% | 1.99 / 2.01 | CHA +0.5 | 220.5 | CHA +1.5 covers 53%; o212.5 66% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Collin Murray-Boyles (TOR) | Day-To-Day | 70% | 19.9 | 8.6 | 4.1 | 1.4 | 0.3 | 0.9 | 0.8 | 1.2 | 14.1 | small |

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scottie Barnes | 88% | 34.6<br><sub>38,-,39,38,35</sub> | 23.0<br><sub>39,-,54,27,24</sub> | 25.5 · –<br><sub>o 46% · u 54%</sub> | 6.3<br><sub>4,-,7,6,14</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 5.7<br><sub>9,-,7,11,6</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.9<br><sub>2,-,1,0,0</sub> |  | 1.5 | 1.1 | 2.6 | 35.1 |
| RJ Barrett | 99% | 32.0<br><sub>-,-,-,23,29</sub> | 19.1<br><sub>-,-,-,17,16</sub> |  | 5.1<br><sub>-,-,-,3,2</sub> |  | 3.5<br><sub>-,-,-,3,5</sub> |  | 1.6<br><sub>-,-,-,2,2</sub> |  | 0.8 | 0.4 | 2.0 | 27.7 |
| Immanuel Quickley | 98% | 31.1<br><sub>33,-,32,35,33</sub> | 14.2<br><sub>15,-,8,16,12</sub> | 16.5 · –<br><sub>o 45% · u 55%</sub> | 3.7<br><sub>3,-,4,7,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.4<br><sub>9,-,10,11,11</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>3,-,1,3,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.1 | 1.3 | 24.3 |
| Ja'Kobe Walter | 99% | 28.6<br><sub>34,20,30,33,36</sub> | 9.8<br><sub>12,8,5,5,21</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>2,2,4,3,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>1,0,1,3,1</sub> |  | 1.6<br><sub>1,1,1,1,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.2 | 0.8 | 14.5 |
| Jakob Poeltl | 98% | 25.5<br><sub>28,30,34,23,33</sub> | 9.9<br><sub>11,16,18,10,14</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>8,10,10,9,13</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>2,5,2,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.0 | 1.2 | 18.5 |
| Kawhi Leonard | 67% | 25.0<br><sub>-,-,-,-,-</sub> | 19.9<br><sub>-,-,-,-,-</sub> |  | 5.1<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.6 | 0.4 | 1.6 | 27.3 |
| Jamal Shead | 99% | 19.8<br><sub>19,37,26,21,20</sub> | 6.4<br><sub>10,23,3,10,9</sub> |  | 1.6<br><sub>0,1,3,2,1</sub> |  | 4.3<br><sub>3,9,8,4,3</sub> |  | 0.7<br><sub>2,2,0,1,1</sub> |  | 0.8 | 0.2 | 1.2 | 12.3 |
| Jamison Battle | 99% | 17.7<br><sub>24,31,25,22,17</sub> | 7.0<br><sub>6,10,14,23,7</sub> |  | 2.4<br><sub>4,7,5,2,4</sub> |  | 0.5<br><sub>0,0,2,0,1</sub> |  | 1.1<br><sub>1,2,3,7,1</sub> |  | 0.4 | 0.1 | 0.5 | 9.9 |
| Allen Graves | 99% | 15.5<br><sub>29,37,20,16,13</sub> | 4.5<br><sub>12,25,0,2,0</sub> |  | 2.7<br><sub>7,8,4,3,3</sub> |  | 0.6<br><sub>0,3,0,1,0</sub> |  | 0.5<br><sub>2,3,0,0,0</sub> |  | 0.6 | 0.2 | 0.5 | 7.8 |
| Alijah Martin | 88% | 12.2<br><sub>-,32,19,5,17</sub> | 4.4<br><sub>-,12,9,5,5</sub> |  | 1.6<br><sub>-,3,1,1,4</sub> |  | 0.7<br><sub>-,3,1,0,1</sub> |  | 0.3<br><sub>-,0,0,1,1</sub> |  | 0.5 | 0.2 | 0.7 | 6.8 |
| Malachi Smith | 52% | 7.4<br><sub>-,16,-,-,-</sub> | 2.4<br><sub>-,10,-,-,-</sub> |  | 1.1<br><sub>-,3,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Kyle Anderson | 36% | 7.1<br><sub>-,10,-,-,-</sub> | 2.2<br><sub>-,2,-,-,-</sub> |  | 1.2<br><sub>-,3,-,-,-</sub> |  | 1.1<br><sub>-,3,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.5 |
| Jaden Bradley | 38% | 6.2<br><sub>-,13,-,-,-</sub> | 2.3<br><sub>-,3,-,-,-</sub> |  | 0.9<br><sub>-,1,-,-,-</sub> |  | 0.8<br><sub>-,1,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 4.1 |
| Nate Bittle | 58% | 6.0<br><sub>-,9,-,-,7</sub> | 3.0<br><sub>-,0,-,-,2</sub> |  | 1.1<br><sub>-,0,-,-,1</sub> |  | 0.3<br><sub>-,0,-,-,0</sub> |  | 0.2<br><sub>-,0,-,-,0</sub> |  | 0.1 | 0.2 | 0.5 | 4.4 |
| Kevin McCullar Jr. | 16% | 5.6<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.3 |

</details>

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 33.2<br><sub>29,32,40,36,32</sub> | 17.6<br><sub>16,9,24,22,8</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 7.9<br><sub>10,3,14,8,14</sub> | 8.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>4,1,1,2,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 2.2<br><sub>2,1,3,4,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.8 | 2.5 | 27.8 |
| Brandon Miller | 99% | 33.1<br><sub>32,35,29,32,36</sub> | 20.5<br><sub>24,12,18,11,25</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>3,3,4,5,9</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>6,3,2,3,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.9<br><sub>2,2,2,3,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.6 | 2.8 | 28.0 |
| Moussa Diabate | 91% | 30.6<br><sub>30,31,31,36,30</sub> | 10.2<br><sub>7,10,19,15,11</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 9.9<br><sub>7,9,11,9,10</sub> | 10.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>6,3,2,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.0 | 1.6 | 22.5 |
| Coby White | 99% | 28.9<br><sub>31,30,31,33,33</sub> | 19.1<br><sub>32,25,20,21,16</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>2,3,2,5,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 4.3<br><sub>2,4,3,9,8</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>7,4,4,4,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.2 | 2.9 | 26.6 |
| Grayson Allen | 98% | 28.0<br><sub>26,27,35,34,27</sub> | 13.3<br><sub>11,10,13,15,10</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>3,9,4,2,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.7<br><sub>3,3,3,3,1</sub> | 3.5<br><sub>o 37% · u 63%</sub> | 2.2<br><sub>3,2,2,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.3 | 1.9 | 19.3 |
| Dennis Schroder | 80% | 19.8<br><sub>-,-,16,15,21</sub> | 7.4<br><sub>-,-,8,1,12</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>-,-,2,0,1</sub> |  | 2.8<br><sub>-,-,1,2,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.6<br><sub>-,-,1,0,2</sub> |  | 0.6 | 0.1 | 1.8 | 12.3 |
| Grant Williams | 96% | 19.6<br><sub>23,23,19,19,19</sub> | 7.1<br><sub>9,13,0,11,2</sub> | 5.5 · –<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>4,4,4,0,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.2<br><sub>0,1,1,0,4</sub> |  | 1.0<br><sub>1,3,0,3,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.5 | 0.4 | 0.9 | 11.5 |
| Christian Anderson | 98% | 15.8<br><sub>23,22,9,7,21</sub> | 6.5<br><sub>7,4,3,2,10</sub> |  | 1.7<br><sub>3,5,0,0,4</sub> |  | 2.0<br><sub>6,3,0,0,1</sub> |  | 0.9<br><sub>1,0,1,0,2</sub> |  | 0.4 | 0.2 | 1.1 | 10.2 |
| Ryan Kalkbrenner | 99% | 14.7<br><sub>18,16,11,13,13</sub> | 3.9<br><sub>6,4,0,2,2</sub> |  | 3.8<br><sub>5,4,2,5,2</sub> |  | 0.8<br><sub>3,2,2,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.9 | 0.7 | 8.5 |
| Sion James | 99% | 14.5<br><sub>17,13,13,15,8</sub> | 3.5<br><sub>1,6,4,3,0</sub> |  | 2.2<br><sub>2,6,2,4,1</sub> |  | 1.2<br><sub>0,1,0,0,1</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.4 | 0.1 | 0.6 | 7.0 |
| Royce O'Neale | 48% | 13.7<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 6.8 |
| Tidjane Salaun | 58% | 8.0<br><sub>11,11,5,-,-</sub> | 2.9<br><sub>2,6,2,-,-</sub> |  | 1.9<br><sub>6,1,2,-,-</sub> |  | 0.3<br><sub>0,1,0,-,-</sub> |  | 0.2<br><sub>0,1,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.1 |

</details>


### BKN @ DET
Out: Cade Cunningham (DET), Jalen Duren (DET), Taurean Prince (DET), Nolan Traore (BKN), Moritz Wagner (BKN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 105.0–110.8 | BKN 34% | 2.96 / 1.51 | DET -5.5 | 215.5 | DET -8.5 covers 43%; o213.5 55% |
| Expected (weighted by chance each plays) | 105.1–112.6 | BKN 30% | 3.36 / 1.42 | DET -7.5 | 217.5 | DET -8.5 covers 46%; o213.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Grant Nelson (BKN) | Day-To-Day | 70% | 9.1 | 2.1 | 2.0 | 1.2 | 0.0 | 0.3 | 0.5 | 0.5 | 5.3 | small |
| Paul Reed (DET) | Day-To-Day | 70% | 19.9 | 10.3 | 5.6 | 1.9 | 0.2 | 1.2 | 1.0 | 1.3 | 17.8 | small |
| Javonte Green (DET) | Day-To-Day | 70% | 15.5 | 6.1 | 2.5 | 0.6 | 0.8 | 1.1 | 0.2 | 0.5 | 9.1 | small |

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 32.5<br><sub>35,37,31,42,32</sub> | 19.5<br><sub>20,18,24,32,26</sub> | 21.5 · –<br><sub>o 44% · u 56%</sub> | 6.0<br><sub>6,5,8,6,8</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 4.1<br><sub>4,7,4,4,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.5<br><sub>4,0,2,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.2 | 3.4 | 29.6 |
| Trey Murphy III | 99% | 31.5<br><sub>-,-,-,34,34</sub> | 15.7<br><sub>-,-,-,22,12</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>-,-,-,5,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>-,-,-,2,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>-,-,-,5,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.4 | 1.8 | 22.8 |
| Mikel Brown Jr. | 99% | 26.9<br><sub>31,29,29,34,30</sub> | 13.7<br><sub>9,24,12,29,18</sub> | 15.5 · –<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>2,6,1,1,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>6,3,3,5,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>1,5,2,5,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.7 | 0.2 | 2.4 | 19.6 |
| Day'Ron Sharpe | 99% | 25.8<br><sub>28,28,28,34,27</sub> | 9.3<br><sub>15,8,4,2,13</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 8.1<br><sub>6,3,9,13,9</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>0,8,5,3,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.3<br><sub>0,0,0,0,1</sub> |  | 1.3 | 0.9 | 2.0 | 20.8 |
| Danny Wolf | 97% | 25.3<br><sub>25,27,26,33,32</sub> | 9.8<br><sub>3,11,22,21,8</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 5.8<br><sub>6,11,10,12,6</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>2,1,4,5,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>1,2,6,6,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.6 | 0.5 | 1.6 | 17.9 |
| Noah Clowney | 99% | 24.2<br><sub>21,27,27,31,28</sub> | 9.0<br><sub>15,12,9,9,9</sub> |  | 3.8<br><sub>2,6,4,3,3</sub> |  | 1.2<br><sub>2,2,1,1,2</sub> |  | 1.2<br><sub>4,2,0,2,2</sub> |  | 0.6 | 0.6 | 1.2 | 14.1 |
| Egor Demin | 99% | 19.8<br><sub>20,18,20,17,17</sub> | 8.4<br><sub>9,3,6,5,10</sub> |  | 2.2<br><sub>2,1,3,0,0</sub> |  | 2.5<br><sub>3,6,3,2,4</sub> |  | 1.2<br><sub>1,1,0,0,2</sub> |  | 0.7 | 0.2 | 1.7 | 13.1 |
| Jordan Poole | 97% | 16.2<br><sub>-,-,-,17,8</sub> | 8.6<br><sub>-,-,-,8,3</sub> |  | 1.5<br><sub>-,-,-,3,1</sub> |  | 2.1<br><sub>-,-,-,3,2</sub> |  | 1.1<br><sub>-,-,-,1,1</sub> |  | 0.6 | 0.2 | 1.2 | 12.2 |
| Keon Ellis | 98% | 15.0<br><sub>21,24,18,16,10</sub> | 3.8<br><sub>4,8,9,0,0</sub> |  | 1.6<br><sub>1,4,0,4,1</sub> |  | 0.9<br><sub>1,2,0,1,0</sub> |  | 0.4<br><sub>1,2,1,0,0</sub> |  | 0.7 | 0.3 | 0.6 | 6.2 |
| Chaney Johnson | 58% | 9.9<br><sub>-,-,-,-,9</sub> | 2.9<br><sub>-,-,-,-,3</sub> |  | 1.7<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,1</sub> |  | 0.2<br><sub>-,-,-,-,1</sub> |  | 0.3 | 0.3 | 0.6 | 5.1 |
| Ben Saraf | 48% | 8.6<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 1.1 | 5.3 |
| Josh Minott | 52% | 8.1<br><sub>-,-,5,-,8</sub> | 3.7<br><sub>-,-,0,-,3</sub> |  | 1.4<br><sub>-,-,1,-,0</sub> |  | 0.4<br><sub>-,-,1,-,0</sub> |  | 0.4<br><sub>-,-,0,-,1</sub> |  | 0.4 | 0.2 | 0.5 | 5.5 |
| Drake Powell | 52% | 7.7<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 3.6 |
| Tyler Bilodeau | 76% | 7.0<br><sub>-,-,5,1,5</sub> | 3.2<br><sub>-,-,3,0,0</sub> |  | 1.4<br><sub>-,-,2,0,2</sub> |  | 0.5<br><sub>-,-,0,0,0</sub> |  | 0.3<br><sub>-,-,1,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 5.1 |
| Joshua Jefferson | 52% | 6.0<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 0.9 |

</details>

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 33.0<br><sub>33,35,37,28,33</sub> | 16.9<br><sub>4,24,22,20,23</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>4,3,2,1,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 5.4<br><sub>2,4,3,6,4</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.1<br><sub>0,2,4,4,5</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.2 | 2.3 | 25.9 |
| Ausar Thompson | 99% | 31.4<br><sub>29,33,35,29,30</sub> | 12.4<br><sub>10,11,18,12,9</sub> | 12.5 · –<br><sub>o 44% · u 56%</sub> | 7.9<br><sub>3,4,13,11,8</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 6.0<br><sub>6,6,10,7,2</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 2.0 | 1.4 | 2.1 | 26.3 |
| Isaiah Joe | 98% | 30.6<br><sub>31,36,32,31,32</sub> | 15.6<br><sub>18,15,21,12,5</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>8,0,1,5,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 3.2<br><sub>10,1,0,8,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 3.1<br><sub>4,4,5,2,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.4 | 0.2 | 1.3 | 21.9 |
| Duncan Robinson | 99% | 30.3<br><sub>21,27,30,30,32</sub> | 16.2<br><sub>6,12,10,15,18</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>2,1,1,2,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.6<br><sub>2,1,3,2,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.9<br><sub>2,1,1,3,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.2 | 1.2 | 21.2 |
| Kevin Huerter | 99% | 30.2<br><sub>-,26,31,31,25</sub> | 12.3<br><sub>-,6,9,9,10</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 3.7<br><sub>-,8,4,7,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.9<br><sub>-,5,3,3,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>-,0,1,1,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.6 | 1.7 | 19.9 |
| John Collins | 99% | 29.0<br><sub>30,23,28,24,33</sub> | 15.2<br><sub>33,8,14,18,19</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>4,3,3,4,9</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,1,0,1,2</sub> |  | 1.6<br><sub>6,0,2,4,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.9 | 1.7 | 22.3 |
| Ronald Holland II | 99% | 19.8<br><sub>22,13,14,19,19</sub> | 8.0<br><sub>3,6,6,8,5</sub> |  | 4.0<br><sub>2,3,3,1,5</sub> |  | 1.8<br><sub>6,2,1,2,2</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.5 | 1.1 | 13.7 |
| Tolu Smith | 67% | 16.3<br><sub>18,-,4,24,21</sub> | 6.2<br><sub>10,-,1,11,6</sub> |  | 5.3<br><sub>8,-,1,10,8</sub> |  | 1.1<br><sub>1,-,0,0,4</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.9 | 0.9 | 12.6 |
| Ebuka Okorie | 64% | 15.9<br><sub>-,-,-,20,15</sub> | 7.0<br><sub>-,-,-,5,13</sub> |  | 1.6<br><sub>-,-,-,1,1</sub> |  | 1.8<br><sub>-,-,-,2,1</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.1 | 1.1 | 10.4 |
| Elijah Harkless | 58% | 13.6<br><sub>16,14,13,-,-</sub> | 4.7<br><sub>3,6,0,-,-</sub> |  | 1.7<br><sub>3,1,1,-,-</sub> |  | 3.2<br><sub>6,2,2,-,-</sub> |  | 0.4<br><sub>1,1,0,-,-</sub> |  | 0.7 | 0.2 | 1.1 | 9.6 |
| Chaz Lanier | 58% | 12.1<br><sub>20,-,2,4,-</sub> | 4.4<br><sub>11,-,0,0,-</sub> |  | 1.1<br><sub>0,-,0,1,-</sub> |  | 0.7<br><sub>1,-,0,0,-</sub> |  | 0.6<br><sub>3,-,0,0,-</sub> |  | 0.3 | 0.0 | 0.1 | 6.2 |
| Ugonna Onyenso | 2% | 8.9 | 4.0 |  | 1.7 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.5 | 6.5 |
| Isaac Jones | 23% | 5.8<br><sub>-,-,-,-,-</sub> | 6.6<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 8.4 |

</details>


### PHI @ ORL
Out: Paolo Banchero (ORL), Jonathan Isaac (ORL), Noah Penda (ORL), Franz Wagner (ORL), Jaylen Brown (PHI), Ariel Hukporti (PHI), Dean Wade (PHI)

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 96% | 36.4<br><sub>38,33,40,33,34</sub> | 23.4<br><sub>29,26,15,19,29</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>2,11,4,4,1</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 5.1<br><sub>4,7,4,4,2</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>2,1,0,0,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.4 | 0.5 | 2.3 | 32.0 |
| VJ Edgecombe | 99% | 35.4<br><sub>34,32,36,30,38</sub> | 13.6<br><sub>11,26,15,7,9</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>6,3,6,3,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.3<br><sub>6,4,6,3,6</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.7<br><sub>1,5,2,1,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.5 | 0.5 | 1.5 | 23.2 |
| LeBron James | 99% | 34.4<br><sub>38,-,36,32,33</sub> | 18.4<br><sub>20,-,28,12,16</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 6.3<br><sub>7,-,4,8,4</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 5.9<br><sub>7,-,4,4,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>2,-,5,1,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.6 | 2.7 | 30.5 |
| Joel Embiid | 99% | 33.4<br><sub>35,-,35,27,35</sub> | 22.3<br><sub>14,-,24,14,14</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 8.5<br><sub>11,-,7,8,11</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>9,-,9,2,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 0.9<br><sub>0,-,2,0,0</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 0.9 | 1.3 | 3.0 | 35.5 |
| Kentavious Caldwell-Pope | 99% | 25.8<br><sub>21,34,24,25,30</sub> | 6.3<br><sub>8,6,4,3,11</sub> | 6.5 · –<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>4,4,0,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>0,0,0,1,2</sub> |  | 0.9<br><sub>1,2,1,1,3</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.9 | 0.3 | 0.7 | 10.2 |
| Anfernee Simons | 99% | 23.4<br><sub>20,23,20,28,24</sub> | 9.6<br><sub>0,13,0,6,9</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>1,0,0,3,2</sub> |  | 1.4<br><sub>1,1,2,1,0</sub> |  | 1.7<br><sub>0,3,0,0,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.6 | 0.1 | 0.8 | 12.8 |
| Dominick Barlow | 74% | 18.0<br><sub>30,-,25,23,14</sub> | 6.2<br><sub>16,-,8,12,6</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>9,-,5,5,2</sub> | 5.5<br><sub>o 39% · u 61%</sub> | 0.8<br><sub>1,-,0,2,1</sub> |  | 0.1<br><sub>0,-,0,0,0</sub> |  | 0.6 | 0.8 | 0.6 | 10.9 |
| Jabari Walker | 98% | 12.9<br><sub>10,24,12,9,7</sub> | 4.4<br><sub>5,6,4,0,0</sub> |  | 3.3<br><sub>3,7,4,2,3</sub> |  | 0.6<br><sub>0,1,0,0,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 8.3 |
| Adem Bona | 98% | 12.4<br><sub>10,27,13,13,8</sub> | 3.0<br><sub>0,14,0,6,2</sub> |  | 3.5<br><sub>4,15,2,3,6</sub> |  | 0.5<br><sub>0,3,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.8 | 0.6 | 7.0 |
| Justin Edwards | 67% | 10.3<br><sub>-,30,-,5,9</sub> | 3.8<br><sub>-,14,-,2,0</sub> |  | 1.3<br><sub>-,4,-,1,0</sub> |  | 0.5<br><sub>-,0,-,0,1</sub> |  | 0.4<br><sub>-,3,-,0,0</sub> |  | 0.4 | 0.1 | 0.3 | 5.5 |
| Labaron Philon Jr. | 76% | 7.9<br><sub>4,15,-,9,3</sub> | 3.3<br><sub>0,6,-,10,2</sub> |  | 0.9<br><sub>0,3,-,1,0</sub> |  | 0.7<br><sub>0,3,-,0,0</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.9 |
| Rayan Rupert | 52% | 7.3<br><sub>-,4,-,-,-</sub> | 2.6<br><sub>-,0,-,-,-</sub> |  | 1.5<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.6 |
| Tacko Fall | 67% | 7.2<br><sub>-,14,-,7,5</sub> | 2.2<br><sub>-,8,-,2,2</sub> |  | 2.0<br><sub>-,4,-,3,2</sub> |  | 0.2<br><sub>-,1,-,0,0</sub> |  | 0.0<br><sub>-,0,-,0,0</sub> |  | 0.2 | 0.6 | 0.4 | 4.5 |
| Caleb Love | 52% | 5.7<br><sub>-,3,-,-,-</sub> | 2.4<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,1,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.5 |

</details>

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Desmond Bane | 99% | 35.9<br><sub>34,36,35,34,36</sub> | 22.0<br><sub>27,22,20,19,20</sub> | 19.5 · –<br><sub>o 53% · u 47%</sub> | 4.3<br><sub>6,2,3,2,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 3.8<br><sub>2,2,3,2,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>4,7,3,5,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.5 | 2.3 | 30.1 |
| Wendell Carter Jr. | 99% | 33.4<br><sub>38,35,27,31,31</sub> | 12.9<br><sub>11,7,13,18,6</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 9.1<br><sub>10,9,7,11,10</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>2,2,2,0,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9<br><sub>0,0,1,0,0</sub> | 0.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.9 | 1.6 | 24.4 |
| Tristan da Silva | 97% | 32.0<br><sub>29,31,30,28,32</sub> | 15.0<br><sub>9,23,14,5,15</sub> | 12.5 · –<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>4,8,3,1,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>2,1,1,0,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>3,7,4,1,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.7 | 0.3 | 1.2 | 21.1 |
| Anthony Black | 99% | 31.4<br><sub>19,32,30,25,30</sub> | 15.2<br><sub>7,11,8,5,10</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>2,8,8,4,8</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 5.0<br><sub>5,8,3,6,6</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.5<br><sub>0,0,0,1,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.7 | 2.5 | 25.1 |
| Jalen Suggs | 99% | 28.8<br><sub>33,23,27,21,27</sub> | 13.6<br><sub>11,4,13,3,22</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>8,3,5,6,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.8<br><sub>6,4,1,3,4</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>3,1,1,1,5</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.4 | 0.5 | 2.8 | 23.0 |
| Goga Bitadze | 98% | 24.1<br><sub>25,18,29,26,28</sub> | 7.2<br><sub>4,5,8,6,6</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 8.0<br><sub>9,1,9,9,11</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>2,0,1,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.6 | 1.2 | 17.0 |
| Kevin Porter Jr. | 80% | 19.2<br><sub>-,13,14,22,17</sub> | 10.9<br><sub>-,0,5,24,14</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>-,5,4,5,1</sub> |  | 3.9<br><sub>-,3,2,3,2</sub> |  | 0.6<br><sub>-,0,0,3,0</sub> | 1.5<br><sub>o 29% · u 71%</sub> | 1.0 | 0.2 | 1.8 | 18.3 |
| Nikola Vucevic | 88% | 13.8<br><sub>19,15,8,10,11</sub> | 5.5<br><sub>3,6,0,0,0</sub> |  | 4.0<br><sub>5,1,2,3,5</sub> |  | 1.4<br><sub>1,0,0,0,1</sub> |  | 0.5<br><sub>1,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.6 | 10.9 |
| Jevon Carter | 88% | 11.3<br><sub>6,-,1,6,6</sub> | 4.4<br><sub>5,-,0,0,3</sub> |  | 1.1<br><sub>1,-,0,0,0</sub> |  | 1.2<br><sub>2,-,0,0,1</sub> |  | 0.6<br><sub>1,-,0,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 6.7 |
| Jamal Cain | 63% | 11.2<br><sub>-,-,1,-,2</sub> | 4.4<br><sub>-,-,0,-,0</sub> |  | 2.1<br><sub>-,-,0,-,0</sub> |  | 0.5<br><sub>-,-,0,-,0</sub> |  | 0.4<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 7.0 |
| Jase Richardson | 58% | 10.1<br><sub>-,-,1,-,2</sub> | 3.9<br><sub>-,-,0,-,4</sub> |  | 1.1<br><sub>-,-,0,-,0</sub> |  | 1.1<br><sub>-,-,0,-,0</sub> |  | 0.3<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 6.0 |
| Alex Morales | 52% | 8.5<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.0 |
| Colin Castleton | 48% | 6.5<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.5 | 4.7 |

</details>


### WAS @ BOS
Out: Justin Champagnie (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 104.7–110.9 | WAS 33% | 3.07 / 1.48 | BOS -6.5 | 215.5 | BOS -9.5 covers 41%; o214.5 52% |
| Expected (weighted by chance each plays) | 105.9–114.2 | WAS 28% | 3.56 / 1.39 | BOS -8.5 | 219.5 | BOS -9.5 covers 46%; o214.5 63% |
| if Kyshawn George plays | 105.3–111.2 | WAS 34% | 2.96 / 1.51 | BOS -5.5 | 216.5 | BOS -9.5 covers 40%; o214.5 54% |
| if Payton Pritchard plays | 106.1–113.0 | WAS 31% | 3.22 / 1.45 | BOS -6.5 | 218.5 | BOS -9.5 covers 42%; o214.5 60% |
| if Neemias Queta plays | 104.9–111.8 | WAS 31% | 3.24 / 1.45 | BOS -6.5 | 216.5 | BOS -9.5 covers 43%; o214.5 55% |
| if Paul George plays | 105.9–113.2 | WAS 30% | 3.34 / 1.43 | BOS -7.5 | 219.5 | BOS -9.5 covers 44%; o214.5 60% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kyshawn George (WAS) | Questionable | 55% | 34.7 | 15.7 | 5.2 | 4.3 | 2.3 | 0.9 | 0.9 | 2.6 | 25.2 | full tables below |
| Payton Pritchard (BOS) | Day-To-Day | 70% | 30.6 | 17.1 | 3.7 | 5.0 | 2.4 | 0.7 | 0.1 | 1.3 | 25.9 | full tables below |
| Neemias Queta (BOS) | Day-To-Day | 70% | 25.6 | 12.4 | 9.2 | 2.4 | 0.2 | 0.7 | 1.2 | 1.6 | 24.0 | full tables below |
| Paul George (BOS) | Day-To-Day | 70% | 33.0 | 20.9 | 5.8 | 4.2 | 3.1 | 1.9 | 0.4 | 2.2 | 30.9 | full tables below |

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa | 99% | 37.7<br><sub>33,35,35,35,35</sub> | 18.0<br><sub>17,25,22,16,12</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 8.2<br><sub>6,14,8,10,10</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>4,3,2,2,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>2,1,2,0,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.5 | 2.7 | 29.5 |
| Anthony Davis | 99% | 37.4<br><sub>38,37,40,33,32</sub> | 24.6<br><sub>20,19,37,15,12</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 11.9<br><sub>10,14,16,14,11</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>7,4,4,7,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.7<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.4 | 2.5 | 39.8 |
| Trae Young | 99% | 35.7<br><sub>31,30,35,33,34</sub> | 18.1<br><sub>26,12,15,26,16</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>2,2,2,5,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 9.1<br><sub>7,10,12,12,4</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>5,3,2,5,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.2 | 2.8 | 30.0 |
| Alex Sarr | 99% | 28.1<br><sub>21,29,19,29,27</sub> | 11.1<br><sub>9,4,2,6,13</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 6.1<br><sub>5,6,5,5,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>0,2,2,2,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>1,1,0,0,1</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 0.6 | 1.2 | 1.3 | 19.3 |
| Bilal Coulibaly | 99% | 26.1<br><sub>26,19,24,23,22</sub> | 8.3<br><sub>0,0,7,5,7</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,1,3,2,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>1,2,0,1,0</sub> |  | 1.1<br><sub>0,0,1,1,1</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.8 | 1.1 | 13.8 |
| Khris Middleton | 91% | 20.2<br><sub>16,3,12,16,21</sub> | 5.7<br><sub>6,0,3,5,2</sub> |  | 3.1<br><sub>1,1,2,3,6</sub> |  | 1.8<br><sub>0,1,0,2,3</sub> |  | 0.7<br><sub>2,0,1,0,0</sub> |  | 0.5 | 0.1 | 1.2 | 10.7 |
| Tre Johnson | 98% | 19.0<br><sub>15,24,15,20,15</sub> | 7.8<br><sub>6,22,0,11,10</sub> |  | 1.9<br><sub>1,1,1,1,1</sub> |  | 0.9<br><sub>0,1,0,0,1</sub> |  | 1.2<br><sub>1,6,0,3,2</sub> |  | 0.4 | 0.1 | 0.7 | 10.5 |
| Will Riley | 97% | 18.3<br><sub>16,21,22,15,20</sub> | 6.8<br><sub>2,7,10,5,6</sub> |  | 2.2<br><sub>2,2,2,2,1</sub> |  | 1.3<br><sub>0,2,2,1,0</sub> |  | 0.8<br><sub>0,1,1,1,2</sub> |  | 0.5 | 0.2 | 0.8 | 10.2 |
| Bub Carrington | 43% | 13.8<br><sub>-,-,-,-,-</sub> | 4.4<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.9 | 7.7 |
| Deandre Ayton | 64% | 13.1<br><sub>10,10,-,-,-</sub> | 3.6<br><sub>4,4,-,-,-</sub> |  | 3.6<br><sub>2,2,-,-,-</sub> |  | 0.5<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.6 | 7.7 |
| Anthony Gill | 35% | 9.7<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 5.5 |
| John Ukomadu | 30% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Felix Okpara | 52% | 8.2<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.3 | 5.2 |
| Tre Mann | 48% | 8.1<br><sub>-,2,-,-,-</sub> | 2.8<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.7 |

</details>

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 35.7<br><sub>38,37,37,41,38</sub> | 31.5<br><sub>17,27,33,14,36</sub> |  | 8.8<br><sub>11,6,10,18,6</sub> |  | 7.4<br><sub>7,6,3,7,11</sub> |  | 3.5<br><sub>0,4,7,0,5</sub> |  | 1.3 | 0.6 | 3.2 | 47.7 |
| Derrick White | 96% | 33.5<br><sub>28,34,32,36,36</sub> | 17.9<br><sub>18,12,16,19,22</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>2,6,1,4,0</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>4,8,5,2,4</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>4,2,2,4,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.8 | 1.7 | 27.8 |
| Baylor Scheierman | 99% | 29.1<br><sub>16,16,19,28,30</sub> | 11.1<br><sub>2,4,2,14,12</sub> |  | 6.0<br><sub>3,5,2,10,5</sub> |  | 2.7<br><sub>0,3,2,2,3</sub> |  | 1.8<br><sub>0,0,0,4,4</sub> |  | 1.1 | 0.1 | 1.3 | 19.8 |
| Sam Hauser | 99% | 27.9<br><sub>19,15,13,13,30</sub> | 11.1<br><sub>9,2,3,2,16</sub> |  | 4.4<br><sub>1,2,2,3,3</sub> |  | 1.8<br><sub>1,0,1,0,3</sub> |  | 2.4<br><sub>3,0,1,0,4</sub> |  | 0.6 | 0.3 | 0.4 | 17.2 |
| Mitchell Robinson | 99% | 27.3<br><sub>18,22,21,26,28</sub> | 8.4<br><sub>2,4,7,6,7</sub> |  | 10.8<br><sub>5,5,15,6,7</sub> |  | 1.1<br><sub>1,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.4 | 1.2 | 20.3 |
| Hugo Gonzalez | 84% | 21.3<br><sub>10,7,12,-,17</sub> | 7.0<br><sub>3,0,11,-,3</sub> |  | 4.6<br><sub>1,0,1,-,6</sub> |  | 1.1<br><sub>2,0,0,-,0</sub> |  | 0.7<br><sub>1,0,2,-,0</sub> |  | 0.8 | 0.5 | 0.8 | 12.7 |
| Jordan Walsh | 88% | 20.2<br><sub>18,19,13,9,13</sub> | 6.6<br><sub>2,17,2,3,5</sub> |  | 4.2<br><sub>5,5,0,0,3</sub> |  | 1.0<br><sub>0,0,0,1,1</sub> |  | 0.8<br><sub>0,3,0,1,1</sub> |  | 0.8 | 0.4 | 0.5 | 11.8 |
| Luka Garza | 67% | 19.2<br><sub>6,4,-,-,17</sub> | 8.7<br><sub>0,2,-,-,2</sub> |  | 4.4<br><sub>0,0,-,-,3</sub> |  | 1.4<br><sub>0,0,-,-,1</sub> |  | 0.9<br><sub>0,0,-,-,0</sub> |  | 0.5 | 0.5 | 0.8 | 14.5 |
| Mike Conley | 52% | 16.8<br><sub>5,-,-,-,15</sub> | 6.3<br><sub>3,-,-,-,6</sub> |  | 2.0<br><sub>1,-,-,-,1</sub> |  | 3.0<br><sub>1,-,-,-,5</sub> |  | 1.0<br><sub>1,-,-,-,2</sub> |  | 0.8 | 0.2 | 0.6 | 11.2 |
| Ron Harper Jr. | 58% | 15.3<br><sub>-,1,-,-,13</sub> | 5.7<br><sub>-,0,-,-,6</sub> |  | 2.1<br><sub>-,0,-,-,1</sub> |  | 0.9<br><sub>-,0,-,-,0</sub> |  | 0.8<br><sub>-,0,-,-,2</sub> |  | 0.5 | 0.3 | 0.4 | 8.7 |
| Chris Cenac Jr. | 36% | 13.2<br><sub>-,-,-,-,-</sub> | 5.0<br><sub>-,-,-,-,-</sub> |  | 3.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.8 | 9.5 |
| Devin Carter | 48% | 13.1<br><sub>-,-,-,-,-</sub> | 6.1<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.2 | 1.0 | 10.3 |
| Amari Williams | 48% | 8.6<br><sub>-,-,-,-,3</sub> | 2.4<br><sub>-,-,-,-,0</sub> |  | 2.5<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.6 | 0.5 | 5.4 |
| Dillon Mitchell | 26% | 8.3<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 1.0 |

</details>

<details><summary>if Neemias Queta plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 99% | 36.2<br><sub>38,37,37,41,38</sub> | 31.3<br><sub>17,27,33,14,36</sub> |  | 8.9<br><sub>11,6,10,18,6</sub> |  | 7.5<br><sub>7,6,3,7,11</sub> |  | 3.5<br><sub>0,4,7,0,5</sub> |  | 1.2 | 0.6 | 3.0 | 47.7 |
| Derrick White (BOS) | 96% | 33.7<br><sub>28,34,32,36,36</sub> | 17.5<br><sub>18,12,16,19,22</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>2,6,1,4,0</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 5.9<br><sub>4,8,5,2,4</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>4,2,2,4,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.8 | 1.5 | 27.4 |
| Baylor Scheierman (BOS) | 99% | 27.0<br><sub>16,16,19,28,30</sub> | 9.5<br><sub>2,4,2,14,12</sub> |  | 5.4<br><sub>3,5,2,10,5</sub> |  | 2.6<br><sub>0,3,2,2,3</sub> |  | 1.6<br><sub>0,0,0,4,4</sub> |  | 1.1 | 0.1 | 1.1 | 17.5 |
| Sam Hauser (BOS) | 99% | 25.9<br><sub>19,15,13,13,30</sub> | 10.0<br><sub>9,2,3,2,16</sub> |  | 4.0<br><sub>1,2,2,3,3</sub> |  | 1.6<br><sub>1,0,1,0,3</sub> |  | 2.0<br><sub>3,0,1,0,4</sub> |  | 0.6 | 0.3 | 0.5 | 15.6 |
| Neemias Queta (BOS) | 100% | 25.6<br><sub>24,19,27,22,-</sub> | 12.4<br><sub>12,10,8,7,-</sub> | 11.5 · – | 9.2<br><sub>5,6,6,5,-</sub> | 8.5 | 2.4<br><sub>0,2,3,3,-</sub> |  | 0.2<br><sub>0,1,1,1,-</sub> |  | 0.7 | 1.2 | 1.6 | 24.0 |
| Mitchell Robinson (BOS) | 99% | 24.2<br><sub>18,22,21,26,28</sub> | 6.9<br><sub>2,4,7,6,7</sub> |  | 9.6<br><sub>5,5,15,6,7</sub> |  | 1.0<br><sub>1,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.0 | 17.5 |
| Hugo Gonzalez (BOS) | 84% | 18.6<br><sub>10,7,12,-,17</sub> | 5.8<br><sub>3,0,11,-,3</sub> |  | 3.9<br><sub>1,0,1,-,6</sub> |  | 1.1<br><sub>2,0,0,-,0</sub> |  | 0.6<br><sub>1,0,2,-,0</sub> |  | 0.7 | 0.5 | 0.7 | 10.8 |
| Jordan Walsh (BOS) | 88% | 17.8<br><sub>18,19,13,9,13</sub> | 5.7<br><sub>2,17,2,3,5</sub> |  | 3.5<br><sub>5,5,0,0,3</sub> |  | 0.9<br><sub>0,0,0,1,1</sub> |  | 0.7<br><sub>0,3,0,1,1</sub> |  | 0.7 | 0.3 | 0.4 | 10.1 |
| Luka Garza (BOS) | 67% | 15.3<br><sub>6,4,-,-,17</sub> | 7.0<br><sub>0,2,-,-,2</sub> |  | 3.5<br><sub>0,0,-,-,3</sub> |  | 1.2<br><sub>0,0,-,-,1</sub> |  | 0.7<br><sub>0,0,-,-,0</sub> |  | 0.4 | 0.4 | 0.7 | 11.6 |
| Mike Conley (BOS) | 52% | 14.7<br><sub>5,-,-,-,15</sub> | 5.3<br><sub>3,-,-,-,6</sub> |  | 1.6<br><sub>1,-,-,-,1</sub> |  | 2.7<br><sub>1,-,-,-,5</sub> |  | 0.8<br><sub>1,-,-,-,2</sub> |  | 0.7 | 0.2 | 0.5 | 9.6 |
| Ron Harper Jr. (BOS) | 58% | 13.8<br><sub>-,1,-,-,13</sub> | 5.2<br><sub>-,0,-,-,6</sub> |  | 1.8<br><sub>-,0,-,-,1</sub> |  | 0.8<br><sub>-,0,-,-,0</sub> |  | 0.7<br><sub>-,0,-,-,2</sub> |  | 0.5 | 0.2 | 0.4 | 7.8 |
| Devin Carter (BOS) | 48% | 13.2<br><sub>-,-,-,-,-</sub> | 5.8<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.2 | 1.1 | 10.1 |
| Chris Cenac Jr. (BOS) | 36% | 12.1<br><sub>-,-,-,-,-</sub> | 4.2<br><sub>-,-,-,-,-</sub> |  | 3.5<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.8 | 8.4 |
| Dillon Mitchell (BOS) | 26% | 8.3<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 1.0 |
| Amari Williams (BOS) | 48% | 7.6<br><sub>-,-,-,-,3</sub> | 2.0<br><sub>-,-,-,-,0</sub> |  | 2.2<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.5 | 0.5 | 4.6 |
| AJ Dybantsa (WAS) | 99% | 37.8<br><sub>33,35,35,35,35</sub> | 18.0<br><sub>17,25,22,16,12</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 8.2<br><sub>6,14,8,10,10</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>4,3,2,2,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>2,1,2,0,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.5 | 2.7 | 29.4 |
| Anthony Davis (WAS) | 99% | 37.4<br><sub>38,37,40,33,32</sub> | 24.6<br><sub>20,19,37,15,12</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 12.0<br><sub>10,14,16,14,11</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>7,4,4,7,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.7<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.4 | 2.5 | 40.0 |
| Trae Young (WAS) | 99% | 35.6<br><sub>31,30,35,33,34</sub> | 18.2<br><sub>26,12,15,26,16</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>2,2,2,5,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 9.1<br><sub>7,10,12,12,4</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>5,3,2,5,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.2 | 2.8 | 30.1 |
| Alex Sarr (WAS) | 99% | 28.2<br><sub>21,29,19,29,27</sub> | 11.1<br><sub>9,4,2,6,13</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 6.1<br><sub>5,6,5,5,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>0,2,2,2,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>1,1,0,0,1</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 0.6 | 1.2 | 1.4 | 19.3 |
| Bilal Coulibaly (WAS) | 99% | 26.2<br><sub>26,19,24,23,22</sub> | 8.3<br><sub>0,0,7,5,7</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,1,3,2,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>1,2,0,1,0</sub> |  | 1.1<br><sub>0,0,1,1,1</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.8 | 1.1 | 13.8 |
| Khris Middleton (WAS) | 91% | 20.3<br><sub>16,3,12,16,21</sub> | 5.8<br><sub>6,0,3,5,2</sub> |  | 3.1<br><sub>1,1,2,3,6</sub> |  | 1.8<br><sub>0,1,0,2,3</sub> |  | 0.7<br><sub>2,0,1,0,0</sub> |  | 0.5 | 0.1 | 1.2 | 10.7 |
| Tre Johnson (WAS) | 98% | 19.0<br><sub>15,24,15,20,15</sub> | 7.8<br><sub>6,22,0,11,10</sub> |  | 1.9<br><sub>1,1,1,1,1</sub> |  | 0.9<br><sub>0,1,0,0,1</sub> |  | 1.2<br><sub>1,6,0,3,2</sub> |  | 0.4 | 0.1 | 0.7 | 10.5 |
| Will Riley (WAS) | 97% | 18.2<br><sub>16,21,22,15,20</sub> | 6.7<br><sub>2,7,10,5,6</sub> |  | 2.2<br><sub>2,2,2,2,1</sub> |  | 1.3<br><sub>0,2,2,1,0</sub> |  | 0.7<br><sub>0,1,1,1,2</sub> |  | 0.5 | 0.2 | 0.8 | 10.2 |
| Bub Carrington (WAS) | 43% | 13.8<br><sub>-,-,-,-,-</sub> | 4.3<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.8 | 7.6 |
| Deandre Ayton (WAS) | 64% | 13.1<br><sub>10,10,-,-,-</sub> | 3.6<br><sub>4,4,-,-,-</sub> |  | 3.7<br><sub>2,2,-,-,-</sub> |  | 0.5<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.6 | 7.8 |
| Anthony Gill (WAS) | 35% | 9.7<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 5.6 |
| John Ukomadu (WAS) | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Tre Mann (WAS) | 48% | 8.1<br><sub>-,2,-,-,-</sub> | 2.8<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.7 |
| Felix Okpara (WAS) | 52% | 8.1<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 5.1 |

</details>

<details><summary>if Payton Pritchard plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 99% | 35.8<br><sub>38,37,37,41,38</sub> | 30.7<br><sub>17,27,33,14,36</sub> |  | 8.9<br><sub>11,6,10,18,6</sub> |  | 7.2<br><sub>7,6,3,7,11</sub> |  | 3.5<br><sub>0,4,7,0,5</sub> |  | 1.2 | 0.6 | 2.9 | 46.7 |
| Derrick White (BOS) | 96% | 32.6<br><sub>28,34,32,36,36</sub> | 16.6<br><sub>18,12,16,19,22</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>2,6,1,4,0</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>4,8,5,2,4</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>4,2,2,4,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.8 | 1.4 | 26.0 |
| Payton Pritchard (BOS) | 100% | 30.6<br><sub>26,33,33,27,-</sub> | 17.1<br><sub>16,23,20,7,-</sub> | 17.5 · – | 3.7<br><sub>3,1,2,1,-</sub> | 3.5 | 5.0<br><sub>5,5,5,2,-</sub> | 5.5 | 2.4<br><sub>2,1,2,1,-</sub> | 2.5 | 0.7 | 0.1 | 1.3 | 25.9 |
| Sam Hauser (BOS) | 99% | 25.0<br><sub>19,15,13,13,30</sub> | 9.5<br><sub>9,2,3,2,16</sub> |  | 3.9<br><sub>1,2,2,3,3</sub> |  | 1.5<br><sub>1,0,1,0,3</sub> |  | 1.9<br><sub>3,0,1,0,4</sub> |  | 0.6 | 0.3 | 0.4 | 14.9 |
| Baylor Scheierman (BOS) | 99% | 24.8<br><sub>16,16,19,28,30</sub> | 8.8<br><sub>2,4,2,14,12</sub> |  | 5.2<br><sub>3,5,2,10,5</sub> |  | 2.2<br><sub>0,3,2,2,3</sub> |  | 1.4<br><sub>0,0,0,4,4</sub> |  | 1.0 | 0.1 | 0.9 | 16.2 |
| Mitchell Robinson (BOS) | 99% | 24.3<br><sub>18,22,21,26,28</sub> | 7.0<br><sub>2,4,7,6,7</sub> |  | 9.5<br><sub>5,5,15,6,7</sub> |  | 0.9<br><sub>1,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.3 | 0.9 | 17.4 |
| Luka Garza (BOS) | 67% | 16.5<br><sub>6,4,-,-,17</sub> | 7.6<br><sub>0,2,-,-,2</sub> |  | 3.9<br><sub>0,0,-,-,3</sub> |  | 1.2<br><sub>0,0,-,-,1</sub> |  | 0.7<br><sub>0,0,-,-,0</sub> |  | 0.4 | 0.4 | 0.7 | 12.7 |
| Hugo Gonzalez (BOS) | 84% | 16.2<br><sub>10,7,12,-,17</sub> | 5.2<br><sub>3,0,11,-,3</sub> |  | 3.5<br><sub>1,0,1,-,6</sub> |  | 0.9<br><sub>2,0,0,-,0</sub> |  | 0.5<br><sub>1,0,2,-,0</sub> |  | 0.6 | 0.4 | 0.6 | 9.6 |
| Jordan Walsh (BOS) | 88% | 15.3<br><sub>18,19,13,9,13</sub> | 5.0<br><sub>2,17,2,3,5</sub> |  | 3.1<br><sub>5,5,0,0,3</sub> |  | 0.7<br><sub>0,0,0,1,1</sub> |  | 0.5<br><sub>0,3,0,1,1</sub> |  | 0.6 | 0.3 | 0.3 | 8.9 |
| Mike Conley (BOS) | 52% | 12.6<br><sub>5,-,-,-,15</sub> | 4.5<br><sub>3,-,-,-,6</sub> |  | 1.4<br><sub>1,-,-,-,1</sub> |  | 2.3<br><sub>1,-,-,-,5</sub> |  | 0.6<br><sub>1,-,-,-,2</sub> |  | 0.6 | 0.2 | 0.4 | 8.2 |
| Devin Carter (BOS) | 48% | 11.9<br><sub>-,-,-,-,-</sub> | 5.1<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.9 | 8.9 |
| Ron Harper Jr. (BOS) | 58% | 11.8<br><sub>-,1,-,-,13</sub> | 4.5<br><sub>-,0,-,-,6</sub> |  | 1.5<br><sub>-,0,-,-,1</sub> |  | 0.7<br><sub>-,0,-,-,0</sub> |  | 0.6<br><sub>-,0,-,-,2</sub> |  | 0.4 | 0.2 | 0.3 | 6.8 |
| Chris Cenac Jr. (BOS) | 36% | 11.4<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 3.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.7 | 8.1 |
| Dillon Mitchell (BOS) | 26% | 7.6<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 0.9 |
| Amari Williams (BOS) | 48% | 6.3<br><sub>-,-,-,-,3</sub> | 1.7<br><sub>-,-,-,-,0</sub> |  | 1.8<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.4 | 0.4 | 3.9 |
| AJ Dybantsa (WAS) | 99% | 37.7<br><sub>33,35,35,35,35</sub> | 18.1<br><sub>17,25,22,16,12</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 8.2<br><sub>6,14,8,10,10</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>4,3,2,2,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>2,1,2,0,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.5 | 2.7 | 29.6 |
| Anthony Davis (WAS) | 99% | 37.5<br><sub>38,37,40,33,32</sub> | 24.6<br><sub>20,19,37,15,12</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 12.0<br><sub>10,14,16,14,11</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>7,4,4,7,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.7<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.5 | 2.5 | 39.9 |
| Trae Young (WAS) | 99% | 35.7<br><sub>31,30,35,33,34</sub> | 18.3<br><sub>26,12,15,26,16</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>2,2,2,5,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 9.1<br><sub>7,10,12,12,4</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>5,3,2,5,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.2 | 2.8 | 30.2 |
| Alex Sarr (WAS) | 99% | 28.1<br><sub>21,29,19,29,27</sub> | 11.0<br><sub>9,4,2,6,13</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 6.1<br><sub>5,6,5,5,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>0,2,2,2,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>1,1,0,0,1</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 0.6 | 1.2 | 1.3 | 19.3 |
| Bilal Coulibaly (WAS) | 99% | 26.1<br><sub>26,19,24,23,22</sub> | 8.4<br><sub>0,0,7,5,7</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,1,3,2,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>1,2,0,1,0</sub> |  | 1.1<br><sub>0,0,1,1,1</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.7 | 0.8 | 1.1 | 13.8 |
| Khris Middleton (WAS) | 91% | 20.4<br><sub>16,3,12,16,21</sub> | 5.8<br><sub>6,0,3,5,2</sub> |  | 3.1<br><sub>1,1,2,3,6</sub> |  | 1.9<br><sub>0,1,0,2,3</sub> |  | 0.7<br><sub>2,0,1,0,0</sub> |  | 0.5 | 0.1 | 1.2 | 10.8 |
| Tre Johnson (WAS) | 98% | 18.9<br><sub>15,24,15,20,15</sub> | 7.8<br><sub>6,22,0,11,10</sub> |  | 1.9<br><sub>1,1,1,1,1</sub> |  | 0.9<br><sub>0,1,0,0,1</sub> |  | 1.2<br><sub>1,6,0,3,2</sub> |  | 0.4 | 0.1 | 0.7 | 10.5 |
| Will Riley (WAS) | 97% | 18.3<br><sub>16,21,22,15,20</sub> | 6.8<br><sub>2,7,10,5,6</sub> |  | 2.2<br><sub>2,2,2,2,1</sub> |  | 1.3<br><sub>0,2,2,1,0</sub> |  | 0.8<br><sub>0,1,1,1,2</sub> |  | 0.5 | 0.2 | 0.8 | 10.3 |
| Bub Carrington (WAS) | 43% | 13.9<br><sub>-,-,-,-,-</sub> | 4.4<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.8 | 7.7 |
| Deandre Ayton (WAS) | 64% | 13.0<br><sub>10,10,-,-,-</sub> | 3.6<br><sub>4,4,-,-,-</sub> |  | 3.6<br><sub>2,2,-,-,-</sub> |  | 0.5<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.6 | 7.8 |
| Anthony Gill (WAS) | 35% | 9.7<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 5.6 |
| John Ukomadu (WAS) | 30% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Tre Mann (WAS) | 48% | 8.2<br><sub>-,2,-,-,-</sub> | 2.9<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.8 |
| Felix Okpara (WAS) | 52% | 8.2<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 5.2 |

</details>

<details><summary>if Kyshawn George plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 99% | 35.7<br><sub>38,37,37,41,38</sub> | 31.7<br><sub>17,27,33,14,36</sub> |  | 8.8<br><sub>11,6,10,18,6</sub> |  | 7.4<br><sub>7,6,3,7,11</sub> |  | 3.6<br><sub>0,4,7,0,5</sub> |  | 1.2 | 0.6 | 3.2 | 47.9 |
| Derrick White (BOS) | 96% | 33.5<br><sub>28,34,32,36,36</sub> | 18.0<br><sub>18,12,16,19,22</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>2,6,1,4,0</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>4,8,5,2,4</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>4,2,2,4,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.8 | 1.7 | 27.9 |
| Baylor Scheierman (BOS) | 99% | 29.2<br><sub>16,16,19,28,30</sub> | 11.1<br><sub>2,4,2,14,12</sub> |  | 6.1<br><sub>3,5,2,10,5</sub> |  | 2.7<br><sub>0,3,2,2,3</sub> |  | 1.8<br><sub>0,0,0,4,4</sub> |  | 1.1 | 0.1 | 1.3 | 19.8 |
| Sam Hauser (BOS) | 99% | 27.8<br><sub>19,15,13,13,30</sub> | 11.1<br><sub>9,2,3,2,16</sub> |  | 4.4<br><sub>1,2,2,3,3</sub> |  | 1.8<br><sub>1,0,1,0,3</sub> |  | 2.3<br><sub>3,0,1,0,4</sub> |  | 0.7 | 0.3 | 0.4 | 17.2 |
| Mitchell Robinson (BOS) | 99% | 27.3<br><sub>18,22,21,26,28</sub> | 8.4<br><sub>2,4,7,6,7</sub> |  | 10.7<br><sub>5,5,15,6,7</sub> |  | 1.1<br><sub>1,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.4 | 1.2 | 20.3 |
| Hugo Gonzalez (BOS) | 84% | 21.4<br><sub>10,7,12,-,17</sub> | 7.0<br><sub>3,0,11,-,3</sub> |  | 4.6<br><sub>1,0,1,-,6</sub> |  | 1.1<br><sub>2,0,0,-,0</sub> |  | 0.7<br><sub>1,0,2,-,0</sub> |  | 0.8 | 0.5 | 0.8 | 12.7 |
| Jordan Walsh (BOS) | 88% | 20.2<br><sub>18,19,13,9,13</sub> | 6.7<br><sub>2,17,2,3,5</sub> |  | 4.2<br><sub>5,5,0,0,3</sub> |  | 1.0<br><sub>0,0,0,1,1</sub> |  | 0.8<br><sub>0,3,0,1,1</sub> |  | 0.8 | 0.4 | 0.5 | 11.8 |
| Luka Garza (BOS) | 67% | 19.0<br><sub>6,4,-,-,17</sub> | 8.7<br><sub>0,2,-,-,2</sub> |  | 4.3<br><sub>0,0,-,-,3</sub> |  | 1.4<br><sub>0,0,-,-,1</sub> |  | 0.9<br><sub>0,0,-,-,0</sub> |  | 0.5 | 0.5 | 0.8 | 14.4 |
| Mike Conley (BOS) | 52% | 16.7<br><sub>5,-,-,-,15</sub> | 6.1<br><sub>3,-,-,-,6</sub> |  | 1.9<br><sub>1,-,-,-,1</sub> |  | 3.0<br><sub>1,-,-,-,5</sub> |  | 1.0<br><sub>1,-,-,-,2</sub> |  | 0.8 | 0.2 | 0.6 | 11.1 |
| Ron Harper Jr. (BOS) | 58% | 15.1<br><sub>-,1,-,-,13</sub> | 5.7<br><sub>-,0,-,-,6</sub> |  | 2.1<br><sub>-,0,-,-,1</sub> |  | 0.8<br><sub>-,0,-,-,0</sub> |  | 0.8<br><sub>-,0,-,-,2</sub> |  | 0.5 | 0.3 | 0.4 | 8.6 |
| Chris Cenac Jr. (BOS) | 36% | 13.2<br><sub>-,-,-,-,-</sub> | 5.0<br><sub>-,-,-,-,-</sub> |  | 3.9<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.8 | 9.5 |
| Devin Carter (BOS) | 48% | 13.1<br><sub>-,-,-,-,-</sub> | 6.1<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.2 | 1.0 | 10.4 |
| Amari Williams (BOS) | 48% | 8.6<br><sub>-,-,-,-,3</sub> | 2.4<br><sub>-,-,-,-,0</sub> |  | 2.5<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.6 | 0.5 | 5.4 |
| Dillon Mitchell (BOS) | 26% | 8.3<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 1.0 |
| Anthony Davis (WAS) | 99% | 36.1<br><sub>38,37,40,33,32</sub> | 22.4<br><sub>20,19,37,15,12</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 11.6<br><sub>10,14,16,14,11</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>7,4,4,7,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.6<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.6 | 2.3 | 37.1 |
| AJ Dybantsa (WAS) | 99% | 35.9<br><sub>33,35,35,35,35</sub> | 16.3<br><sub>17,25,22,16,12</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 8.0<br><sub>6,14,8,10,10</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>4,3,2,2,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>2,1,2,0,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.6 | 2.5 | 27.4 |
| Kyshawn George (WAS) | 100% | 34.7<br><sub>33,30,38,36,33</sub> | 15.7<br><sub>13,28,19,17,12</sub> | 15.5 · – | 5.2<br><sub>4,6,3,8,7</sub> | 4.5 | 4.3<br><sub>5,7,5,2,5</sub> | 3.5 | 2.3<br><sub>1,5,4,3,2</sub> | 2.5 | 0.9 | 0.9 | 2.6 | 25.2 |
| Trae Young (WAS) | 99% | 34.2<br><sub>31,30,35,33,34</sub> | 16.8<br><sub>26,12,15,26,16</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>2,2,2,5,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 8.9<br><sub>7,10,12,12,4</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>5,3,2,5,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.2 | 2.5 | 28.4 |
| Alex Sarr (WAS) | 99% | 25.9<br><sub>21,29,19,29,27</sub> | 9.4<br><sub>9,4,2,6,13</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>5,6,5,5,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>0,2,2,2,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0<br><sub>1,1,0,0,1</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 0.6 | 1.2 | 1.1 | 16.9 |
| Bilal Coulibaly (WAS) | 99% | 22.3<br><sub>26,19,24,23,22</sub> | 6.8<br><sub>0,0,7,5,7</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>3,1,3,2,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>1,2,0,1,0</sub> |  | 0.8<br><sub>0,0,1,1,1</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.7 | 0.6 | 1.0 | 11.4 |
| Tre Johnson (WAS) | 98% | 16.2<br><sub>15,24,15,20,15</sub> | 6.4<br><sub>6,22,0,11,10</sub> |  | 1.5<br><sub>1,1,1,1,1</sub> |  | 0.7<br><sub>0,1,0,0,1</sub> |  | 1.0<br><sub>1,6,0,3,2</sub> |  | 0.3 | 0.1 | 0.6 | 8.6 |
| Khris Middleton (WAS) | 91% | 15.7<br><sub>16,3,12,16,21</sub> | 4.2<br><sub>6,0,3,5,2</sub> |  | 2.5<br><sub>1,1,2,3,6</sub> |  | 1.4<br><sub>0,1,0,2,3</sub> |  | 0.5<br><sub>2,0,1,0,0</sub> |  | 0.4 | 0.1 | 0.9 | 8.0 |
| Will Riley (WAS) | 97% | 15.2<br><sub>16,21,22,15,20</sub> | 5.3<br><sub>2,7,10,5,6</sub> |  | 1.8<br><sub>2,2,2,2,1</sub> |  | 1.0<br><sub>0,2,2,1,0</sub> |  | 0.6<br><sub>0,1,1,1,2</sub> |  | 0.4 | 0.1 | 0.7 | 8.1 |
| Bub Carrington (WAS) | 43% | 9.5<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.6 | 5.1 |
| Deandre Ayton (WAS) | 64% | 9.3<br><sub>10,10,-,-,-</sub> | 2.7<br><sub>4,4,-,-,-</sub> |  | 2.6<br><sub>2,2,-,-,-</sub> |  | 0.3<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.7 |
| John Ukomadu (WAS) | 30% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Anthony Gill (WAS) | 35% | 6.8<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.0 |
| Felix Okpara (WAS) | 52% | 6.0<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 4.1 |
| Tre Mann (WAS) | 48% | 5.9<br><sub>-,2,-,-,-</sub> | 2.2<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.6 |

</details>

<details><summary>if Paul George plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 99% | 35.8<br><sub>38,37,37,41,38</sub> | 30.0<br><sub>17,27,33,14,36</sub> |  | 8.8<br><sub>11,6,10,18,6</sub> |  | 7.1<br><sub>7,6,3,7,11</sub> |  | 3.4<br><sub>0,4,7,0,5</sub> |  | 1.2 | 0.6 | 2.8 | 45.9 |
| Derrick White (BOS) | 96% | 33.3<br><sub>28,34,32,36,36</sub> | 15.8<br><sub>18,12,16,19,22</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>2,6,1,4,0</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>4,8,5,2,4</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>4,2,2,4,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.8 | 1.3 | 25.4 |
| Paul George (BOS) | 100% | 33.0<br><sub>33,34,34,37,-</sub> | 20.9<br><sub>21,16,9,22,-</sub> | 21.5 · – | 5.8<br><sub>1,10,5,6,-</sub> | 5.5 | 4.2<br><sub>5,3,3,5,-</sub> | 4.5 | 3.1<br><sub>3,0,1,4,-</sub> | 2.5 | 1.9 | 0.4 | 2.2 | 30.9 |
| Baylor Scheierman (BOS) | 99% | 26.0<br><sub>16,16,19,28,30</sub> | 8.8<br><sub>2,4,2,14,12</sub> |  | 5.3<br><sub>3,5,2,10,5</sub> |  | 2.4<br><sub>0,3,2,2,3</sub> |  | 1.5<br><sub>0,0,0,4,4</sub> |  | 1.1 | 0.1 | 0.9 | 16.5 |
| Mitchell Robinson (BOS) | 99% | 24.4<br><sub>18,22,21,26,28</sub> | 7.0<br><sub>2,4,7,6,7</sub> |  | 9.4<br><sub>5,5,15,6,7</sub> |  | 0.9<br><sub>1,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.3 | 0.9 | 17.3 |
| Sam Hauser (BOS) | 99% | 23.5<br><sub>19,15,13,13,30</sub> | 8.7<br><sub>9,2,3,2,16</sub> |  | 3.6<br><sub>1,2,2,3,3</sub> |  | 1.4<br><sub>1,0,1,0,3</sub> |  | 1.7<br><sub>3,0,1,0,4</sub> |  | 0.6 | 0.3 | 0.4 | 13.7 |
| Hugo Gonzalez (BOS) | 84% | 17.8<br><sub>10,7,12,-,17</sub> | 5.5<br><sub>3,0,11,-,3</sub> |  | 3.8<br><sub>1,0,1,-,6</sub> |  | 1.0<br><sub>2,0,0,-,0</sub> |  | 0.5<br><sub>1,0,2,-,0</sub> |  | 0.7 | 0.4 | 0.6 | 10.2 |
| Jordan Walsh (BOS) | 88% | 17.1<br><sub>18,19,13,9,13</sub> | 5.4<br><sub>2,17,2,3,5</sub> |  | 3.4<br><sub>5,5,0,0,3</sub> |  | 0.9<br><sub>0,0,0,1,1</sub> |  | 0.6<br><sub>0,3,0,1,1</sub> |  | 0.7 | 0.3 | 0.4 | 9.7 |
| Luka Garza (BOS) | 67% | 16.2<br><sub>6,4,-,-,17</sub> | 7.2<br><sub>0,2,-,-,2</sub> |  | 3.7<br><sub>0,0,-,-,3</sub> |  | 1.2<br><sub>0,0,-,-,1</sub> |  | 0.7<br><sub>0,0,-,-,0</sub> |  | 0.4 | 0.4 | 0.7 | 12.1 |
| Mike Conley (BOS) | 52% | 14.5<br><sub>5,-,-,-,15</sub> | 4.9<br><sub>3,-,-,-,6</sub> |  | 1.6<br><sub>1,-,-,-,1</sub> |  | 2.7<br><sub>1,-,-,-,5</sub> |  | 0.7<br><sub>1,-,-,-,2</sub> |  | 0.7 | 0.2 | 0.5 | 9.2 |
| Ron Harper Jr. (BOS) | 58% | 13.2<br><sub>-,1,-,-,13</sub> | 4.8<br><sub>-,0,-,-,6</sub> |  | 1.7<br><sub>-,0,-,-,1</sub> |  | 0.8<br><sub>-,0,-,-,0</sub> |  | 0.7<br><sub>-,0,-,-,2</sub> |  | 0.5 | 0.2 | 0.3 | 7.2 |
| Devin Carter (BOS) | 48% | 12.5<br><sub>-,-,-,-,-</sub> | 5.2<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.2 | 0.9 | 9.2 |
| Chris Cenac Jr. (BOS) | 36% | 9.9<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 3.0<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.7 | 7.0 |
| Dillon Mitchell (BOS) | 26% | 8.1<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 1.0 |
| Amari Williams (BOS) | 48% | 6.7<br><sub>-,-,-,-,3</sub> | 1.7<br><sub>-,-,-,-,0</sub> |  | 1.9<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.5 | 0.4 | 4.1 |
| AJ Dybantsa (WAS) | 99% | 37.8<br><sub>33,35,35,35,35</sub> | 18.0<br><sub>17,25,22,16,12</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 8.2<br><sub>6,14,8,10,10</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>4,3,2,2,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>2,1,2,0,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.5 | 2.6 | 29.5 |
| Anthony Davis (WAS) | 99% | 37.5<br><sub>38,37,40,33,32</sub> | 24.6<br><sub>20,19,37,15,12</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 12.0<br><sub>10,14,16,14,11</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>7,4,4,7,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.7<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.4 | 2.5 | 40.0 |
| Trae Young (WAS) | 99% | 35.7<br><sub>31,30,35,33,34</sub> | 18.3<br><sub>26,12,15,26,16</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>2,2,2,5,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 9.1<br><sub>7,10,12,12,4</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>5,3,2,5,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.2 | 2.8 | 30.2 |
| Alex Sarr (WAS) | 99% | 28.1<br><sub>21,29,19,29,27</sub> | 11.1<br><sub>9,4,2,6,13</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 6.1<br><sub>5,6,5,5,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>0,2,2,2,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>1,1,0,0,1</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 0.6 | 1.1 | 1.4 | 19.3 |
| Bilal Coulibaly (WAS) | 99% | 26.2<br><sub>26,19,24,23,22</sub> | 8.4<br><sub>0,0,7,5,7</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,1,3,2,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>1,2,0,1,0</sub> |  | 1.1<br><sub>0,0,1,1,1</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.8 | 1.1 | 13.8 |
| Khris Middleton (WAS) | 91% | 20.3<br><sub>16,3,12,16,21</sub> | 5.8<br><sub>6,0,3,5,2</sub> |  | 3.1<br><sub>1,1,2,3,6</sub> |  | 1.9<br><sub>0,1,0,2,3</sub> |  | 0.7<br><sub>2,0,1,0,0</sub> |  | 0.5 | 0.1 | 1.2 | 10.8 |
| Tre Johnson (WAS) | 98% | 19.0<br><sub>15,24,15,20,15</sub> | 7.8<br><sub>6,22,0,11,10</sub> |  | 1.9<br><sub>1,1,1,1,1</sub> |  | 0.9<br><sub>0,1,0,0,1</sub> |  | 1.2<br><sub>1,6,0,3,2</sub> |  | 0.4 | 0.1 | 0.7 | 10.6 |
| Will Riley (WAS) | 97% | 18.2<br><sub>16,21,22,15,20</sub> | 6.7<br><sub>2,7,10,5,6</sub> |  | 2.1<br><sub>2,2,2,2,1</sub> |  | 1.3<br><sub>0,2,2,1,0</sub> |  | 0.7<br><sub>0,1,1,1,2</sub> |  | 0.5 | 0.2 | 0.8 | 10.2 |
| Bub Carrington (WAS) | 43% | 13.8<br><sub>-,-,-,-,-</sub> | 4.3<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.8 | 7.6 |
| Deandre Ayton (WAS) | 64% | 13.0<br><sub>10,10,-,-,-</sub> | 3.6<br><sub>4,4,-,-,-</sub> |  | 3.6<br><sub>2,2,-,-,-</sub> |  | 0.5<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.6 | 7.8 |
| Anthony Gill (WAS) | 35% | 9.8<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 5.6 |
| John Ukomadu (WAS) | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 5.9 |
| Tre Mann (WAS) | 48% | 8.2<br><sub>-,2,-,-,-</sub> | 2.9<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.8 |
| Felix Okpara (WAS) | 52% | 8.2<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 5.2 |

</details>


### MIA @ CHI
Out: Caleb Wilson (CHI)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 121.3–117.8 | MIA 60% | 1.67 / 2.50 | CHI +3.5 | 238.5 | CHI +8.5 covers 64%; o233.5 61% |
| Expected (weighted by chance each plays) | 121.0–118.7 | MIA 57% | 1.76 / 2.32 | CHI +2.5 | 239.5 | CHI +8.5 covers 67%; o233.5 63% |
| if Pelle Larsson plays | 121.5–118.3 | MIA 59% | 1.70 / 2.44 | CHI +3.5 | 239.5 | CHI +8.5 covers 65%; o233.5 63% |
| if Norman Powell plays | 120.8–118.5 | MIA 56% | 1.78 / 2.28 | CHI +2.5 | 239.5 | CHI +8.5 covers 67%; o233.5 61% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Pelle Larsson (MIA) | Questionable | 55% | 25.0 | 10.0 | 3.2 | 2.8 | 0.9 | 0.9 | 0.2 | 1.4 | 16.0 | full tables below |
| Norman Powell (CHI) | Day-To-Day | 70% | 27.0 | 18.7 | 2.8 | 2.3 | 2.2 | 1.0 | 0.2 | 1.9 | 23.8 | full tables below |
| Leonard Miller (CHI) | Day-To-Day | 70% | 8.6 | 4.2 | 2.3 | 0.6 | 0.3 | 0.2 | 0.3 | 0.4 | 7.1 | small |

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell | 99% | 36.9<br><sub>37,37,34,24,38</sub> | 15.0<br><sub>16,16,11,7,15</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>2,2,2,3,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 8.9<br><sub>9,12,8,5,7</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>3,2,1,1,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.4 | 0.4 | 2.4 | 26.8 |
| Bam Adebayo | 99% | 35.4<br><sub>36,35,34,23,31</sub> | 20.7<br><sub>8,23,20,20,11</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 10.4<br><sub>10,13,1,11,14</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>5,9,1,6,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>0,2,1,3,0</sub> |  | 1.5 | 0.8 | 1.6 | 35.1 |
| Giannis Antetokounmpo | 88% | 34.6<br><sub>32,34,-,27,33</sub> | 30.4<br><sub>27,29,-,21,23</sub> | 29.5 · –<br><sub>o 47% · u 53%</sub> | 12.9<br><sub>9,13,-,4,16</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>5,3,-,7,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 0.5<br><sub>2,1,-,0,1</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 1.2 | 1.1 | 3.1 | 49.1 |
| Klay Thompson | 97% | 26.2<br><sub>28,29,19,23,22</sub> | 14.1<br><sub>27,18,6,12,15</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>3,4,1,4,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.0<br><sub>1,1,4,5,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.6<br><sub>7,3,0,4,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.6 | 1.0 | 18.4 |
| Ryan Conwell | 98% | 25.4<br><sub>23,27,20,19,28</sub> | 10.4<br><sub>4,13,8,19,17</sub> |  | 2.8<br><sub>5,2,3,0,4</sub> |  | 1.6<br><sub>2,3,1,1,0</sub> |  | 1.7<br><sub>0,3,2,5,4</sub> |  | 1.0 | 0.2 | 1.1 | 14.8 |
| Andrew Wiggins | 99% | 23.8<br><sub>23,18,21,22,19</sub> | 9.4<br><sub>5,8,10,12,5</sub> |  | 3.1<br><sub>4,1,5,3,0</sub> |  | 1.6<br><sub>1,0,2,3,0</sub> |  | 1.2<br><sub>1,1,2,2,1</sub> |  | 0.9 | 0.7 | 0.9 | 14.2 |
| Bobby Portis | 99% | 17.0<br><sub>17,14,17,21,15</sub> | 7.9<br><sub>2,8,11,10,12</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 5.0<br><sub>5,8,6,5,7</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 0.9<br><sub>1,1,0,0,0</sub> |  | 1.0<br><sub>0,2,1,2,4</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.6 | 0.2 | 0.6 | 13.8 |
| Myron Gardner | 91% | 15.4<br><sub>10,15,15,3,27</sub> | 4.7<br><sub>2,10,6,0,0</sub> |  | 3.5<br><sub>2,0,4,0,7</sub> |  | 1.2<br><sub>0,0,0,0,3</sub> |  | 0.5<br><sub>0,2,0,0,0</sub> |  | 0.5 | 0.4 | 0.6 | 9.4 |
| Nikola Jovic | 76% | 14.7<br><sub>5,13,27,13,17</sub> | 5.2<br><sub>1,0,12,8,6</sub> |  | 2.9<br><sub>2,1,5,2,4</sub> |  | 1.9<br><sub>0,3,9,3,1</sub> |  | 0.6<br><sub>0,0,2,2,2</sub> |  | 0.5 | 0.4 | 0.7 | 9.9 |
| Tim Hardaway Jr. | 35% | 12.5<br><sub>-,-,-,-,-</sub> | 4.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.8 |
| Dru Smith | 58% | 12.2<br><sub>-,-,3,23,10</sub> | 3.4<br><sub>-,-,0,6,0</sub> |  | 1.7<br><sub>-,-,0,4,1</sub> |  | 1.8<br><sub>-,-,0,6,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 1.2 | 0.2 | 0.6 | 6.9 |
| Simone Fontecchio | 52% | 10.9<br><sub>-,-,17,8,-</sub> | 5.0<br><sub>-,-,10,6,-</sub> |  | 2.0<br><sub>-,-,3,0,-</sub> |  | 0.8<br><sub>-,-,1,1,-</sub> |  | 0.6<br><sub>-,-,2,2,-</sub> |  | 0.4 | 0.1 | 0.4 | 7.8 |
| Keshad Johnson | 52% | 7.0<br><sub>-,-,-,6,-</sub> | 3.1<br><sub>-,-,-,0,-</sub> |  | 1.7<br><sub>-,-,-,2,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.2 | 0.3 | 5.1 |
| Vladislav Goldin | 38% | 6.7<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.6 | 0.5 | 5.0 |
| Nick Richards | 48% | 6.4<br><sub>-,-,4,7,-</sub> | 2.6<br><sub>-,-,2,8,-</sub> |  | 2.5<br><sub>-,-,2,3,-</sub> |  | 0.3<br><sub>-,-,0,1,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.1 | 0.3 | 0.5 | 5.3 |
| Tre Donaldson | 48% | 5.8<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.8 | 3.1 |

</details>

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matas Buzelis | 99% | 29.5<br><sub>32,30,21,26,37</sub> | 18.6<br><sub>26,16,8,10,18</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>5,4,4,2,8</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>3,3,3,5,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>3,1,2,2,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.6 | 1.0 | 2.2 | 26.2 |
| Josh Giddey | 99% | 28.1<br><sub>31,26,-,32,26</sub> | 13.5<br><sub>6,12,-,18,9</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 6.4<br><sub>4,7,-,8,3</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 8.7<br><sub>12,5,-,4,11</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>0,2,-,3,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.5 | 2.8 | 28.5 |
| Isaac Okoro | 99% | 25.8<br><sub>27,18,19,34,28</sub> | 8.9<br><sub>2,5,1,9,18</sub> | 8.5 · –<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>5,0,4,3,7</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>2,3,2,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0<br><sub>0,1,0,1,3</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.4 | 0.9 | 13.8 |
| Jalen Smith | 99% | 24.4<br><sub>31,26,18,24,24</sub> | 12.8<br><sub>26,13,2,14,4</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 7.7<br><sub>1,10,5,9,10</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>4,4,1,1,4</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>6,2,0,3,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.5 | 0.7 | 1.4 | 22.5 |
| Tre Jones | 99% | 22.7<br><sub>20,19,24,20,25</sub> | 14.1<br><sub>16,13,10,17,11</sub> |  | 2.8<br><sub>3,4,5,3,0</sub> |  | 4.7<br><sub>7,1,6,1,5</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 0.9 | 0.2 | 1.6 | 21.6 |
| Buddy Hield | 96% | 20.9<br><sub>17,30,16,22,18</sub> | 11.5<br><sub>6,17,11,10,14</sub> |  | 3.1<br><sub>1,8,1,5,3</sub> |  | 1.7<br><sub>0,1,0,1,1</sub> |  | 2.0<br><sub>2,5,3,1,4</sub> |  | 0.7 | 0.2 | 1.1 | 16.4 |
| Nic Claxton | 98% | 20.9<br><sub>17,17,18,24,24</sub> | 8.4<br><sub>4,4,11,5,15</sub> |  | 5.2<br><sub>3,5,3,6,5</sub> |  | 1.6<br><sub>3,0,0,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 1.1 | 15.2 |
| Jordan Hawkins | 91% | 19.0<br><sub>31,21,12,-,28</sub> | 9.6<br><sub>18,0,3,-,19</sub> |  | 2.2<br><sub>4,1,1,-,1</sub> |  | 1.4<br><sub>3,2,3,-,0</sub> |  | 1.4<br><sub>5,0,0,-,3</sub> |  | 0.5 | 0.2 | 0.8 | 13.1 |
| Patrick Williams | 97% | 17.1<br><sub>17,14,18,18,16</sub> | 6.1<br><sub>8,6,5,0,3</sub> |  | 2.5<br><sub>6,1,1,1,0</sub> |  | 1.3<br><sub>0,0,2,3,2</sub> |  | 0.8<br><sub>2,2,1,0,1</sub> |  | 0.6 | 0.3 | 0.9 | 9.9 |
| Noa Essengue | 98% | 13.2<br><sub>17,25,19,13,15</sub> | 6.0<br><sub>11,9,6,9,4</sub> |  | 2.9<br><sub>5,4,3,2,3</sub> |  | 0.7<br><sub>1,0,1,0,1</sub> |  | 0.6<br><sub>2,1,2,1,0</sub> |  | 0.5 | 0.2 | 0.8 | 9.6 |
| Zach Collins | 52% | 9.1<br><sub>-,3,12,-,-</sub> | 3.9<br><sub>-,5,7,-,-</sub> |  | 2.5<br><sub>-,1,1,-,-</sub> |  | 1.0<br><sub>-,1,0,-,-</sub> |  | 0.2<br><sub>-,1,1,-,-</sub> |  | 0.3 | 0.2 | 0.6 | 7.3 |
| Jaylin Sellers | 88% | 8.3<br><sub>-,-,26,-,-</sub> | 4.0<br><sub>-,-,13,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 1.3<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,3,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.0 |
| Dailyn Swain | 52% | 7.4<br><sub>-,3,24,-,-</sub> | 3.1<br><sub>-,0,12,-,-</sub> |  | 1.0<br><sub>-,0,2,-,-</sub> |  | 1.0<br><sub>-,1,3,-,-</sub> |  | 0.2<br><sub>-,0,2,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.1 |
| Orlando Robinson | 25% | 6.9<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.6 |
| Tobe Awaka | 48% | 6.6<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 5.3 |
| Drew Peterson | 52% | 5.4<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.0 |

</details>

<details><summary>if Norman Powell plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matas Buzelis (CHI) | 99% | 27.5<br><sub>32,30,21,26,37</sub> | 15.7<br><sub>26,16,8,10,18</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>5,4,4,2,8</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>3,3,3,5,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.1<br><sub>3,1,2,2,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.6 | 1.0 | 1.9 | 22.9 |
| Norman Powell (CHI) | 100% | 27.0<br><sub>-,-,-,26,-</sub> | 18.7<br><sub>-,-,-,14,-</sub> | 18.5 · – | 2.8<br><sub>-,-,-,1,-</sub> | 2.5 | 2.3<br><sub>-,-,-,2,-</sub> | 2.5 | 2.2<br><sub>-,-,-,1,-</sub> | 2.5 | 1.0 | 0.2 | 1.9 | 23.8 |
| Josh Giddey (CHI) | 99% | 25.7<br><sub>31,26,-,32,26</sub> | 11.2<br><sub>6,12,-,18,9</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 5.9<br><sub>4,7,-,8,3</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 7.9<br><sub>12,5,-,4,11</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>0,2,-,3,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.5 | 2.3 | 25.1 |
| Isaac Okoro (CHI) | 99% | 23.5<br><sub>27,18,19,34,28</sub> | 7.8<br><sub>2,5,1,9,18</sub> | 8.5 · –<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>5,0,4,3,7</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>2,3,2,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9<br><sub>0,1,0,1,3</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.4 | 0.8 | 12.3 |
| Jalen Smith (CHI) | 99% | 22.0<br><sub>31,26,18,24,24</sub> | 11.0<br><sub>26,13,2,14,4</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 6.9<br><sub>1,10,5,9,10</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>4,4,1,1,4</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.5<br><sub>6,2,0,3,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.5 | 0.6 | 1.1 | 19.6 |
| Tre Jones (CHI) | 99% | 19.4<br><sub>20,19,24,20,25</sub> | 11.6<br><sub>16,13,10,17,11</sub> |  | 2.5<br><sub>3,4,5,3,0</sub> |  | 4.2<br><sub>7,1,6,1,5</sub> |  | 0.4<br><sub>0,0,0,1,0</sub> |  | 0.8 | 0.2 | 1.2 | 18.2 |
| Nic Claxton (CHI) | 98% | 18.7<br><sub>17,17,18,24,24</sub> | 7.6<br><sub>4,4,11,5,15</sub> |  | 4.7<br><sub>3,5,3,6,5</sub> |  | 1.5<br><sub>3,0,0,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.7 | 1.0 | 13.8 |
| Buddy Hield (CHI) | 96% | 18.2<br><sub>17,30,16,22,18</sub> | 9.8<br><sub>6,17,11,10,14</sub> |  | 2.7<br><sub>1,8,1,5,3</sub> |  | 1.6<br><sub>0,1,0,1,1</sub> |  | 1.7<br><sub>2,5,3,1,4</sub> |  | 0.7 | 0.2 | 0.9 | 14.1 |
| Patrick Williams (CHI) | 97% | 15.2<br><sub>17,14,18,18,16</sub> | 5.2<br><sub>8,6,5,0,3</sub> |  | 2.3<br><sub>6,1,1,1,0</sub> |  | 1.2<br><sub>0,0,2,3,2</sub> |  | 0.7<br><sub>2,2,1,0,1</sub> |  | 0.5 | 0.3 | 0.8 | 8.7 |
| Jordan Hawkins (CHI) | 91% | 14.6<br><sub>31,21,12,-,28</sub> | 7.1<br><sub>18,0,3,-,19</sub> |  | 1.7<br><sub>4,1,1,-,1</sub> |  | 1.1<br><sub>3,2,3,-,0</sub> |  | 0.9<br><sub>5,0,0,-,3</sub> |  | 0.4 | 0.2 | 0.6 | 9.8 |
| Noa Essengue (CHI) | 98% | 11.2<br><sub>17,25,19,13,15</sub> | 5.4<br><sub>11,9,6,9,4</sub> |  | 2.5<br><sub>5,4,3,2,3</sub> |  | 0.6<br><sub>1,0,1,0,1</sub> |  | 0.5<br><sub>2,1,2,1,0</sub> |  | 0.5 | 0.2 | 0.7 | 8.5 |
| Zach Collins (CHI) | 52% | 8.2<br><sub>-,3,12,-,-</sub> | 3.6<br><sub>-,5,7,-,-</sub> |  | 2.2<br><sub>-,1,1,-,-</sub> |  | 0.9<br><sub>-,1,0,-,-</sub> |  | 0.2<br><sub>-,1,1,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 6.8 |
| Jaylin Sellers (CHI) | 88% | 7.1<br><sub>-,-,26,-,-</sub> | 3.5<br><sub>-,-,13,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 1.1<br><sub>-,-,3,-,-</sub> |  | 0.3<br><sub>-,-,3,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.3 |
| Orlando Robinson (CHI) | 25% | 6.6<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.3 |
| Tobe Awaka (CHI) | 48% | 6.4<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 5.3 |
| Dailyn Swain (CHI) | 52% | 6.4<br><sub>-,3,24,-,-</sub> | 2.8<br><sub>-,0,12,-,-</sub> |  | 0.9<br><sub>-,0,2,-,-</sub> |  | 0.9<br><sub>-,1,3,-,-</sub> |  | 0.2<br><sub>-,0,2,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.6 |
| Drew Peterson (CHI) | 52% | 5.4<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.0 |
| Davion Mitchell (MIA) | 99% | 36.9<br><sub>37,37,34,24,38</sub> | 14.9<br><sub>16,16,11,7,15</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>2,2,2,3,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 8.9<br><sub>9,12,8,5,7</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>3,2,1,1,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.4 | 0.4 | 2.4 | 26.7 |
| Bam Adebayo (MIA) | 99% | 35.5<br><sub>36,35,34,23,31</sub> | 20.7<br><sub>8,23,20,20,11</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 10.4<br><sub>10,13,1,11,14</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>5,9,1,6,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>0,2,1,3,0</sub> |  | 1.5 | 0.8 | 1.6 | 35.1 |
| Giannis Antetokounmpo (MIA) | 88% | 34.6<br><sub>32,34,-,27,33</sub> | 30.4<br><sub>27,29,-,21,23</sub> | 29.5 · –<br><sub>o 47% · u 53%</sub> | 12.9<br><sub>9,13,-,4,16</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>5,3,-,7,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 0.5<br><sub>2,1,-,0,1</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 1.2 | 1.1 | 3.1 | 49.1 |
| Klay Thompson (MIA) | 97% | 26.2<br><sub>28,29,19,23,22</sub> | 14.0<br><sub>27,18,6,12,15</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>3,4,1,4,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.0<br><sub>1,1,4,5,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.6<br><sub>7,3,0,4,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.6 | 1.0 | 18.4 |
| Ryan Conwell (MIA) | 98% | 25.4<br><sub>23,27,20,19,28</sub> | 10.3<br><sub>4,13,8,19,17</sub> |  | 2.8<br><sub>5,2,3,0,4</sub> |  | 1.6<br><sub>2,3,1,1,0</sub> |  | 1.7<br><sub>0,3,2,5,4</sub> |  | 1.0 | 0.2 | 1.1 | 14.8 |
| Andrew Wiggins (MIA) | 99% | 23.9<br><sub>23,18,21,22,19</sub> | 9.4<br><sub>5,8,10,12,5</sub> |  | 3.1<br><sub>4,1,5,3,0</sub> |  | 1.6<br><sub>1,0,2,3,0</sub> |  | 1.2<br><sub>1,1,2,2,1</sub> |  | 0.9 | 0.7 | 0.9 | 14.2 |
| Bobby Portis (MIA) | 99% | 17.0<br><sub>17,14,17,21,15</sub> | 7.9<br><sub>2,8,11,10,12</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 5.0<br><sub>5,8,6,5,7</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 0.9<br><sub>1,1,0,0,0</sub> |  | 1.0<br><sub>0,2,1,2,4</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.6 | 0.2 | 0.6 | 13.8 |
| Myron Gardner (MIA) | 91% | 15.4<br><sub>10,15,15,3,27</sub> | 4.6<br><sub>2,10,6,0,0</sub> |  | 3.6<br><sub>2,0,4,0,7</sub> |  | 1.2<br><sub>0,0,0,0,3</sub> |  | 0.5<br><sub>0,2,0,0,0</sub> |  | 0.5 | 0.4 | 0.6 | 9.3 |
| Nikola Jovic (MIA) | 76% | 14.6<br><sub>5,13,27,13,17</sub> | 5.1<br><sub>1,0,12,8,6</sub> |  | 2.8<br><sub>2,1,5,2,4</sub> |  | 1.9<br><sub>0,3,9,3,1</sub> |  | 0.6<br><sub>0,0,2,2,2</sub> |  | 0.5 | 0.4 | 0.7 | 9.8 |
| Tim Hardaway Jr. (MIA) | 35% | 12.5<br><sub>-,-,-,-,-</sub> | 4.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 6.8 |
| Dru Smith (MIA) | 58% | 12.2<br><sub>-,-,3,23,10</sub> | 3.4<br><sub>-,-,0,6,0</sub> |  | 1.7<br><sub>-,-,0,4,1</sub> |  | 1.8<br><sub>-,-,0,6,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 1.2 | 0.2 | 0.6 | 7.0 |
| Simone Fontecchio (MIA) | 52% | 11.0<br><sub>-,-,17,8,-</sub> | 5.0<br><sub>-,-,10,6,-</sub> |  | 2.0<br><sub>-,-,3,0,-</sub> |  | 0.8<br><sub>-,-,1,1,-</sub> |  | 0.6<br><sub>-,-,2,2,-</sub> |  | 0.4 | 0.1 | 0.4 | 7.9 |
| Keshad Johnson (MIA) | 52% | 7.0<br><sub>-,-,-,6,-</sub> | 3.1<br><sub>-,-,-,0,-</sub> |  | 1.7<br><sub>-,-,-,2,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.2 | 0.3 | 5.2 |
| Vladislav Goldin (MIA) | 38% | 6.6<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.6 | 0.5 | 4.9 |
| Nick Richards (MIA) | 48% | 6.5<br><sub>-,-,4,7,-</sub> | 2.6<br><sub>-,-,2,8,-</sub> |  | 2.5<br><sub>-,-,2,3,-</sub> |  | 0.3<br><sub>-,-,0,1,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.1 | 0.3 | 0.5 | 5.4 |
| Tre Donaldson (MIA) | 48% | 5.8<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.8 | 3.2 |

</details>

<details><summary>if Pelle Larsson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matas Buzelis (CHI) | 99% | 29.5<br><sub>32,30,21,26,37</sub> | 18.5<br><sub>26,16,8,10,18</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>5,4,4,2,8</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>3,3,3,5,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>3,1,2,2,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.6 | 1.0 | 2.2 | 26.1 |
| Josh Giddey (CHI) | 99% | 28.1<br><sub>31,26,-,32,26</sub> | 13.5<br><sub>6,12,-,18,9</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 6.4<br><sub>4,7,-,8,3</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 8.8<br><sub>12,5,-,4,11</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>0,2,-,3,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.5 | 2.8 | 28.7 |
| Isaac Okoro (CHI) | 99% | 25.7<br><sub>27,18,19,34,28</sub> | 8.9<br><sub>2,5,1,9,18</sub> | 8.5 · –<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>5,0,4,3,7</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>2,3,2,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0<br><sub>0,1,0,1,3</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.4 | 0.9 | 13.8 |
| Jalen Smith (CHI) | 99% | 24.4<br><sub>31,26,18,24,24</sub> | 12.9<br><sub>26,13,2,14,4</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 7.7<br><sub>1,10,5,9,10</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>4,4,1,1,4</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>6,2,0,3,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.5 | 0.7 | 1.4 | 22.7 |
| Tre Jones (CHI) | 99% | 22.8<br><sub>20,19,24,20,25</sub> | 14.2<br><sub>16,13,10,17,11</sub> |  | 2.8<br><sub>3,4,5,3,0</sub> |  | 4.8<br><sub>7,1,6,1,5</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 0.9 | 0.2 | 1.6 | 21.8 |
| Nic Claxton (CHI) | 98% | 20.9<br><sub>17,17,18,24,24</sub> | 8.4<br><sub>4,4,11,5,15</sub> |  | 5.2<br><sub>3,5,3,6,5</sub> |  | 1.6<br><sub>3,0,0,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 1.1 | 15.2 |
| Buddy Hield (CHI) | 96% | 20.9<br><sub>17,30,16,22,18</sub> | 11.6<br><sub>6,17,11,10,14</sub> |  | 3.1<br><sub>1,8,1,5,3</sub> |  | 1.7<br><sub>0,1,0,1,1</sub> |  | 2.0<br><sub>2,5,3,1,4</sub> |  | 0.7 | 0.2 | 1.1 | 16.4 |
| Jordan Hawkins (CHI) | 91% | 18.9<br><sub>31,21,12,-,28</sub> | 9.6<br><sub>18,0,3,-,19</sub> |  | 2.2<br><sub>4,1,1,-,1</sub> |  | 1.3<br><sub>3,2,3,-,0</sub> |  | 1.4<br><sub>5,0,0,-,3</sub> |  | 0.5 | 0.2 | 0.8 | 13.1 |
| Patrick Williams (CHI) | 97% | 17.0<br><sub>17,14,18,18,16</sub> | 6.2<br><sub>8,6,5,0,3</sub> |  | 2.5<br><sub>6,1,1,1,0</sub> |  | 1.3<br><sub>0,0,2,3,2</sub> |  | 0.8<br><sub>2,2,1,0,1</sub> |  | 0.6 | 0.3 | 0.9 | 9.9 |
| Noa Essengue (CHI) | 98% | 13.2<br><sub>17,25,19,13,15</sub> | 6.1<br><sub>11,9,6,9,4</sub> |  | 2.9<br><sub>5,4,3,2,3</sub> |  | 0.7<br><sub>1,0,1,0,1</sub> |  | 0.6<br><sub>2,1,2,1,0</sub> |  | 0.5 | 0.2 | 0.8 | 9.7 |
| Zach Collins (CHI) | 52% | 9.1<br><sub>-,3,12,-,-</sub> | 3.8<br><sub>-,5,7,-,-</sub> |  | 2.5<br><sub>-,1,1,-,-</sub> |  | 1.0<br><sub>-,1,0,-,-</sub> |  | 0.2<br><sub>-,1,1,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 7.3 |
| Jaylin Sellers (CHI) | 88% | 8.4<br><sub>-,-,26,-,-</sub> | 4.0<br><sub>-,-,13,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 1.3<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,3,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.0 |
| Dailyn Swain (CHI) | 52% | 7.4<br><sub>-,3,24,-,-</sub> | 3.1<br><sub>-,0,12,-,-</sub> |  | 1.0<br><sub>-,0,2,-,-</sub> |  | 1.0<br><sub>-,1,3,-,-</sub> |  | 0.2<br><sub>-,0,2,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.1 |
| Orlando Robinson (CHI) | 25% | 6.7<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.5 |
| Tobe Awaka (CHI) | 48% | 6.6<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 5.2 |
| Drew Peterson (CHI) | 52% | 5.4<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.0 |
| Davion Mitchell (MIA) | 99% | 35.1<br><sub>37,37,34,24,38</sub> | 14.2<br><sub>16,16,11,7,15</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>2,2,2,3,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 8.7<br><sub>9,12,8,5,7</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>3,2,1,1,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.4 | 0.3 | 2.3 | 25.6 |
| Bam Adebayo (MIA) | 99% | 34.0<br><sub>36,35,34,23,31</sub> | 20.1<br><sub>8,23,20,20,11</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 9.9<br><sub>10,13,1,11,14</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>5,9,1,6,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>0,2,1,3,0</sub> |  | 1.5 | 0.7 | 1.6 | 33.9 |
| Giannis Antetokounmpo (MIA) | 88% | 32.6<br><sub>32,34,-,27,33</sub> | 28.9<br><sub>27,29,-,21,23</sub> | 29.5 · –<br><sub>o 47% · u 53%</sub> | 12.2<br><sub>9,13,-,4,16</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>5,3,-,7,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 0.5<br><sub>2,1,-,0,1</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 1.1 | 1.1 | 3.1 | 46.9 |
| Pelle Larsson (MIA) | 100% | 25.0<br><sub>29,17,29,23,-</sub> | 10.0<br><sub>13,0,14,10,-</sub> | 10.5 · – | 3.2<br><sub>1,1,6,1,-</sub> | 2.5 | 2.8<br><sub>3,2,2,1,-</sub> | 2.5 | 0.9<br><sub>1,0,0,0,-</sub> | 0.5 | 0.9 | 0.2 | 1.4 | 16.0 |
| Klay Thompson (MIA) | 97% | 22.5<br><sub>28,29,19,23,22</sub> | 11.9<br><sub>27,18,6,12,15</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>3,4,1,4,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.8<br><sub>1,1,4,5,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.3<br><sub>7,3,0,4,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 0.6 | 0.5 | 0.8 | 15.8 |
| Ryan Conwell (MIA) | 98% | 21.5<br><sub>23,27,20,19,28</sub> | 8.8<br><sub>4,13,8,19,17</sub> |  | 2.6<br><sub>5,2,3,0,4</sub> |  | 1.4<br><sub>2,3,1,1,0</sub> |  | 1.4<br><sub>0,3,2,5,4</sub> |  | 0.9 | 0.2 | 0.9 | 12.8 |
| Andrew Wiggins (MIA) | 99% | 21.0<br><sub>23,18,21,22,19</sub> | 8.4<br><sub>5,8,10,12,5</sub> |  | 2.8<br><sub>4,1,5,3,0</sub> |  | 1.5<br><sub>1,0,2,3,0</sub> |  | 1.1<br><sub>1,1,2,2,1</sub> |  | 0.8 | 0.6 | 0.8 | 12.7 |
| Bobby Portis (MIA) | 99% | 15.2<br><sub>17,14,17,21,15</sub> | 7.1<br><sub>2,8,11,10,12</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>5,8,6,5,7</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 0.8<br><sub>1,1,0,0,0</sub> |  | 0.9<br><sub>0,2,1,2,4</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.5 | 0.2 | 0.6 | 12.5 |
| Nikola Jovic (MIA) | 76% | 13.3<br><sub>5,13,27,13,17</sub> | 5.1<br><sub>1,0,12,8,6</sub> |  | 2.6<br><sub>2,1,5,2,4</sub> |  | 1.8<br><sub>0,3,9,3,1</sub> |  | 0.6<br><sub>0,0,2,2,2</sub> |  | 0.4 | 0.3 | 0.7 | 9.5 |
| Myron Gardner (MIA) | 91% | 12.7<br><sub>10,15,15,3,27</sub> | 4.1<br><sub>2,10,6,0,0</sub> |  | 3.0<br><sub>2,0,4,0,7</sub> |  | 1.0<br><sub>0,0,0,0,3</sub> |  | 0.4<br><sub>0,2,0,0,0</sub> |  | 0.4 | 0.3 | 0.5 | 8.1 |
| Dru Smith (MIA) | 58% | 9.5<br><sub>-,-,3,23,10</sub> | 2.9<br><sub>-,-,0,6,0</sub> |  | 1.4<br><sub>-,-,0,4,1</sub> |  | 1.5<br><sub>-,-,0,6,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.9 | 0.2 | 0.5 | 5.8 |
| Tim Hardaway Jr. (MIA) | 35% | 8.4<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.9 |
| Simone Fontecchio (MIA) | 52% | 8.2<br><sub>-,-,17,8,-</sub> | 4.2<br><sub>-,-,10,6,-</sub> |  | 1.5<br><sub>-,-,3,0,-</sub> |  | 0.6<br><sub>-,-,1,1,-</sub> |  | 0.5<br><sub>-,-,2,2,-</sub> |  | 0.3 | 0.1 | 0.3 | 6.4 |
| Keshad Johnson (MIA) | 52% | 6.1<br><sub>-,-,-,6,-</sub> | 3.0<br><sub>-,-,-,0,-</sub> |  | 1.5<br><sub>-,-,-,2,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.8 |
| Nick Richards (MIA) | 48% | 5.8<br><sub>-,-,4,7,-</sub> | 2.6<br><sub>-,-,2,8,-</sub> |  | 2.3<br><sub>-,-,2,3,-</sub> |  | 0.3<br><sub>-,-,0,1,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.1 | 0.3 | 0.5 | 5.2 |
| Vladislav Goldin (MIA) | 38% | 5.4<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.5 | 0.5 | 4.3 |
| Tre Donaldson (MIA) | 48% | 5.2<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.9 | 3.1 |

</details>


### MIL @ DAL
Out: Sergio de Larrea (DAL), Dereck Lively II (DAL), Kasparas Jakucionis (MIL), Kam Jones (MIL), Myles Turner (MIL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.8–117.7 | MIL 31% | 3.18 / 1.46 | DAL -6.5 | 228.5 | DAL -7.5 covers 48%; o231.5 44% |
| Expected (weighted by chance each plays) | 111.1–118.4 | MIL 30% | 3.30 / 1.43 | DAL -7.5 | 229.5 | DAL -7.5 covers 49%; o231.5 46% |
| if Kyrie Irving plays | 110.5–118.7 | MIL 28% | 3.54 / 1.39 | DAL -8.5 | 229.5 | DAL -7.5 covers 52%; o231.5 45% |
| if Kyle Kuzma plays | 111.3–118.0 | MIL 32% | 3.13 / 1.47 | DAL -6.5 | 229.5 | DAL -7.5 covers 48%; o231.5 45% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kyrie Irving (DAL) | Doubtful | 20% | 31.8 | 21.0 | 4.1 | 5.2 | 2.8 | 1.2 | 0.5 | 1.6 | 30.3 | full tables below |
| Moussa Cisse (DAL) | Questionable | 55% | 6.7 | 2.3 | 2.5 | 0.2 | 0.0 | 0.3 | 0.5 | 0.3 | 5.0 | small |
| Jett Howard (DAL) | Questionable | 55% | 6.9 | 3.3 | 0.8 | 0.5 | 0.3 | 0.2 | 0.1 | 0.3 | 4.5 | small |
| Kyle Kuzma (MIL) | Questionable | 55% | 26.5 | 13.0 | 4.5 | 2.5 | 1.5 | 0.6 | 0.5 | 1.7 | 20.0 | full tables below |

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 99% | 34.7<br><sub>32,35,30,38,32</sub> | 22.9<br><sub>19,19,20,25,17</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>3,5,4,5,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.4<br><sub>6,7,3,7,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>2,3,4,5,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.3 | 3.1 | 33.1 |
| Jaime Jaquez Jr. | 99% | 29.8<br><sub>-,21,25,32,31</sub> | 16.0<br><sub>-,4,19,20,22</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>-,3,8,7,0</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 4.1<br><sub>-,3,3,5,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>-,0,1,2,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.3 | 2.0 | 25.1 |
| Kel'el Ware | 99% | 27.5<br><sub>29,30,32,28,27</sub> | 12.7<br><sub>20,18,8,9,13</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 9.6<br><sub>11,13,9,10,9</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>5,2,1,1,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0<br><sub>2,0,0,3,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.8 | 1.4 | 1.6 | 23.9 |
| Ryan Rollins | 99% | 27.0<br><sub>34,33,29,17,20</sub> | 13.6<br><sub>21,13,12,4,5</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>7,0,5,1,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.8<br><sub>8,6,5,2,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>5,3,2,0,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.3 | 2.4 | 22.5 |
| Brayden Burries | 99% | 25.7<br><sub>15,19,22,26,25</sub> | 12.7<br><sub>7,10,7,13,14</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>5,9,3,8,1</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 3.2<br><sub>3,1,5,2,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>0,1,1,1,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.0 | 0.2 | 1.6 | 21.7 |
| Pete Nance | 98% | 24.0<br><sub>19,18,13,22,29</sub> | 7.6<br><sub>7,8,5,10,12</sub> |  | 3.9<br><sub>5,5,2,3,3</sub> |  | 2.0<br><sub>3,2,0,1,3</sub> |  | 1.2<br><sub>1,2,1,2,4</sub> |  | 0.6 | 0.4 | 0.8 | 13.5 |
| Nate Ament | 98% | 20.9<br><sub>16,10,16,25,23</sub> | 7.0<br><sub>0,0,2,19,4</sub> |  | 3.7<br><sub>2,1,0,5,4</sub> |  | 0.9<br><sub>1,0,1,2,0</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.3 | 1.1 | 11.6 |
| Ousmane Dieng | 86% | 18.6<br><sub>31,23,26,11,17</sub> | 7.1<br><sub>17,7,9,4,2</sub> |  | 3.1<br><sub>7,3,6,1,1</sub> |  | 3.0<br><sub>7,4,6,1,5</sub> |  | 0.8<br><sub>3,1,1,1,0</sub> |  | 0.5 | 0.2 | 1.1 | 13.3 |
| AJ Green | 91% | 16.4<br><sub>23,20,17,15,15</sub> | 6.2<br><sub>17,12,13,5,6</sub> |  | 1.7<br><sub>3,4,2,1,1</sub> |  | 1.2<br><sub>2,2,1,1,2</sub> |  | 1.1<br><sub>5,4,4,1,2</sub> |  | 0.3 | 0.1 | 0.6 | 9.1 |
| Cormac Ryan | 58% | 14.4<br><sub>-,-,-,-,5</sub> | 6.4<br><sub>-,-,-,-,6</sub> |  | 1.9<br><sub>-,-,-,-,2</sub> |  | 1.2<br><sub>-,-,-,-,1</sub> |  | 0.9<br><sub>-,-,-,-,2</sub> |  | 0.6 | 0.2 | 0.9 | 9.5 |
| Jericho Sims | 52% | 12.9<br><sub>-,-,7,-,12</sub> | 2.5<br><sub>-,-,1,-,2</sub> |  | 3.6<br><sub>-,-,1,-,6</sub> |  | 1.0<br><sub>-,-,0,-,1</sub> |  | 0.0<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.2 | 0.8 | 7.0 |
| Gary Trent Jr. | 40% | 12.4<br><sub>-,-,-,-,-</sub> | 5.0<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.0 | 0.5 | 6.6 |
| Caris LeVert | 63% | 11.3<br><sub>16,-,4,-,5</sub> | 3.8<br><sub>6,-,0,-,0</sub> |  | 1.4<br><sub>1,-,0,-,0</sub> |  | 1.2<br><sub>1,-,0,-,1</sub> |  | 0.3<br><sub>0,-,0,-,0</sub> |  | 0.5 | 0.3 | 0.6 | 6.4 |

</details>

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 36.3<br><sub>42,31,40,41,37</sub> | 28.2<br><sub>34,17,28,38,25</sub> | 27.5 · –<br><sub>o 50% · u 50%</sub> | 7.3<br><sub>7,7,8,7,8</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 7.6<br><sub>8,5,10,8,10</sub> | 8.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>1,2,1,2,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.8 | 1.1 | 3.0 | 43.2 |
| P.J. Washington | 99% | 32.8<br><sub>25,21,44,39,28</sub> | 16.3<br><sub>7,11,19,18,15</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 7.5<br><sub>6,7,8,8,5</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>1,2,0,2,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>1,1,4,4,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.9 | 1.6 | 25.6 |
| Daniel Gafford | 99% | 28.3<br><sub>21,18,33,33,31</sub> | 14.1<br><sub>8,2,5,32,22</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 8.4<br><sub>8,1,8,11,9</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>1,3,0,5,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.3<br><sub>0,0,0,3,2</sub> |  | 1.1 | 1.8 | 1.3 | 24.8 |
| Zaccharie Risacher | 99% | 23.5<br><sub>31,25,22,23,15</sub> | 9.2<br><sub>10,3,6,6,3</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>6,2,2,4,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.3<br><sub>1,1,0,2,1</sub> |  | 1.0<br><sub>1,1,0,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.7 | 0.9 | 15.3 |
| Caleb Martin | 98% | 21.2<br><sub>14,-,-,-,16</sub> | 6.9<br><sub>5,-,-,-,7</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>3,-,-,-,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>4,-,-,-,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.8<br><sub>1,-,-,-,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.3 | 0.8 | 12.8 |
| Naji Marshall | 98% | 20.9<br><sub>31,20,19,5,19</sub> | 10.9<br><sub>14,9,4,0,9</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>2,1,5,1,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.7<br><sub>5,0,2,0,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.8<br><sub>2,0,0,0,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.1 | 1.2 | 16.5 |
| Max Christie | 99% | 19.0<br><sub>20,22,16,17,14</sub> | 8.1<br><sub>16,17,7,3,3</sub> |  | 2.3<br><sub>3,4,0,2,1</sub> |  | 1.3<br><sub>2,1,0,0,1</sub> |  | 1.3<br><sub>2,5,1,1,1</sub> |  | 0.5 | 0.3 | 0.8 | 11.7 |
| Santi Aldama | 98% | 17.6<br><sub>12,22,2,32,21</sub> | 8.5<br><sub>6,17,0,5,10</sub> |  | 4.3<br><sub>3,4,0,11,3</sub> |  | 1.4<br><sub>2,0,0,3,1</sub> |  | 1.0<br><sub>0,1,0,1,2</sub> |  | 0.5 | 0.4 | 0.8 | 14.2 |
| Morez Johnson Jr. | 99% | 17.2<br><sub>26,23,15,14,18</sub> | 7.2<br><sub>4,8,10,4,9</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.8<br><sub>4,4,3,2,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.7<br><sub>4,2,1,1,2</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.2 | 1.0 | 12.7 |
| Walter Clayton Jr. | 98% | 16.2<br><sub>18,18,12,5,4</sub> | 6.9<br><sub>9,2,2,0,8</sub> |  | 2.2<br><sub>0,2,2,0,0</sub> |  | 2.9<br><sub>3,4,1,1,0</sub> |  | 0.9<br><sub>1,0,0,0,2</sub> |  | 0.5 | 0.2 | 1.2 | 11.9 |
| Marcus Sasser | 48% | 12.2<br><sub>-,1,-,-,-</sub> | 5.1<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 1.6<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 7.8 |
| Tobi Lawal | 28% | 6.8<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.6 |

</details>

<details><summary>if Kyle Kuzma plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 36.3<br><sub>42,31,40,41,37</sub> | 28.3<br><sub>34,17,28,38,25</sub> | 27.5 · –<br><sub>o 50% · u 50%</sub> | 7.4<br><sub>7,7,8,7,8</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 7.6<br><sub>8,5,10,8,10</sub> | 8.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>1,2,1,2,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.8 | 1.1 | 3.0 | 43.3 |
| P.J. Washington (DAL) | 99% | 32.8<br><sub>25,21,44,39,28</sub> | 16.4<br><sub>7,11,19,18,15</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 7.5<br><sub>6,7,8,8,5</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>1,2,0,2,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>1,1,4,4,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.9 | 1.6 | 25.7 |
| Daniel Gafford (DAL) | 99% | 28.3<br><sub>21,18,33,33,31</sub> | 14.0<br><sub>8,2,5,32,22</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 8.4<br><sub>8,1,8,11,9</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>1,3,0,5,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.3<br><sub>0,0,0,3,2</sub> |  | 1.1 | 1.8 | 1.3 | 24.8 |
| Zaccharie Risacher (DAL) | 99% | 23.6<br><sub>31,25,22,23,15</sub> | 9.3<br><sub>10,3,6,6,3</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>6,2,2,4,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.3<br><sub>1,1,0,2,1</sub> |  | 1.0<br><sub>1,1,0,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.7 | 0.9 | 15.3 |
| Caleb Martin (DAL) | 98% | 21.2<br><sub>14,-,-,-,16</sub> | 6.9<br><sub>5,-,-,-,7</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>3,-,-,-,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>4,-,-,-,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.9<br><sub>1,-,-,-,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.3 | 0.8 | 12.8 |
| Naji Marshall (DAL) | 98% | 20.9<br><sub>31,20,19,5,19</sub> | 10.9<br><sub>14,9,4,0,9</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>2,1,5,1,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.7<br><sub>5,0,2,0,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.8<br><sub>2,0,0,0,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.1 | 1.2 | 16.6 |
| Max Christie (DAL) | 99% | 19.0<br><sub>20,22,16,17,14</sub> | 8.1<br><sub>16,17,7,3,3</sub> |  | 2.3<br><sub>3,4,0,2,1</sub> |  | 1.3<br><sub>2,1,0,0,1</sub> |  | 1.3<br><sub>2,5,1,1,1</sub> |  | 0.5 | 0.3 | 0.8 | 11.7 |
| Santi Aldama (DAL) | 98% | 17.6<br><sub>12,22,2,32,21</sub> | 8.4<br><sub>6,17,0,5,10</sub> |  | 4.3<br><sub>3,4,0,11,3</sub> |  | 1.4<br><sub>2,0,0,3,1</sub> |  | 1.0<br><sub>0,1,0,1,2</sub> |  | 0.5 | 0.4 | 0.8 | 14.2 |
| Morez Johnson Jr. (DAL) | 99% | 17.2<br><sub>26,23,15,14,18</sub> | 7.2<br><sub>4,8,10,4,9</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.7<br><sub>4,4,3,2,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.7<br><sub>4,2,1,1,2</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.2 | 1.0 | 12.6 |
| Walter Clayton Jr. (DAL) | 98% | 16.1<br><sub>18,18,12,5,4</sub> | 6.8<br><sub>9,2,2,0,8</sub> |  | 2.2<br><sub>0,2,2,0,0</sub> |  | 2.9<br><sub>3,4,1,1,0</sub> |  | 0.9<br><sub>1,0,0,0,2</sub> |  | 0.5 | 0.2 | 1.2 | 11.9 |
| Marcus Sasser (DAL) | 48% | 12.2<br><sub>-,1,-,-,-</sub> | 5.1<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 1.6<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 7.8 |
| Tobi Lawal (DAL) | 28% | 6.6<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.5 |
| Tyler Herro (MIL) | 99% | 33.1<br><sub>32,35,30,38,32</sub> | 21.5<br><sub>19,19,20,25,17</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>3,5,4,5,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>6,7,3,7,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>2,3,4,5,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.3 | 2.9 | 31.2 |
| Jaime Jaquez Jr. (MIL) | 99% | 27.8<br><sub>-,21,25,32,31</sub> | 14.4<br><sub>-,4,19,20,22</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>-,3,8,7,0</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 3.7<br><sub>-,3,3,5,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>-,0,1,2,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.3 | 1.9 | 22.9 |
| Kyle Kuzma (MIL) | 100% | 26.5<br><sub>26,30,16,26,-</sub> | 13.0<br><sub>18,23,4,10,-</sub> | 11.5 · – | 4.5<br><sub>9,8,0,2,-</sub> | 3.5 | 2.5<br><sub>2,4,0,2,-</sub> | 2.5 | 1.5<br><sub>2,3,0,1,-</sub> | 1.5 | 0.6 | 0.5 | 1.7 | 20.0 |
| Kel'el Ware (MIL) | 99% | 24.8<br><sub>29,30,32,28,27</sub> | 11.1<br><sub>20,18,8,9,13</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 8.6<br><sub>11,13,9,10,9</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>5,2,1,1,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.9<br><sub>2,0,0,3,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.8 | 1.2 | 1.4 | 21.1 |
| Ryan Rollins (MIL) | 99% | 24.6<br><sub>34,33,29,17,20</sub> | 11.7<br><sub>21,13,12,4,5</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>7,0,5,1,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>8,6,5,2,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>5,3,2,0,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.4 | 2.2 | 19.8 |
| Brayden Burries (MIL) | 99% | 23.5<br><sub>15,19,22,26,25</sub> | 11.4<br><sub>7,10,7,13,14</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>5,9,3,8,1</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>3,1,5,2,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1<br><sub>0,1,1,1,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.0 | 0.2 | 1.5 | 19.6 |
| Pete Nance (MIL) | 98% | 19.6<br><sub>19,18,13,22,29</sub> | 6.1<br><sub>7,8,5,10,12</sub> |  | 3.2<br><sub>5,5,2,3,3</sub> |  | 1.6<br><sub>3,2,0,1,3</sub> |  | 0.9<br><sub>1,2,1,2,4</sub> |  | 0.5 | 0.4 | 0.6 | 10.8 |
| Nate Ament (MIL) | 98% | 17.4<br><sub>16,10,16,25,23</sub> | 5.9<br><sub>0,0,2,19,4</sub> |  | 3.1<br><sub>2,1,0,5,4</sub> |  | 0.8<br><sub>1,0,1,2,0</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 0.5 | 0.3 | 0.9 | 9.8 |
| Ousmane Dieng (MIL) | 86% | 16.2<br><sub>31,23,26,11,17</sub> | 6.0<br><sub>17,7,9,4,2</sub> |  | 2.7<br><sub>7,3,6,1,1</sub> |  | 2.5<br><sub>7,4,6,1,5</sub> |  | 0.7<br><sub>3,1,1,1,0</sub> |  | 0.4 | 0.2 | 0.9 | 11.2 |
| AJ Green (MIL) | 91% | 15.1<br><sub>23,20,17,15,15</sub> | 5.5<br><sub>17,12,13,5,6</sub> |  | 1.6<br><sub>3,4,2,1,1</sub> |  | 1.1<br><sub>2,2,1,1,2</sub> |  | 1.0<br><sub>5,4,4,1,2</sub> |  | 0.3 | 0.1 | 0.5 | 8.2 |
| Cormac Ryan (MIL) | 58% | 13.4<br><sub>-,-,-,-,5</sub> | 6.3<br><sub>-,-,-,-,6</sub> |  | 1.7<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.9<br><sub>-,-,-,-,2</sub> |  | 0.5 | 0.2 | 0.9 | 9.0 |
| Jericho Sims (MIL) | 52% | 11.5<br><sub>-,-,7,-,12</sub> | 2.3<br><sub>-,-,1,-,2</sub> |  | 3.1<br><sub>-,-,1,-,6</sub> |  | 0.9<br><sub>-,-,0,-,1</sub> |  | 0.0<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.2 | 0.7 | 6.2 |
| Gary Trent Jr. (MIL) | 40% | 8.8<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.0 | 0.3 | 4.6 |
| Caris LeVert (MIL) | 63% | 8.4<br><sub>16,-,4,-,5</sub> | 2.7<br><sub>6,-,0,-,0</sub> |  | 1.1<br><sub>1,-,0,-,0</sub> |  | 0.9<br><sub>1,-,0,-,1</sub> |  | 0.1<br><sub>0,-,0,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.7 |

</details>

<details><summary>if Kyrie Irving plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 33.8<br><sub>42,31,40,41,37</sub> | 25.4<br><sub>34,17,28,38,25</sub> | 27.5 · –<br><sub>o 50% · u 50%</sub> | 6.9<br><sub>7,7,8,7,8</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 7.1<br><sub>8,5,10,8,10</sub> | 8.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>1,2,1,2,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.7 | 1.0 | 2.8 | 39.4 |
| Kyrie Irving (DAL) | 100% | 31.8<br><sub>-,29,37,30,35</sub> | 21.0<br><sub>-,15,15,16,18</sub> |  | 4.1<br><sub>-,2,5,4,4</sub> |  | 5.2<br><sub>-,4,6,8,6</sub> |  | 2.8<br><sub>-,1,0,2,0</sub> |  | 1.2 | 0.5 | 1.6 | 30.3 |
| P.J. Washington (DAL) | 99% | 29.5<br><sub>25,21,44,39,28</sub> | 14.3<br><sub>7,11,19,18,15</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 6.7<br><sub>6,7,8,8,5</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>1,2,0,2,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>1,1,4,4,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.9 | 1.4 | 22.6 |
| Daniel Gafford (DAL) | 99% | 25.2<br><sub>21,18,33,33,31</sub> | 12.4<br><sub>8,2,5,32,22</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 7.5<br><sub>8,1,8,11,9</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>1,3,0,5,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.3<br><sub>0,0,0,3,2</sub> |  | 1.0 | 1.7 | 1.2 | 21.9 |
| Zaccharie Risacher (DAL) | 99% | 20.1<br><sub>31,25,22,23,15</sub> | 7.8<br><sub>10,3,6,6,3</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>6,2,2,4,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.1<br><sub>1,1,0,2,1</sub> |  | 0.8<br><sub>1,1,0,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.6 | 0.8 | 12.9 |
| Naji Marshall (DAL) | 98% | 19.1<br><sub>31,20,19,5,19</sub> | 9.5<br><sub>14,9,4,0,9</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>2,1,5,1,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.5<br><sub>5,0,2,0,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.7<br><sub>2,0,0,0,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.1 | 1.1 | 14.7 |
| Caleb Martin (DAL) | 98% | 18.7<br><sub>14,-,-,-,16</sub> | 6.1<br><sub>5,-,-,-,7</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>3,-,-,-,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>4,-,-,-,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.7<br><sub>1,-,-,-,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.3 | 0.7 | 11.3 |
| Max Christie (DAL) | 99% | 15.7<br><sub>20,22,16,17,14</sub> | 6.4<br><sub>16,17,7,3,3</sub> |  | 2.0<br><sub>3,4,0,2,1</sub> |  | 1.1<br><sub>2,1,0,0,1</sub> |  | 1.0<br><sub>2,5,1,1,1</sub> |  | 0.5 | 0.3 | 0.6 | 9.4 |
| Santi Aldama (DAL) | 98% | 15.6<br><sub>12,22,2,32,21</sub> | 7.2<br><sub>6,17,0,5,10</sub> |  | 3.8<br><sub>3,4,0,11,3</sub> |  | 1.4<br><sub>2,0,0,3,1</sub> |  | 0.8<br><sub>0,1,0,1,2</sub> |  | 0.5 | 0.3 | 0.7 | 12.4 |
| Morez Johnson Jr. (DAL) | 99% | 15.1<br><sub>26,23,15,14,18</sub> | 6.3<br><sub>4,8,10,4,9</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>4,4,3,2,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>4,2,1,1,2</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.8 | 11.1 |
| Walter Clayton Jr. (DAL) | 98% | 10.0<br><sub>18,18,12,5,4</sub> | 4.1<br><sub>9,2,2,0,8</sub> |  | 1.4<br><sub>0,2,2,0,0</sub> |  | 1.8<br><sub>3,4,1,1,0</sub> |  | 0.5<br><sub>1,0,0,0,2</sub> |  | 0.3 | 0.1 | 0.7 | 7.3 |
| Marcus Sasser (DAL) | 48% | 7.4<br><sub>-,1,-,-,-</sub> | 3.0<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 1.0<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.7 |
| Tobi Lawal (DAL) | 28% | 6.0<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.1 |
| Tyler Herro (MIL) | 99% | 34.6<br><sub>32,35,30,38,32</sub> | 23.0<br><sub>19,19,20,25,17</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>3,5,4,5,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.4<br><sub>6,7,3,7,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>2,3,4,5,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.3 | 3.1 | 33.2 |
| Jaime Jaquez Jr. (MIL) | 99% | 29.8<br><sub>-,21,25,32,31</sub> | 15.9<br><sub>-,4,19,20,22</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>-,3,8,7,0</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 4.0<br><sub>-,3,3,5,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>-,0,1,2,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.3 | 2.0 | 25.1 |
| Kel'el Ware (MIL) | 99% | 27.6<br><sub>29,30,32,28,27</sub> | 12.7<br><sub>20,18,8,9,13</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 9.7<br><sub>11,13,9,10,9</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>5,2,1,1,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0<br><sub>2,0,0,3,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.8 | 1.4 | 1.6 | 23.9 |
| Ryan Rollins (MIL) | 99% | 27.1<br><sub>34,33,29,17,20</sub> | 13.6<br><sub>21,13,12,4,5</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>7,0,5,1,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.8<br><sub>8,6,5,2,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>5,3,2,0,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.4 | 2.4 | 22.4 |
| Brayden Burries (MIL) | 99% | 25.7<br><sub>15,19,22,26,25</sub> | 12.7<br><sub>7,10,7,13,14</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>5,9,3,8,1</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 3.2<br><sub>3,1,5,2,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>0,1,1,1,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.0 | 0.2 | 1.6 | 21.7 |
| Pete Nance (MIL) | 98% | 24.0<br><sub>19,18,13,22,29</sub> | 7.6<br><sub>7,8,5,10,12</sub> |  | 3.9<br><sub>5,5,2,3,3</sub> |  | 2.0<br><sub>3,2,0,1,3</sub> |  | 1.1<br><sub>1,2,1,2,4</sub> |  | 0.6 | 0.4 | 0.8 | 13.5 |
| Nate Ament (MIL) | 98% | 20.9<br><sub>16,10,16,25,23</sub> | 7.0<br><sub>0,0,2,19,4</sub> |  | 3.7<br><sub>2,1,0,5,4</sub> |  | 0.9<br><sub>1,0,1,2,0</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.3 | 1.1 | 11.6 |
| Ousmane Dieng (MIL) | 86% | 18.6<br><sub>31,23,26,11,17</sub> | 7.1<br><sub>17,7,9,4,2</sub> |  | 3.2<br><sub>7,3,6,1,1</sub> |  | 3.0<br><sub>7,4,6,1,5</sub> |  | 0.8<br><sub>3,1,1,1,0</sub> |  | 0.5 | 0.2 | 1.1 | 13.3 |
| AJ Green (MIL) | 91% | 16.4<br><sub>23,20,17,15,15</sub> | 6.2<br><sub>17,12,13,5,6</sub> |  | 1.7<br><sub>3,4,2,1,1</sub> |  | 1.3<br><sub>2,2,1,1,2</sub> |  | 1.1<br><sub>5,4,4,1,2</sub> |  | 0.3 | 0.1 | 0.5 | 9.1 |
| Cormac Ryan (MIL) | 58% | 14.3<br><sub>-,-,-,-,5</sub> | 6.4<br><sub>-,-,-,-,6</sub> |  | 1.9<br><sub>-,-,-,-,2</sub> |  | 1.2<br><sub>-,-,-,-,1</sub> |  | 0.9<br><sub>-,-,-,-,2</sub> |  | 0.6 | 0.2 | 0.9 | 9.4 |
| Jericho Sims (MIL) | 52% | 12.8<br><sub>-,-,7,-,12</sub> | 2.4<br><sub>-,-,1,-,2</sub> |  | 3.5<br><sub>-,-,1,-,6</sub> |  | 1.0<br><sub>-,-,0,-,1</sub> |  | 0.0<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.2 | 0.8 | 6.9 |
| Gary Trent Jr. (MIL) | 40% | 12.4<br><sub>-,-,-,-,-</sub> | 5.1<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 6.6 |
| Caris LeVert (MIL) | 63% | 11.4<br><sub>16,-,4,-,5</sub> | 3.8<br><sub>6,-,0,-,0</sub> |  | 1.4<br><sub>1,-,0,-,0</sub> |  | 1.2<br><sub>1,-,0,-,1</sub> |  | 0.3<br><sub>0,-,0,-,0</sub> |  | 0.5 | 0.3 | 0.6 | 6.4 |

</details>


### GSW @ MEM
Out: Cameron Boozer (MEM), GG Jackson (MEM), Ty Jerome (MEM), Jimmy Butler III (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaylen Wells 3PM under 1.5 | GSW @ MEM | draftkings | 2.32 | 2.31 | 1.89 | 53.0% | 40.3% | 43.3% | +0.4% | +22.9% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.1–113.4 | GSW 41% | 2.45 / 1.69 | MEM -3.5 | 223.5 | MEM +1.5 covers 62%; o223.5 50% |
| Expected (weighted by chance each plays) | 110.6–113.2 | GSW 43% | 2.33 / 1.75 | MEM -2.5 | 223.5 | MEM +1.5 covers 60%; o223.5 50% |
| if Draymond Green plays | 110.8–112.9 | GSW 44% | 2.25 / 1.80 | MEM -2.5 | 223.5 | MEM +1.5 covers 59%; o223.5 50% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Gary Payton II (GSW) | Questionable | 55% | 13.2 | 4.8 | 2.5 | 0.9 | 0.3 | 0.7 | 0.2 | 0.6 | 8.3 | small |
| Draymond Green (GSW) | Questionable | 55% | 23.0 | 5.5 | 4.5 | 4.6 | 0.7 | 0.8 | 0.7 | 2.0 | 14.6 | full tables below |

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 98% | 35.7<br><sub>34,36,37,33,37</sub> | 16.4<br><sub>24,21,12,23,24</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 5.4<br><sub>2,3,9,7,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 4.0<br><sub>2,5,1,7,6</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>5,3,3,3,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.3 | 1.8 | 25.8 |
| Yaxel Lendeborg | 99% | 34.5<br><sub>38,34,26,33,36</sub> | 18.4<br><sub>26,22,8,25,27</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 7.8<br><sub>8,8,9,9,7</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>6,3,4,8,9</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>3,4,0,0,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.8 | 3.0 | 30.7 |
| Stephen Curry | 98% | 30.3<br><sub>-,-,31,27,30</sub> | 24.6<br><sub>-,-,47,23,24</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>-,-,2,1,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 4.4<br><sub>-,-,3,6,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.1<br><sub>-,-,9,6,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.4 | 2.5 | 32.6 |
| De'Anthony Melton | 84% | 24.7<br><sub>30,24,22,-,24</sub> | 9.7<br><sub>3,13,6,-,10</sub> |  | 3.7<br><sub>6,1,5,-,3</sub> |  | 3.2<br><sub>9,3,3,-,3</sub> |  | 1.6<br><sub>1,1,0,-,2</sub> |  | 1.5 | 0.5 | 1.9 | 16.6 |
| Gui Santos | 98% | 23.2<br><sub>17,25,22,24,25</sub> | 9.0<br><sub>4,9,13,16,6</sub> | 9.5 · –<br><sub>o 44% · u 56%</sub> | 4.2<br><sub>0,5,8,1,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>2,3,1,6,4</sub> |  | 1.0<br><sub>0,1,2,4,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.8 | 0.4 | 1.5 | 15.7 |
| Charles Bassey | 99% | 20.8<br><sub>23,22,18,21,24</sub> | 9.3<br><sub>17,7,14,14,12</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 8.0<br><sub>12,6,11,9,7</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>0,3,1,0,3</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.3 | 18.5 |
| Georges Niang | 99% | 19.8<br><sub>20,14,25,24,18</sub> | 7.0<br><sub>9,5,2,9,6</sub> |  | 2.8<br><sub>4,0,4,3,2</sub> |  | 1.2<br><sub>2,0,0,4,0</sub> |  | 1.1<br><sub>3,1,0,1,2</sub> |  | 0.4 | 0.2 | 0.9 | 11.0 |
| Al Horford | 99% | 17.6<br><sub>16,16,7,22,21</sub> | 5.1<br><sub>2,5,0,12,5</sub> |  | 4.2<br><sub>7,5,3,4,4</sub> |  | 2.1<br><sub>1,3,0,4,2</sub> |  | 0.7<br><sub>0,1,0,4,1</sub> |  | 0.4 | 0.9 | 0.5 | 11.3 |
| Brandon Williams | 96% | 16.0<br><sub>14,18,15,18,13</sub> | 8.7<br><sub>9,15,13,12,2</sub> |  | 2.1<br><sub>3,4,1,3,0</sub> |  | 2.4<br><sub>5,2,1,2,0</sub> |  | 0.5<br><sub>1,1,0,1,0</sub> |  | 0.6 | 0.3 | 1.2 | 13.1 |
| Will Richard | 76% | 15.5<br><sub>9,12,9,18,-</sub> | 4.1<br><sub>3,0,0,2,-</sub> |  | 1.9<br><sub>2,4,0,4,-</sub> |  | 1.0<br><sub>1,2,3,0,-</sub> |  | 0.4<br><sub>1,0,0,0,-</sub> |  | 0.8 | 0.2 | 0.6 | 7.0 |
| LJ Cryer | 52% | 9.3<br><sub>-,-,-,3,-</sub> | 4.1<br><sub>-,-,-,6,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.9<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,2,-</sub> |  | 0.2 | 0.0 | 0.4 | 5.8 |
| Graham Ike | 86% | 8.1<br><sub>-,-,2,-,2</sub> | 3.1<br><sub>-,-,0,-,0</sub> |  | 1.8<br><sub>-,-,1,-,0</sub> |  | 0.8<br><sub>-,-,0,-,0</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.4 | 0.5 | 5.7 |
| Malevy Leons | 48% | 7.1<br><sub>-,-,-,3,-</sub> | 1.8<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,2,-</sub> |  | 0.5<br><sub>-,-,-,2,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.3 | 0.3 | 3.7 |

</details>

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 99% | 29.1<br><sub>29,32,28,34,30</sub> | 17.4<br><sub>24,12,9,17,25</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.3<br><sub>3,10,8,8,11</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>4,3,2,4,7</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>4,2,1,3,6</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.6 | 2.3 | 28.4 |
| Cam Spencer | 99% | 27.7<br><sub>27,28,32,37,29</sub> | 14.8<br><sub>21,10,24,15,25</sub> | 17.5 · –<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>0,7,5,6,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>7,5,7,6,8</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>1,2,5,1,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.2 | 1.9 | 24.9 |
| Jaylen Wells | 99% | 23.9<br><sub>27,23,26,26,20</sub> | 10.8<br><sub>5,10,9,7,8</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>4,3,6,4,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.4<br><sub>0,2,1,1,3</sub> |  | 1.6<br><sub>1,2,2,1,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.7 | 0.2 | 0.8 | 15.3 |
| Kris Murray | 98% | 22.5<br><sub>30,30,27,23,28</sub> | 6.0<br><sub>7,3,9,5,8</sub> | 7.5 · –<br><sub>o 43% · u 57%</sub> | 3.6<br><sub>7,7,7,1,9</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>3,0,4,1,3</sub> |  | 0.6<br><sub>1,0,1,1,1</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.4 | 0.8 | 11.2 |
| Taylor Hendricks | 98% | 20.3<br><sub>23,22,18,28,21</sub> | 9.6<br><sub>13,12,8,10,6</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>6,4,5,7,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>2,0,0,2,0</sub> |  | 1.1<br><sub>3,2,1,0,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.8 | 0.4 | 1.1 | 14.7 |
| Zach Edey | 96% | 20.1<br><sub>-,22,22,19,23</sub> | 9.4<br><sub>-,8,9,5,19</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 7.4<br><sub>-,5,7,11,8</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.0<br><sub>-,0,1,1,2</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.4 | 1.0 | 1.4 | 17.8 |
| Jerami Grant | 99% | 19.3<br><sub>-,-,-,-,17</sub> | 10.1<br><sub>-,-,-,-,7</sub> |  | 1.8<br><sub>-,-,-,-,1</sub> |  | 1.4<br><sub>-,-,-,-,2</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.5 | 0.5 | 1.1 | 13.3 |
| Isaiah Stewart | 99% | 18.1<br><sub>23,18,21,20,19</sub> | 9.2<br><sub>9,6,13,8,10</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>7,5,7,6,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 0.8<br><sub>0,0,2,0,0</sub> |  | 0.6<br><sub>1,0,0,0,1</sub> |  | 0.3 | 1.0 | 1.1 | 14.2 |
| Scotty Pippen Jr. | 98% | 17.0<br><sub>-,-,-,19,14</sub> | 8.6<br><sub>-,-,-,11,6</sub> |  | 2.3<br><sub>-,-,-,1,3</sub> |  | 3.0<br><sub>-,-,-,1,3</sub> |  | 0.8<br><sub>-,-,-,2,0</sub> |  | 1.0 | 0.2 | 1.8 | 13.9 |
| Javon Small | 98% | 16.9<br><sub>15,16,8,11,19</sub> | 8.4<br><sub>4,4,6,5,17</sub> |  | 2.7<br><sub>5,3,3,3,5</sub> |  | 3.5<br><sub>4,1,1,3,9</sub> |  | 0.9<br><sub>0,1,0,1,3</sub> |  | 0.7 | 0.2 | 1.2 | 14.6 |
| Jahmai Mashack | 88% | 13.1<br><sub>12,16,23,11,11</sub> | 3.1<br><sub>0,5,0,0,0</sub> |  | 1.7<br><sub>3,4,4,2,2</sub> |  | 1.5<br><sub>0,3,0,2,1</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.7 | 0.3 | 0.8 | 6.4 |
| Olivier-Maxence Prosper | 88% | 9.0<br><sub>12,-,6,12,4</sub> | 4.8<br><sub>0,-,0,8,3</sub> |  | 1.7<br><sub>1,-,2,1,0</sub> |  | 0.5<br><sub>2,-,0,0,0</sub> |  | 0.3<br><sub>0,-,0,1,0</sub> |  | 0.3 | 0.1 | 0.5 | 7.0 |
| Quinten Post | 67% | 6.2<br><sub>-,-,2,1,4</sub> | 2.5<br><sub>-,-,0,0,2</sub> |  | 1.4<br><sub>-,-,1,1,1</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.2 |
| Lawson Lovering | 80% | 6.1<br><sub>14,3,2,-,-</sub> | 1.8<br><sub>2,2,0,-,-</sub> |  | 1.4<br><sub>3,0,1,-,-</sub> |  | 0.3<br><sub>1,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 3.6 |

</details>

<details><summary>if Draymond Green plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 98% | 34.0<br><sub>34,36,37,33,37</sub> | 16.1<br><sub>24,21,12,23,24</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>2,3,9,7,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.7<br><sub>2,5,1,7,6</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>5,3,3,3,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.3 | 1.6 | 25.0 |
| Yaxel Lendeborg (GSW) | 99% | 32.7<br><sub>38,34,26,33,36</sub> | 17.9<br><sub>26,22,8,25,27</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 7.4<br><sub>8,8,9,9,7</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>6,3,4,8,9</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>3,4,0,0,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.8 | 3.0 | 29.4 |
| Stephen Curry (GSW) | 98% | 28.6<br><sub>-,-,31,27,30</sub> | 23.5<br><sub>-,-,47,23,24</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>-,-,2,1,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 4.0<br><sub>-,-,3,6,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.0<br><sub>-,-,9,6,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.4 | 2.4 | 30.9 |
| Draymond Green (GSW) | 100% | 23.0<br><sub>26,24,26,-,-</sub> | 5.5<br><sub>6,7,5,-,-</sub> | 4.5 · – | 4.5<br><sub>5,0,10,-,-</sub> | 4.5 | 4.6<br><sub>2,1,9,-,-</sub> | 5.5 | 0.7<br><sub>2,1,0,-,-</sub> | 0.5 | 0.8 | 0.7 | 2.0 | 14.6 |
| De'Anthony Melton (GSW) | 84% | 22.7<br><sub>30,24,22,-,24</sub> | 9.5<br><sub>3,13,6,-,10</sub> |  | 3.4<br><sub>6,1,5,-,3</sub> |  | 2.9<br><sub>9,3,3,-,3</sub> |  | 1.5<br><sub>1,1,0,-,2</sub> |  | 1.3 | 0.5 | 1.7 | 15.8 |
| Gui Santos (GSW) | 98% | 20.1<br><sub>17,25,22,24,25</sub> | 8.2<br><sub>4,9,13,16,6</sub> | 9.5 · –<br><sub>o 44% · u 56%</sub> | 3.7<br><sub>0,5,8,1,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.1<br><sub>2,3,1,6,4</sub> |  | 0.9<br><sub>0,1,2,4,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.8 | 0.3 | 1.3 | 14.0 |
| Charles Bassey (GSW) | 99% | 18.7<br><sub>23,22,18,21,24</sub> | 9.0<br><sub>17,7,14,14,12</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>12,6,11,9,7</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 1.0<br><sub>0,3,1,0,3</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.3 | 17.2 |
| Georges Niang (GSW) | 99% | 17.2<br><sub>20,14,25,24,18</sub> | 6.4<br><sub>9,5,2,9,6</sub> |  | 2.4<br><sub>4,0,4,3,2</sub> |  | 1.0<br><sub>2,0,0,4,0</sub> |  | 1.0<br><sub>3,1,0,1,2</sub> |  | 0.3 | 0.2 | 0.8 | 9.8 |
| Al Horford (GSW) | 99% | 15.7<br><sub>16,16,7,22,21</sub> | 4.8<br><sub>2,5,0,12,5</sub> |  | 3.7<br><sub>7,5,3,4,4</sub> |  | 1.8<br><sub>1,3,0,4,2</sub> |  | 0.7<br><sub>0,1,0,4,1</sub> |  | 0.4 | 0.8 | 0.5 | 10.2 |
| Brandon Williams (GSW) | 96% | 14.6<br><sub>14,18,15,18,13</sub> | 8.5<br><sub>9,15,13,12,2</sub> |  | 1.9<br><sub>3,4,1,3,0</sub> |  | 2.1<br><sub>5,2,1,2,0</sub> |  | 0.5<br><sub>1,1,0,1,0</sub> |  | 0.6 | 0.3 | 1.2 | 12.6 |
| Will Richard (GSW) | 76% | 11.6<br><sub>9,12,9,18,-</sub> | 3.4<br><sub>3,0,0,2,-</sub> |  | 1.5<br><sub>2,4,0,4,-</sub> |  | 0.7<br><sub>1,2,3,0,-</sub> |  | 0.3<br><sub>1,0,0,0,-</sub> |  | 0.6 | 0.1 | 0.4 | 5.5 |
| LJ Cryer (GSW) | 52% | 7.1<br><sub>-,-,-,3,-</sub> | 3.5<br><sub>-,-,-,6,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,2,-</sub> |  | 0.2 | 0.0 | 0.3 | 4.8 |
| Graham Ike (GSW) | 86% | 6.1<br><sub>-,-,2,-,2</sub> | 2.6<br><sub>-,-,0,-,0</sub> |  | 1.4<br><sub>-,-,1,-,0</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.3 | 0.4 | 4.6 |
| Malevy Leons (GSW) | 48% | 5.6<br><sub>-,-,-,3,-</sub> | 1.6<br><sub>-,-,-,0,-</sub> |  | 1.1<br><sub>-,-,-,2,-</sub> |  | 0.4<br><sub>-,-,-,2,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.0 |
| Cedric Coward (MEM) | 99% | 29.1<br><sub>29,32,28,34,30</sub> | 17.3<br><sub>24,12,9,17,25</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.3<br><sub>3,10,8,8,11</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>4,3,2,4,7</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>4,2,1,3,6</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.6 | 2.3 | 28.3 |
| Cam Spencer (MEM) | 99% | 27.6<br><sub>27,28,32,37,29</sub> | 14.8<br><sub>21,10,24,15,25</sub> | 17.5 · –<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>0,7,5,6,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 6.9<br><sub>7,5,7,6,8</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>1,2,5,1,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.2 | 1.9 | 24.9 |
| Jaylen Wells (MEM) | 99% | 24.0<br><sub>27,23,26,26,20</sub> | 10.8<br><sub>5,10,9,7,8</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>4,3,6,4,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.4<br><sub>0,2,1,1,3</sub> |  | 1.6<br><sub>1,2,2,1,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.7 | 0.1 | 0.8 | 15.4 |
| Kris Murray (MEM) | 98% | 22.5<br><sub>30,30,27,23,28</sub> | 6.0<br><sub>7,3,9,5,8</sub> | 7.5 · –<br><sub>o 43% · u 57%</sub> | 3.6<br><sub>7,7,7,1,9</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>3,0,4,1,3</sub> |  | 0.6<br><sub>1,0,1,1,1</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.4 | 0.8 | 11.4 |
| Taylor Hendricks (MEM) | 98% | 20.2<br><sub>23,22,18,28,21</sub> | 9.5<br><sub>13,12,8,10,6</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>6,4,5,7,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>2,0,0,2,0</sub> |  | 1.1<br><sub>3,2,1,0,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.8 | 0.4 | 1.1 | 14.6 |
| Zach Edey (MEM) | 96% | 20.1<br><sub>-,22,22,19,23</sub> | 9.3<br><sub>-,8,9,5,19</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 7.4<br><sub>-,5,7,11,8</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.0<br><sub>-,0,1,1,2</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.4 | 1.0 | 1.4 | 17.8 |
| Jerami Grant (MEM) | 99% | 19.4<br><sub>-,-,-,-,17</sub> | 10.2<br><sub>-,-,-,-,7</sub> |  | 1.9<br><sub>-,-,-,-,1</sub> |  | 1.4<br><sub>-,-,-,-,2</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.5 | 0.5 | 1.1 | 13.4 |
| Isaiah Stewart (MEM) | 99% | 18.0<br><sub>23,18,21,20,19</sub> | 9.1<br><sub>9,6,13,8,10</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>7,5,7,6,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 0.8<br><sub>0,0,2,0,0</sub> |  | 0.6<br><sub>1,0,0,0,1</sub> |  | 0.3 | 1.0 | 1.1 | 14.1 |
| Scotty Pippen Jr. (MEM) | 98% | 17.0<br><sub>-,-,-,19,14</sub> | 8.6<br><sub>-,-,-,11,6</sub> |  | 2.3<br><sub>-,-,-,1,3</sub> |  | 3.0<br><sub>-,-,-,1,3</sub> |  | 0.8<br><sub>-,-,-,2,0</sub> |  | 1.0 | 0.2 | 1.8 | 13.8 |
| Javon Small (MEM) | 98% | 17.0<br><sub>15,16,8,11,19</sub> | 8.4<br><sub>4,4,6,5,17</sub> |  | 2.7<br><sub>5,3,3,3,5</sub> |  | 3.5<br><sub>4,1,1,3,9</sub> |  | 1.0<br><sub>0,1,0,1,3</sub> |  | 0.7 | 0.2 | 1.2 | 14.7 |
| Jahmai Mashack (MEM) | 88% | 13.1<br><sub>12,16,23,11,11</sub> | 3.1<br><sub>0,5,0,0,0</sub> |  | 1.8<br><sub>3,4,4,2,2</sub> |  | 1.5<br><sub>0,3,0,2,1</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.7 | 0.3 | 0.8 | 6.4 |
| Olivier-Maxence Prosper (MEM) | 88% | 9.0<br><sub>12,-,6,12,4</sub> | 4.8<br><sub>0,-,0,8,3</sub> |  | 1.7<br><sub>1,-,2,1,0</sub> |  | 0.5<br><sub>2,-,0,0,0</sub> |  | 0.3<br><sub>0,-,0,1,0</sub> |  | 0.3 | 0.1 | 0.5 | 7.0 |
| Quinten Post (MEM) | 67% | 6.2<br><sub>-,-,2,1,4</sub> | 2.5<br><sub>-,-,0,0,2</sub> |  | 1.4<br><sub>-,-,1,1,1</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.2 |
| Lawson Lovering (MEM) | 80% | 6.1<br><sub>14,3,2,-,-</sub> | 1.8<br><sub>2,2,0,-,-</sub> |  | 1.4<br><sub>3,0,1,-,-</sub> |  | 0.3<br><sub>1,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 3.6 |

</details>


### NYK @ HOU
Out: Jordan Clarkson (NYK), Miles McBride (NYK)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 107.4–109.9 | NYK 43% | 2.33 / 1.75 | HOU -2.5 | 217.5 | HOU -4.5 covers 45%; o212.5 60% |
| Expected (weighted by chance each plays) | 108.5–109.7 | NYK 46% | 2.16 / 1.86 | HOU -1.5 | 217.5 | HOU -4.5 covers 42%; o212.5 62% |
| if Jalen Brunson plays | 109.3–110.0 | NYK 48% | 2.09 / 1.92 | HOU -1.5 | 219.5 | HOU -4.5 covers 40%; o212.5 64% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andre Drummond (NYK) | Questionable | 55% | 14.0 | 4.3 | 5.6 | 0.8 | 0.1 | 0.4 | 0.6 | 0.8 | 10.6 | small |
| Jalen Brunson (NYK) | Questionable | 55% | 36.7 | 26.0 | 3.2 | 6.3 | 2.4 | 1.1 | 0.1 | 2.6 | 35.6 | full tables below |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| OG Anunoby | 99% | 35.7<br><sub>35,37,-,-,26</sub> | 19.6<br><sub>17,20,-,-,21</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 5.6<br><sub>1,12,-,-,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>1,7,-,-,1</sub> |  | 2.2<br><sub>1,3,-,-,7</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.8 | 0.9 | 1.9 | 27.4 |
| Mikal Bridges | 99% | 35.4<br><sub>37,35,31,33,38</sub> | 15.9<br><sub>22,16,11,20,16</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 3.8<br><sub>4,3,2,4,7</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>7,2,8,2,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.8<br><sub>2,4,1,1,4</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.3 | 0.5 | 1.6 | 23.5 |
| Karl-Anthony Towns | 99% | 35.3<br><sub>32,-,33,38,31</sub> | 23.4<br><sub>23,-,20,33,15</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 11.9<br><sub>13,-,13,10,15</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>7,-,2,6,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.7<br><sub>2,-,1,3,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.8 | 3.2 | 39.9 |
| Josh Hart | 99% | 34.5<br><sub>-,35,34,27,32</sub> | 11.9<br><sub>-,17,15,11,2</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 6.8<br><sub>-,5,8,2,5</sub> | 7.5<br><sub>o 42% · u 58%</sub> | 5.0<br><sub>-,3,4,5,1</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.5<br><sub>-,5,3,1,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.4 | 0.2 | 1.8 | 23.6 |
| Landry Shamet | 99% | 32.9<br><sub>28,28,34,35,26</sub> | 13.5<br><sub>7,11,15,15,3</sub> |  | 2.5<br><sub>5,3,2,7,2</sub> |  | 2.0<br><sub>5,3,2,1,1</sub> |  | 2.2<br><sub>2,2,3,4,1</sub> |  | 0.8 | 0.1 | 1.1 | 18.0 |
| Tyler Kolek | 63% | 17.6<br><sub>10,-,-,-,17</sub> | 6.9<br><sub>2,-,-,-,11</sub> |  | 2.2<br><sub>0,-,-,-,1</sub> |  | 4.2<br><sub>3,-,-,-,4</sub> |  | 0.7<br><sub>0,-,-,-,1</sub> |  | 0.6 | 0.1 | 1.0 | 13.3 |
| Jose Alvarado | 96% | 17.0<br><sub>12,10,9,11,6</sub> | 6.8<br><sub>7,0,0,5,0</sub> |  | 1.8<br><sub>2,1,0,0,0</sub> |  | 2.5<br><sub>1,2,0,2,0</sub> |  | 0.9<br><sub>1,0,0,1,0</sub> |  | 0.8 | 0.1 | 0.9 | 11.1 |
| Mohamed Diawara | 88% | 14.9<br><sub>18,18,21,12,11</sub> | 5.2<br><sub>7,12,5,3,3</sub> |  | 2.3<br><sub>3,3,2,4,0</sub> |  | 1.4<br><sub>2,1,0,1,2</sub> |  | 0.7<br><sub>1,4,1,1,1</sub> |  | 0.4 | 0.2 | 0.6 | 8.8 |
| James Wiseman | 67% | 12.8<br><sub>13,19,2,-,6</sub> | 4.4<br><sub>2,6,0,-,1</sub> |  | 3.7<br><sub>3,3,1,-,3</sub> |  | 0.5<br><sub>0,1,0,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.2 | 0.5 | 0.8 | 8.7 |
| Pacome Dadiet | 52% | 11.4<br><sub>5,-,-,4,-</sub> | 4.3<br><sub>0,-,-,0,-</sub> |  | 1.7<br><sub>1,-,-,0,-</sub> |  | 0.8<br><sub>0,-,-,0,-</sub> |  | 0.4<br><sub>0,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.8 |
| Jaden Akins | 30% | 8.9<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 1.2 |
| Dalton Knecht | 48% | 8.7<br><sub>-,-,-,3,-</sub> | 3.2<br><sub>-,-,-,0,-</sub> |  | 1.5<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.1 |
| Tyler Nickel | 63% | 7.9<br><sub>-,-,6,-,-</sub> | 2.9<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 3.7 |

</details>

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 99% | 36.2<br><sub>32,39,30,34,38</sub> | 21.2<br><sub>15,23,15,33,26</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>4,6,1,3,3</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 4.5<br><sub>0,9,3,8,6</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 1.9<br><sub>2,3,0,5,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.9 | 2.8 | 30.9 |
| Alperen Sengun | 98% | 35.9<br><sub>36,39,37,33,33</sub> | 20.8<br><sub>27,19,35,21,18</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 9.4<br><sub>3,10,12,10,8</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 7.2<br><sub>8,8,8,11,11</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 0.7<br><sub>1,0,1,0,0</sub> | 0.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.9 | 3.0 | 37.5 |
| Amen Thompson | 96% | 35.3<br><sub>39,36,31,27,38</sub> | 16.5<br><sub>22,18,11,12,31</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>6,2,7,8,7</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>2,1,4,1,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 0.5<br><sub>2,1,0,0,2</sub> |  | 1.1 | 0.7 | 1.8 | 26.8 |
| Jabari Smith Jr. | 99% | 33.9<br><sub>36,24,36,30,34</sub> | 14.5<br><sub>18,14,20,17,9</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 6.3<br><sub>11,4,6,5,9</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>2,0,3,1,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>2,2,1,5,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.6 | 0.8 | 1.2 | 22.4 |
| Fred VanVleet | 88% | 32.0<br><sub>32,-,24,29,34</sub> | 11.7<br><sub>9,-,9,8,3</sub> |  | 2.9<br><sub>1,-,2,3,1</sub> |  | 5.5<br><sub>10,-,8,6,7</sub> |  | 2.1<br><sub>2,-,1,2,1</sub> |  | 1.1 | 0.4 | 1.3 | 20.0 |
| Tari Eason | 99% | 21.7<br><sub>14,26,19,23,23</sub> | 8.4<br><sub>2,13,8,11,10</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>4,11,6,6,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>2,3,0,0,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9<br><sub>0,0,1,3,0</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 0.8 | 0.6 | 1.0 | 14.7 |
| Marcus Smart | 91% | 21.6<br><sub>25,28,25,19,23</sub> | 6.5<br><sub>2,11,2,3,10</sub> | 9.5 · –<br><sub>o 42% · u 58%</sub> | 2.2<br><sub>1,2,4,3,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>5,4,2,3,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.9<br><sub>0,0,0,0,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.4 | 1.4 | 11.1 |
| Reed Sheppard | 98% | 16.9<br><sub>16,21,24,18,13</sub> | 7.3<br><sub>13,12,18,14,0</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>1,1,2,2,0</sub> | 2.5<br><sub>o 35% · u 65%</sub> | 1.9<br><sub>0,1,3,1,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>3,2,4,4,0</sub> | 2.5<br><sub>o 33% · u 67%</sub> | 0.8 | 0.3 | 0.8 | 10.7 |
| Steven Adams | 58% | 11.3<br><sub>-,16,9,15,-</sub> | 2.7<br><sub>-,1,3,6,-</sub> |  | 3.7<br><sub>-,3,2,6,-</sub> |  | 0.6<br><sub>-,1,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.3 | 0.5 | 7.0 |
| Bogdan Bogdanovic | 58% | 8.7<br><sub>-,12,-,10,-</sub> | 3.1<br><sub>-,8,-,2,-</sub> |  | 1.0<br><sub>-,1,-,2,-</sub> |  | 0.8<br><sub>-,0,-,2,-</sub> |  | 0.3<br><sub>-,2,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.9 |
| Quadir Copeland | 2% | 8.3 | 3.5 |  | 1.5 |  | 0.6 |  | 0.2 |  | 0.2 | 0.2 | 0.3 | 5.6 |
| Clint Capela | 58% | 7.3<br><sub>12,-,-,1,4</sub> | 1.9<br><sub>2,-,-,0,0</sub> |  | 2.4<br><sub>4,-,-,0,0</sub> |  | 0.5<br><sub>1,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.4 | 0.3 | 4.7 |
| Oscar Tshiebwe | 64% | 7.0<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.6 |
| Isaiah Crawford | 52% | 5.7<br><sub>-,-,2,1,-</sub> | 1.9<br><sub>-,-,0,0,-</sub> |  | 1.2<br><sub>-,-,0,0,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.1 | 0.1 | 0.2 | 3.4 |
| Jae'Sean Tate | 52% | 5.6<br><sub>-,-,2,1,-</sub> | 1.7<br><sub>-,-,0,0,-</sub> |  | 1.3<br><sub>-,-,0,0,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.3 |
| Julian Phillips | 3% | 5.4 | 1.8 |  | 0.6 |  | 0.2 |  | 0.1 |  | 0.2 | 0.1 | 0.2 | 2.6 |
| Bruce Thornton | 52% | 5.4<br><sub>-,-,2,1,-</sub> | 2.4<br><sub>-,-,0,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.4<br><sub>-,-,0,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.0 |

</details>

<details><summary>if Jalen Brunson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant (HOU) | 99% | 36.3<br><sub>32,39,30,34,38</sub> | 21.3<br><sub>15,23,15,33,26</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>4,6,1,3,3</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 4.5<br><sub>0,9,3,8,6</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 1.9<br><sub>2,3,0,5,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.9 | 2.8 | 31.0 |
| Alperen Sengun (HOU) | 98% | 35.9<br><sub>36,39,37,33,33</sub> | 20.9<br><sub>27,19,35,21,18</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 9.4<br><sub>3,10,12,10,8</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 7.2<br><sub>8,8,8,11,11</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 0.7<br><sub>1,0,1,0,0</sub> | 0.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.9 | 3.0 | 37.5 |
| Amen Thompson (HOU) | 96% | 35.2<br><sub>39,36,31,27,38</sub> | 16.4<br><sub>22,18,11,12,31</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>6,2,7,8,7</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>2,1,4,1,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 0.5<br><sub>2,1,0,0,2</sub> |  | 1.1 | 0.7 | 1.8 | 26.7 |
| Jabari Smith Jr. (HOU) | 99% | 33.9<br><sub>36,24,36,30,34</sub> | 14.4<br><sub>18,14,20,17,9</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 6.3<br><sub>11,4,6,5,9</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>2,0,3,1,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>2,2,1,5,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.6 | 0.8 | 1.2 | 22.4 |
| Fred VanVleet (HOU) | 88% | 32.0<br><sub>32,-,24,29,34</sub> | 11.7<br><sub>9,-,9,8,3</sub> |  | 2.8<br><sub>1,-,2,3,1</sub> |  | 5.5<br><sub>10,-,8,6,7</sub> |  | 2.1<br><sub>2,-,1,2,1</sub> |  | 1.1 | 0.4 | 1.3 | 20.0 |
| Tari Eason (HOU) | 99% | 21.6<br><sub>14,26,19,23,23</sub> | 8.4<br><sub>2,13,8,11,10</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>4,11,6,6,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>2,3,0,0,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9<br><sub>0,0,1,3,0</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 0.8 | 0.6 | 1.1 | 14.6 |
| Marcus Smart (HOU) | 91% | 21.5<br><sub>25,28,25,19,23</sub> | 6.4<br><sub>2,11,2,3,10</sub> | 9.5 · –<br><sub>o 42% · u 58%</sub> | 2.2<br><sub>1,2,4,3,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>5,4,2,3,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.8<br><sub>0,0,0,0,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.4 | 1.4 | 11.0 |
| Reed Sheppard (HOU) | 98% | 16.9<br><sub>16,21,24,18,13</sub> | 7.3<br><sub>13,12,18,14,0</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>1,1,2,2,0</sub> | 2.5<br><sub>o 35% · u 65%</sub> | 1.9<br><sub>0,1,3,1,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>3,2,4,4,0</sub> | 2.5<br><sub>o 33% · u 67%</sub> | 0.8 | 0.4 | 0.8 | 10.7 |
| Steven Adams (HOU) | 58% | 11.2<br><sub>-,16,9,15,-</sub> | 2.7<br><sub>-,1,3,6,-</sub> |  | 3.7<br><sub>-,3,2,6,-</sub> |  | 0.6<br><sub>-,1,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.3 | 0.5 | 7.0 |
| Quadir Copeland (HOU) | 2% | 8.8 | 3.7 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 6.1 |
| Bogdan Bogdanovic (HOU) | 58% | 8.7<br><sub>-,12,-,10,-</sub> | 3.2<br><sub>-,8,-,2,-</sub> |  | 1.0<br><sub>-,1,-,2,-</sub> |  | 0.8<br><sub>-,0,-,2,-</sub> |  | 0.3<br><sub>-,2,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.9 |
| Clint Capela (HOU) | 58% | 7.2<br><sub>12,-,-,1,4</sub> | 1.9<br><sub>2,-,-,0,0</sub> |  | 2.4<br><sub>4,-,-,0,0</sub> |  | 0.5<br><sub>1,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.4 | 0.3 | 4.8 |
| Oscar Tshiebwe (HOU) | 64% | 6.9<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.6 |
| Isaiah Crawford (HOU) | 52% | 5.7<br><sub>-,-,2,1,-</sub> | 1.9<br><sub>-,-,0,0,-</sub> |  | 1.2<br><sub>-,-,0,0,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.1 | 0.1 | 0.2 | 3.4 |
| Jae'Sean Tate (HOU) | 52% | 5.6<br><sub>-,-,2,1,-</sub> | 1.7<br><sub>-,-,0,0,-</sub> |  | 1.2<br><sub>-,-,0,0,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.2 |
| Bruce Thornton (HOU) | 52% | 5.4<br><sub>-,-,2,1,-</sub> | 2.4<br><sub>-,-,0,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.0 |
| Julian Phillips (HOU) | 3% | 5.2 | 1.7 |  | 0.6 |  | 0.2 |  | 0.1 |  | 0.2 | 0.1 | 0.2 | 2.5 |
| Jalen Brunson (NYK) | 100% | 36.7<br><sub>35,38,38,37,37</sub> | 26.0<br><sub>27,13,37,22,24</sub> | 23.5 · – | 3.2<br><sub>4,3,3,1,3</sub> | 2.5 | 6.3<br><sub>6,9,7,5,6</sub> | 6.5 | 2.4<br><sub>1,1,3,1,2</sub> | 2.5 | 1.1 | 0.1 | 2.6 | 35.6 |
| OG Anunoby (NYK) | 99% | 35.1<br><sub>35,37,-,-,26</sub> | 16.8<br><sub>17,20,-,-,21</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 5.5<br><sub>1,12,-,-,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>1,7,-,-,1</sub> |  | 2.1<br><sub>1,3,-,-,7</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.6 | 0.9 | 1.7 | 24.3 |
| Karl-Anthony Towns (NYK) | 99% | 34.3<br><sub>32,-,33,38,31</sub> | 20.6<br><sub>23,-,20,33,15</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 11.8<br><sub>13,-,13,10,15</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>7,-,2,6,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.6<br><sub>2,-,1,3,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.8 | 2.8 | 36.6 |
| Mikal Bridges (NYK) | 99% | 33.6<br><sub>37,35,31,33,38</sub> | 13.0<br><sub>22,16,11,20,16</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>4,3,2,4,7</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>7,2,8,2,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.6<br><sub>2,4,1,1,4</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.6 | 1.2 | 19.8 |
| Josh Hart (NYK) | 99% | 32.7<br><sub>-,35,34,27,32</sub> | 9.9<br><sub>-,17,15,11,2</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 6.5<br><sub>-,5,8,2,5</sub> | 7.5<br><sub>o 42% · u 58%</sub> | 4.3<br><sub>-,3,4,5,1</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.3<br><sub>-,5,3,1,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.3 | 0.2 | 1.4 | 20.7 |
| Landry Shamet (NYK) | 99% | 29.6<br><sub>28,28,34,35,26</sub> | 10.2<br><sub>7,11,15,15,3</sub> |  | 2.3<br><sub>5,3,2,7,2</sub> |  | 1.6<br><sub>5,3,2,1,1</sub> |  | 1.8<br><sub>2,2,3,4,1</sub> |  | 0.7 | 0.1 | 0.8 | 14.1 |
| Tyler Kolek (NYK) | 63% | 13.1<br><sub>10,-,-,-,17</sub> | 4.5<br><sub>2,-,-,-,11</sub> |  | 1.6<br><sub>0,-,-,-,1</sub> |  | 3.0<br><sub>3,-,-,-,4</sub> |  | 0.4<br><sub>0,-,-,-,1</sub> |  | 0.5 | 0.1 | 0.7 | 9.1 |
| Mohamed Diawara (NYK) | 88% | 11.7<br><sub>18,18,21,12,11</sub> | 3.7<br><sub>7,12,5,3,3</sub> |  | 1.8<br><sub>3,3,2,4,0</sub> |  | 1.0<br><sub>2,1,0,1,2</sub> |  | 0.4<br><sub>1,4,1,1,1</sub> |  | 0.3 | 0.1 | 0.4 | 6.5 |
| Jose Alvarado (NYK) | 96% | 11.4<br><sub>12,10,9,11,6</sub> | 4.2<br><sub>7,0,0,5,0</sub> |  | 1.3<br><sub>2,1,0,0,0</sub> |  | 1.5<br><sub>1,2,0,2,0</sub> |  | 0.5<br><sub>1,0,0,1,0</sub> |  | 0.6 | 0.1 | 0.6 | 7.0 |
| James Wiseman (NYK) | 67% | 8.9<br><sub>13,19,2,-,6</sub> | 3.0<br><sub>2,6,0,-,1</sub> |  | 2.6<br><sub>3,3,1,-,3</sub> |  | 0.4<br><sub>0,1,0,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.2 | 0.4 | 0.5 | 6.0 |
| Jaden Akins (NYK) | 30% | 6.8<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 0.9 |
| Pacome Dadiet (NYK) | 52% | 6.8<br><sub>5,-,-,4,-</sub> | 2.4<br><sub>0,-,-,0,-</sub> |  | 1.0<br><sub>1,-,-,0,-</sub> |  | 0.4<br><sub>0,-,-,0,-</sub> |  | 0.2<br><sub>0,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.9 |
| Dalton Knecht (NYK) | 48% | 6.0<br><sub>-,-,-,3,-</sub> | 2.3<br><sub>-,-,-,0,-</sub> |  | 1.1<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.1 | 0.1 | 0.2 | 3.6 |
| Tyler Nickel (NYK) | 63% | 5.9<br><sub>-,-,6,-,-</sub> | 2.4<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 3.0 |

</details>


### ATL @ PHX
Out: Luke Kennard (PHX), Mark Williams (PHX), Mouhamed Gueye (ATL), Jalen Johnson (ATL), CJ McCollum (ATL), Asa Newell (ATL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 114.9–113.5 | ATL 54% | 1.85 / 2.18 | PHX +1.5 | 228.5 | PHX -1.5 covers 43%; o223.5 60% |
| Expected (weighted by chance each plays) | 114.5–113.7 | ATL 53% | 1.88 / 2.13 | PHX +1.5 | 228.5 | PHX -1.5 covers 44%; o223.5 60% |
| if Luguentz Dort plays | 115.3–113.3 | ATL 56% | 1.79 / 2.26 | PHX +2.5 | 228.5 | PHX -1.5 covers 41%; o223.5 61% |
| if Khaman Maluach plays | 114.2–114.0 | ATL 51% | 1.96 / 2.04 | PHX +0.5 | 228.5 | PHX -1.5 covers 46%; o223.5 60% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luguentz Dort (ATL) | Questionable | 55% | 23.4 | 9.5 | 2.9 | 1.2 | 1.4 | 1.0 | 0.2 | 0.9 | 13.6 | full tables below |
| Rafael Castro (ATL) | Doubtful | 20% | 8.6 | 3.7 | 1.6 | 0.8 | 0.2 | 0.2 | 0.2 | 0.4 | 6.0 | small |
| Khaman Maluach (PHX) | Questionable | 55% | 20.3 | 7.0 | 6.8 | 0.8 | 0.1 | 0.4 | 1.1 | 1.2 | 14.6 | full tables below |

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels | 99% | 35.7<br><sub>35,36,38,36,27</sub> | 13.3<br><sub>0,16,17,11,2</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 8.2<br><sub>10,7,10,10,4</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 6.0<br><sub>5,6,3,4,3</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 0.6<br><sub>0,0,1,0,0</sub> |  | 2.7 | 0.4 | 2.1 | 27.5 |
| Nickeil Alexander-Walker | 99% | 35.5<br><sub>31,32,31,36,34</sub> | 24.2<br><sub>17,9,21,20,24</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>2,2,3,6,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.5<br><sub>3,3,2,4,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.1<br><sub>2,0,3,1,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.5 | 2.5 | 31.6 |
| Aaron Wiggins | 99% | 34.5<br><sub>21,26,31,34,35</sub> | 20.0<br><sub>11,16,18,16,12</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>3,4,7,0,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.8<br><sub>1,1,3,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>2,3,2,4,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.4 | 2.1 | 27.1 |
| Onyeka Okongwu | 99% | 34.2<br><sub>34,31,28,37,25</sub> | 17.2<br><sub>15,11,10,19,22</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 8.6<br><sub>10,3,4,14,5</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>2,1,2,8,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>1,1,0,5,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1 | 1.0 | 1.8 | 29.1 |
| Kingston Flemings | 88% | 33.3<br><sub>21,25,31,25,39</sub> | 12.0<br><sub>2,11,4,5,16</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>4,5,6,0,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 6.6<br><sub>3,4,9,3,17</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>0,0,0,1,0</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 1.1 | 0.3 | 2.7 | 22.7 |
| Zuby Ejiofor | 96% | 25.9<br><sub>14,17,20,11,27</sub> | 8.5<br><sub>6,7,2,1,13</sub> |  | 5.8<br><sub>5,5,4,1,8</sub> |  | 2.0<br><sub>1,4,3,0,0</sub> |  | 0.8<br><sub>0,0,0,0,2</sub> |  | 0.8 | 0.4 | 1.0 | 16.3 |
| Corey Kispert | 91% | 24.6<br><sub>14,15,19,24,20</sub> | 12.6<br><sub>3,16,7,11,10</sub> |  | 4.0<br><sub>0,2,6,8,8</sub> |  | 1.8<br><sub>1,0,1,0,1</sub> |  | 2.0<br><sub>1,4,1,1,2</sub> |  | 0.5 | 0.2 | 1.1 | 18.5 |
| Jock Landale | 52% | 19.2<br><sub>-,-,4,-,23</sub> | 9.3<br><sub>-,-,2,-,19</sub> |  | 5.1<br><sub>-,-,0,-,8</sub> |  | 1.6<br><sub>-,-,0,-,2</sub> |  | 0.9<br><sub>-,-,0,-,5</sub> |  | 0.5 | 0.5 | 1.0 | 16.1 |
| Jalen Wilson | 23% | 15.5<br><sub>-,-,-,-,-</sub> | 6.1<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.8 | 9.9 |
| RayJ Dennis | 35% | 12.3<br><sub>-,-,-,-,-</sub> | 5.1<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.9 | 8.9 |
| Dorian Finney-Smith | 30% | 11.4<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 5.3 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 37.9<br><sub>36,35,35,39,36</sub> | 26.0<br><sub>13,31,31,19,22</sub> | 24.5 · –<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>2,5,0,3,0</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 6.0<br><sub>6,4,5,7,3</sub> | 4.5<br><sub>o 60% · u 40%</sub> | 2.2<br><sub>2,3,1,1,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.3 | 3.5 | 35.3 |
| Dillon Brooks | 99% | 33.6<br><sub>31,27,36,36,31</sub> | 20.2<br><sub>25,20,32,33,28</sub> | 17.5 · –<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>4,3,2,3,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>0,2,0,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>3,2,3,5,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.2 | 1.9 | 26.5 |
| Miles Bridges | 99% | 31.1<br><sub>32,28,27,25,29</sub> | 14.9<br><sub>18,13,13,11,26</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 6.8<br><sub>6,4,8,3,6</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>4,4,2,2,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>2,1,3,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.5 | 1.3 | 24.6 |
| Collin Gillespie | 99% | 29.2<br><sub>18,29,32,27,27</sub> | 11.4<br><sub>5,17,12,3,6</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>1,8,6,0,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>0,4,8,3,8</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>1,3,3,1,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3 | 0.2 | 1.6 | 19.4 |
| Dejounte Murray | 98% | 27.0<br><sub>-,-,-,18,20</sub> | 13.2<br><sub>-,-,-,12,8</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>-,-,-,2,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>-,-,-,2,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>-,-,-,1,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.3 | 2.3 | 22.5 |
| Jordan Goodwin | 99% | 23.5<br><sub>17,27,16,24,22</sub> | 8.9<br><sub>0,5,0,14,10</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>2,7,4,8,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>1,7,1,0,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.4<br><sub>0,1,0,2,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.2 | 1.0 | 15.9 |
| Oso Ighodaro | 99% | 22.7<br><sub>26,20,19,19,14</sub> | 6.3<br><sub>6,4,4,3,2</sub> |  | 5.1<br><sub>7,2,3,4,2</sub> |  | 2.6<br><sub>1,3,3,2,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.7 | 1.1 | 14.0 |
| Ryan Dunn | 99% | 18.3<br><sub>13,12,19,20,19</sub> | 5.0<br><sub>0,10,2,5,0</sub> |  | 4.0<br><sub>2,7,2,6,2</sub> |  | 1.2<br><sub>2,0,1,1,2</sub> |  | 0.6<br><sub>0,2,0,1,0</sub> |  | 0.7 | 0.5 | 0.6 | 10.2 |
| Koa Peat | 67% | 10.9<br><sub>-,2,2,1,14</sub> | 5.2<br><sub>-,0,2,0,8</sub> |  | 2.2<br><sub>-,1,0,0,2</sub> |  | 0.4<br><sub>-,0,0,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.6 | 7.9 |
| Drew Timme | 3% | 9.0 | 3.4 |  | 1.6 |  | 0.7 |  | 0.2 |  | 0.2 | 0.1 | 0.5 | 5.7 |
| Jamaree Bouyea | 64% | 8.8<br><sub>-,3,12,1,3</sub> | 3.3<br><sub>-,0,0,0,7</sub> |  | 1.1<br><sub>-,0,1,0,0</sub> |  | 1.2<br><sub>-,0,1,0,1</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 5.7 |
| Pat Spencer | 63% | 8.0<br><sub>-,2,-,1,3</sub> | 2.7<br><sub>-,0,-,0,0</sub> |  | 1.1<br><sub>-,0,-,0,0</sub> |  | 1.2<br><sub>-,0,-,0,1</sub> |  | 0.2<br><sub>-,0,-,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.0 |
| Rasheer Fleming | 64% | 7.9<br><sub>-,2,2,1,3</sub> | 2.9<br><sub>-,0,2,0,2</sub> |  | 1.4<br><sub>-,1,0,0,0</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.6 |
| Duop Reath | 52% | 7.7<br><sub>-,2,2,-,-</sub> | 3.0<br><sub>-,0,2,-,-</sub> |  | 1.7<br><sub>-,1,3,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.0 |

</details>

<details><summary>if Luguentz Dort plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels (ATL) | 99% | 34.7<br><sub>35,36,38,36,27</sub> | 11.9<br><sub>0,16,17,11,2</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 8.0<br><sub>10,7,10,10,4</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 5.9<br><sub>5,6,3,4,3</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 0.6<br><sub>0,0,1,0,0</sub> |  | 2.7 | 0.4 | 1.9 | 25.8 |
| Nickeil Alexander-Walker (ATL) | 99% | 34.2<br><sub>31,32,31,36,34</sub> | 23.5<br><sub>17,9,21,20,24</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>2,2,3,6,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.4<br><sub>3,3,2,4,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.0<br><sub>2,0,3,1,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.5 | 2.2 | 30.6 |
| Onyeka Okongwu (ATL) | 99% | 33.7<br><sub>34,31,28,37,25</sub> | 16.3<br><sub>15,11,10,19,22</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 8.3<br><sub>10,3,4,14,5</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>2,1,2,8,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,1,0,5,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1 | 1.0 | 1.8 | 27.7 |
| Aaron Wiggins (ATL) | 99% | 30.9<br><sub>21,26,31,34,35</sub> | 17.1<br><sub>11,16,18,16,12</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,4,7,0,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>1,1,3,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>2,3,2,4,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1 | 0.4 | 1.7 | 23.5 |
| Kingston Flemings (ATL) | 88% | 30.7<br><sub>21,25,31,25,39</sub> | 10.6<br><sub>2,11,4,5,16</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>4,5,6,0,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 6.1<br><sub>3,4,9,3,17</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 0.7<br><sub>0,0,0,1,0</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.3 | 2.5 | 20.5 |
| Luguentz Dort (ATL) | 100% | 23.4<br><sub>32,24,4,-,-</sub> | 9.5<br><sub>17,7,3,-,-</sub> | 8.5 · – | 2.9<br><sub>4,0,0,-,-</sub> | 3.5 | 1.2<br><sub>1,1,0,-,-</sub> | 1.5 | 1.4<br><sub>2,1,1,-,-</sub> | 1.5 | 1.0 | 0.2 | 0.9 | 13.6 |
| Zuby Ejiofor (ATL) | 96% | 22.9<br><sub>14,17,20,11,27</sub> | 7.7<br><sub>6,7,2,1,13</sub> |  | 5.1<br><sub>5,5,4,1,8</sub> |  | 1.8<br><sub>1,4,3,0,0</sub> |  | 0.7<br><sub>0,0,0,0,2</sub> |  | 0.7 | 0.3 | 1.0 | 14.5 |
| Corey Kispert (ATL) | 91% | 21.6<br><sub>14,15,19,24,20</sub> | 11.3<br><sub>3,16,7,11,10</sub> |  | 3.6<br><sub>0,2,6,8,8</sub> |  | 1.6<br><sub>1,0,1,0,1</sub> |  | 1.7<br><sub>1,4,1,1,2</sub> |  | 0.4 | 0.2 | 0.9 | 16.5 |
| Jock Landale (ATL) | 52% | 17.3<br><sub>-,-,4,-,23</sub> | 8.4<br><sub>-,-,2,-,19</sub> |  | 4.6<br><sub>-,-,0,-,8</sub> |  | 1.5<br><sub>-,-,0,-,2</sub> |  | 0.8<br><sub>-,-,0,-,5</sub> |  | 0.4 | 0.4 | 1.0 | 14.6 |
| Jalen Wilson (ATL) | 23% | 12.5<br><sub>-,-,-,-,-</sub> | 5.0<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.7 | 8.1 |
| RayJ Dennis (ATL) | 35% | 8.0<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 6.0 |
| Dorian Finney-Smith (ATL) | 30% | 7.7<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.7 |
| Devin Booker (PHX) | 99% | 37.9<br><sub>36,35,35,39,36</sub> | 26.0<br><sub>13,31,31,19,22</sub> | 24.5 · –<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>2,5,0,3,0</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 6.0<br><sub>6,4,5,7,3</sub> | 4.5<br><sub>o 60% · u 40%</sub> | 2.2<br><sub>2,3,1,1,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.3 | 3.5 | 35.3 |
| Dillon Brooks (PHX) | 99% | 33.5<br><sub>31,27,36,36,31</sub> | 20.2<br><sub>25,20,32,33,28</sub> | 17.5 · –<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>4,3,2,3,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>0,2,0,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>3,2,3,5,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.2 | 1.9 | 26.5 |
| Miles Bridges (PHX) | 99% | 31.0<br><sub>32,28,27,25,29</sub> | 15.0<br><sub>18,13,13,11,26</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 6.8<br><sub>6,4,8,3,6</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>4,4,2,2,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>2,1,3,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.5 | 1.3 | 24.7 |
| Collin Gillespie (PHX) | 99% | 29.2<br><sub>18,29,32,27,27</sub> | 11.3<br><sub>5,17,12,3,6</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>1,8,6,0,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>0,4,8,3,8</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>1,3,3,1,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3 | 0.2 | 1.6 | 19.3 |
| Dejounte Murray (PHX) | 98% | 27.1<br><sub>-,-,-,18,20</sub> | 13.2<br><sub>-,-,-,12,8</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>-,-,-,2,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>-,-,-,2,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>-,-,-,1,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.5 | 0.3 | 2.3 | 22.5 |
| Jordan Goodwin (PHX) | 99% | 23.5<br><sub>17,27,16,24,22</sub> | 8.8<br><sub>0,5,0,14,10</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>2,7,4,8,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>1,7,1,0,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.4<br><sub>0,1,0,2,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.2 | 1.0 | 15.8 |
| Oso Ighodaro (PHX) | 99% | 22.7<br><sub>26,20,19,19,14</sub> | 6.3<br><sub>6,4,4,3,2</sub> |  | 5.1<br><sub>7,2,3,4,2</sub> |  | 2.6<br><sub>1,3,3,2,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.7 | 1.1 | 14.0 |
| Ryan Dunn (PHX) | 99% | 18.3<br><sub>13,12,19,20,19</sub> | 5.0<br><sub>0,10,2,5,0</sub> |  | 4.0<br><sub>2,7,2,6,2</sub> |  | 1.2<br><sub>2,0,1,1,2</sub> |  | 0.6<br><sub>0,2,0,1,0</sub> |  | 0.7 | 0.5 | 0.6 | 10.2 |
| Koa Peat (PHX) | 67% | 10.9<br><sub>-,2,2,1,14</sub> | 5.2<br><sub>-,0,2,0,8</sub> |  | 2.3<br><sub>-,1,0,0,2</sub> |  | 0.4<br><sub>-,0,0,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.4 | 0.6 | 7.9 |
| Drew Timme (PHX) | 3% | 9.3 | 3.5 |  | 1.7 |  | 0.8 |  | 0.3 |  | 0.2 | 0.1 | 0.6 | 6.0 |
| Jamaree Bouyea (PHX) | 64% | 8.8<br><sub>-,3,12,1,3</sub> | 3.2<br><sub>-,0,0,0,7</sub> |  | 1.1<br><sub>-,0,1,0,0</sub> |  | 1.2<br><sub>-,0,1,0,1</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 5.6 |
| Rasheer Fleming (PHX) | 64% | 8.0<br><sub>-,2,2,1,3</sub> | 2.9<br><sub>-,0,2,0,2</sub> |  | 1.4<br><sub>-,1,0,0,0</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.6 |
| Pat Spencer (PHX) | 63% | 8.0<br><sub>-,2,-,1,3</sub> | 2.7<br><sub>-,0,-,0,0</sub> |  | 1.1<br><sub>-,0,-,0,0</sub> |  | 1.2<br><sub>-,0,-,0,1</sub> |  | 0.2<br><sub>-,0,-,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.0 |
| Duop Reath (PHX) | 52% | 7.7<br><sub>-,2,2,-,-</sub> | 3.1<br><sub>-,0,2,-,-</sub> |  | 1.7<br><sub>-,1,3,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.1 |

</details>

<details><summary>if Khaman Maluach plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels (ATL) | 99% | 35.7<br><sub>35,36,38,36,27</sub> | 13.2<br><sub>0,16,17,11,2</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 8.2<br><sub>10,7,10,10,4</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 6.0<br><sub>5,6,3,4,3</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 0.6<br><sub>0,0,1,0,0</sub> |  | 2.7 | 0.4 | 2.1 | 27.4 |
| Nickeil Alexander-Walker (ATL) | 99% | 35.4<br><sub>31,32,31,36,34</sub> | 24.2<br><sub>17,9,21,20,24</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>2,2,3,6,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.5<br><sub>3,3,2,4,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.1<br><sub>2,0,3,1,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.5 | 2.5 | 31.6 |
| Aaron Wiggins (ATL) | 99% | 34.5<br><sub>21,26,31,34,35</sub> | 19.8<br><sub>11,16,18,16,12</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>3,4,7,0,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.8<br><sub>1,1,3,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>2,3,2,4,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.4 | 2.1 | 26.9 |
| Onyeka Okongwu (ATL) | 99% | 34.3<br><sub>34,31,28,37,25</sub> | 17.2<br><sub>15,11,10,19,22</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 8.6<br><sub>10,3,4,14,5</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>2,1,2,8,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>1,1,0,5,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1 | 1.0 | 1.9 | 29.0 |
| Kingston Flemings (ATL) | 88% | 33.3<br><sub>21,25,31,25,39</sub> | 12.0<br><sub>2,11,4,5,16</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>4,5,6,0,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 6.6<br><sub>3,4,9,3,17</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>0,0,0,1,0</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 1.1 | 0.3 | 2.7 | 22.7 |
| Zuby Ejiofor (ATL) | 96% | 25.9<br><sub>14,17,20,11,27</sub> | 8.5<br><sub>6,7,2,1,13</sub> |  | 5.8<br><sub>5,5,4,1,8</sub> |  | 2.0<br><sub>1,4,3,0,0</sub> |  | 0.8<br><sub>0,0,0,0,2</sub> |  | 0.8 | 0.4 | 1.0 | 16.3 |
| Corey Kispert (ATL) | 91% | 24.6<br><sub>14,15,19,24,20</sub> | 12.6<br><sub>3,16,7,11,10</sub> |  | 4.1<br><sub>0,2,6,8,8</sub> |  | 1.8<br><sub>1,0,1,0,1</sub> |  | 1.9<br><sub>1,4,1,1,2</sub> |  | 0.5 | 0.2 | 1.1 | 18.5 |
| Jock Landale (ATL) | 52% | 19.2<br><sub>-,-,4,-,23</sub> | 9.2<br><sub>-,-,2,-,19</sub> |  | 5.1<br><sub>-,-,0,-,8</sub> |  | 1.7<br><sub>-,-,0,-,2</sub> |  | 0.9<br><sub>-,-,0,-,5</sub> |  | 0.5 | 0.5 | 1.1 | 16.0 |
| Jalen Wilson (ATL) | 23% | 15.4<br><sub>-,-,-,-,-</sub> | 6.0<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.8 | 9.7 |
| RayJ Dennis (ATL) | 35% | 12.3<br><sub>-,-,-,-,-</sub> | 5.0<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.9 | 8.9 |
| Dorian Finney-Smith (ATL) | 30% | 11.5<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 5.4 |
| Devin Booker (PHX) | 99% | 37.3<br><sub>36,35,35,39,36</sub> | 25.7<br><sub>13,31,31,19,22</sub> | 24.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>2,5,0,3,0</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 6.0<br><sub>6,4,5,7,3</sub> | 4.5<br><sub>o 60% · u 40%</sub> | 2.1<br><sub>2,3,1,1,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.3 | 3.4 | 34.9 |
| Dillon Brooks (PHX) | 99% | 32.5<br><sub>31,27,36,36,31</sub> | 19.2<br><sub>25,20,32,33,28</sub> | 17.5 · –<br><sub>o 53% · u 47%</sub> | 4.0<br><sub>4,3,2,3,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>0,2,0,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>3,2,3,5,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.2 | 1.9 | 25.3 |
| Miles Bridges (PHX) | 99% | 30.0<br><sub>32,28,27,25,29</sub> | 14.7<br><sub>18,13,13,11,26</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>6,4,8,3,6</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>4,4,2,2,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>2,1,3,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.5 | 1.2 | 24.0 |
| Collin Gillespie (PHX) | 99% | 27.0<br><sub>18,29,32,27,27</sub> | 10.6<br><sub>5,17,12,3,6</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>1,8,6,0,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>0,4,8,3,8</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>1,3,3,1,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 0.2 | 1.5 | 18.2 |
| Dejounte Murray (PHX) | 98% | 25.3<br><sub>-,-,-,18,20</sub> | 12.2<br><sub>-,-,-,12,8</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>-,-,-,2,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>-,-,-,2,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>-,-,-,1,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.3 | 2.2 | 20.9 |
| Jordan Goodwin (PHX) | 99% | 21.4<br><sub>17,27,16,24,22</sub> | 8.3<br><sub>0,5,0,14,10</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>2,7,4,8,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>1,7,1,0,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2<br><sub>0,1,0,2,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.2 | 0.9 | 14.7 |
| Khaman Maluach (PHX) | 100% | 20.3<br><sub>13,26,25,28,19</sub> | 7.0<br><sub>5,11,10,4,0</sub> | 8.5 · – | 6.8<br><sub>9,11,7,9,5</sub> | 7.5 | 0.8<br><sub>0,0,3,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.1 | 1.2 | 14.6 |
| Oso Ighodaro (PHX) | 99% | 20.1<br><sub>26,20,19,19,14</sub> | 5.6<br><sub>6,4,4,3,2</sub> |  | 4.5<br><sub>7,2,3,4,2</sub> |  | 2.4<br><sub>1,3,3,2,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.6 | 1.0 | 12.5 |
| Ryan Dunn (PHX) | 99% | 16.2<br><sub>13,12,19,20,19</sub> | 4.3<br><sub>0,10,2,5,0</sub> |  | 3.5<br><sub>2,7,2,6,2</sub> |  | 1.1<br><sub>2,0,1,1,2</sub> |  | 0.4<br><sub>0,2,0,1,0</sub> |  | 0.7 | 0.4 | 0.5 | 8.9 |
| Koa Peat (PHX) | 67% | 8.4<br><sub>-,2,2,1,14</sub> | 4.3<br><sub>-,0,2,0,8</sub> |  | 1.8<br><sub>-,1,0,0,2</sub> |  | 0.3<br><sub>-,0,0,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.2 | 0.3 | 0.5 | 6.4 |
| Pat Spencer (PHX) | 63% | 7.3<br><sub>-,2,-,1,3</sub> | 2.8<br><sub>-,0,-,0,0</sub> |  | 1.0<br><sub>-,0,-,0,0</sub> |  | 1.2<br><sub>-,0,-,0,1</sub> |  | 0.2<br><sub>-,0,-,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.0 |
| Jamaree Bouyea (PHX) | 64% | 7.0<br><sub>-,3,12,1,3</sub> | 2.8<br><sub>-,0,0,0,7</sub> |  | 0.9<br><sub>-,0,1,0,0</sub> |  | 1.0<br><sub>-,0,1,0,1</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.7 |
| Drew Timme (PHX) | 3% | 7.0 | 2.8 |  | 1.3 |  | 0.6 |  | 0.2 |  | 0.2 | 0.1 | 0.4 | 4.7 |
| Rasheer Fleming (PHX) | 64% | 6.7<br><sub>-,2,2,1,3</sub> | 2.5<br><sub>-,0,2,0,2</sub> |  | 1.2<br><sub>-,1,0,0,0</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.0 |
| Duop Reath (PHX) | 52% | 5.9<br><sub>-,2,2,-,-</sub> | 2.5<br><sub>-,0,2,-,-</sub> |  | 1.3<br><sub>-,1,3,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.1 |

</details>


### MIN @ UTA
Out: Josh Green (UTA), Donte DiVincenzo (MIN), Anthony Edwards (MIN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Lauri Markkanen 3PM under 2.5 | MIN @ UTA | draftkings | 2.07 | 2.07 | 1.70 | 58.7% | 45.1% | 48.4% | +0.1% | +21.6% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.4–114.1 | MIN 60% | 1.68 / 2.47 | UTA +3.5 | 231.5 | UTA +4.5 covers 53%; o224.5 64% |
| Expected (weighted by chance each plays) | 119.6–115.2 | MIN 62% | 1.62 / 2.61 | UTA +4.5 | 234.5 | UTA +4.5 covers 50%; o224.5 71% |
| if Terrence Shannon Jr. plays | 118.7–114.9 | MIN 61% | 1.64 / 2.55 | UTA +3.5 | 233.5 | UTA +4.5 covers 52%; o224.5 69% |
| if Joan Beringer plays | 118.2–114.5 | MIN 60% | 1.66 / 2.52 | UTA +3.5 | 232.5 | UTA +4.5 covers 52%; o224.5 67% |
| if LaMelo Ball plays | 119.6–115.0 | MIN 63% | 1.59 / 2.69 | UTA +4.5 | 234.5 | UTA +4.5 covers 50%; o224.5 70% |
| if Jaren Jackson Jr. plays | 117.4–114.1 | MIN 60% | 1.68 / 2.47 | UTA +3.5 | 231.5 | UTA +4.5 covers 53%; o224.5 64% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Terrence Shannon Jr. (MIN) | Questionable | 55% | 29.0 | 16.4 | 3.4 | 3.2 | 1.6 | 0.9 | 0.1 | 1.8 | 22.9 | full tables below |
| Joan Beringer (MIN) | Questionable | 55% | 21.1 | 7.2 | 7.3 | 0.8 | 0.0 | 0.8 | 1.9 | 0.8 | 15.3 | full tables below |
| LaMelo Ball (MIN) | Questionable | 55% | 29.1 | 20.0 | 4.5 | 5.4 | 3.3 | 1.5 | 0.3 | 2.9 | 29.9 | full tables below |
| Jaren Jackson Jr. (UTA) | Questionable | 55% | 22.2 | 13.6 | 4.4 | 1.7 | 1.1 | 0.9 | 1.1 | 2.1 | 19.7 | full tables below |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels | 88% | 36.1<br><sub>30,37,-,39,30</sub> | 19.5<br><sub>17,11,-,7,11</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 6.5<br><sub>7,12,-,5,4</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>2,7,-,7,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>3,1,-,0,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.7 | 0.9 | 2.5 | 30.4 |
| Ayo Dosunmu | 99% | 36.0<br><sub>37,29,34,35,36</sub> | 22.5<br><sub>6,10,10,21,23</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>4,2,2,5,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 4.9<br><sub>0,2,3,2,8</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>0,0,2,1,4</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.4 | 0.4 | 2.6 | 31.8 |
| Jonathan Kuminga | 96% | 35.3<br><sub>35,34,38,28,35</sub> | 18.7<br><sub>20,16,21,9,25</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>7,9,5,4,6</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>4,4,3,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,2,1,1,5</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.7 | 2.2 | 28.1 |
| Bones Hyland | 99% | 33.4<br><sub>22,25,28,25,34</sub> | 24.2<br><sub>16,32,17,21,28</sub> |  | 3.8<br><sub>5,2,5,3,5</sub> |  | 5.9<br><sub>8,3,4,1,6</sub> |  | 4.4<br><sub>3,8,3,6,7</sub> |  | 1.4 | 0.5 | 2.9 | 33.9 |
| Rudy Gobert | 88% | 33.4<br><sub>29,-,32,36,35</sub> | 10.8<br><sub>13,-,9,11,12</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 10.9<br><sub>12,-,7,13,9</sub> | 11.5<br><sub>o 42% · u 58%</sub> | 2.6<br><sub>3,-,2,1,6</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.4 | 1.4 | 24.4 |
| Trey Lyles | 99% | 30.2<br><sub>24,20,36,23,29</sub> | 10.3<br><sub>11,5,17,10,2</sub> |  | 7.2<br><sub>9,3,10,7,6</sub> |  | 1.8<br><sub>3,0,0,1,0</sub> |  | 1.6<br><sub>3,1,3,2,0</sub> |  | 1.0 | 0.5 | 0.9 | 19.4 |
| Zyon Pullin | 88% | 24.6<br><sub>13,16,9,17,25</sub> | 11.0<br><sub>5,8,3,12,25</sub> |  | 3.0<br><sub>1,2,1,3,1</sub> |  | 3.2<br><sub>2,3,0,1,4</sub> |  | 0.5<br><sub>1,0,0,0,1</sub> |  | 0.9 | 0.1 | 1.3 | 17.1 |
| Jaylen Clark | 40% | 16.1<br><sub>-,-,-,-,-</sub> | 5.5<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 1.0 | 0.2 | 0.5 | 8.7 |
| Johni Broome | 52% | 13.8<br><sub>-,-,-,12,13</sub> | 4.6<br><sub>-,-,-,2,5</sub> |  | 3.7<br><sub>-,-,-,5,3</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.3 | 0.7 | 9.0 |
| Cody Williams | 63% | 11.1<br><sub>4,9,10,-,2</sub> | 0.8<br><sub>0,0,2,-,0</sub> |  | 1.4<br><sub>0,2,0,-,0</sub> |  | 0.4<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.4 | 0.3 | 0.4 | 2.5 |
| Isaiah Evans | 38% | 9.0<br><sub>-,-,-,-,2</sub> | 7.7<br><sub>-,-,-,-,0</sub> |  | 1.7<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.1 | 0.4 | 10.0 |

</details>

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 34.4<br><sub>40,40,36,36,32</sub> | 19.7<br><sub>18,19,22,26,12</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>4,3,5,4,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 6.3<br><sub>5,3,7,13,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,1,1,4,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.2 | 3.2 | 29.8 |
| Darryn Peterson | 99% | 31.7<br><sub>40,37,30,34,34</sub> | 15.2<br><sub>19,22,21,6,11</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>5,2,1,5,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 4.0<br><sub>4,3,6,5,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.9 | 2.2 | 23.2 |
| Lauri Markkanen | 98% | 28.8<br><sub>-,-,-,29,23</sub> | 18.6<br><sub>-,-,-,24,9</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 5.9<br><sub>-,-,-,5,4</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>-,-,-,0,2</sub> |  | 2.4<br><sub>-,-,-,3,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.5 | 1.6 | 26.0 |
| Ace Bailey | 99% | 28.2<br><sub>34,38,32,36,18</sub> | 12.1<br><sub>26,13,23,14,8</sub> |  | 4.6<br><sub>6,8,5,2,3</sub> |  | 1.7<br><sub>0,4,2,1,0</sub> |  | 1.4<br><sub>3,1,2,2,0</sub> |  | 1.0 | 0.9 | 1.6 | 18.3 |
| Brice Sensabaugh | 99% | 23.4<br><sub>34,28,34,24,30</sub> | 12.9<br><sub>18,12,19,13,35</sub> |  | 3.5<br><sub>4,0,4,3,9</sub> |  | 1.8<br><sub>6,3,0,3,0</sub> |  | 1.9<br><sub>4,2,3,3,6</sub> |  | 0.8 | 0.3 | 1.7 | 18.2 |
| Jusuf Nurkic | 96% | 22.7<br><sub>20,22,19,22,25</sub> | 9.1<br><sub>9,5,6,8,15</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 8.7<br><sub>7,4,8,11,11</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>9,2,7,6,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 0.5<br><sub>1,0,0,0,1</sub> |  | 1.0 | 0.6 | 2.0 | 22.7 |
| Jaxson Hayes | 96% | 20.1<br><sub>28,25,26,26,19</sub> | 7.8<br><sub>6,16,18,19,5</sub> |  | 5.4<br><sub>10,10,9,2,9</sub> |  | 1.3<br><sub>3,3,2,4,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 1.0 | 14.6 |
| Svi Mykhailiuk | 67% | 18.6<br><sub>-,-,-,-,18</sub> | 6.8<br><sub>-,-,-,-,9</sub> |  | 2.1<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 1.0<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.1 | 0.9 | 10.3 |
| Josh Okogie | 99% | 13.1<br><sub>16,17,13,6,14</sub> | 3.1<br><sub>3,5,2,0,0</sub> |  | 1.9<br><sub>2,3,0,0,2</sub> |  | 0.8<br><sub>1,1,3,0,3</sub> |  | 0.3<br><sub>1,1,0,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 5.8 |
| Cam Thomas | 96% | 12.7<br><sub>16,19,14,18,9</sub> | 7.1<br><sub>5,17,4,8,7</sub> |  | 1.4<br><sub>1,0,2,4,1</sub> |  | 1.5<br><sub>2,2,3,3,1</sub> |  | 0.6<br><sub>1,2,1,0,1</sub> |  | 0.3 | 0.1 | 1.0 | 10.0 |
| Isaiah Collier | 52% | 12.2<br><sub>-,-,18,-,10</sub> | 5.3<br><sub>-,-,11,-,3</sub> |  | 1.8<br><sub>-,-,4,-,1</sub> |  | 3.1<br><sub>-,-,5,-,5</sub> |  | 0.3<br><sub>-,-,2,-,1</sub> |  | 0.5 | 0.2 | 1.1 | 10.2 |
| Kyle Filipowski | 91% | 9.4<br><sub>9,13,16,8,5</sub> | 4.9<br><sub>8,0,10,2,7</sub> |  | 3.1<br><sub>5,4,7,2,1</sub> |  | 1.0<br><sub>0,0,0,0,1</sub> |  | 0.3<br><sub>1,0,1,0,1</sub> |  | 0.4 | 0.2 | 0.7 | 9.1 |
| Mo Bamba | 64% | 8.7<br><sub>-,-,3,-,5</sub> | 2.8<br><sub>-,-,0,-,2</sub> |  | 2.8<br><sub>-,-,0,-,1</sub> |  | 0.5<br><sub>-,-,0,-,1</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.7 | 0.4 | 6.0 |

</details>

<details><summary>if Jaren Jackson Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels (MIN) | 88% | 36.1<br><sub>30,37,-,39,30</sub> | 19.6<br><sub>17,11,-,7,11</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 6.5<br><sub>7,12,-,5,4</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>2,7,-,7,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>3,1,-,0,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.7 | 0.9 | 2.5 | 30.4 |
| Ayo Dosunmu (MIN) | 99% | 36.0<br><sub>37,29,34,35,36</sub> | 22.5<br><sub>6,10,10,21,23</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>4,2,2,5,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 5.0<br><sub>0,2,3,2,8</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>0,0,2,1,4</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.4 | 0.4 | 2.5 | 31.8 |
| Jonathan Kuminga (MIN) | 96% | 35.3<br><sub>35,34,38,28,35</sub> | 18.8<br><sub>20,16,21,9,25</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>7,9,5,4,6</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>4,4,3,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,2,1,1,5</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.7 | 2.2 | 28.2 |
| Bones Hyland (MIN) | 99% | 33.4<br><sub>22,25,28,25,34</sub> | 24.2<br><sub>16,32,17,21,28</sub> |  | 3.8<br><sub>5,2,5,3,5</sub> |  | 5.9<br><sub>8,3,4,1,6</sub> |  | 4.4<br><sub>3,8,3,6,7</sub> |  | 1.4 | 0.5 | 2.9 | 34.0 |
| Rudy Gobert (MIN) | 88% | 33.3<br><sub>29,-,32,36,35</sub> | 10.8<br><sub>13,-,9,11,12</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 10.9<br><sub>12,-,7,13,9</sub> | 11.5<br><sub>o 42% · u 58%</sub> | 2.7<br><sub>3,-,2,1,6</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.4 | 1.4 | 24.4 |
| Trey Lyles (MIN) | 99% | 30.3<br><sub>24,20,36,23,29</sub> | 10.3<br><sub>11,5,17,10,2</sub> |  | 7.3<br><sub>9,3,10,7,6</sub> |  | 1.8<br><sub>3,0,0,1,0</sub> |  | 1.6<br><sub>3,1,3,2,0</sub> |  | 1.0 | 0.5 | 0.9 | 19.4 |
| Zyon Pullin (MIN) | 88% | 24.6<br><sub>13,16,9,17,25</sub> | 11.0<br><sub>5,8,3,12,25</sub> |  | 3.0<br><sub>1,2,1,3,1</sub> |  | 3.2<br><sub>2,3,0,1,4</sub> |  | 0.5<br><sub>1,0,0,0,1</sub> |  | 0.9 | 0.1 | 1.3 | 17.1 |
| Jaylen Clark (MIN) | 40% | 16.1<br><sub>-,-,-,-,-</sub> | 5.4<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 1.0 | 0.2 | 0.5 | 8.6 |
| Johni Broome (MIN) | 52% | 13.8<br><sub>-,-,-,12,13</sub> | 4.6<br><sub>-,-,-,2,5</sub> |  | 3.7<br><sub>-,-,-,5,3</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.3 | 0.7 | 9.1 |
| Cody Williams (MIN) | 63% | 11.1<br><sub>4,9,10,-,2</sub> | 0.8<br><sub>0,0,2,-,0</sub> |  | 1.4<br><sub>0,2,0,-,0</sub> |  | 0.4<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.4 | 0.3 | 0.4 | 2.5 |
| Isaiah Evans (MIN) | 38% | 9.1<br><sub>-,-,-,-,2</sub> | 7.7<br><sub>-,-,-,-,0</sub> |  | 1.7<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.4 | 10.0 |
| Keyonte George (UTA) | 99% | 34.5<br><sub>40,40,36,36,32</sub> | 18.7<br><sub>18,19,22,26,12</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>4,3,5,4,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 6.2<br><sub>5,3,7,13,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,1,1,4,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.2 | 3.2 | 28.7 |
| Darryn Peterson (UTA) | 99% | 31.8<br><sub>40,37,30,34,34</sub> | 14.4<br><sub>19,22,21,6,11</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>5,2,1,5,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 4.0<br><sub>4,3,6,5,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.9 | 2.2 | 22.4 |
| Lauri Markkanen (UTA) | 98% | 28.8<br><sub>-,-,-,29,23</sub> | 17.6<br><sub>-,-,-,24,9</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 5.9<br><sub>-,-,-,5,4</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>-,-,-,0,2</sub> |  | 2.3<br><sub>-,-,-,3,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.5 | 1.6 | 25.1 |
| Ace Bailey (UTA) | 99% | 28.1<br><sub>34,38,32,36,18</sub> | 11.3<br><sub>26,13,23,14,8</sub> |  | 4.6<br><sub>6,8,5,2,3</sub> |  | 1.7<br><sub>0,4,2,1,0</sub> |  | 1.4<br><sub>3,1,2,2,0</sub> |  | 1.0 | 0.9 | 1.6 | 17.6 |
| Brice Sensabaugh (UTA) | 99% | 23.4<br><sub>34,28,34,24,30</sub> | 12.2<br><sub>18,12,19,13,35</sub> |  | 3.5<br><sub>4,0,4,3,9</sub> |  | 1.8<br><sub>6,3,0,3,0</sub> |  | 1.8<br><sub>4,2,3,3,6</sub> |  | 0.8 | 0.3 | 1.7 | 17.5 |
| Jusuf Nurkic (UTA) | 96% | 22.7<br><sub>20,22,19,22,25</sub> | 8.5<br><sub>9,5,6,8,15</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 8.7<br><sub>7,4,8,11,11</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>9,2,7,6,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 0.5<br><sub>1,0,0,0,1</sub> |  | 1.0 | 0.6 | 2.0 | 22.3 |
| Jaren Jackson Jr. (UTA) | 100% | 22.2<br><sub>-,-,-,-,-</sub> | 13.6<br><sub>-,-,-,-,-</sub> | 15.5 · – | 4.4<br><sub>-,-,-,-,-</sub> | 4.5 | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> | 1.5 | 0.9 | 1.1 | 2.1 | 19.7 |
| Jaxson Hayes (UTA) | 96% | 20.0<br><sub>28,25,26,26,19</sub> | 7.4<br><sub>6,16,18,19,5</sub> |  | 5.4<br><sub>10,10,9,2,9</sub> |  | 1.3<br><sub>3,3,2,4,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 1.0 | 14.2 |
| Svi Mykhailiuk (UTA) | 67% | 18.5<br><sub>-,-,-,-,18</sub> | 6.4<br><sub>-,-,-,-,9</sub> |  | 2.1<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 1.0<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.1 | 0.9 | 10.0 |
| Josh Okogie (UTA) | 99% | 13.0<br><sub>16,17,13,6,14</sub> | 2.9<br><sub>3,5,2,0,0</sub> |  | 1.9<br><sub>2,3,0,0,2</sub> |  | 0.8<br><sub>1,1,3,0,3</sub> |  | 0.2<br><sub>1,1,0,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 5.6 |
| Cam Thomas (UTA) | 96% | 12.7<br><sub>16,19,14,18,9</sub> | 6.8<br><sub>5,17,4,8,7</sub> |  | 1.4<br><sub>1,0,2,4,1</sub> |  | 1.6<br><sub>2,2,3,3,1</sub> |  | 0.6<br><sub>1,2,1,0,1</sub> |  | 0.3 | 0.1 | 0.9 | 9.7 |
| Isaiah Collier (UTA) | 52% | 12.3<br><sub>-,-,18,-,10</sub> | 5.1<br><sub>-,-,11,-,3</sub> |  | 1.8<br><sub>-,-,4,-,1</sub> |  | 3.2<br><sub>-,-,5,-,5</sub> |  | 0.2<br><sub>-,-,2,-,1</sub> |  | 0.5 | 0.2 | 1.1 | 10.0 |
| Kyle Filipowski (UTA) | 91% | 9.5<br><sub>9,13,16,8,5</sub> | 4.7<br><sub>8,0,10,2,7</sub> |  | 3.2<br><sub>5,4,7,2,1</sub> |  | 1.0<br><sub>0,0,0,0,1</sub> |  | 0.3<br><sub>1,0,1,0,1</sub> |  | 0.4 | 0.2 | 0.7 | 8.9 |
| Mo Bamba (UTA) | 64% | 8.8<br><sub>-,-,3,-,5</sub> | 2.6<br><sub>-,-,0,-,2</sub> |  | 2.9<br><sub>-,-,0,-,1</sub> |  | 0.5<br><sub>-,-,0,-,1</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.7 | 0.4 | 5.9 |

</details>

<details><summary>if LaMelo Ball plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu (MIN) | 99% | 35.3<br><sub>37,29,34,35,36</sub> | 19.7<br><sub>6,10,10,21,23</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>4,2,2,5,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 4.0<br><sub>0,2,3,2,8</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>0,0,2,1,4</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.3 | 0.4 | 2.0 | 27.9 |
| Jaden McDaniels (MIN) | 88% | 34.7<br><sub>30,37,-,39,30</sub> | 16.9<br><sub>17,11,-,7,11</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 6.1<br><sub>7,12,-,5,4</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>2,7,-,7,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>3,1,-,0,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.6 | 0.9 | 2.0 | 26.7 |
| Jonathan Kuminga (MIN) | 96% | 34.0<br><sub>35,34,38,28,35</sub> | 16.2<br><sub>20,16,21,9,25</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 5.9<br><sub>7,9,5,4,6</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>4,4,3,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>2,2,1,1,5</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.7 | 1.7 | 24.7 |
| Rudy Gobert (MIN) | 88% | 32.1<br><sub>29,-,32,36,35</sub> | 9.7<br><sub>13,-,9,11,12</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 10.3<br><sub>12,-,7,13,9</sub> | 11.5<br><sub>o 42% · u 58%</sub> | 2.3<br><sub>3,-,2,1,6</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.4 | 1.2 | 22.4 |
| LaMelo Ball (MIN) | 100% | 29.1<br><sub>-,-,-,-,-</sub> | 20.0<br><sub>-,-,-,-,-</sub> | 16.5 · – | 4.5<br><sub>-,-,-,-,-</sub> | 4.5 | 5.4<br><sub>-,-,-,-,-</sub> | 5.5 | 3.3<br><sub>-,-,-,-,-</sub> | 2.5 | 1.5 | 0.3 | 2.9 | 29.9 |
| Bones Hyland (MIN) | 99% | 29.0<br><sub>22,25,28,25,34</sub> | 19.3<br><sub>16,32,17,21,28</sub> |  | 3.3<br><sub>5,2,5,3,5</sub> |  | 4.6<br><sub>8,3,4,1,6</sub> |  | 3.5<br><sub>3,8,3,6,7</sub> |  | 1.3 | 0.4 | 2.1 | 27.2 |
| Trey Lyles (MIN) | 99% | 27.5<br><sub>24,20,36,23,29</sub> | 9.0<br><sub>11,5,17,10,2</sub> |  | 6.5<br><sub>9,3,10,7,6</sub> |  | 1.5<br><sub>3,0,0,1,0</sub> |  | 1.3<br><sub>3,1,3,2,0</sub> |  | 0.9 | 0.5 | 0.8 | 17.0 |
| Zyon Pullin (MIN) | 88% | 18.8<br><sub>13,16,9,17,25</sub> | 8.5<br><sub>5,8,3,12,25</sub> |  | 2.3<br><sub>1,2,1,3,1</sub> |  | 2.3<br><sub>2,3,0,1,4</sub> |  | 0.3<br><sub>1,0,0,0,1</sub> |  | 0.7 | 0.1 | 1.0 | 13.0 |
| Johni Broome (MIN) | 52% | 11.9<br><sub>-,-,-,12,13</sub> | 3.9<br><sub>-,-,-,2,5</sub> |  | 3.2<br><sub>-,-,-,5,3</sub> |  | 0.7<br><sub>-,-,-,0,0</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.3 | 0.5 | 7.8 |
| Jaylen Clark (MIN) | 40% | 11.9<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.1 | 0.3 | 6.2 |
| Cody Williams (MIN) | 63% | 8.1<br><sub>4,9,10,-,2</sub> | 0.5<br><sub>0,0,2,-,0</sub> |  | 1.0<br><sub>0,2,0,-,0</sub> |  | 0.3<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 1.8 |
| Isaiah Evans (MIN) | 38% | 6.4<br><sub>-,-,-,-,2</sub> | 5.5<br><sub>-,-,-,-,0</sub> |  | 1.2<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.3 | 7.1 |
| Keyonte George (UTA) | 99% | 34.4<br><sub>40,40,36,36,32</sub> | 19.8<br><sub>18,19,22,26,12</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>4,3,5,4,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 6.2<br><sub>5,3,7,13,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,1,1,4,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.2 | 3.2 | 29.8 |
| Darryn Peterson (UTA) | 99% | 31.7<br><sub>40,37,30,34,34</sub> | 15.3<br><sub>19,22,21,6,11</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>5,2,1,5,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 4.1<br><sub>4,3,6,5,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.9 | 2.2 | 23.4 |
| Lauri Markkanen (UTA) | 98% | 28.7<br><sub>-,-,-,29,23</sub> | 18.7<br><sub>-,-,-,24,9</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 6.0<br><sub>-,-,-,5,4</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>-,-,-,0,2</sub> |  | 2.3<br><sub>-,-,-,3,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.5 | 1.5 | 26.1 |
| Ace Bailey (UTA) | 99% | 28.2<br><sub>34,38,32,36,18</sub> | 12.1<br><sub>26,13,23,14,8</sub> |  | 4.6<br><sub>6,8,5,2,3</sub> |  | 1.7<br><sub>0,4,2,1,0</sub> |  | 1.4<br><sub>3,1,2,2,0</sub> |  | 1.0 | 0.8 | 1.6 | 18.3 |
| Brice Sensabaugh (UTA) | 99% | 23.4<br><sub>34,28,34,24,30</sub> | 13.0<br><sub>18,12,19,13,35</sub> |  | 3.5<br><sub>4,0,4,3,9</sub> |  | 1.8<br><sub>6,3,0,3,0</sub> |  | 1.9<br><sub>4,2,3,3,6</sub> |  | 0.8 | 0.3 | 1.7 | 18.2 |
| Jusuf Nurkic (UTA) | 96% | 22.7<br><sub>20,22,19,22,25</sub> | 9.1<br><sub>9,5,6,8,15</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 8.7<br><sub>7,4,8,11,11</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>9,2,7,6,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 0.5<br><sub>1,0,0,0,1</sub> |  | 1.0 | 0.6 | 2.0 | 22.7 |
| Jaxson Hayes (UTA) | 96% | 20.1<br><sub>28,25,26,26,19</sub> | 7.9<br><sub>6,16,18,19,5</sub> |  | 5.4<br><sub>10,10,9,2,9</sub> |  | 1.3<br><sub>3,3,2,4,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 1.0 | 14.6 |
| Svi Mykhailiuk (UTA) | 67% | 18.5<br><sub>-,-,-,-,18</sub> | 6.8<br><sub>-,-,-,-,9</sub> |  | 2.1<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 1.0<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.1 | 0.9 | 10.4 |
| Josh Okogie (UTA) | 99% | 13.1<br><sub>16,17,13,6,14</sub> | 3.1<br><sub>3,5,2,0,0</sub> |  | 2.0<br><sub>2,3,0,0,2</sub> |  | 0.8<br><sub>1,1,3,0,3</sub> |  | 0.3<br><sub>1,1,0,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 5.9 |
| Cam Thomas (UTA) | 96% | 12.7<br><sub>16,19,14,18,9</sub> | 7.2<br><sub>5,17,4,8,7</sub> |  | 1.4<br><sub>1,0,2,4,1</sub> |  | 1.6<br><sub>2,2,3,3,1</sub> |  | 0.6<br><sub>1,2,1,0,1</sub> |  | 0.3 | 0.1 | 0.9 | 10.1 |
| Isaiah Collier (UTA) | 52% | 12.2<br><sub>-,-,18,-,10</sub> | 5.4<br><sub>-,-,11,-,3</sub> |  | 1.8<br><sub>-,-,4,-,1</sub> |  | 3.1<br><sub>-,-,5,-,5</sub> |  | 0.2<br><sub>-,-,2,-,1</sub> |  | 0.5 | 0.2 | 1.1 | 10.3 |
| Kyle Filipowski (UTA) | 91% | 9.5<br><sub>9,13,16,8,5</sub> | 4.9<br><sub>8,0,10,2,7</sub> |  | 3.2<br><sub>5,4,7,2,1</sub> |  | 1.1<br><sub>0,0,0,0,1</sub> |  | 0.3<br><sub>1,0,1,0,1</sub> |  | 0.4 | 0.2 | 0.7 | 9.1 |
| Mo Bamba (UTA) | 64% | 8.8<br><sub>-,-,3,-,5</sub> | 2.8<br><sub>-,-,0,-,2</sub> |  | 2.9<br><sub>-,-,0,-,1</sub> |  | 0.5<br><sub>-,-,0,-,1</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.7 | 0.4 | 6.1 |

</details>

<details><summary>if Terrence Shannon Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu (MIN) | 99% | 35.0<br><sub>37,29,34,35,36</sub> | 20.5<br><sub>6,10,10,21,23</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>4,2,2,5,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 4.4<br><sub>0,2,3,2,8</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>0,0,2,1,4</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.3 | 0.4 | 2.2 | 29.1 |
| Jaden McDaniels (MIN) | 88% | 34.4<br><sub>30,37,-,39,30</sub> | 17.2<br><sub>17,11,-,7,11</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 6.1<br><sub>7,12,-,5,4</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>2,7,-,7,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>3,1,-,0,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.6 | 0.9 | 2.1 | 27.1 |
| Jonathan Kuminga (MIN) | 96% | 33.9<br><sub>35,34,38,28,35</sub> | 16.7<br><sub>20,16,21,9,25</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 5.9<br><sub>7,9,5,4,6</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>4,4,3,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>2,2,1,1,5</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.6 | 1.9 | 25.4 |
| Rudy Gobert (MIN) | 88% | 31.9<br><sub>29,-,32,36,35</sub> | 9.7<br><sub>13,-,9,11,12</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 10.3<br><sub>12,-,7,13,9</sub> | 11.5<br><sub>o 42% · u 58%</sub> | 2.4<br><sub>3,-,2,1,6</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.4 | 1.2 | 22.4 |
| Bones Hyland (MIN) | 99% | 30.4<br><sub>22,25,28,25,34</sub> | 20.9<br><sub>16,32,17,21,28</sub> |  | 3.4<br><sub>5,2,5,3,5</sub> |  | 5.1<br><sub>8,3,4,1,6</sub> |  | 3.9<br><sub>3,8,3,6,7</sub> |  | 1.4 | 0.4 | 2.3 | 29.5 |
| Terrence Shannon Jr. (MIN) | 100% | 29.0<br><sub>29,30,36,24,-</sub> | 16.4<br><sub>17,21,18,13,-</sub> |  | 3.4<br><sub>1,2,2,0,-</sub> |  | 3.2<br><sub>2,1,5,2,-</sub> |  | 1.6<br><sub>3,3,2,3,-</sub> |  | 0.9 | 0.1 | 1.8 | 22.9 |
| Trey Lyles (MIN) | 99% | 27.8<br><sub>24,20,36,23,29</sub> | 9.2<br><sub>11,5,17,10,2</sub> |  | 6.5<br><sub>9,3,10,7,6</sub> |  | 1.6<br><sub>3,0,0,1,0</sub> |  | 1.4<br><sub>3,1,3,2,0</sub> |  | 0.9 | 0.5 | 0.8 | 17.3 |
| Zyon Pullin (MIN) | 88% | 20.2<br><sub>13,16,9,17,25</sub> | 9.0<br><sub>5,8,3,12,25</sub> |  | 2.4<br><sub>1,2,1,3,1</sub> |  | 2.6<br><sub>2,3,0,1,4</sub> |  | 0.3<br><sub>1,0,0,0,1</sub> |  | 0.8 | 0.1 | 1.1 | 14.0 |
| Johni Broome (MIN) | 52% | 12.4<br><sub>-,-,-,12,13</sub> | 4.2<br><sub>-,-,-,2,5</sub> |  | 3.4<br><sub>-,-,-,5,3</sub> |  | 0.7<br><sub>-,-,-,0,0</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.3 | 0.6 | 8.3 |
| Jaylen Clark (MIN) | 40% | 11.8<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.1 | 0.4 | 6.3 |
| Cody Williams (MIN) | 63% | 8.7<br><sub>4,9,10,-,2</sub> | 0.6<br><sub>0,0,2,-,0</sub> |  | 1.1<br><sub>0,2,0,-,0</sub> |  | 0.3<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 2.0 |
| Isaiah Evans (MIN) | 38% | 6.5<br><sub>-,-,-,-,2</sub> | 5.7<br><sub>-,-,-,-,0</sub> |  | 1.2<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.3 | 7.3 |
| Keyonte George (UTA) | 99% | 34.5<br><sub>40,40,36,36,32</sub> | 19.9<br><sub>18,19,22,26,12</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>4,3,5,4,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 6.2<br><sub>5,3,7,13,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,1,1,4,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.2 | 3.2 | 29.9 |
| Darryn Peterson (UTA) | 99% | 31.8<br><sub>40,37,30,34,34</sub> | 15.3<br><sub>19,22,21,6,11</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>5,2,1,5,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 4.0<br><sub>4,3,6,5,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.9 | 2.2 | 23.3 |
| Lauri Markkanen (UTA) | 98% | 28.7<br><sub>-,-,-,29,23</sub> | 18.7<br><sub>-,-,-,24,9</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 5.9<br><sub>-,-,-,5,4</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>-,-,-,0,2</sub> |  | 2.3<br><sub>-,-,-,3,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.5 | 1.6 | 26.1 |
| Ace Bailey (UTA) | 99% | 28.2<br><sub>34,38,32,36,18</sub> | 12.1<br><sub>26,13,23,14,8</sub> |  | 4.6<br><sub>6,8,5,2,3</sub> |  | 1.7<br><sub>0,4,2,1,0</sub> |  | 1.4<br><sub>3,1,2,2,0</sub> |  | 1.0 | 0.8 | 1.6 | 18.4 |
| Brice Sensabaugh (UTA) | 99% | 23.4<br><sub>34,28,34,24,30</sub> | 13.0<br><sub>18,12,19,13,35</sub> |  | 3.5<br><sub>4,0,4,3,9</sub> |  | 1.8<br><sub>6,3,0,3,0</sub> |  | 1.9<br><sub>4,2,3,3,6</sub> |  | 0.8 | 0.3 | 1.7 | 18.3 |
| Jusuf Nurkic (UTA) | 96% | 22.7<br><sub>20,22,19,22,25</sub> | 9.1<br><sub>9,5,6,8,15</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 8.7<br><sub>7,4,8,11,11</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>9,2,7,6,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 0.5<br><sub>1,0,0,0,1</sub> |  | 1.0 | 0.6 | 2.0 | 22.7 |
| Jaxson Hayes (UTA) | 96% | 20.1<br><sub>28,25,26,26,19</sub> | 8.0<br><sub>6,16,18,19,5</sub> |  | 5.4<br><sub>10,10,9,2,9</sub> |  | 1.3<br><sub>3,3,2,4,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 1.0 | 14.7 |
| Svi Mykhailiuk (UTA) | 67% | 18.4<br><sub>-,-,-,-,18</sub> | 6.8<br><sub>-,-,-,-,9</sub> |  | 2.1<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 1.0<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.1 | 0.9 | 10.3 |
| Josh Okogie (UTA) | 99% | 13.1<br><sub>16,17,13,6,14</sub> | 3.1<br><sub>3,5,2,0,0</sub> |  | 2.0<br><sub>2,3,0,0,2</sub> |  | 0.8<br><sub>1,1,3,0,3</sub> |  | 0.3<br><sub>1,1,0,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 5.9 |
| Cam Thomas (UTA) | 96% | 12.6<br><sub>16,19,14,18,9</sub> | 7.1<br><sub>5,17,4,8,7</sub> |  | 1.4<br><sub>1,0,2,4,1</sub> |  | 1.6<br><sub>2,2,3,3,1</sub> |  | 0.6<br><sub>1,2,1,0,1</sub> |  | 0.3 | 0.1 | 0.9 | 10.0 |
| Isaiah Collier (UTA) | 52% | 12.2<br><sub>-,-,18,-,10</sub> | 5.3<br><sub>-,-,11,-,3</sub> |  | 1.8<br><sub>-,-,4,-,1</sub> |  | 3.1<br><sub>-,-,5,-,5</sub> |  | 0.3<br><sub>-,-,2,-,1</sub> |  | 0.5 | 0.2 | 1.1 | 10.2 |
| Kyle Filipowski (UTA) | 91% | 9.4<br><sub>9,13,16,8,5</sub> | 4.9<br><sub>8,0,10,2,7</sub> |  | 3.1<br><sub>5,4,7,2,1</sub> |  | 1.0<br><sub>0,0,0,0,1</sub> |  | 0.3<br><sub>1,0,1,0,1</sub> |  | 0.4 | 0.2 | 0.7 | 9.1 |
| Mo Bamba (UTA) | 64% | 8.7<br><sub>-,-,3,-,5</sub> | 2.8<br><sub>-,-,0,-,2</sub> |  | 2.8<br><sub>-,-,0,-,1</sub> |  | 0.5<br><sub>-,-,0,-,1</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.7 | 0.4 | 6.1 |

</details>

<details><summary>if Joan Beringer plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu (MIN) | 99% | 35.6<br><sub>37,29,34,35,36</sub> | 22.2<br><sub>6,10,10,21,23</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>4,2,2,5,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 4.7<br><sub>0,2,3,2,8</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>0,0,2,1,4</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.4 | 0.4 | 2.5 | 31.2 |
| Jaden McDaniels (MIN) | 88% | 34.4<br><sub>30,37,-,39,30</sub> | 18.6<br><sub>17,11,-,7,11</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 6.1<br><sub>7,12,-,5,4</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>2,7,-,7,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>3,1,-,0,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.6 | 0.9 | 2.3 | 28.7 |
| Jonathan Kuminga (MIN) | 96% | 33.8<br><sub>35,34,38,28,35</sub> | 17.6<br><sub>20,16,21,9,25</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>7,9,5,4,6</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>4,4,3,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>2,2,1,1,5</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.6 | 2.1 | 26.3 |
| Rudy Gobert (MIN) | 88% | 32.4<br><sub>29,-,32,36,35</sub> | 10.6<br><sub>13,-,9,11,12</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 10.5<br><sub>12,-,7,13,9</sub> | 11.5<br><sub>o 42% · u 58%</sub> | 2.6<br><sub>3,-,2,1,6</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.3 | 1.4 | 23.6 |
| Bones Hyland (MIN) | 99% | 32.0<br><sub>22,25,28,25,34</sub> | 23.6<br><sub>16,32,17,21,28</sub> |  | 3.6<br><sub>5,2,5,3,5</sub> |  | 5.7<br><sub>8,3,4,1,6</sub> |  | 4.2<br><sub>3,8,3,6,7</sub> |  | 1.4 | 0.4 | 2.7 | 32.9 |
| Trey Lyles (MIN) | 99% | 27.6<br><sub>24,20,36,23,29</sub> | 9.4<br><sub>11,5,17,10,2</sub> |  | 6.5<br><sub>9,3,10,7,6</sub> |  | 1.6<br><sub>3,0,0,1,0</sub> |  | 1.4<br><sub>3,1,3,2,0</sub> |  | 0.9 | 0.5 | 0.9 | 17.6 |
| Zyon Pullin (MIN) | 88% | 21.7<br><sub>13,16,9,17,25</sub> | 9.6<br><sub>5,8,3,12,25</sub> |  | 2.6<br><sub>1,2,1,3,1</sub> |  | 2.7<br><sub>2,3,0,1,4</sub> |  | 0.5<br><sub>1,0,0,0,1</sub> |  | 0.8 | 0.1 | 1.2 | 15.0 |
| Joan Beringer (MIN) | 100% | 21.1<br><sub>18,40,16,-,-</sub> | 7.2<br><sub>8,21,8,-,-</sub> |  | 7.3<br><sub>7,12,8,-,-</sub> |  | 0.8<br><sub>0,4,1,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.8 | 1.9 | 0.8 | 15.3 |
| Jaylen Clark (MIN) | 40% | 13.6<br><sub>-,-,-,-,-</sub> | 4.6<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.1 | 0.4 | 7.3 |
| Johni Broome (MIN) | 52% | 12.2<br><sub>-,-,-,12,13</sub> | 4.1<br><sub>-,-,-,2,5</sub> |  | 3.3<br><sub>-,-,-,5,3</sub> |  | 0.7<br><sub>-,-,-,0,0</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.3 | 0.6 | 8.2 |
| Cody Williams (MIN) | 63% | 8.3<br><sub>4,9,10,-,2</sub> | 0.6<br><sub>0,0,2,-,0</sub> |  | 1.0<br><sub>0,2,0,-,0</sub> |  | 0.3<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 1.9 |
| Isaiah Evans (MIN) | 38% | 6.6<br><sub>-,-,-,-,2</sub> | 5.8<br><sub>-,-,-,-,0</sub> |  | 1.2<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.3 | 7.4 |
| Keyonte George (UTA) | 99% | 34.4<br><sub>40,40,36,36,32</sub> | 19.8<br><sub>18,19,22,26,12</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>4,3,5,4,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 6.2<br><sub>5,3,7,13,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,1,1,4,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.2 | 3.2 | 29.8 |
| Darryn Peterson (UTA) | 99% | 31.8<br><sub>40,37,30,34,34</sub> | 15.2<br><sub>19,22,21,6,11</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>5,2,1,5,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 4.0<br><sub>4,3,6,5,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.9 | 2.2 | 23.3 |
| Lauri Markkanen (UTA) | 98% | 28.8<br><sub>-,-,-,29,23</sub> | 18.8<br><sub>-,-,-,24,9</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 5.9<br><sub>-,-,-,5,4</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>-,-,-,0,2</sub> |  | 2.3<br><sub>-,-,-,3,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.5 | 1.6 | 26.2 |
| Ace Bailey (UTA) | 99% | 28.2<br><sub>34,38,32,36,18</sub> | 12.0<br><sub>26,13,23,14,8</sub> |  | 4.6<br><sub>6,8,5,2,3</sub> |  | 1.7<br><sub>0,4,2,1,0</sub> |  | 1.4<br><sub>3,1,2,2,0</sub> |  | 1.0 | 0.9 | 1.6 | 18.2 |
| Brice Sensabaugh (UTA) | 99% | 23.4<br><sub>34,28,34,24,30</sub> | 12.9<br><sub>18,12,19,13,35</sub> |  | 3.5<br><sub>4,0,4,3,9</sub> |  | 1.8<br><sub>6,3,0,3,0</sub> |  | 1.9<br><sub>4,2,3,3,6</sub> |  | 0.8 | 0.3 | 1.7 | 18.2 |
| Jusuf Nurkic (UTA) | 96% | 22.7<br><sub>20,22,19,22,25</sub> | 9.1<br><sub>9,5,6,8,15</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 8.7<br><sub>7,4,8,11,11</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>9,2,7,6,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 0.5<br><sub>1,0,0,0,1</sub> |  | 1.0 | 0.6 | 2.0 | 22.8 |
| Jaxson Hayes (UTA) | 96% | 20.1<br><sub>28,25,26,26,19</sub> | 7.9<br><sub>6,16,18,19,5</sub> |  | 5.4<br><sub>10,10,9,2,9</sub> |  | 1.3<br><sub>3,3,2,4,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 1.0 | 14.7 |
| Svi Mykhailiuk (UTA) | 67% | 18.4<br><sub>-,-,-,-,18</sub> | 6.8<br><sub>-,-,-,-,9</sub> |  | 2.1<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 1.0<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.1 | 0.9 | 10.3 |
| Josh Okogie (UTA) | 99% | 13.0<br><sub>16,17,13,6,14</sub> | 3.1<br><sub>3,5,2,0,0</sub> |  | 1.9<br><sub>2,3,0,0,2</sub> |  | 0.8<br><sub>1,1,3,0,3</sub> |  | 0.3<br><sub>1,1,0,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 5.8 |
| Cam Thomas (UTA) | 96% | 12.7<br><sub>16,19,14,18,9</sub> | 7.2<br><sub>5,17,4,8,7</sub> |  | 1.4<br><sub>1,0,2,4,1</sub> |  | 1.6<br><sub>2,2,3,3,1</sub> |  | 0.6<br><sub>1,2,1,0,1</sub> |  | 0.3 | 0.1 | 0.9 | 10.1 |
| Isaiah Collier (UTA) | 52% | 12.2<br><sub>-,-,18,-,10</sub> | 5.4<br><sub>-,-,11,-,3</sub> |  | 1.8<br><sub>-,-,4,-,1</sub> |  | 3.2<br><sub>-,-,5,-,5</sub> |  | 0.2<br><sub>-,-,2,-,1</sub> |  | 0.5 | 0.2 | 1.1 | 10.3 |
| Kyle Filipowski (UTA) | 91% | 9.5<br><sub>9,13,16,8,5</sub> | 4.9<br><sub>8,0,10,2,7</sub> |  | 3.2<br><sub>5,4,7,2,1</sub> |  | 1.0<br><sub>0,0,0,0,1</sub> |  | 0.3<br><sub>1,0,1,0,1</sub> |  | 0.4 | 0.2 | 0.7 | 9.1 |
| Mo Bamba (UTA) | 64% | 8.8<br><sub>-,-,3,-,5</sub> | 2.8<br><sub>-,-,0,-,2</sub> |  | 2.9<br><sub>-,-,0,-,1</sub> |  | 0.5<br><sub>-,-,0,-,1</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.7 | 0.4 | 6.1 |

</details>


### NOP @ LAL
Out: Luka Doncic (LAL), Bennedict Mathurin (NOP), Karlo Matkovic (NOP)

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. | 97% | 33.1<br><sub>-,-,-,42,34</sub> | 19.2<br><sub>-,-,-,21,28</sub> | 19.5 · –<br><sub>o 46% · u 54%</sub> | 6.3<br><sub>-,-,-,13,7</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>-,-,-,2,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 2.5<br><sub>-,-,-,3,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.2 | 2.2 | 27.5 |
| Zion Williamson | 93% | 31.6<br><sub>38,35,32,39,35</sub> | 20.1<br><sub>34,18,29,31,23</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 5.4<br><sub>12,5,9,5,3</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>5,5,3,6,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.5<br><sub>2,0,2,1,0</sub> |  | 1.3 | 0.6 | 2.5 | 28.6 |
| Jeremiah Fears | 99% | 27.6<br><sub>37,34,25,24,23</sub> | 13.5<br><sub>21,20,14,4,12</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>3,7,4,2,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.7<br><sub>6,10,3,2,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>0,0,2,0,2</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.2 | 0.4 | 2.5 | 21.9 |
| Saddiq Bey | 99% | 26.2<br><sub>29,32,27,32,16</sub> | 11.9<br><sub>12,20,7,11,7</sub> |  | 4.0<br><sub>3,4,3,5,3</sub> |  | 2.0<br><sub>0,3,4,2,2</sub> |  | 1.5<br><sub>2,3,2,3,1</sub> |  | 0.8 | 0.2 | 0.9 | 17.8 |
| Jalen Green | 99% | 26.1<br><sub>-,-,28,31,26</sub> | 12.6<br><sub>-,-,19,12,4</sub> | 14.5 · –<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>-,-,2,4,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>-,-,1,4,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>-,-,3,2,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.2 | 2.0 | 18.2 |
| Herbert Jones | 99% | 22.4<br><sub>-,-,15,29,24</sub> | 6.3<br><sub>-,-,3,3,8</sub> |  | 2.6<br><sub>-,-,3,3,3</sub> |  | 1.8<br><sub>-,-,1,1,1</sub> |  | 0.8<br><sub>-,-,1,1,1</sub> |  | 1.2 | 0.3 | 1.1 | 10.6 |
| Derik Queen | 99% | 20.8<br><sub>19,20,15,24,28</sub> | 10.3<br><sub>7,12,7,14,14</sub> |  | 6.4<br><sub>4,10,4,5,10</sub> |  | 2.1<br><sub>3,1,2,1,5</sub> |  | 0.4<br><sub>1,0,0,0,0</sub> |  | 0.9 | 0.8 | 2.1 | 18.8 |
| Yves Missi | 98% | 17.6<br><sub>-,17,13,20,19</sub> | 5.1<br><sub>-,2,2,7,8</sub> | 4.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>-,9,5,5,10</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 0.9<br><sub>-,1,0,0,2</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.9 | 0.8 | 12.0 |
| Bryce McGowens | 71% | 16.1<br><sub>34,31,15,-,23</sub> | 6.3<br><sub>18,22,10,-,13</sub> |  | 1.8<br><sub>2,6,1,-,2</sub> |  | 1.0<br><sub>2,3,0,-,3</sub> |  | 0.6<br><sub>4,3,2,-,2</sub> |  | 0.8 | 0.2 | 0.6 | 9.1 |
| Trendon Watford | 93% | 13.3<br><sub>22,18,18,14,11</sub> | 4.4<br><sub>7,2,3,4,5</sub> |  | 2.5<br><sub>6,4,5,0,3</sub> |  | 1.1<br><sub>2,1,2,0,1</sub> |  | 0.2<br><sub>1,0,0,0,1</sub> |  | 0.4 | 0.3 | 0.9 | 8.1 |
| DeAndre Jordan | 26% | 8.4<br><sub>26,-,-,-,-</sub> | 2.3<br><sub>3,-,-,-,-</sub> |  | 3.4<br><sub>11,-,-,-,-</sub> |  | 0.5<br><sub>1,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 6.2 |
| Terance Mann | 48% | 7.8<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.0 |
| Jaron Pierre Jr. | 58% | 7.7<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.9 |
| AJ Johnson | 35% | 6.1<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.4 |
| Malik Dia | 48% | 5.9<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.9 |
| Julian Reese | 52% | 5.7<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.2 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 37.4<br><sub>37,40,38,39,35</sub> | 29.7<br><sub>27,18,19,26,34</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>8,0,4,5,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 6.7<br><sub>6,4,4,6,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>3,3,2,2,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.5 | 4.0 | 40.9 |
| Walker Kessler | 99% | 33.3<br><sub>35,32,32,33,35</sub> | 14.8<br><sub>11,10,11,6,12</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 13.4<br><sub>16,12,10,11,12</sub> | 11.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>2,1,0,6,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.0 | 2.4 | 2.0 | 30.6 |
| Quentin Grimes | 99% | 32.9<br><sub>24,22,32,21,39</sub> | 17.1<br><sub>7,6,14,14,24</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>1,1,2,1,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>0,4,4,2,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>1,1,2,2,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.4 | 2.2 | 24.7 |
| Jake LaRavia | 99% | 25.7<br><sub>26,25,19,21,24</sub> | 7.2<br><sub>5,5,2,11,2</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>6,7,4,2,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>2,2,2,1,3</sub> |  | 0.7<br><sub>1,1,0,2,0</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 1.3 | 0.6 | 1.1 | 14.1 |
| Matisse Thybulle | 99% | 24.7<br><sub>23,22,11,25,26</sub> | 8.2<br><sub>3,14,2,3,10</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>2,4,1,3,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>0,0,0,2,3</sub> |  | 1.3<br><sub>1,2,0,1,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 2.2 | 0.8 | 1.2 | 12.6 |
| Ziaire Williams | 99% | 22.4<br><sub>20,17,25,26,21</sub> | 9.9<br><sub>5,7,20,17,5</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>4,5,4,3,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>0,0,1,2,0</sub> |  | 1.4<br><sub>1,1,5,5,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.3 | 1.1 | 14.3 |
| Collin Sexton | 99% | 20.0<br><sub>15,10,12,11,20</sub> | 13.7<br><sub>6,2,9,7,16</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>2,2,3,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.7<br><sub>1,0,2,0,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>0,0,0,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.8 | 0.2 | 1.9 | 18.6 |
| Sandro Mamukelashvili | 99% | 19.4<br><sub>16,28,17,14,17</sub> | 9.4<br><sub>1,17,7,6,10</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>2,6,2,6,1</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>2,2,1,0,0</sub> |  | 1.2<br><sub>0,5,1,1,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.7 | 0.5 | 0.8 | 15.4 |
| Jarred Vanderbilt | 76% | 11.8<br><sub>9,8,9,9,-</sub> | 2.8<br><sub>0,0,0,0,-</sub> |  | 3.4<br><sub>1,3,3,0,-</sub> |  | 1.0<br><sub>0,0,0,1,-</sub> |  | 0.1<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.2 | 0.5 | 7.2 |
| Carson Cooper | 48% | 11.6<br><sub>-,-,-,-,13</sub> | 3.7<br><sub>-,-,-,-,4</sub> |  | 3.7<br><sub>-,-,-,-,4</sub> |  | 2.0<br><sub>-,-,-,-,4</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.3 | 0.7 | 9.4 |
| Kevon Looney | 16% | 8.7<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 3.3<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.3 | 6.0 |
| Arthur Kaluma | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 6.0 |
| Cameron Carr | 38% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.2 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Adou Thiero | 63% | 8.5<br><sub>-,-,6,4,9</sub> | 2.5<br><sub>-,-,0,0,2</sub> |  | 2.0<br><sub>-,-,0,1,2</sub> |  | 0.7<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.3 | 0.5 | 5.1 |
| Jaden Hardy | 23% | 7.5<br><sub>-,-,-,-,-</sub> | 4.3<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.6 |
| Chris Manon | 52% | 6.0<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 3.4 |
| Bronny James | 36% | 5.8<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 2.7 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-14/`._
