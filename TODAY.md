# NBA model · Mon 14 Dec 2026 (US date)

Updated **Tue 15 Dec, 02:25 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-14/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

2 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| TOR @ CHA | player minutes | Allen Graves projected 16 min; he's averaged 27 in his last 10 | minutes 16 vs 19 this season |
| MIN @ UTA | player points | Ayo Dosunmu projected 22.4 pts vs DraftKings line 16.5 | minutes 36 vs 33 this season; scoring 0.62/min vs 0.56 this season, 0.54 last season; teammates out: DiVincenzo, Edwards (~64 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant PTS over 34.5 (35+) | NYK @ HOU | draftkings | 24.00 | 21.19 | 13.56 | 7.4% | 3.9% | 4.7% | +13.2% | +76.9% | 0.1% |
| Devin Booker AST over 9.5 (10+) | ATL @ PHX | draftkings | 15.00 | 13.26 | 8.48 | 11.8% | 6.2% | 7.5% | +13.1% | +76.9% | 0.2% |
| Desmond Bane PTS over 34.5 (35+) | PHI @ ORL | draftkings | 18.60 | 16.58 | 10.75 | 9.3% | 5.0% | 6.0% | +12.2% | +73.0% | 0.2% |
| Devin Booker PTS over 44.5 (45+) | ATL @ PHX | draftkings | 31.00 | 27.86 | 18.36 | 5.5% | 3.0% | 3.6% | +11.3% | +68.9% | 0.1% |
| Bam Adebayo PRA over 49.5 (50+) | MIA @ CHI | draftkings | 20.80 | 18.83 | 12.56 | 8.0% | 4.5% | 5.3% | +10.5% | +65.6% | 0.1% |
| Devin Booker PTS over 39.5 (40+) | ATL @ PHX | draftkings | 15.60 | 14.12 | 9.43 | 10.6% | 6.0% | 7.1% | +10.5% | +65.5% | 0.2% |
| Bam Adebayo PRA over 44.5 (45+) | MIA @ CHI | draftkings | 10.20 | 9.31 | 6.31 | 15.8% | 9.2% | 10.7% | +9.6% | +61.7% | 0.3% |
| Kevin Durant PTS over 29.5 (30+) | NYK @ HOU | draftkings | 10.00 | 9.14 | 6.21 | 16.1% | 9.3% | 10.9% | +9.4% | +61.1% | 0.3% |
| Anthony Davis AST over 5.5 (6+) | WAS @ BOS | draftkings | 12.80 | 11.74 | 8.03 | 12.5% | 7.3% | 8.5% | +9.0% | +59.5% | 0.2% |
| Giannis Antetokounmpo PTS over 49.5 (50+) | MIA @ CHI | draftkings | 28.00 | 25.77 | 17.76 | 5.6% | 3.3% | 3.9% | +8.6% | +57.7% | 0.1% |
| Giannis Antetokounmpo PA over 54.5 (55+) | MIA @ CHI | draftkings | 22.00 | 20.28 | 13.98 | 7.1% | 4.2% | 4.9% | +8.5% | +57.4% | 0.1% |
| Kevin Durant PR over 39.5 (40+) | NYK @ HOU | draftkings | 17.60 | 16.26 | 11.25 | 8.9% | 5.3% | 6.2% | +8.3% | +56.4% | 0.1% |
| Cooper Flagg PTS over 44.5 (45+) | MIL @ DAL | draftkings | 19.00 | 17.57 | 12.20 | 8.2% | 4.9% | 5.7% | +8.2% | +55.7% | 0.1% |
| Desmond Bane PTS over 29.5 (30+) | PHI @ ORL | draftkings | 8.20 | 7.59 | 5.28 | 18.9% | 11.4% | 13.2% | +8.1% | +55.4% | 0.3% |
| Devin Booker AST over 7.5 (8+) | ATL @ PHX | draftkings | 5.34 | 4.95 | 3.46 | 28.9% | 17.5% | 20.2% | +7.8% | +54.2% | 0.4% |
| WAS to win | WAS @ BOS | unibet | 4.80 | 4.46 | 3.80 | 26.3% | 22.4% | 22.4% | +7.7% | +26.4% | 0.5% |
| Giannis Antetokounmpo PTS over 44.5 (45+) | MIA @ CHI | draftkings | 14.80 | 13.76 | 9.64 | 10.4% | 6.3% | 7.3% | +7.6% | +53.4% | 0.1% |
| Bam Adebayo REB over 15.5 (16+) | MIA @ CHI | draftkings | 18.40 | 17.12 | 12.07 | 8.3% | 5.1% | 5.8% | +7.4% | +52.5% | 0.1% |
| Jusuf Nurkic PR over 24.5 (25+) | MIN @ UTA | draftkings | 9.00 | 8.38 | 5.91 | 16.9% | 10.4% | 11.9% | +7.4% | +52.4% | 0.2% |
| Anthony Davis PRA over 54.5 (55+) | WAS @ BOS | draftkings | 18.00 | 16.78 | 11.84 | 8.4% | 5.2% | 6.0% | +7.3% | +52.0% | 0.1% |
| Wendell Carter Jr. AST over 3.5 (4+) | PHI @ ORL | draftkings | 6.86 | 6.43 | 4.58 | 21.8% | 13.6% | 15.6% | +6.7% | +49.7% | 0.3% |
| Trae Young AST over 13.5 (14+) | WAS @ BOS | draftkings | 12.40 | 11.63 | 8.32 | 12.0% | 7.5% | 8.6% | +6.6% | +49.1% | 0.1% |
| Giannis Antetokounmpo PA over 49.5 (50+) | MIA @ CHI | draftkings | 11.80 | 11.07 | 7.92 | 12.6% | 7.9% | 9.0% | +6.6% | +48.9% | 0.1% |
| Bam Adebayo REB over 13.5 (14+) | MIA @ CHI | draftkings | 8.60 | 8.08 | 5.79 | 17.3% | 10.9% | 12.4% | +6.5% | +48.6% | 0.2% |
| Joel Embiid PRA over 49.5 (50+) | PHI @ ORL | draftkings | 14.00 | 13.18 | 9.47 | 10.6% | 6.7% | 7.6% | +6.3% | +47.9% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Immanuel Quickley PTS under 16.5 | TOR @ CHA | draftkings | 1.96 | Collin Murray-Boyles | 69.0% | 76.4% | +5.9% |
| Immanuel Quickley PR under 20.5 | TOR @ CHA | draftkings | 1.93 | Collin Murray-Boyles | 69.0% | 77.1% | +5.6% |
| Immanuel Quickley PRA under 28.5 | TOR @ CHA | draftkings | 1.82 | Collin Murray-Boyles | 72.2% | 80.7% | +5.2% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Marcus Smart 3PM under 1.5 | NYK @ HOU | draftkings | 1.84 | 1.73 | 1.24 | 80.3% | 50.8% | 57.8% | +6.3% | +47.8% | 1.9% |
| Marcus Smart AST under 3.5 | NYK @ HOU | draftkings | 1.91 | 1.81 | 1.33 | 75.0% | 48.9% | 55.1% | +5.2% | +43.2% | 1.4% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| TOR @ CHA | Tue 15 Dec 11:00 | 110.2–110.9 | TOR 48% | 2.08 / 1.93 | CHA -1.5 | 220.5 | CHA +1.5 covers 55%; o212.5 68% |
| BKN @ DET | Tue 15 Dec 11:00 | 105.2–111.3 | BKN 33% | 3.02 / 1.49 | DET -6.5 | 216.5 | DET -8.5 covers 43%; o213.5 56% |
| PHI @ ORL | Tue 15 Dec 11:00 | 108.2–110.4 | PHI 44% | 2.27 / 1.79 | ORL -2.5 | 218.5 | ORL +1.5 covers 59%; o210.5 66% |
| WAS @ BOS | Tue 15 Dec 11:30 | 104.4–111.6 | WAS 30% | 3.31 / 1.43 | BOS -7.5 | 215.5 | BOS -9.5 covers 43%; o214.5 53% |
| MIA @ CHI | Tue 15 Dec 12:00 | 121.9–116.9 | MIA 64% | 1.57 / 2.75 | CHI +4.5 | 238.5 | CHI +8.5 covers 60%; o235.5 56% |
| MIL @ DAL | Tue 15 Dec 12:00 | 110.6–118.1 | MIL 30% | 3.35 / 1.43 | DAL -7.5 | 228.5 | DAL -7.5 covers 50%; o231.5 44% |
| GSW @ MEM | Tue 15 Dec 12:00 | 109.8–112.1 | GSW 44% | 2.29 / 1.77 | MEM -2.5 | 221.5 | MEM +1.5 covers 59%; o223.5 46% |
| NYK @ HOU | Tue 15 Dec 12:30 | 107.8–109.8 | NYK 44% | 2.26 / 1.80 | HOU -2.5 | 217.5 | HOU -4.5 covers 44%; o212.5 60% |
| ATL @ PHX | Tue 15 Dec 13:00 | 114.2–113.9 | ATL 51% | 1.95 / 2.05 | PHX +0.5 | 227.5 | PHX -1.5 covers 46%; o223.5 60% |
| MIN @ UTA | Tue 15 Dec 13:00 | 117.5–114.3 | MIN 59% | 1.69 / 2.44 | UTA +3.5 | 231.5 | UTA +4.5 covers 53%; o225.5 63% |
| NOP @ LAL | Tue 15 Dec 14:00 | 110.4–119.1 | NOP 27% | 3.67 / 1.38 | LAL -8.5 | 229.5 | LAL -7.5 covers 54%; o228.5 52% |

### TOR @ CHA
Out: PJ Hall (CHA), Kon Knueppel (CHA), Liam McNeeley (CHA), Hannes Steinbach (CHA), Trayce Jackson-Davis (TOR)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.2–110.9 | TOR 48% | 2.08 / 1.93 | CHA -1.5 | 220.5 | CHA +1.5 covers 55%; o212.5 68% |
| Expected (weighted by chance each plays) | 110.6–110.6 | TOR 50% | 1.99 / 2.01 | CHA +0.5 | 221.5 | CHA +1.5 covers 53%; o212.5 68% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Collin Murray-Boyles (TOR) | Day-To-Day | 70% | 19.6 | 8.2 | 4.0 | 1.4 | 0.3 | 1.0 | 0.8 | 1.2 | 13.6 | small |

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scottie Barnes | 88% | 34.7<br><sub>38,-,39,38,35</sub> | 23.2<br><sub>39,-,54,27,24</sub> | 25.5 · –<br><sub>o 45% · u 55%</sub> | 6.6<br><sub>4,-,7,6,14</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>9,-,7,11,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 0.9<br><sub>2,-,1,0,0</sub> |  | 1.5 | 1.1 | 2.6 | 35.6 |
| RJ Barrett | 99% | 32.0<br><sub>-,-,-,23,29</sub> | 18.7<br><sub>-,-,-,17,16</sub> |  | 5.3<br><sub>-,-,-,3,2</sub> |  | 3.5<br><sub>-,-,-,3,5</sub> |  | 1.6<br><sub>-,-,-,2,2</sub> |  | 0.8 | 0.4 | 1.9 | 27.6 |
| Immanuel Quickley | 98% | 31.0<br><sub>33,-,32,35,33</sub> | 14.1<br><sub>15,-,8,16,12</sub> | 16.5 · –<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>3,-,4,7,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.4<br><sub>9,-,10,11,11</sub> | 7.5<br><sub>o 40% · u 60%</sub> | 2.1<br><sub>3,-,1,3,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.1 | 1.3 | 24.1 |
| Ja'Kobe Walter | 99% | 28.6<br><sub>34,20,30,33,36</sub> | 9.7<br><sub>12,8,5,5,21</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>2,2,4,3,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>1,0,1,3,1</sub> |  | 1.6<br><sub>1,1,1,1,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.2 | 0.8 | 14.4 |
| Jakob Poeltl | 98% | 25.8<br><sub>28,30,34,23,33</sub> | 10.1<br><sub>11,16,18,10,14</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 6.8<br><sub>8,10,10,9,13</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>2,5,2,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.9 | 1.3 | 18.7 |
| Kawhi Leonard | 67% | 25.4<br><sub>-,-,-,-,-</sub> | 19.9<br><sub>-,-,-,-,-</sub> |  | 5.3<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.5 | 0.4 | 1.7 | 27.7 |
| Jamal Shead | 99% | 19.4<br><sub>19,37,26,21,20</sub> | 6.5<br><sub>10,23,3,10,9</sub> |  | 1.5<br><sub>0,1,3,2,1</sub> |  | 4.3<br><sub>3,9,8,4,3</sub> |  | 0.7<br><sub>2,2,0,1,1</sub> |  | 0.8 | 0.2 | 1.2 | 12.3 |
| Jamison Battle | 99% | 18.0<br><sub>24,31,25,22,17</sub> | 6.9<br><sub>6,10,14,23,7</sub> |  | 2.5<br><sub>4,7,5,2,4</sub> |  | 0.6<br><sub>0,0,2,0,1</sub> |  | 1.1<br><sub>1,2,3,7,1</sub> |  | 0.4 | 0.1 | 0.5 | 10.0 |
| Allen Graves | 99% | 16.2<br><sub>29,37,20,16,13</sub> | 4.8<br><sub>12,25,0,2,0</sub> |  | 2.8<br><sub>7,8,4,3,3</sub> |  | 0.6<br><sub>0,3,0,1,0</sub> |  | 0.6<br><sub>2,3,0,0,0</sub> |  | 0.6 | 0.2 | 0.5 | 8.3 |
| Alijah Martin | 88% | 12.0<br><sub>-,32,19,5,17</sub> | 4.2<br><sub>-,12,9,5,5</sub> |  | 1.6<br><sub>-,3,1,1,4</sub> |  | 0.7<br><sub>-,3,1,0,1</sub> |  | 0.3<br><sub>-,0,0,1,1</sub> |  | 0.5 | 0.2 | 0.6 | 6.6 |
| Malachi Smith | 52% | 7.3<br><sub>-,16,-,-,-</sub> | 2.4<br><sub>-,10,-,-,-</sub> |  | 1.1<br><sub>-,3,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |
| Kyle Anderson | 36% | 6.9<br><sub>-,10,-,-,-</sub> | 2.1<br><sub>-,2,-,-,-</sub> |  | 1.1<br><sub>-,3,-,-,-</sub> |  | 1.1<br><sub>-,3,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.3 |
| Nate Bittle | 58% | 6.4<br><sub>-,9,-,-,7</sub> | 3.5<br><sub>-,0,-,-,2</sub> |  | 1.0<br><sub>-,0,-,-,1</sub> |  | 0.4<br><sub>-,0,-,-,0</sub> |  | 0.2<br><sub>-,0,-,-,0</sub> |  | 0.2 | 0.2 | 0.5 | 4.9 |
| Jaden Bradley | 38% | 6.1<br><sub>-,13,-,-,-</sub> | 2.3<br><sub>-,3,-,-,-</sub> |  | 0.9<br><sub>-,1,-,-,-</sub> |  | 0.8<br><sub>-,1,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.0 |
| Kevin McCullar Jr. | 16% | 5.7<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.3 |

</details>

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 33.2<br><sub>29,32,40,36,32</sub> | 17.6<br><sub>16,9,24,22,8</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 7.9<br><sub>10,3,14,8,14</sub> | 8.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>4,1,1,2,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 2.2<br><sub>2,1,3,4,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.9 | 0.8 | 2.5 | 27.8 |
| Brandon Miller | 99% | 33.0<br><sub>32,35,29,32,36</sub> | 20.6<br><sub>24,12,18,11,25</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>3,3,4,5,9</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>6,3,2,3,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.9<br><sub>2,2,2,3,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.7 | 2.7 | 28.3 |
| Moussa Diabate | 91% | 30.4<br><sub>30,31,31,36,30</sub> | 10.1<br><sub>7,10,19,15,11</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 9.7<br><sub>7,9,11,9,10</sub> | 10.5<br><sub>o 44% · u 56%</sub> | 2.4<br><sub>6,3,2,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.9 | 1.6 | 22.2 |
| Coby White | 99% | 28.6<br><sub>31,30,31,33,33</sub> | 19.4<br><sub>32,25,20,21,16</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>2,3,2,5,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 4.3<br><sub>2,4,3,9,8</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>7,4,4,4,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.7 | 0.2 | 2.8 | 26.9 |
| Grayson Allen | 98% | 27.8<br><sub>26,27,35,34,27</sub> | 13.5<br><sub>11,10,13,15,10</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>3,9,4,2,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.8<br><sub>3,3,3,3,1</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 2.3<br><sub>3,2,2,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.3 | 1.9 | 19.6 |
| Dennis Schroder | 80% | 19.6<br><sub>-,-,16,15,21</sub> | 7.3<br><sub>-,-,8,1,12</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>-,-,2,0,1</sub> |  | 2.9<br><sub>-,-,1,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.6<br><sub>-,-,1,0,2</sub> |  | 0.6 | 0.2 | 1.7 | 12.2 |
| Grant Williams | 96% | 19.4<br><sub>23,23,19,19,19</sub> | 7.0<br><sub>9,13,0,11,2</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>4,4,4,0,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.2<br><sub>0,1,1,0,4</sub> |  | 1.0<br><sub>1,3,0,3,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.5 | 0.4 | 0.9 | 11.4 |
| Christian Anderson | 98% | 15.7<br><sub>23,22,9,7,21</sub> | 6.3<br><sub>7,4,3,2,10</sub> |  | 1.7<br><sub>3,5,0,0,4</sub> |  | 2.1<br><sub>6,3,0,0,1</sub> |  | 0.9<br><sub>1,0,1,0,2</sub> |  | 0.4 | 0.2 | 1.1 | 10.1 |
| Ryan Kalkbrenner | 99% | 14.8<br><sub>18,16,11,13,13</sub> | 4.0<br><sub>6,4,0,2,2</sub> |  | 4.0<br><sub>5,4,2,5,2</sub> |  | 0.8<br><sub>3,2,2,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.9 | 0.6 | 8.7 |
| Sion James | 99% | 14.4<br><sub>17,13,13,15,8</sub> | 3.6<br><sub>1,6,4,3,0</sub> |  | 2.2<br><sub>2,6,2,4,1</sub> |  | 1.3<br><sub>0,1,0,0,1</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.4 | 0.1 | 0.6 | 7.1 |
| Royce O'Neale | 48% | 13.6<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 6.7 |
| Tidjane Salaun | 58% | 7.9<br><sub>11,11,5,-,-</sub> | 2.8<br><sub>2,6,2,-,-</sub> |  | 1.9<br><sub>6,1,2,-,-</sub> |  | 0.3<br><sub>0,1,0,-,-</sub> |  | 0.2<br><sub>0,1,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.9 |

</details>


### BKN @ DET
Out: Cade Cunningham (DET), Jalen Duren (DET), Taurean Prince (DET), Grant Nelson (BKN), Nolan Traore (BKN), Moritz Wagner (BKN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 105.2–111.3 | BKN 33% | 3.02 / 1.49 | DET -6.5 | 216.5 | DET -8.5 covers 43%; o213.5 56% |
| Expected (weighted by chance each plays) | 105.4–112.6 | BKN 30% | 3.32 / 1.43 | DET -7.5 | 217.5 | DET -8.5 covers 46%; o213.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Paul Reed (DET) | Day-To-Day | 70% | 19.7 | 10.3 | 5.5 | 1.9 | 0.2 | 1.1 | 1.0 | 1.2 | 17.7 | small |
| Javonte Green (DET) | Day-To-Day | 70% | 15.6 | 6.0 | 2.5 | 0.6 | 0.8 | 1.0 | 0.3 | 0.5 | 9.0 | small |

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 32.8<br><sub>35,37,31,42,32</sub> | 19.8<br><sub>20,18,24,32,26</sub> | 21.5 · –<br><sub>o 45% · u 55%</sub> | 6.0<br><sub>6,5,8,6,8</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 4.1<br><sub>4,7,4,4,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>4,0,2,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.2 | 3.4 | 29.9 |
| Trey Murphy III | 99% | 31.8<br><sub>-,-,-,34,34</sub> | 16.1<br><sub>-,-,-,22,12</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>-,-,-,5,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>-,-,-,2,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>-,-,-,5,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4 | 0.4 | 1.8 | 23.3 |
| Mikel Brown Jr. | 99% | 26.9<br><sub>31,29,29,34,30</sub> | 13.4<br><sub>9,24,12,29,18</sub> | 15.5 · –<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>2,6,1,1,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>6,3,3,5,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>1,5,2,5,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.7 | 0.2 | 2.4 | 19.3 |
| Day'Ron Sharpe | 99% | 25.8<br><sub>28,28,28,34,27</sub> | 9.5<br><sub>15,8,4,2,13</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 8.3<br><sub>6,3,9,13,9</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>0,8,5,3,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.3<br><sub>0,0,0,0,1</sub> |  | 1.3 | 0.9 | 2.0 | 21.2 |
| Danny Wolf | 97% | 25.3<br><sub>25,27,26,33,32</sub> | 9.7<br><sub>3,11,22,21,8</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 5.9<br><sub>6,11,10,12,6</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>2,1,4,5,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>1,2,6,6,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.6 | 0.6 | 1.6 | 17.9 |
| Noah Clowney | 99% | 24.1<br><sub>21,27,27,31,28</sub> | 8.8<br><sub>15,12,9,9,9</sub> |  | 3.8<br><sub>2,6,4,3,3</sub> |  | 1.3<br><sub>2,2,1,1,2</sub> |  | 1.2<br><sub>4,2,0,2,2</sub> |  | 0.6 | 0.7 | 1.1 | 13.9 |
| Egor Demin | 99% | 19.8<br><sub>20,18,20,17,17</sub> | 8.4<br><sub>9,3,6,5,10</sub> |  | 2.1<br><sub>2,1,3,0,0</sub> |  | 2.5<br><sub>3,6,3,2,4</sub> |  | 1.2<br><sub>1,1,0,0,2</sub> |  | 0.7 | 0.2 | 1.8 | 13.0 |
| Jordan Poole | 97% | 16.7<br><sub>-,-,-,17,8</sub> | 8.8<br><sub>-,-,-,8,3</sub> |  | 1.5<br><sub>-,-,-,3,1</sub> |  | 2.1<br><sub>-,-,-,3,2</sub> |  | 1.1<br><sub>-,-,-,1,1</sub> |  | 0.6 | 0.2 | 1.2 | 12.4 |
| Keon Ellis | 98% | 15.2<br><sub>21,24,18,16,10</sub> | 3.8<br><sub>4,8,9,0,0</sub> |  | 1.5<br><sub>1,4,0,4,1</sub> |  | 0.9<br><sub>1,2,0,1,0</sub> |  | 0.5<br><sub>1,2,1,0,0</sub> |  | 0.7 | 0.3 | 0.5 | 6.3 |
| Chaney Johnson | 58% | 10.8<br><sub>-,-,-,-,9</sub> | 3.2<br><sub>-,-,-,-,3</sub> |  | 1.8<br><sub>-,-,-,-,1</sub> |  | 0.6<br><sub>-,-,-,-,1</sub> |  | 0.2<br><sub>-,-,-,-,1</sub> |  | 0.3 | 0.3 | 0.6 | 5.6 |
| Ben Saraf | 48% | 8.8<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 1.1 | 5.5 |
| Josh Minott | 52% | 8.2<br><sub>-,-,5,-,8</sub> | 3.7<br><sub>-,-,0,-,3</sub> |  | 1.4<br><sub>-,-,1,-,0</sub> |  | 0.4<br><sub>-,-,1,-,0</sub> |  | 0.4<br><sub>-,-,0,-,1</sub> |  | 0.5 | 0.2 | 0.4 | 5.5 |
| Drake Powell | 52% | 8.0<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 3.5 |
| Tyler Bilodeau | 76% | 7.0<br><sub>-,-,5,1,5</sub> | 3.3<br><sub>-,-,3,0,0</sub> |  | 1.4<br><sub>-,-,2,0,2</sub> |  | 0.5<br><sub>-,-,0,0,0</sub> |  | 0.3<br><sub>-,-,1,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 5.3 |
| Joshua Jefferson | 52% | 6.1<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 1.0 |

</details>

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 32.9<br><sub>33,35,37,28,33</sub> | 16.5<br><sub>4,24,22,20,23</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>4,3,2,1,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 5.5<br><sub>2,4,3,6,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>0,2,4,4,5</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.2 | 2.3 | 25.6 |
| Ausar Thompson | 99% | 31.1<br><sub>29,33,35,29,30</sub> | 12.4<br><sub>10,11,18,12,9</sub> | 12.5 · –<br><sub>o 44% · u 56%</sub> | 7.7<br><sub>3,4,13,11,8</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 6.0<br><sub>6,6,10,7,2</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.9 | 1.4 | 2.0 | 26.0 |
| Isaiah Joe | 98% | 30.4<br><sub>31,36,32,31,32</sub> | 16.0<br><sub>18,15,21,12,5</sub> | 17.5 · –<br><sub>o 44% · u 56%</sub> | 3.0<br><sub>8,0,1,5,3</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 3.2<br><sub>10,1,0,8,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.1<br><sub>4,4,5,2,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.3 | 1.3 | 22.2 |
| Duncan Robinson | 99% | 30.4<br><sub>21,27,30,30,32</sub> | 16.1<br><sub>6,12,10,15,18</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>2,1,1,2,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>2,1,3,2,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.9<br><sub>2,1,1,3,3</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.2 | 1.2 | 21.1 |
| Kevin Huerter | 99% | 30.2<br><sub>-,26,31,31,25</sub> | 12.6<br><sub>-,6,9,9,10</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>-,8,4,7,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.9<br><sub>-,5,3,3,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>-,0,1,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.6 | 1.7 | 20.3 |
| John Collins | 99% | 29.0<br><sub>30,23,28,24,33</sub> | 15.2<br><sub>33,8,14,18,19</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 5.7<br><sub>4,3,3,4,9</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>1,1,0,1,2</sub> |  | 1.6<br><sub>6,0,2,4,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.9 | 1.6 | 22.2 |
| Ronald Holland II | 99% | 19.6<br><sub>22,13,14,19,19</sub> | 7.9<br><sub>3,6,6,8,5</sub> |  | 3.9<br><sub>2,3,3,1,5</sub> |  | 1.9<br><sub>6,2,1,2,2</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.5 | 1.1 | 13.7 |
| Tolu Smith | 67% | 16.6<br><sub>18,-,4,24,21</sub> | 6.2<br><sub>10,-,1,11,6</sub> |  | 5.4<br><sub>8,-,1,10,8</sub> |  | 1.1<br><sub>1,-,0,0,4</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.9 | 0.9 | 12.7 |
| Ebuka Okorie | 64% | 15.1<br><sub>-,-,-,20,15</sub> | 6.7<br><sub>-,-,-,5,13</sub> |  | 1.6<br><sub>-,-,-,1,1</sub> |  | 1.7<br><sub>-,-,-,2,1</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.1 | 1.1 | 9.9 |
| Elijah Harkless | 58% | 14.2<br><sub>16,14,13,-,-</sub> | 4.9<br><sub>3,6,0,-,-</sub> |  | 1.8<br><sub>3,1,1,-,-</sub> |  | 3.4<br><sub>6,2,2,-,-</sub> |  | 0.4<br><sub>1,1,0,-,-</sub> |  | 0.7 | 0.2 | 1.1 | 10.1 |
| Chaz Lanier | 58% | 12.0<br><sub>20,-,2,4,-</sub> | 4.6<br><sub>11,-,0,0,-</sub> |  | 1.1<br><sub>0,-,0,1,-</sub> |  | 0.6<br><sub>1,-,0,0,-</sub> |  | 0.7<br><sub>3,-,0,0,-</sub> |  | 0.3 | 0.0 | 0.1 | 6.2 |
| Ugonna Onyenso | 2% | 8.8 | 3.8 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.2 | 0.1 | 0.5 | 6.3 |
| Isaac Jones | 23% | 5.9<br><sub>-,-,-,-,-</sub> | 6.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.3 | 8.6 |

</details>


### PHI @ ORL
Out: Paolo Banchero (ORL), Jonathan Isaac (ORL), Noah Penda (ORL), Franz Wagner (ORL), Jaylen Brown (PHI), Ariel Hukporti (PHI), Dean Wade (PHI)

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 96% | 36.3<br><sub>38,33,40,33,34</sub> | 23.4<br><sub>29,26,15,19,29</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>2,11,4,4,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 5.0<br><sub>4,7,4,4,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>2,1,0,0,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.4 | 0.5 | 2.3 | 31.9 |
| VJ Edgecombe | 99% | 35.3<br><sub>34,32,36,30,38</sub> | 13.4<br><sub>11,26,15,7,9</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>6,3,6,3,5</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>6,4,6,3,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.7<br><sub>1,5,2,1,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.5 | 0.5 | 1.5 | 23.1 |
| LeBron James | 99% | 34.3<br><sub>38,-,36,32,33</sub> | 18.6<br><sub>20,-,28,12,16</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>7,-,4,8,4</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>7,-,4,4,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>2,-,5,1,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.6 | 2.7 | 30.8 |
| Joel Embiid | 99% | 33.5<br><sub>35,-,35,27,35</sub> | 22.4<br><sub>14,-,24,14,14</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 8.5<br><sub>11,-,7,8,11</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>9,-,9,2,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 0.9<br><sub>0,-,2,0,0</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 1.0 | 1.2 | 3.1 | 35.6 |
| Kentavious Caldwell-Pope | 99% | 26.0<br><sub>21,34,24,25,30</sub> | 6.3<br><sub>8,6,4,3,11</sub> | 6.5 · –<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>4,4,0,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>0,0,0,1,2</sub> |  | 0.9<br><sub>1,2,1,1,3</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.9 | 0.3 | 0.8 | 10.3 |
| Anfernee Simons | 99% | 23.5<br><sub>20,23,20,28,24</sub> | 9.7<br><sub>0,13,0,6,9</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>1,0,0,3,2</sub> |  | 1.4<br><sub>1,1,2,1,0</sub> |  | 1.7<br><sub>0,3,0,0,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.5 | 0.1 | 0.8 | 12.9 |
| Dominick Barlow | 74% | 17.8<br><sub>30,-,25,23,14</sub> | 6.0<br><sub>16,-,8,12,6</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>9,-,5,5,2</sub> | 5.5<br><sub>o 38% · u 62%</sub> | 0.8<br><sub>1,-,0,2,1</sub> |  | 0.1<br><sub>0,-,0,0,0</sub> |  | 0.6 | 0.8 | 0.6 | 10.6 |
| Jabari Walker | 98% | 13.0<br><sub>10,24,12,9,7</sub> | 4.3<br><sub>5,6,4,0,0</sub> |  | 3.3<br><sub>3,7,4,2,3</sub> |  | 0.6<br><sub>0,1,0,0,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 8.3 |
| Adem Bona | 98% | 12.2<br><sub>10,27,13,13,8</sub> | 3.0<br><sub>0,14,0,6,2</sub> |  | 3.4<br><sub>4,15,2,3,6</sub> |  | 0.5<br><sub>0,3,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.8 | 0.6 | 6.9 |
| Justin Edwards | 67% | 10.1<br><sub>-,30,-,5,9</sub> | 3.7<br><sub>-,14,-,2,0</sub> |  | 1.2<br><sub>-,4,-,1,0</sub> |  | 0.5<br><sub>-,0,-,0,1</sub> |  | 0.4<br><sub>-,3,-,0,0</sub> |  | 0.4 | 0.1 | 0.3 | 5.4 |
| Labaron Philon Jr. | 76% | 8.0<br><sub>4,15,-,9,3</sub> | 3.2<br><sub>0,6,-,10,2</sub> |  | 1.0<br><sub>0,3,-,1,0</sub> |  | 0.8<br><sub>0,3,-,0,0</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 5.0 |
| Rayan Rupert | 52% | 7.6<br><sub>-,4,-,-,-</sub> | 2.7<br><sub>-,0,-,-,-</sub> |  | 1.5<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.8 |
| Tacko Fall | 67% | 7.2<br><sub>-,14,-,7,5</sub> | 2.1<br><sub>-,8,-,2,2</sub> |  | 1.9<br><sub>-,4,-,3,2</sub> |  | 0.2<br><sub>-,1,-,0,0</sub> |  | 0.0<br><sub>-,0,-,0,0</sub> |  | 0.2 | 0.6 | 0.4 | 4.3 |
| Caleb Love | 52% | 5.9<br><sub>-,3,-,-,-</sub> | 2.7<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,1,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |

</details>

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Desmond Bane | 99% | 36.0<br><sub>34,36,35,34,36</sub> | 22.2<br><sub>27,22,20,19,20</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>6,2,3,2,4</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 3.8<br><sub>2,2,3,2,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>4,7,3,5,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.5 | 2.4 | 30.4 |
| Wendell Carter Jr. | 99% | 33.4<br><sub>38,35,27,31,31</sub> | 13.2<br><sub>11,7,13,18,6</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 9.0<br><sub>10,9,7,11,10</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>2,2,2,0,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9<br><sub>0,0,1,0,0</sub> | 0.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.9 | 1.6 | 24.6 |
| Tristan da Silva | 97% | 31.9<br><sub>29,31,30,28,32</sub> | 14.8<br><sub>9,23,14,5,15</sub> | 12.5 · –<br><sub>o 54% · u 46%</sub> | 4.2<br><sub>4,8,3,1,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>2,1,1,0,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>3,7,4,1,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.7 | 0.3 | 1.2 | 20.9 |
| Anthony Black | 99% | 31.4<br><sub>19,32,30,25,30</sub> | 15.1<br><sub>7,11,8,5,10</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>2,8,8,4,8</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 5.0<br><sub>5,8,3,6,6</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>0,0,0,1,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.3 | 0.7 | 2.6 | 24.9 |
| Jalen Suggs | 99% | 28.8<br><sub>33,23,27,21,27</sub> | 13.9<br><sub>11,4,13,3,22</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>8,3,5,6,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.9<br><sub>6,4,1,3,4</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>3,1,1,1,5</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.4 | 0.6 | 2.9 | 23.4 |
| Goga Bitadze | 98% | 24.2<br><sub>25,18,29,26,28</sub> | 7.3<br><sub>4,5,8,6,6</sub> | 8.5 · –<br><sub>o 43% · u 57%</sub> | 8.0<br><sub>9,1,9,9,11</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>2,0,1,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.6 | 1.2 | 17.1 |
| Kevin Porter Jr. | 80% | 19.6<br><sub>-,13,14,22,17</sub> | 11.2<br><sub>-,0,5,24,14</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>-,5,4,5,1</sub> |  | 3.9<br><sub>-,3,2,3,2</sub> |  | 0.6<br><sub>-,0,0,3,0</sub> | 1.5<br><sub>o 29% · u 71%</sub> | 1.1 | 0.3 | 1.9 | 18.6 |
| Nikola Vucevic | 88% | 13.6<br><sub>19,15,8,10,11</sub> | 5.3<br><sub>3,6,0,0,0</sub> |  | 3.9<br><sub>5,1,2,3,5</sub> |  | 1.4<br><sub>1,0,0,0,1</sub> |  | 0.5<br><sub>1,0,0,0,0</sub> |  | 0.2 | 0.3 | 0.6 | 10.7 |
| Jamal Cain | 63% | 11.2<br><sub>-,-,1,-,2</sub> | 4.4<br><sub>-,-,0,-,0</sub> |  | 2.0<br><sub>-,-,0,-,0</sub> |  | 0.5<br><sub>-,-,0,-,0</sub> |  | 0.4<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.2 | 0.5 | 6.9 |
| Jevon Carter | 88% | 11.2<br><sub>6,-,1,6,6</sub> | 4.7<br><sub>5,-,0,0,3</sub> |  | 1.1<br><sub>1,-,0,0,0</sub> |  | 1.2<br><sub>2,-,0,0,1</sub> |  | 0.7<br><sub>1,-,0,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 7.0 |
| Jase Richardson | 58% | 10.2<br><sub>-,-,1,-,2</sub> | 4.0<br><sub>-,-,0,-,4</sub> |  | 1.1<br><sub>-,-,0,-,0</sub> |  | 1.1<br><sub>-,-,0,-,0</sub> |  | 0.3<br><sub>-,-,0,-,0</sub> |  | 0.4 | 0.1 | 0.5 | 6.2 |
| Alex Morales | 52% | 8.3<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.9 |
| Colin Castleton | 48% | 6.7<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.5 | 4.5 |

</details>


### WAS @ BOS
Out: Justin Champagnie (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 104.4–111.6 | WAS 30% | 3.31 / 1.43 | BOS -7.5 | 215.5 | BOS -9.5 covers 43%; o214.5 53% |
| Expected (weighted by chance each plays) | 105.5–114.7 | WAS 26% | 3.80 / 1.36 | BOS -9.5 | 220.5 | BOS -9.5 covers 49%; o214.5 63% |
| if Kyshawn George plays | 104.9–111.7 | WAS 31% | 3.20 / 1.46 | BOS -6.5 | 216.5 | BOS -9.5 covers 42%; o214.5 54% |
| if Payton Pritchard plays | 105.4–113.4 | WAS 28% | 3.53 / 1.40 | BOS -7.5 | 218.5 | BOS -9.5 covers 45%; o214.5 59% |
| if Neemias Queta plays | 104.5–112.4 | WAS 28% | 3.51 / 1.40 | BOS -7.5 | 216.5 | BOS -9.5 covers 45%; o214.5 55% |
| if Paul George plays | 105.3–113.6 | WAS 28% | 3.63 / 1.38 | BOS -8.5 | 218.5 | BOS -9.5 covers 46%; o214.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kyshawn George (WAS) | Questionable | 55% | 34.4 | 15.5 | 5.2 | 4.3 | 2.3 | 0.9 | 0.9 | 2.6 | 25.0 | full tables below |
| Payton Pritchard (BOS) | Day-To-Day | 70% | 30.9 | 17.0 | 3.5 | 5.1 | 2.4 | 0.7 | 0.1 | 1.3 | 25.6 | full tables below |
| Neemias Queta (BOS) | Day-To-Day | 70% | 25.8 | 12.6 | 9.3 | 2.4 | 0.3 | 0.6 | 1.1 | 1.6 | 24.2 | full tables below |
| Paul George (BOS) | Day-To-Day | 70% | 33.3 | 20.6 | 5.8 | 4.3 | 3.1 | 1.8 | 0.4 | 2.2 | 30.7 | full tables below |

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa | 99% | 37.5<br><sub>33,35,35,35,35</sub> | 17.9<br><sub>17,25,22,16,12</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 8.2<br><sub>6,14,8,10,10</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>4,3,2,2,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>2,1,2,0,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.5 | 2.9 | 29.4 |
| Anthony Davis | 99% | 37.3<br><sub>38,37,40,33,32</sub> | 24.3<br><sub>20,19,37,15,12</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 11.7<br><sub>10,14,16,14,11</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>7,4,4,7,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.6<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.5 | 2.7 | 39.4 |
| Trae Young | 99% | 35.3<br><sub>31,30,35,33,34</sub> | 17.7<br><sub>26,12,15,26,16</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>2,2,2,5,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 9.2<br><sub>7,10,12,12,4</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>5,3,2,5,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.3 | 2.8 | 29.6 |
| Alex Sarr | 99% | 27.9<br><sub>21,29,19,29,27</sub> | 10.7<br><sub>9,4,2,6,13</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 6.3<br><sub>5,6,5,5,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>0,2,2,2,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>1,1,0,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.6 | 1.2 | 1.4 | 19.1 |
| Bilal Coulibaly | 99% | 26.2<br><sub>26,19,24,23,22</sub> | 8.7<br><sub>0,0,7,5,7</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>3,1,3,2,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>1,2,0,1,0</sub> |  | 1.0<br><sub>0,0,1,1,1</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.7 | 1.1 | 14.1 |
| Khris Middleton | 91% | 20.3<br><sub>16,3,12,16,21</sub> | 6.0<br><sub>6,0,3,5,2</sub> |  | 3.1<br><sub>1,1,2,3,6</sub> |  | 1.8<br><sub>0,1,0,2,3</sub> |  | 0.7<br><sub>2,0,1,0,0</sub> |  | 0.5 | 0.1 | 1.3 | 10.9 |
| Tre Johnson | 98% | 19.2<br><sub>15,24,15,20,15</sub> | 7.6<br><sub>6,22,0,11,10</sub> |  | 1.9<br><sub>1,1,1,1,1</sub> |  | 1.0<br><sub>0,1,0,0,1</sub> |  | 1.2<br><sub>1,6,0,3,2</sub> |  | 0.4 | 0.1 | 0.8 | 10.5 |
| Will Riley | 97% | 18.5<br><sub>16,21,22,15,20</sub> | 7.0<br><sub>2,7,10,5,6</sub> |  | 2.2<br><sub>2,2,2,2,1</sub> |  | 1.3<br><sub>0,2,2,1,0</sub> |  | 0.8<br><sub>0,1,1,1,2</sub> |  | 0.5 | 0.2 | 0.9 | 10.5 |
| Bub Carrington | 43% | 13.4<br><sub>-,-,-,-,-</sub> | 4.3<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.8 | 7.6 |
| Deandre Ayton | 64% | 13.2<br><sub>10,10,-,-,-</sub> | 3.9<br><sub>4,4,-,-,-</sub> |  | 3.8<br><sub>2,2,-,-,-</sub> |  | 0.5<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 8.1 |
| Anthony Gill | 35% | 10.0<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.6 |
| John Ukomadu | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Felix Okpara | 52% | 8.3<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 5.2 |
| Tre Mann | 48% | 8.0<br><sub>-,2,-,-,-</sub> | 2.7<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.6 |

</details>

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 35.8<br><sub>38,37,37,41,38</sub> | 31.3<br><sub>17,27,33,14,36</sub> |  | 8.7<br><sub>11,6,10,18,6</sub> |  | 7.4<br><sub>7,6,3,7,11</sub> |  | 3.5<br><sub>0,4,7,0,5</sub> |  | 1.2 | 0.6 | 3.4 | 47.3 |
| Derrick White | 96% | 33.3<br><sub>28,34,32,36,36</sub> | 17.4<br><sub>18,12,16,19,22</sub> | 17.5 · –<br><sub>o 43% · u 57%</sub> | 4.0<br><sub>2,6,1,4,0</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 5.6<br><sub>4,8,5,2,4</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>4,2,2,4,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.8 | 1.5 | 27.0 |
| Baylor Scheierman | 99% | 29.6<br><sub>16,16,19,28,30</sub> | 11.2<br><sub>2,4,2,14,12</sub> |  | 6.2<br><sub>3,5,2,10,5</sub> |  | 2.8<br><sub>0,3,2,2,3</sub> |  | 1.8<br><sub>0,0,0,4,4</sub> |  | 1.2 | 0.1 | 1.3 | 20.2 |
| Sam Hauser | 99% | 28.0<br><sub>19,15,13,13,30</sub> | 11.5<br><sub>9,2,3,2,16</sub> |  | 4.4<br><sub>1,2,2,3,3</sub> |  | 1.8<br><sub>1,0,1,0,3</sub> |  | 2.4<br><sub>3,0,1,0,4</sub> |  | 0.7 | 0.3 | 0.4 | 17.6 |
| Mitchell Robinson | 99% | 27.6<br><sub>18,22,21,26,28</sub> | 8.5<br><sub>2,4,7,6,7</sub> |  | 10.9<br><sub>5,5,15,6,7</sub> |  | 1.1<br><sub>1,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.3 | 1.1 | 20.4 |
| Hugo Gonzalez | 84% | 21.5<br><sub>10,7,12,-,17</sub> | 7.1<br><sub>3,0,11,-,3</sub> |  | 4.5<br><sub>1,0,1,-,6</sub> |  | 1.1<br><sub>2,0,0,-,0</sub> |  | 0.8<br><sub>1,0,2,-,0</sub> |  | 0.8 | 0.5 | 0.9 | 12.8 |
| Jordan Walsh | 88% | 20.1<br><sub>18,19,13,9,13</sub> | 6.8<br><sub>2,17,2,3,5</sub> |  | 4.2<br><sub>5,5,0,0,3</sub> |  | 0.9<br><sub>0,0,0,1,1</sub> |  | 0.8<br><sub>0,3,0,1,1</sub> |  | 0.8 | 0.4 | 0.4 | 11.9 |
| Luka Garza | 67% | 19.1<br><sub>6,4,-,-,17</sub> | 8.8<br><sub>0,2,-,-,2</sub> |  | 4.4<br><sub>0,0,-,-,3</sub> |  | 1.4<br><sub>0,0,-,-,1</sub> |  | 0.9<br><sub>0,0,-,-,0</sub> |  | 0.5 | 0.5 | 0.8 | 14.6 |
| Mike Conley | 52% | 17.6<br><sub>5,-,-,-,15</sub> | 6.7<br><sub>3,-,-,-,6</sub> |  | 2.1<br><sub>1,-,-,-,1</sub> |  | 3.1<br><sub>1,-,-,-,5</sub> |  | 1.0<br><sub>1,-,-,-,2</sub> |  | 0.9 | 0.2 | 0.7 | 11.8 |
| Ron Harper Jr. | 58% | 16.0<br><sub>-,1,-,-,13</sub> | 6.3<br><sub>-,0,-,-,6</sub> |  | 2.1<br><sub>-,0,-,-,1</sub> |  | 0.8<br><sub>-,0,-,-,0</sub> |  | 0.9<br><sub>-,0,-,-,2</sub> |  | 0.6 | 0.3 | 0.5 | 9.2 |
| Chris Cenac Jr. | 36% | 13.6<br><sub>-,-,-,-,-</sub> | 4.9<br><sub>-,-,-,-,-</sub> |  | 3.8<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.8 | 9.5 |
| Devin Carter | 48% | 13.0<br><sub>-,-,-,-,-</sub> | 6.0<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.2 | 0.9 | 10.2 |
| Dillon Mitchell | 26% | 8.8<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.3 | 1.1 |
| Amari Williams | 48% | 8.8<br><sub>-,-,-,-,3</sub> | 2.6<br><sub>-,-,-,-,0</sub> |  | 2.5<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.5 | 0.4 | 5.7 |

</details>

<details><summary>if Neemias Queta plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 99% | 36.4<br><sub>38,37,37,41,38</sub> | 31.1<br><sub>17,27,33,14,36</sub> |  | 9.0<br><sub>11,6,10,18,6</sub> |  | 7.5<br><sub>7,6,3,7,11</sub> |  | 3.6<br><sub>0,4,7,0,5</sub> |  | 1.2 | 0.6 | 3.2 | 47.5 |
| Derrick White (BOS) | 96% | 33.7<br><sub>28,34,32,36,36</sub> | 17.1<br><sub>18,12,16,19,22</sub> | 17.5 · –<br><sub>o 43% · u 57%</sub> | 3.9<br><sub>2,6,1,4,0</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>4,8,5,2,4</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>4,2,2,4,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.8 | 1.4 | 26.8 |
| Baylor Scheierman (BOS) | 99% | 27.1<br><sub>16,16,19,28,30</sub> | 9.6<br><sub>2,4,2,14,12</sub> |  | 5.6<br><sub>3,5,2,10,5</sub> |  | 2.6<br><sub>0,3,2,2,3</sub> |  | 1.6<br><sub>0,0,0,4,4</sub> |  | 1.1 | 0.1 | 1.1 | 17.9 |
| Sam Hauser (BOS) | 99% | 26.0<br><sub>19,15,13,13,30</sub> | 10.4<br><sub>9,2,3,2,16</sub> |  | 3.9<br><sub>1,2,2,3,3</sub> |  | 1.7<br><sub>1,0,1,0,3</sub> |  | 2.1<br><sub>3,0,1,0,4</sub> |  | 0.6 | 0.3 | 0.5 | 16.0 |
| Neemias Queta (BOS) | 100% | 25.8<br><sub>24,19,27,22,-</sub> | 12.6<br><sub>12,10,8,7,-</sub> | 12.5 · – | 9.3<br><sub>5,6,6,5,-</sub> | 8.5 | 2.4<br><sub>0,2,3,3,-</sub> |  | 0.3<br><sub>0,1,1,1,-</sub> |  | 0.6 | 1.1 | 1.6 | 24.2 |
| Mitchell Robinson (BOS) | 99% | 24.5<br><sub>18,22,21,26,28</sub> | 7.3<br><sub>2,4,7,6,7</sub> |  | 9.8<br><sub>5,5,15,6,7</sub> |  | 1.0<br><sub>1,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.2 | 1.0 | 18.1 |
| Hugo Gonzalez (BOS) | 84% | 19.0<br><sub>10,7,12,-,17</sub> | 5.8<br><sub>3,0,11,-,3</sub> |  | 3.9<br><sub>1,0,1,-,6</sub> |  | 1.1<br><sub>2,0,0,-,0</sub> |  | 0.6<br><sub>1,0,2,-,0</sub> |  | 0.7 | 0.5 | 0.7 | 10.8 |
| Jordan Walsh (BOS) | 88% | 18.1<br><sub>18,19,13,9,13</sub> | 6.0<br><sub>2,17,2,3,5</sub> |  | 3.6<br><sub>5,5,0,0,3</sub> |  | 0.8<br><sub>0,0,0,1,1</sub> |  | 0.7<br><sub>0,3,0,1,1</sub> |  | 0.7 | 0.3 | 0.4 | 10.4 |
| Mike Conley (BOS) | 52% | 15.5<br><sub>5,-,-,-,15</sub> | 5.6<br><sub>3,-,-,-,6</sub> |  | 1.7<br><sub>1,-,-,-,1</sub> |  | 2.8<br><sub>1,-,-,-,5</sub> |  | 0.8<br><sub>1,-,-,-,2</sub> |  | 0.8 | 0.2 | 0.6 | 10.1 |
| Luka Garza (BOS) | 67% | 14.9<br><sub>6,4,-,-,17</sub> | 6.8<br><sub>0,2,-,-,2</sub> |  | 3.5<br><sub>0,0,-,-,3</sub> |  | 1.2<br><sub>0,0,-,-,1</sub> |  | 0.6<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.4 | 0.7 | 11.4 |
| Ron Harper Jr. (BOS) | 58% | 14.0<br><sub>-,1,-,-,13</sub> | 5.2<br><sub>-,0,-,-,6</sub> |  | 1.8<br><sub>-,0,-,-,1</sub> |  | 0.8<br><sub>-,0,-,-,0</sub> |  | 0.7<br><sub>-,0,-,-,2</sub> |  | 0.5 | 0.2 | 0.4 | 7.7 |
| Devin Carter (BOS) | 48% | 12.0<br><sub>-,-,-,-,-</sub> | 5.2<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.9 | 9.1 |
| Chris Cenac Jr. (BOS) | 36% | 12.0<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 3.4<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.8 | 8.2 |
| Dillon Mitchell (BOS) | 26% | 8.3<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 1.0 |
| Amari Williams (BOS) | 48% | 7.4<br><sub>-,-,-,-,3</sub> | 2.1<br><sub>-,-,-,-,0</sub> |  | 2.1<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.5 | 0.4 | 4.7 |
| AJ Dybantsa (WAS) | 99% | 37.6<br><sub>33,35,35,35,35</sub> | 17.8<br><sub>17,25,22,16,12</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 8.2<br><sub>6,14,8,10,10</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>4,3,2,2,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>2,1,2,0,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.5 | 2.9 | 29.4 |
| Anthony Davis (WAS) | 99% | 37.3<br><sub>38,37,40,33,32</sub> | 24.3<br><sub>20,19,37,15,12</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 11.8<br><sub>10,14,16,14,11</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>7,4,4,7,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.6<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.5 | 2.7 | 39.5 |
| Trae Young (WAS) | 99% | 35.3<br><sub>31,30,35,33,34</sub> | 17.7<br><sub>26,12,15,26,16</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>2,2,2,5,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 9.3<br><sub>7,10,12,12,4</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>5,3,2,5,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.2 | 2.8 | 29.8 |
| Alex Sarr (WAS) | 99% | 27.9<br><sub>21,29,19,29,27</sub> | 10.7<br><sub>9,4,2,6,13</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 6.2<br><sub>5,6,5,5,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>0,2,2,2,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>1,1,0,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.6 | 1.2 | 1.4 | 19.1 |
| Bilal Coulibaly (WAS) | 99% | 26.2<br><sub>26,19,24,23,22</sub> | 8.7<br><sub>0,0,7,5,7</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>3,1,3,2,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>1,2,0,1,0</sub> |  | 1.0<br><sub>0,0,1,1,1</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.7 | 1.1 | 14.1 |
| Khris Middleton (WAS) | 91% | 20.4<br><sub>16,3,12,16,21</sub> | 6.1<br><sub>6,0,3,5,2</sub> |  | 3.1<br><sub>1,1,2,3,6</sub> |  | 1.8<br><sub>0,1,0,2,3</sub> |  | 0.7<br><sub>2,0,1,0,0</sub> |  | 0.5 | 0.1 | 1.3 | 11.0 |
| Tre Johnson (WAS) | 98% | 19.2<br><sub>15,24,15,20,15</sub> | 7.7<br><sub>6,22,0,11,10</sub> |  | 1.9<br><sub>1,1,1,1,1</sub> |  | 1.0<br><sub>0,1,0,0,1</sub> |  | 1.2<br><sub>1,6,0,3,2</sub> |  | 0.4 | 0.1 | 0.8 | 10.6 |
| Will Riley (WAS) | 97% | 18.4<br><sub>16,21,22,15,20</sub> | 6.9<br><sub>2,7,10,5,6</sub> |  | 2.2<br><sub>2,2,2,2,1</sub> |  | 1.3<br><sub>0,2,2,1,0</sub> |  | 0.8<br><sub>0,1,1,1,2</sub> |  | 0.5 | 0.2 | 0.9 | 10.4 |
| Deandre Ayton (WAS) | 64% | 13.3<br><sub>10,10,-,-,-</sub> | 3.9<br><sub>4,4,-,-,-</sub> |  | 3.7<br><sub>2,2,-,-,-</sub> |  | 0.5<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 8.2 |
| Bub Carrington (WAS) | 43% | 13.2<br><sub>-,-,-,-,-</sub> | 4.2<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.8 | 7.4 |
| Anthony Gill (WAS) | 35% | 10.0<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.6 |
| John Ukomadu (WAS) | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Felix Okpara (WAS) | 52% | 8.4<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 5.1 |
| Tre Mann (WAS) | 48% | 8.0<br><sub>-,2,-,-,-</sub> | 2.8<br><sub>-,0,-,-,-</sub> |  | 1.0<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.7 |

</details>

<details><summary>if Payton Pritchard plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 99% | 35.9<br><sub>38,37,37,41,38</sub> | 30.9<br><sub>17,27,33,14,36</sub> |  | 9.0<br><sub>11,6,10,18,6</sub> |  | 7.1<br><sub>7,6,3,7,11</sub> |  | 3.5<br><sub>0,4,7,0,5</sub> |  | 1.2 | 0.6 | 3.0 | 47.0 |
| Derrick White (BOS) | 96% | 32.7<br><sub>28,34,32,36,36</sub> | 16.3<br><sub>18,12,16,19,22</sub> | 17.5 · –<br><sub>o 43% · u 57%</sub> | 3.9<br><sub>2,6,1,4,0</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>4,8,5,2,4</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>4,2,2,4,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.8 | 1.3 | 25.5 |
| Payton Pritchard (BOS) | 100% | 30.9<br><sub>26,33,33,27,-</sub> | 17.0<br><sub>16,23,20,7,-</sub> | 17.5 · – | 3.5<br><sub>3,1,2,1,-</sub> | 3.5 | 5.1<br><sub>5,5,5,2,-</sub> | 5.5 | 2.4<br><sub>2,1,2,1,-</sub> | 2.5 | 0.7 | 0.1 | 1.3 | 25.6 |
| Sam Hauser (BOS) | 99% | 25.3<br><sub>19,15,13,13,30</sub> | 10.1<br><sub>9,2,3,2,16</sub> |  | 3.8<br><sub>1,2,2,3,3</sub> |  | 1.6<br><sub>1,0,1,0,3</sub> |  | 2.0<br><sub>3,0,1,0,4</sub> |  | 0.6 | 0.3 | 0.4 | 15.5 |
| Mitchell Robinson (BOS) | 99% | 25.0<br><sub>18,22,21,26,28</sub> | 7.5<br><sub>2,4,7,6,7</sub> |  | 9.7<br><sub>5,5,15,6,7</sub> |  | 1.0<br><sub>1,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.2 | 0.9 | 18.2 |
| Baylor Scheierman (BOS) | 99% | 24.7<br><sub>16,16,19,28,30</sub> | 8.8<br><sub>2,4,2,14,12</sub> |  | 5.2<br><sub>3,5,2,10,5</sub> |  | 2.2<br><sub>0,3,2,2,3</sub> |  | 1.4<br><sub>0,0,0,4,4</sub> |  | 1.0 | 0.1 | 0.9 | 16.2 |
| Luka Garza (BOS) | 67% | 16.5<br><sub>6,4,-,-,17</sub> | 7.5<br><sub>0,2,-,-,2</sub> |  | 3.9<br><sub>0,0,-,-,3</sub> |  | 1.2<br><sub>0,0,-,-,1</sub> |  | 0.7<br><sub>0,0,-,-,0</sub> |  | 0.4 | 0.4 | 0.7 | 12.6 |
| Hugo Gonzalez (BOS) | 84% | 16.2<br><sub>10,7,12,-,17</sub> | 5.0<br><sub>3,0,11,-,3</sub> |  | 3.5<br><sub>1,0,1,-,6</sub> |  | 0.8<br><sub>2,0,0,-,0</sub> |  | 0.5<br><sub>1,0,2,-,0</sub> |  | 0.6 | 0.4 | 0.6 | 9.3 |
| Jordan Walsh (BOS) | 88% | 15.0<br><sub>18,19,13,9,13</sub> | 4.9<br><sub>2,17,2,3,5</sub> |  | 3.1<br><sub>5,5,0,0,3</sub> |  | 0.7<br><sub>0,0,0,1,1</sub> |  | 0.5<br><sub>0,3,0,1,1</sub> |  | 0.6 | 0.3 | 0.3 | 8.7 |
| Mike Conley (BOS) | 52% | 12.9<br><sub>5,-,-,-,15</sub> | 4.7<br><sub>3,-,-,-,6</sub> |  | 1.5<br><sub>1,-,-,-,1</sub> |  | 2.2<br><sub>1,-,-,-,5</sub> |  | 0.7<br><sub>1,-,-,-,2</sub> |  | 0.6 | 0.1 | 0.5 | 8.4 |
| Ron Harper Jr. (BOS) | 58% | 11.9<br><sub>-,1,-,-,13</sub> | 4.6<br><sub>-,0,-,-,6</sub> |  | 1.6<br><sub>-,0,-,-,1</sub> |  | 0.7<br><sub>-,0,-,-,0</sub> |  | 0.6<br><sub>-,0,-,-,2</sub> |  | 0.4 | 0.2 | 0.3 | 6.8 |
| Chris Cenac Jr. (BOS) | 36% | 11.8<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 3.4<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.8 | 8.1 |
| Devin Carter (BOS) | 48% | 11.4<br><sub>-,-,-,-,-</sub> | 4.8<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.1 | 0.8 | 8.5 |
| Dillon Mitchell (BOS) | 26% | 7.7<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 0.9 |
| Amari Williams (BOS) | 48% | 6.6<br><sub>-,-,-,-,3</sub> | 1.9<br><sub>-,-,-,-,0</sub> |  | 1.9<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.4 | 0.4 | 4.2 |
| AJ Dybantsa (WAS) | 99% | 37.6<br><sub>33,35,35,35,35</sub> | 17.9<br><sub>17,25,22,16,12</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 8.2<br><sub>6,14,8,10,10</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>4,3,2,2,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>2,1,2,0,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.5 | 2.9 | 29.4 |
| Anthony Davis (WAS) | 99% | 37.3<br><sub>38,37,40,33,32</sub> | 24.3<br><sub>20,19,37,15,12</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 11.8<br><sub>10,14,16,14,11</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>7,4,4,7,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.6<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.4 | 2.7 | 39.4 |
| Trae Young (WAS) | 99% | 35.3<br><sub>31,30,35,33,34</sub> | 17.9<br><sub>26,12,15,26,16</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>2,2,2,5,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 9.3<br><sub>7,10,12,12,4</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>5,3,2,5,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.2 | 2.8 | 29.9 |
| Alex Sarr (WAS) | 99% | 28.0<br><sub>21,29,19,29,27</sub> | 10.8<br><sub>9,4,2,6,13</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 6.3<br><sub>5,6,5,5,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>0,2,2,2,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>1,1,0,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.6 | 1.2 | 1.4 | 19.2 |
| Bilal Coulibaly (WAS) | 99% | 26.3<br><sub>26,19,24,23,22</sub> | 8.7<br><sub>0,0,7,5,7</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>3,1,3,2,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>1,2,0,1,0</sub> |  | 1.1<br><sub>0,0,1,1,1</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.7 | 1.1 | 14.2 |
| Khris Middleton (WAS) | 91% | 20.4<br><sub>16,3,12,16,21</sub> | 6.1<br><sub>6,0,3,5,2</sub> |  | 3.1<br><sub>1,1,2,3,6</sub> |  | 1.8<br><sub>0,1,0,2,3</sub> |  | 0.7<br><sub>2,0,1,0,0</sub> |  | 0.5 | 0.1 | 1.3 | 11.0 |
| Tre Johnson (WAS) | 98% | 19.2<br><sub>15,24,15,20,15</sub> | 7.7<br><sub>6,22,0,11,10</sub> |  | 1.9<br><sub>1,1,1,1,1</sub> |  | 0.9<br><sub>0,1,0,0,1</sub> |  | 1.2<br><sub>1,6,0,3,2</sub> |  | 0.4 | 0.1 | 0.8 | 10.5 |
| Will Riley (WAS) | 97% | 18.4<br><sub>16,21,22,15,20</sub> | 7.0<br><sub>2,7,10,5,6</sub> |  | 2.2<br><sub>2,2,2,2,1</sub> |  | 1.3<br><sub>0,2,2,1,0</sub> |  | 0.8<br><sub>0,1,1,1,2</sub> |  | 0.5 | 0.2 | 0.9 | 10.5 |
| Bub Carrington (WAS) | 43% | 13.4<br><sub>-,-,-,-,-</sub> | 4.3<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.8 | 7.5 |
| Deandre Ayton (WAS) | 64% | 13.2<br><sub>10,10,-,-,-</sub> | 3.9<br><sub>4,4,-,-,-</sub> |  | 3.8<br><sub>2,2,-,-,-</sub> |  | 0.5<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 8.1 |
| Anthony Gill (WAS) | 35% | 10.0<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.6 |
| John Ukomadu (WAS) | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Felix Okpara (WAS) | 52% | 8.4<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 5.2 |
| Tre Mann (WAS) | 48% | 7.9<br><sub>-,2,-,-,-</sub> | 2.8<br><sub>-,0,-,-,-</sub> |  | 1.0<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.6 |

</details>

<details><summary>if Kyshawn George plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 99% | 35.8<br><sub>38,37,37,41,38</sub> | 31.2<br><sub>17,27,33,14,36</sub> |  | 8.7<br><sub>11,6,10,18,6</sub> |  | 7.3<br><sub>7,6,3,7,11</sub> |  | 3.5<br><sub>0,4,7,0,5</sub> |  | 1.2 | 0.6 | 3.4 | 47.3 |
| Derrick White (BOS) | 96% | 33.4<br><sub>28,34,32,36,36</sub> | 17.4<br><sub>18,12,16,19,22</sub> | 17.5 · –<br><sub>o 43% · u 57%</sub> | 4.0<br><sub>2,6,1,4,0</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 5.6<br><sub>4,8,5,2,4</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>4,2,2,4,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.8 | 1.6 | 27.0 |
| Baylor Scheierman (BOS) | 99% | 29.6<br><sub>16,16,19,28,30</sub> | 11.1<br><sub>2,4,2,14,12</sub> |  | 6.2<br><sub>3,5,2,10,5</sub> |  | 2.8<br><sub>0,3,2,2,3</sub> |  | 1.8<br><sub>0,0,0,4,4</sub> |  | 1.2 | 0.1 | 1.3 | 20.2 |
| Sam Hauser (BOS) | 99% | 28.0<br><sub>19,15,13,13,30</sub> | 11.5<br><sub>9,2,3,2,16</sub> |  | 4.3<br><sub>1,2,2,3,3</sub> |  | 1.8<br><sub>1,0,1,0,3</sub> |  | 2.4<br><sub>3,0,1,0,4</sub> |  | 0.7 | 0.3 | 0.4 | 17.6 |
| Mitchell Robinson (BOS) | 99% | 27.6<br><sub>18,22,21,26,28</sub> | 8.6<br><sub>2,4,7,6,7</sub> |  | 10.9<br><sub>5,5,15,6,7</sub> |  | 1.1<br><sub>1,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.3 | 1.2 | 20.5 |
| Hugo Gonzalez (BOS) | 84% | 21.5<br><sub>10,7,12,-,17</sub> | 7.1<br><sub>3,0,11,-,3</sub> |  | 4.5<br><sub>1,0,1,-,6</sub> |  | 1.1<br><sub>2,0,0,-,0</sub> |  | 0.8<br><sub>1,0,2,-,0</sub> |  | 0.8 | 0.5 | 0.8 | 12.8 |
| Jordan Walsh (BOS) | 88% | 20.1<br><sub>18,19,13,9,13</sub> | 6.8<br><sub>2,17,2,3,5</sub> |  | 4.2<br><sub>5,5,0,0,3</sub> |  | 0.9<br><sub>0,0,0,1,1</sub> |  | 0.8<br><sub>0,3,0,1,1</sub> |  | 0.8 | 0.4 | 0.4 | 11.9 |
| Luka Garza (BOS) | 67% | 19.2<br><sub>6,4,-,-,17</sub> | 8.8<br><sub>0,2,-,-,2</sub> |  | 4.4<br><sub>0,0,-,-,3</sub> |  | 1.4<br><sub>0,0,-,-,1</sub> |  | 0.9<br><sub>0,0,-,-,0</sub> |  | 0.5 | 0.5 | 0.8 | 14.6 |
| Mike Conley (BOS) | 52% | 17.5<br><sub>5,-,-,-,15</sub> | 6.7<br><sub>3,-,-,-,6</sub> |  | 2.0<br><sub>1,-,-,-,1</sub> |  | 3.2<br><sub>1,-,-,-,5</sub> |  | 1.1<br><sub>1,-,-,-,2</sub> |  | 0.9 | 0.2 | 0.7 | 11.9 |
| Ron Harper Jr. (BOS) | 58% | 16.2<br><sub>-,1,-,-,13</sub> | 6.3<br><sub>-,0,-,-,6</sub> |  | 2.2<br><sub>-,0,-,-,1</sub> |  | 0.8<br><sub>-,0,-,-,0</sub> |  | 0.9<br><sub>-,0,-,-,2</sub> |  | 0.5 | 0.3 | 0.5 | 9.3 |
| Chris Cenac Jr. (BOS) | 36% | 13.7<br><sub>-,-,-,-,-</sub> | 4.9<br><sub>-,-,-,-,-</sub> |  | 3.9<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.8 | 9.5 |
| Devin Carter (BOS) | 48% | 12.8<br><sub>-,-,-,-,-</sub> | 6.0<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.2 | 0.9 | 10.1 |
| Dillon Mitchell (BOS) | 26% | 8.8<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 1.1 |
| Amari Williams (BOS) | 48% | 8.8<br><sub>-,-,-,-,3</sub> | 2.6<br><sub>-,-,-,-,0</sub> |  | 2.6<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.5 | 0.4 | 5.8 |
| Anthony Davis (WAS) | 99% | 36.1<br><sub>38,37,40,33,32</sub> | 22.2<br><sub>20,19,37,15,12</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 11.5<br><sub>10,14,16,14,11</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>7,4,4,7,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.6<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.5 | 2.4 | 36.9 |
| AJ Dybantsa (WAS) | 99% | 35.9<br><sub>33,35,35,35,35</sub> | 16.4<br><sub>17,25,22,16,12</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 8.1<br><sub>6,14,8,10,10</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>4,3,2,2,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.3<br><sub>2,1,2,0,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.5 | 2.6 | 27.5 |
| Kyshawn George (WAS) | 100% | 34.4<br><sub>33,30,38,36,33</sub> | 15.5<br><sub>13,28,19,17,12</sub> | 15.5 · – | 5.2<br><sub>4,6,3,8,7</sub> | 4.5 | 4.3<br><sub>5,7,5,2,5</sub> | 4.5 | 2.3<br><sub>1,5,4,3,2</sub> | 2.5 | 0.9 | 0.9 | 2.6 | 25.0 |
| Trae Young (WAS) | 99% | 34.3<br><sub>31,30,35,33,34</sub> | 16.4<br><sub>26,12,15,26,16</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>2,2,2,5,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 9.0<br><sub>7,10,12,12,4</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>5,3,2,5,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.2 | 2.7 | 28.0 |
| Alex Sarr (WAS) | 99% | 25.9<br><sub>21,29,19,29,27</sub> | 9.6<br><sub>9,4,2,6,13</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>5,6,5,5,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>0,2,2,2,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1<br><sub>1,1,0,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.5 | 1.1 | 1.2 | 17.0 |
| Bilal Coulibaly (WAS) | 99% | 22.3<br><sub>26,19,24,23,22</sub> | 7.0<br><sub>0,0,7,5,7</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>3,1,3,2,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>1,2,0,1,0</sub> |  | 0.8<br><sub>0,0,1,1,1</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.6 | 0.6 | 1.0 | 11.6 |
| Tre Johnson (WAS) | 98% | 16.0<br><sub>15,24,15,20,15</sub> | 6.2<br><sub>6,22,0,11,10</sub> |  | 1.6<br><sub>1,1,1,1,1</sub> |  | 0.8<br><sub>0,1,0,0,1</sub> |  | 0.9<br><sub>1,6,0,3,2</sub> |  | 0.4 | 0.1 | 0.7 | 8.6 |
| Khris Middleton (WAS) | 91% | 15.6<br><sub>16,3,12,16,21</sub> | 4.4<br><sub>6,0,3,5,2</sub> |  | 2.4<br><sub>1,1,2,3,6</sub> |  | 1.3<br><sub>0,1,0,2,3</sub> |  | 0.5<br><sub>2,0,1,0,0</sub> |  | 0.4 | 0.1 | 0.9 | 8.1 |
| Will Riley (WAS) | 97% | 15.2<br><sub>16,21,22,15,20</sub> | 5.6<br><sub>2,7,10,5,6</sub> |  | 1.8<br><sub>2,2,2,2,1</sub> |  | 1.0<br><sub>0,2,2,1,0</sub> |  | 0.6<br><sub>0,1,1,1,2</sub> |  | 0.4 | 0.1 | 0.7 | 8.4 |
| Bub Carrington (WAS) | 43% | 9.5<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.6 | 5.2 |
| Deandre Ayton (WAS) | 64% | 9.3<br><sub>10,10,-,-,-</sub> | 2.7<br><sub>4,4,-,-,-</sub> |  | 2.6<br><sub>2,2,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.7 |
| John Ukomadu (WAS) | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.8 |
| Anthony Gill (WAS) | 35% | 6.8<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |
| Felix Okpara (WAS) | 52% | 6.1<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 4.1 |
| Tre Mann (WAS) | 48% | 5.9<br><sub>-,2,-,-,-</sub> | 2.4<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.8 |

</details>

<details><summary>if Paul George plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 99% | 36.0<br><sub>38,37,37,41,38</sub> | 30.0<br><sub>17,27,33,14,36</sub> |  | 8.9<br><sub>11,6,10,18,6</sub> |  | 7.2<br><sub>7,6,3,7,11</sub> |  | 3.5<br><sub>0,4,7,0,5</sub> |  | 1.2 | 0.6 | 2.9 | 46.1 |
| Derrick White (BOS) | 96% | 33.4<br><sub>28,34,32,36,36</sub> | 15.7<br><sub>18,12,16,19,22</sub> | 17.5 · –<br><sub>o 43% · u 57%</sub> | 3.9<br><sub>2,6,1,4,0</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>4,8,5,2,4</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>4,2,2,4,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.9 | 1.3 | 25.1 |
| Paul George (BOS) | 100% | 33.3<br><sub>33,34,34,37,-</sub> | 20.6<br><sub>21,16,9,22,-</sub> | 21.5 · – | 5.8<br><sub>1,10,5,6,-</sub> | 5.5 | 4.3<br><sub>5,3,3,5,-</sub> | 4.5 | 3.1<br><sub>3,0,1,4,-</sub> | 2.5 | 1.8 | 0.4 | 2.2 | 30.7 |
| Baylor Scheierman (BOS) | 99% | 26.2<br><sub>16,16,19,28,30</sub> | 8.9<br><sub>2,4,2,14,12</sub> |  | 5.3<br><sub>3,5,2,10,5</sub> |  | 2.4<br><sub>0,3,2,2,3</sub> |  | 1.4<br><sub>0,0,0,4,4</sub> |  | 1.0 | 0.1 | 1.0 | 16.6 |
| Mitchell Robinson (BOS) | 99% | 25.0<br><sub>18,22,21,26,28</sub> | 7.2<br><sub>2,4,7,6,7</sub> |  | 9.8<br><sub>5,5,15,6,7</sub> |  | 1.0<br><sub>1,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.2 | 0.9 | 17.9 |
| Sam Hauser (BOS) | 99% | 23.7<br><sub>19,15,13,13,30</sub> | 9.0<br><sub>9,2,3,2,16</sub> |  | 3.5<br><sub>1,2,2,3,3</sub> |  | 1.5<br><sub>1,0,1,0,3</sub> |  | 1.8<br><sub>3,0,1,0,4</sub> |  | 0.6 | 0.3 | 0.3 | 14.0 |
| Hugo Gonzalez (BOS) | 84% | 17.8<br><sub>10,7,12,-,17</sub> | 5.4<br><sub>3,0,11,-,3</sub> |  | 3.7<br><sub>1,0,1,-,6</sub> |  | 1.0<br><sub>2,0,0,-,0</sub> |  | 0.6<br><sub>1,0,2,-,0</sub> |  | 0.7 | 0.4 | 0.7 | 10.1 |
| Jordan Walsh (BOS) | 88% | 17.2<br><sub>18,19,13,9,13</sub> | 5.5<br><sub>2,17,2,3,5</sub> |  | 3.4<br><sub>5,5,0,0,3</sub> |  | 0.8<br><sub>0,0,0,1,1</sub> |  | 0.6<br><sub>0,3,0,1,1</sub> |  | 0.7 | 0.3 | 0.4 | 9.7 |
| Luka Garza (BOS) | 67% | 16.3<br><sub>6,4,-,-,17</sub> | 7.2<br><sub>0,2,-,-,2</sub> |  | 3.8<br><sub>0,0,-,-,3</sub> |  | 1.3<br><sub>0,0,-,-,1</sub> |  | 0.7<br><sub>0,0,-,-,0</sub> |  | 0.4 | 0.4 | 0.7 | 12.2 |
| Mike Conley (BOS) | 52% | 14.9<br><sub>5,-,-,-,15</sub> | 5.3<br><sub>3,-,-,-,6</sub> |  | 1.6<br><sub>1,-,-,-,1</sub> |  | 2.6<br><sub>1,-,-,-,5</sub> |  | 0.8<br><sub>1,-,-,-,2</sub> |  | 0.7 | 0.1 | 0.5 | 9.6 |
| Ron Harper Jr. (BOS) | 58% | 13.5<br><sub>-,1,-,-,13</sub> | 5.0<br><sub>-,0,-,-,6</sub> |  | 1.7<br><sub>-,0,-,-,1</sub> |  | 0.7<br><sub>-,0,-,-,0</sub> |  | 0.6<br><sub>-,0,-,-,2</sub> |  | 0.5 | 0.2 | 0.3 | 7.4 |
| Devin Carter (BOS) | 48% | 11.4<br><sub>-,-,-,-,-</sub> | 4.7<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.9 | 8.4 |
| Chris Cenac Jr. (BOS) | 36% | 9.7<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 6.7 |
| Dillon Mitchell (BOS) | 26% | 8.1<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 1.0 |
| Amari Williams (BOS) | 48% | 6.7<br><sub>-,-,-,-,3</sub> | 1.9<br><sub>-,-,-,-,0</sub> |  | 1.9<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.4 | 0.3 | 4.2 |
| AJ Dybantsa (WAS) | 99% | 37.5<br><sub>33,35,35,35,35</sub> | 17.9<br><sub>17,25,22,16,12</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 8.2<br><sub>6,14,8,10,10</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>4,3,2,2,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>2,1,2,0,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.5 | 2.9 | 29.5 |
| Anthony Davis (WAS) | 99% | 37.3<br><sub>38,37,40,33,32</sub> | 24.4<br><sub>20,19,37,15,12</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 11.7<br><sub>10,14,16,14,11</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>7,4,4,7,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.6<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.5 | 2.7 | 39.5 |
| Trae Young (WAS) | 99% | 35.3<br><sub>31,30,35,33,34</sub> | 17.8<br><sub>26,12,15,26,16</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>2,2,2,5,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 9.3<br><sub>7,10,12,12,4</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>5,3,2,5,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.2 | 2.8 | 29.8 |
| Alex Sarr (WAS) | 99% | 27.9<br><sub>21,29,19,29,27</sub> | 10.8<br><sub>9,4,2,6,13</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 6.2<br><sub>5,6,5,5,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>0,2,2,2,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>1,1,0,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.6 | 1.2 | 1.4 | 19.2 |
| Bilal Coulibaly (WAS) | 99% | 26.3<br><sub>26,19,24,23,22</sub> | 8.7<br><sub>0,0,7,5,7</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>3,1,3,2,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>1,2,0,1,0</sub> |  | 1.0<br><sub>0,0,1,1,1</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.7 | 1.1 | 14.2 |
| Khris Middleton (WAS) | 91% | 20.2<br><sub>16,3,12,16,21</sub> | 6.1<br><sub>6,0,3,5,2</sub> |  | 3.1<br><sub>1,1,2,3,6</sub> |  | 1.8<br><sub>0,1,0,2,3</sub> |  | 0.7<br><sub>2,0,1,0,0</sub> |  | 0.5 | 0.1 | 1.3 | 10.9 |
| Tre Johnson (WAS) | 98% | 19.3<br><sub>15,24,15,20,15</sub> | 7.7<br><sub>6,22,0,11,10</sub> |  | 1.9<br><sub>1,1,1,1,1</sub> |  | 0.9<br><sub>0,1,0,0,1</sub> |  | 1.2<br><sub>1,6,0,3,2</sub> |  | 0.4 | 0.1 | 0.8 | 10.6 |
| Will Riley (WAS) | 97% | 18.4<br><sub>16,21,22,15,20</sub> | 7.0<br><sub>2,7,10,5,6</sub> |  | 2.2<br><sub>2,2,2,2,1</sub> |  | 1.3<br><sub>0,2,2,1,0</sub> |  | 0.8<br><sub>0,1,1,1,2</sub> |  | 0.5 | 0.2 | 0.9 | 10.4 |
| Deandre Ayton (WAS) | 64% | 13.3<br><sub>10,10,-,-,-</sub> | 3.9<br><sub>4,4,-,-,-</sub> |  | 3.8<br><sub>2,2,-,-,-</sub> |  | 0.5<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 8.2 |
| Bub Carrington (WAS) | 43% | 13.3<br><sub>-,-,-,-,-</sub> | 4.2<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.8 | 7.5 |
| Anthony Gill (WAS) | 35% | 10.0<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.6 |
| John Ukomadu (WAS) | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Felix Okpara (WAS) | 52% | 8.4<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 5.2 |
| Tre Mann (WAS) | 48% | 8.0<br><sub>-,2,-,-,-</sub> | 2.8<br><sub>-,0,-,-,-</sub> |  | 1.0<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.6 |

</details>


### MIA @ CHI
Out: Leonard Miller (CHI), Caleb Wilson (CHI)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 121.9–116.9 | MIA 64% | 1.57 / 2.75 | CHI +4.5 | 238.5 | CHI +8.5 covers 60%; o235.5 56% |
| Expected (weighted by chance each plays) | 121.3–117.5 | MIA 61% | 1.65 / 2.55 | CHI +4.5 | 238.5 | CHI +8.5 covers 63%; o235.5 56% |
| if Pelle Larsson plays | 122.1–117.5 | MIA 63% | 1.60 / 2.68 | CHI +4.5 | 239.5 | CHI +8.5 covers 61%; o235.5 58% |
| if Norman Powell plays | 120.8–117.4 | MIA 59% | 1.68 / 2.46 | CHI +3.5 | 237.5 | CHI +8.5 covers 64%; o235.5 55% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Pelle Larsson (MIA) | Questionable | 55% | 24.9 | 9.9 | 3.2 | 2.8 | 0.8 | 1.0 | 0.2 | 1.5 | 15.9 | full tables below |
| Norman Powell (CHI) | Day-To-Day | 70% | 26.9 | 18.5 | 2.8 | 2.2 | 2.1 | 0.9 | 0.2 | 1.9 | 23.5 | full tables below |

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell | 99% | 37.1<br><sub>37,37,34,24,38</sub> | 15.1<br><sub>16,16,11,7,15</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>2,2,2,3,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 8.5<br><sub>9,12,8,5,7</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>3,2,1,1,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.5 | 0.4 | 2.4 | 26.7 |
| Bam Adebayo | 99% | 35.5<br><sub>36,35,34,23,31</sub> | 21.2<br><sub>8,23,20,20,11</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 10.2<br><sub>10,13,1,11,14</sub> | 8.5<br><sub>o 56% · u 44%</sub> | 3.9<br><sub>5,9,1,6,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>0,2,1,3,0</sub> |  | 1.6 | 0.8 | 1.8 | 35.4 |
| Giannis Antetokounmpo | 88% | 34.5<br><sub>32,34,-,27,33</sub> | 30.3<br><sub>27,29,-,21,23</sub> | 29.5 · –<br><sub>o 47% · u 53%</sub> | 12.7<br><sub>9,13,-,4,16</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 5.9<br><sub>5,3,-,7,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 0.4<br><sub>2,1,-,0,1</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 1.2 | 1.1 | 3.3 | 48.9 |
| Klay Thompson | 97% | 26.1<br><sub>28,29,19,23,22</sub> | 13.7<br><sub>27,18,6,12,15</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>3,4,1,4,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.9<br><sub>1,1,4,5,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.6<br><sub>7,3,0,4,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.6 | 1.0 | 18.0 |
| Ryan Conwell | 98% | 25.0<br><sub>23,27,20,19,28</sub> | 9.8<br><sub>4,13,8,19,17</sub> |  | 2.9<br><sub>5,2,3,0,4</sub> |  | 1.6<br><sub>2,3,1,1,0</sub> |  | 1.6<br><sub>0,3,2,5,4</sub> |  | 0.9 | 0.2 | 1.0 | 14.3 |
| Andrew Wiggins | 99% | 23.5<br><sub>23,18,21,22,19</sub> | 9.4<br><sub>5,8,10,12,5</sub> |  | 3.1<br><sub>4,1,5,3,0</sub> |  | 1.7<br><sub>1,0,2,3,0</sub> |  | 1.2<br><sub>1,1,2,2,1</sub> |  | 0.9 | 0.7 | 0.9 | 14.2 |
| Bobby Portis | 99% | 17.3<br><sub>17,14,17,21,15</sub> | 8.0<br><sub>2,8,11,10,12</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 5.0<br><sub>5,8,6,5,7</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 0.9<br><sub>1,1,0,0,0</sub> |  | 1.0<br><sub>0,2,1,2,4</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.6 | 0.2 | 0.6 | 13.9 |
| Myron Gardner | 91% | 15.4<br><sub>10,15,15,3,27</sub> | 4.7<br><sub>2,10,6,0,0</sub> |  | 3.6<br><sub>2,0,4,0,7</sub> |  | 1.1<br><sub>0,0,0,0,3</sub> |  | 0.5<br><sub>0,2,0,0,0</sub> |  | 0.6 | 0.4 | 0.6 | 9.4 |
| Nikola Jovic | 76% | 14.6<br><sub>5,13,27,13,17</sub> | 5.2<br><sub>1,0,12,8,6</sub> |  | 2.8<br><sub>2,1,5,2,4</sub> |  | 1.8<br><sub>0,3,9,3,1</sub> |  | 0.6<br><sub>0,0,2,2,2</sub> |  | 0.5 | 0.3 | 0.7 | 9.8 |
| Dru Smith | 58% | 12.2<br><sub>-,-,3,23,10</sub> | 3.6<br><sub>-,-,0,6,0</sub> |  | 1.8<br><sub>-,-,0,4,1</sub> |  | 1.9<br><sub>-,-,0,6,0</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 1.2 | 0.2 | 0.6 | 7.2 |
| Tim Hardaway Jr. | 35% | 12.0<br><sub>-,-,-,-,-</sub> | 4.7<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 6.5 |
| Simone Fontecchio | 52% | 10.9<br><sub>-,-,17,8,-</sub> | 5.1<br><sub>-,-,10,6,-</sub> |  | 1.9<br><sub>-,-,3,0,-</sub> |  | 0.8<br><sub>-,-,1,1,-</sub> |  | 0.6<br><sub>-,-,2,2,-</sub> |  | 0.4 | 0.1 | 0.4 | 7.8 |
| Keshad Johnson | 52% | 7.0<br><sub>-,-,-,6,-</sub> | 3.2<br><sub>-,-,-,0,-</sub> |  | 1.7<br><sub>-,-,-,2,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.2 |
| Nick Richards | 48% | 6.4<br><sub>-,-,4,7,-</sub> | 2.6<br><sub>-,-,2,8,-</sub> |  | 2.4<br><sub>-,-,2,3,-</sub> |  | 0.3<br><sub>-,-,0,1,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.1 | 0.3 | 0.5 | 5.2 |
| Vladislav Goldin | 38% | 6.3<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.5 | 0.4 | 4.5 |
| Tre Donaldson | 48% | 5.5<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.8 | 2.9 |

</details>

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matas Buzelis | 99% | 29.5<br><sub>32,30,21,26,37</sub> | 18.4<br><sub>26,16,8,10,18</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 5.4<br><sub>5,4,4,2,8</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>3,3,3,5,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>3,1,2,2,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.6 | 1.1 | 2.2 | 26.1 |
| Josh Giddey | 99% | 28.2<br><sub>31,26,-,32,26</sub> | 13.5<br><sub>6,12,-,18,9</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 6.4<br><sub>4,7,-,8,3</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 8.9<br><sub>12,5,-,4,11</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>0,2,-,3,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.5 | 2.8 | 28.8 |
| Isaac Okoro | 99% | 25.6<br><sub>27,18,19,34,28</sub> | 8.9<br><sub>2,5,1,9,18</sub> | 8.5 · –<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>5,0,4,3,7</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>2,3,2,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0<br><sub>0,1,0,1,3</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.4 | 0.9 | 13.7 |
| Jalen Smith | 99% | 24.4<br><sub>31,26,18,24,24</sub> | 12.8<br><sub>26,13,2,14,4</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>1,10,5,9,10</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>4,4,1,1,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>6,2,0,3,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.5 | 0.8 | 1.4 | 22.3 |
| Tre Jones | 99% | 22.8<br><sub>20,19,24,20,25</sub> | 14.0<br><sub>16,13,10,17,11</sub> |  | 2.8<br><sub>3,4,5,3,0</sub> |  | 4.7<br><sub>7,1,6,1,5</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 1.0 | 0.2 | 1.6 | 21.5 |
| Buddy Hield | 96% | 20.8<br><sub>17,30,16,22,18</sub> | 11.6<br><sub>6,17,11,10,14</sub> |  | 3.1<br><sub>1,8,1,5,3</sub> |  | 1.7<br><sub>0,1,0,1,1</sub> |  | 2.0<br><sub>2,5,3,1,4</sub> |  | 0.8 | 0.2 | 1.1 | 16.5 |
| Nic Claxton | 98% | 20.7<br><sub>17,17,18,24,24</sub> | 8.4<br><sub>4,4,11,5,15</sub> |  | 5.2<br><sub>3,5,3,6,5</sub> |  | 1.6<br><sub>3,0,0,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 1.1 | 15.1 |
| Jordan Hawkins | 91% | 18.5<br><sub>31,21,12,-,28</sub> | 9.4<br><sub>18,0,3,-,19</sub> |  | 2.1<br><sub>4,1,1,-,1</sub> |  | 1.3<br><sub>3,2,3,-,0</sub> |  | 1.3<br><sub>5,0,0,-,3</sub> |  | 0.5 | 0.2 | 0.7 | 12.7 |
| Patrick Williams | 97% | 17.3<br><sub>17,14,18,18,16</sub> | 6.3<br><sub>8,6,5,0,3</sub> |  | 2.5<br><sub>6,1,1,1,0</sub> |  | 1.3<br><sub>0,0,2,3,2</sub> |  | 0.8<br><sub>2,2,1,0,1</sub> |  | 0.6 | 0.3 | 1.0 | 10.1 |
| Noa Essengue | 98% | 13.4<br><sub>17,25,19,13,15</sub> | 6.0<br><sub>11,9,6,9,4</sub> |  | 3.0<br><sub>5,4,3,2,3</sub> |  | 0.7<br><sub>1,0,1,0,1</sub> |  | 0.6<br><sub>2,1,2,1,0</sub> |  | 0.5 | 0.2 | 0.8 | 9.7 |
| Zach Collins | 52% | 9.3<br><sub>-,3,12,-,-</sub> | 4.0<br><sub>-,5,7,-,-</sub> |  | 2.5<br><sub>-,1,1,-,-</sub> |  | 1.0<br><sub>-,1,0,-,-</sub> |  | 0.3<br><sub>-,1,1,-,-</sub> |  | 0.3 | 0.3 | 0.6 | 7.5 |
| Jaylin Sellers | 88% | 8.6<br><sub>-,-,26,-,-</sub> | 4.0<br><sub>-,-,13,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 1.4<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,3,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.2 |
| Dailyn Swain | 52% | 7.2<br><sub>-,3,24,-,-</sub> | 3.0<br><sub>-,0,12,-,-</sub> |  | 1.0<br><sub>-,0,2,-,-</sub> |  | 0.9<br><sub>-,1,3,-,-</sub> |  | 0.2<br><sub>-,0,2,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 4.9 |
| Orlando Robinson | 25% | 6.9<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.5 | 5.5 |
| Tobe Awaka | 48% | 6.5<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.4 | 4.9 |
| Drew Peterson | 52% | 5.2<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 2.8 |

</details>

<details><summary>if Norman Powell plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matas Buzelis (CHI) | 99% | 27.1<br><sub>32,30,21,26,37</sub> | 15.6<br><sub>26,16,8,10,18</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 5.1<br><sub>5,4,4,2,8</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>3,3,3,5,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>3,1,2,2,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.6 | 1.0 | 1.9 | 22.6 |
| Norman Powell (CHI) | 100% | 26.9<br><sub>-,-,-,26,-</sub> | 18.5<br><sub>-,-,-,14,-</sub> | 18.5 · – | 2.8<br><sub>-,-,-,1,-</sub> | 2.5 | 2.2<br><sub>-,-,-,2,-</sub> | 2.5 | 2.1<br><sub>-,-,-,1,-</sub> | 2.5 | 0.9 | 0.2 | 1.9 | 23.5 |
| Josh Giddey (CHI) | 99% | 25.9<br><sub>31,26,-,32,26</sub> | 11.3<br><sub>6,12,-,18,9</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 6.0<br><sub>4,7,-,8,3</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 8.1<br><sub>12,5,-,4,11</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.3<br><sub>0,2,-,3,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.5 | 2.5 | 25.4 |
| Isaac Okoro (CHI) | 99% | 23.4<br><sub>27,18,19,34,28</sub> | 7.8<br><sub>2,5,1,9,18</sub> | 8.5 · –<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>5,0,4,3,7</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>2,3,2,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8<br><sub>0,1,0,1,3</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.3 | 0.7 | 12.2 |
| Jalen Smith (CHI) | 99% | 22.3<br><sub>31,26,18,24,24</sub> | 11.1<br><sub>26,13,2,14,4</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>1,10,5,9,10</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>4,4,1,1,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.5<br><sub>6,2,0,3,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.5 | 0.7 | 1.2 | 19.9 |
| Tre Jones (CHI) | 99% | 19.4<br><sub>20,19,24,20,25</sub> | 11.7<br><sub>16,13,10,17,11</sub> |  | 2.5<br><sub>3,4,5,3,0</sub> |  | 4.2<br><sub>7,1,6,1,5</sub> |  | 0.4<br><sub>0,0,0,1,0</sub> |  | 0.8 | 0.2 | 1.2 | 18.4 |
| Nic Claxton (CHI) | 98% | 18.5<br><sub>17,17,18,24,24</sub> | 7.5<br><sub>4,4,11,5,15</sub> |  | 4.6<br><sub>3,5,3,6,5</sub> |  | 1.5<br><sub>3,0,0,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 1.0 | 13.6 |
| Buddy Hield (CHI) | 96% | 17.9<br><sub>17,30,16,22,18</sub> | 9.5<br><sub>6,17,11,10,14</sub> |  | 2.8<br><sub>1,8,1,5,3</sub> |  | 1.6<br><sub>0,1,0,1,1</sub> |  | 1.6<br><sub>2,5,3,1,4</sub> |  | 0.7 | 0.2 | 0.9 | 13.8 |
| Patrick Williams (CHI) | 97% | 15.4<br><sub>17,14,18,18,16</sub> | 5.4<br><sub>8,6,5,0,3</sub> |  | 2.3<br><sub>6,1,1,1,0</sub> |  | 1.2<br><sub>0,0,2,3,2</sub> |  | 0.7<br><sub>2,2,1,0,1</sub> |  | 0.5 | 0.3 | 0.9 | 9.0 |
| Jordan Hawkins (CHI) | 91% | 14.2<br><sub>31,21,12,-,28</sub> | 6.8<br><sub>18,0,3,-,19</sub> |  | 1.7<br><sub>4,1,1,-,1</sub> |  | 1.0<br><sub>3,2,3,-,0</sub> |  | 0.9<br><sub>5,0,0,-,3</sub> |  | 0.4 | 0.2 | 0.5 | 9.5 |
| Noa Essengue (CHI) | 98% | 11.2<br><sub>17,25,19,13,15</sub> | 5.3<br><sub>11,9,6,9,4</sub> |  | 2.6<br><sub>5,4,3,2,3</sub> |  | 0.6<br><sub>1,0,1,0,1</sub> |  | 0.5<br><sub>2,1,2,1,0</sub> |  | 0.4 | 0.2 | 0.7 | 8.6 |
| Zach Collins (CHI) | 52% | 8.7<br><sub>-,3,12,-,-</sub> | 3.8<br><sub>-,5,7,-,-</sub> |  | 2.4<br><sub>-,1,1,-,-</sub> |  | 1.0<br><sub>-,1,0,-,-</sub> |  | 0.2<br><sub>-,1,1,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 7.2 |
| Jaylin Sellers (CHI) | 88% | 7.2<br><sub>-,-,26,-,-</sub> | 3.5<br><sub>-,-,13,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 1.3<br><sub>-,-,3,-,-</sub> |  | 0.3<br><sub>-,-,3,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.5 |
| Orlando Robinson (CHI) | 25% | 6.5<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.4 | 5.3 |
| Tobe Awaka (CHI) | 48% | 6.2<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.3 | 4.9 |
| Dailyn Swain (CHI) | 52% | 6.1<br><sub>-,3,24,-,-</sub> | 2.6<br><sub>-,0,12,-,-</sub> |  | 0.9<br><sub>-,0,2,-,-</sub> |  | 0.8<br><sub>-,1,3,-,-</sub> |  | 0.1<br><sub>-,0,2,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.4 |
| Drew Peterson (CHI) | 52% | 5.0<br><sub>-,-,-,-,-</sub> | 1.3<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 2.6 |
| Davion Mitchell (MIA) | 99% | 37.1<br><sub>37,37,34,24,38</sub> | 15.1<br><sub>16,16,11,7,15</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>2,2,2,3,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 8.5<br><sub>9,12,8,5,7</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>3,2,1,1,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.4 | 0.4 | 2.4 | 26.6 |
| Bam Adebayo (MIA) | 99% | 35.5<br><sub>36,35,34,23,31</sub> | 21.0<br><sub>8,23,20,20,11</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 10.2<br><sub>10,13,1,11,14</sub> | 8.5<br><sub>o 56% · u 44%</sub> | 3.9<br><sub>5,9,1,6,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>0,2,1,3,0</sub> |  | 1.6 | 0.8 | 1.8 | 35.1 |
| Giannis Antetokounmpo (MIA) | 88% | 34.5<br><sub>32,34,-,27,33</sub> | 30.2<br><sub>27,29,-,21,23</sub> | 29.5 · –<br><sub>o 47% · u 53%</sub> | 12.6<br><sub>9,13,-,4,16</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 6.0<br><sub>5,3,-,7,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 0.4<br><sub>2,1,-,0,1</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 1.2 | 1.1 | 3.3 | 48.8 |
| Klay Thompson (MIA) | 97% | 26.0<br><sub>28,29,19,23,22</sub> | 13.6<br><sub>27,18,6,12,15</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>3,4,1,4,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.9<br><sub>1,1,4,5,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.6<br><sub>7,3,0,4,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.6 | 1.0 | 17.8 |
| Ryan Conwell (MIA) | 98% | 25.0<br><sub>23,27,20,19,28</sub> | 9.8<br><sub>4,13,8,19,17</sub> |  | 2.9<br><sub>5,2,3,0,4</sub> |  | 1.6<br><sub>2,3,1,1,0</sub> |  | 1.6<br><sub>0,3,2,5,4</sub> |  | 0.9 | 0.2 | 1.0 | 14.2 |
| Andrew Wiggins (MIA) | 99% | 23.5<br><sub>23,18,21,22,19</sub> | 9.5<br><sub>5,8,10,12,5</sub> |  | 3.1<br><sub>4,1,5,3,0</sub> |  | 1.7<br><sub>1,0,2,3,0</sub> |  | 1.2<br><sub>1,1,2,2,1</sub> |  | 0.9 | 0.7 | 0.9 | 14.2 |
| Bobby Portis (MIA) | 99% | 17.3<br><sub>17,14,17,21,15</sub> | 8.0<br><sub>2,8,11,10,12</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 5.0<br><sub>5,8,6,5,7</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 0.9<br><sub>1,1,0,0,0</sub> |  | 1.0<br><sub>0,2,1,2,4</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.6 | 0.2 | 0.6 | 14.0 |
| Myron Gardner (MIA) | 91% | 15.5<br><sub>10,15,15,3,27</sub> | 4.7<br><sub>2,10,6,0,0</sub> |  | 3.6<br><sub>2,0,4,0,7</sub> |  | 1.1<br><sub>0,0,0,0,3</sub> |  | 0.5<br><sub>0,2,0,0,0</sub> |  | 0.6 | 0.4 | 0.6 | 9.4 |
| Nikola Jovic (MIA) | 76% | 14.7<br><sub>5,13,27,13,17</sub> | 5.1<br><sub>1,0,12,8,6</sub> |  | 2.8<br><sub>2,1,5,2,4</sub> |  | 1.8<br><sub>0,3,9,3,1</sub> |  | 0.6<br><sub>0,0,2,2,2</sub> |  | 0.5 | 0.3 | 0.7 | 9.8 |
| Dru Smith (MIA) | 58% | 12.2<br><sub>-,-,3,23,10</sub> | 3.5<br><sub>-,-,0,6,0</sub> |  | 1.8<br><sub>-,-,0,4,1</sub> |  | 1.9<br><sub>-,-,0,6,0</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 1.2 | 0.2 | 0.6 | 7.2 |
| Tim Hardaway Jr. (MIA) | 35% | 11.9<br><sub>-,-,-,-,-</sub> | 4.6<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 6.5 |
| Simone Fontecchio (MIA) | 52% | 11.0<br><sub>-,-,17,8,-</sub> | 5.0<br><sub>-,-,10,6,-</sub> |  | 1.9<br><sub>-,-,3,0,-</sub> |  | 0.8<br><sub>-,-,1,1,-</sub> |  | 0.6<br><sub>-,-,2,2,-</sub> |  | 0.4 | 0.1 | 0.4 | 7.8 |
| Keshad Johnson (MIA) | 52% | 7.1<br><sub>-,-,-,6,-</sub> | 3.2<br><sub>-,-,-,0,-</sub> |  | 1.7<br><sub>-,-,-,2,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.2 |
| Nick Richards (MIA) | 48% | 6.4<br><sub>-,-,4,7,-</sub> | 2.6<br><sub>-,-,2,8,-</sub> |  | 2.4<br><sub>-,-,2,3,-</sub> |  | 0.3<br><sub>-,-,0,1,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.1 | 0.3 | 0.5 | 5.2 |
| Vladislav Goldin (MIA) | 38% | 6.2<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.5 | 0.4 | 4.5 |
| Tre Donaldson (MIA) | 48% | 5.6<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.8 | 2.9 |

</details>

<details><summary>if Pelle Larsson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matas Buzelis (CHI) | 99% | 29.5<br><sub>32,30,21,26,37</sub> | 18.5<br><sub>26,16,8,10,18</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 5.5<br><sub>5,4,4,2,8</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>3,3,3,5,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>3,1,2,2,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.6 | 1.0 | 2.2 | 26.1 |
| Josh Giddey (CHI) | 99% | 28.3<br><sub>31,26,-,32,26</sub> | 13.6<br><sub>6,12,-,18,9</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 6.4<br><sub>4,7,-,8,3</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 8.9<br><sub>12,5,-,4,11</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>0,2,-,3,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.5 | 2.8 | 28.9 |
| Isaac Okoro (CHI) | 99% | 25.5<br><sub>27,18,19,34,28</sub> | 8.9<br><sub>2,5,1,9,18</sub> | 8.5 · –<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>5,0,4,3,7</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>2,3,2,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0<br><sub>0,1,0,1,3</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.4 | 0.9 | 13.7 |
| Jalen Smith (CHI) | 99% | 24.3<br><sub>31,26,18,24,24</sub> | 12.8<br><sub>26,13,2,14,4</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>1,10,5,9,10</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>4,4,1,1,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>6,2,0,3,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.5 | 0.8 | 1.4 | 22.4 |
| Tre Jones (CHI) | 99% | 22.8<br><sub>20,19,24,20,25</sub> | 14.0<br><sub>16,13,10,17,11</sub> |  | 2.8<br><sub>3,4,5,3,0</sub> |  | 4.7<br><sub>7,1,6,1,5</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 1.0 | 0.2 | 1.6 | 21.5 |
| Buddy Hield (CHI) | 96% | 20.8<br><sub>17,30,16,22,18</sub> | 11.6<br><sub>6,17,11,10,14</sub> |  | 3.1<br><sub>1,8,1,5,3</sub> |  | 1.7<br><sub>0,1,0,1,1</sub> |  | 2.0<br><sub>2,5,3,1,4</sub> |  | 0.8 | 0.2 | 1.1 | 16.4 |
| Nic Claxton (CHI) | 98% | 20.6<br><sub>17,17,18,24,24</sub> | 8.3<br><sub>4,4,11,5,15</sub> |  | 5.1<br><sub>3,5,3,6,5</sub> |  | 1.6<br><sub>3,0,0,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 1.1 | 15.0 |
| Jordan Hawkins (CHI) | 91% | 18.5<br><sub>31,21,12,-,28</sub> | 9.4<br><sub>18,0,3,-,19</sub> |  | 2.1<br><sub>4,1,1,-,1</sub> |  | 1.3<br><sub>3,2,3,-,0</sub> |  | 1.3<br><sub>5,0,0,-,3</sub> |  | 0.5 | 0.2 | 0.8 | 12.8 |
| Patrick Williams (CHI) | 97% | 17.3<br><sub>17,14,18,18,16</sub> | 6.4<br><sub>8,6,5,0,3</sub> |  | 2.5<br><sub>6,1,1,1,0</sub> |  | 1.3<br><sub>0,0,2,3,2</sub> |  | 0.8<br><sub>2,2,1,0,1</sub> |  | 0.6 | 0.3 | 1.0 | 10.2 |
| Noa Essengue (CHI) | 98% | 13.4<br><sub>17,25,19,13,15</sub> | 6.0<br><sub>11,9,6,9,4</sub> |  | 3.0<br><sub>5,4,3,2,3</sub> |  | 0.7<br><sub>1,0,1,0,1</sub> |  | 0.6<br><sub>2,1,2,1,0</sub> |  | 0.5 | 0.2 | 0.8 | 9.7 |
| Zach Collins (CHI) | 52% | 9.4<br><sub>-,3,12,-,-</sub> | 4.1<br><sub>-,5,7,-,-</sub> |  | 2.5<br><sub>-,1,1,-,-</sub> |  | 1.0<br><sub>-,1,0,-,-</sub> |  | 0.3<br><sub>-,1,1,-,-</sub> |  | 0.3 | 0.3 | 0.6 | 7.6 |
| Jaylin Sellers (CHI) | 88% | 8.6<br><sub>-,-,26,-,-</sub> | 4.0<br><sub>-,-,13,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 1.4<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,3,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.1 |
| Dailyn Swain (CHI) | 52% | 7.2<br><sub>-,3,24,-,-</sub> | 2.9<br><sub>-,0,12,-,-</sub> |  | 1.0<br><sub>-,0,2,-,-</sub> |  | 0.9<br><sub>-,1,3,-,-</sub> |  | 0.2<br><sub>-,0,2,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.9 |
| Orlando Robinson (CHI) | 25% | 6.9<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.4 |
| Tobe Awaka (CHI) | 48% | 6.5<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.4 | 5.0 |
| Drew Peterson (CHI) | 52% | 5.2<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 2.8 |
| Davion Mitchell (MIA) | 99% | 35.2<br><sub>37,37,34,24,38</sub> | 14.6<br><sub>16,16,11,7,15</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>2,2,2,3,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 8.3<br><sub>9,12,8,5,7</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>3,2,1,1,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.4 | 0.3 | 2.3 | 25.8 |
| Bam Adebayo (MIA) | 99% | 34.0<br><sub>36,35,34,23,31</sub> | 20.2<br><sub>8,23,20,20,11</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 9.9<br><sub>10,13,1,11,14</sub> | 8.5<br><sub>o 56% · u 44%</sub> | 3.9<br><sub>5,9,1,6,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>0,2,1,3,0</sub> |  | 1.5 | 0.7 | 1.7 | 34.1 |
| Giannis Antetokounmpo (MIA) | 88% | 32.8<br><sub>32,34,-,27,33</sub> | 28.9<br><sub>27,29,-,21,23</sub> | 29.5 · –<br><sub>o 47% · u 53%</sub> | 12.5<br><sub>9,13,-,4,16</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>5,3,-,7,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 0.5<br><sub>2,1,-,0,1</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 1.1 | 1.0 | 3.3 | 47.2 |
| Pelle Larsson (MIA) | 100% | 24.9<br><sub>29,17,29,23,-</sub> | 9.9<br><sub>13,0,14,10,-</sub> | 10.5 · – | 3.2<br><sub>1,1,6,1,-</sub> | 2.5 | 2.8<br><sub>3,2,2,1,-</sub> | 2.5 | 0.8<br><sub>1,0,0,0,-</sub> | 0.5 | 1.0 | 0.2 | 1.5 | 15.9 |
| Klay Thompson (MIA) | 97% | 22.6<br><sub>28,29,19,23,22</sub> | 11.8<br><sub>27,18,6,12,15</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>3,4,1,4,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.8<br><sub>1,1,4,5,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.3<br><sub>7,3,0,4,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 0.6 | 0.5 | 0.9 | 15.6 |
| Ryan Conwell (MIA) | 98% | 21.0<br><sub>23,27,20,19,28</sub> | 8.4<br><sub>4,13,8,19,17</sub> |  | 2.5<br><sub>5,2,3,0,4</sub> |  | 1.3<br><sub>2,3,1,1,0</sub> |  | 1.4<br><sub>0,3,2,5,4</sub> |  | 0.8 | 0.2 | 0.9 | 12.2 |
| Andrew Wiggins (MIA) | 99% | 20.7<br><sub>23,18,21,22,19</sub> | 8.5<br><sub>5,8,10,12,5</sub> |  | 2.7<br><sub>4,1,5,3,0</sub> |  | 1.5<br><sub>1,0,2,3,0</sub> |  | 1.0<br><sub>1,1,2,2,1</sub> |  | 0.8 | 0.6 | 0.8 | 12.7 |
| Bobby Portis (MIA) | 99% | 15.2<br><sub>17,14,17,21,15</sub> | 7.2<br><sub>2,8,11,10,12</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>5,8,6,5,7</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 0.8<br><sub>1,1,0,0,0</sub> |  | 0.8<br><sub>0,2,1,2,4</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.5 | 0.2 | 0.6 | 12.6 |
| Nikola Jovic (MIA) | 76% | 13.4<br><sub>5,13,27,13,17</sub> | 5.2<br><sub>1,0,12,8,6</sub> |  | 2.6<br><sub>2,1,5,2,4</sub> |  | 1.8<br><sub>0,3,9,3,1</sub> |  | 0.6<br><sub>0,0,2,2,2</sub> |  | 0.5 | 0.3 | 0.6 | 9.6 |
| Myron Gardner (MIA) | 91% | 12.5<br><sub>10,15,15,3,27</sub> | 4.0<br><sub>2,10,6,0,0</sub> |  | 3.0<br><sub>2,0,4,0,7</sub> |  | 0.9<br><sub>0,0,0,0,3</sub> |  | 0.4<br><sub>0,2,0,0,0</sub> |  | 0.5 | 0.3 | 0.5 | 8.0 |
| Dru Smith (MIA) | 58% | 9.4<br><sub>-,-,3,23,10</sub> | 3.0<br><sub>-,-,0,6,0</sub> |  | 1.4<br><sub>-,-,0,4,1</sub> |  | 1.5<br><sub>-,-,0,6,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.9 | 0.2 | 0.5 | 5.9 |
| Simone Fontecchio (MIA) | 52% | 8.2<br><sub>-,-,17,8,-</sub> | 4.1<br><sub>-,-,10,6,-</sub> |  | 1.5<br><sub>-,-,3,0,-</sub> |  | 0.7<br><sub>-,-,1,1,-</sub> |  | 0.4<br><sub>-,-,2,2,-</sub> |  | 0.3 | 0.1 | 0.3 | 6.2 |
| Tim Hardaway Jr. (MIA) | 35% | 8.1<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.7 |
| Keshad Johnson (MIA) | 52% | 6.1<br><sub>-,-,-,6,-</sub> | 2.9<br><sub>-,-,-,0,-</sub> |  | 1.5<br><sub>-,-,-,2,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.7 |
| Nick Richards (MIA) | 48% | 5.8<br><sub>-,-,4,7,-</sub> | 2.6<br><sub>-,-,2,8,-</sub> |  | 2.3<br><sub>-,-,2,3,-</sub> |  | 0.3<br><sub>-,-,0,1,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.1 | 0.3 | 0.4 | 5.2 |
| Tre Donaldson (MIA) | 48% | 5.3<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.9 | 3.0 |
| Vladislav Goldin (MIA) | 38% | 5.3<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.4 | 4.0 |

</details>


### MIL @ DAL
Out: Sergio de Larrea (DAL), Dereck Lively II (DAL), Kasparas Jakucionis (MIL), Kam Jones (MIL), Myles Turner (MIL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.6–118.1 | MIL 30% | 3.35 / 1.43 | DAL -7.5 | 228.5 | DAL -7.5 covers 50%; o231.5 44% |
| Expected (weighted by chance each plays) | 111.0–118.9 | MIL 29% | 3.47 / 1.40 | DAL -7.5 | 229.5 | DAL -7.5 covers 51%; o231.5 47% |
| if Kyrie Irving plays | 110.6–118.8 | MIL 28% | 3.52 / 1.40 | DAL -8.5 | 229.5 | DAL -7.5 covers 52%; o231.5 46% |
| if Kyle Kuzma plays | 111.1–118.8 | MIL 29% | 3.40 / 1.42 | DAL -7.5 | 229.5 | DAL -7.5 covers 51%; o231.5 47% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kyrie Irving (DAL) | Doubtful | 20% | 32.0 | 20.7 | 4.1 | 5.1 | 2.8 | 1.2 | 0.5 | 1.8 | 30.0 | full tables below |
| Moussa Cisse (DAL) | Questionable | 55% | 6.6 | 2.2 | 2.6 | 0.2 | 0.0 | 0.3 | 0.5 | 0.3 | 5.0 | small |
| Jett Howard (DAL) | Questionable | 55% | 7.0 | 3.3 | 0.8 | 0.5 | 0.3 | 0.1 | 0.1 | 0.3 | 4.6 | small |
| Kyle Kuzma (MIL) | Questionable | 55% | 26.4 | 12.8 | 4.6 | 2.5 | 1.5 | 0.6 | 0.5 | 1.7 | 19.9 | full tables below |

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 99% | 34.6<br><sub>32,35,30,38,32</sub> | 22.7<br><sub>19,19,20,25,17</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>3,5,4,5,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.5<br><sub>6,7,3,7,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 3.0<br><sub>2,3,4,5,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.3 | 3.0 | 33.0 |
| Jaime Jaquez Jr. | 99% | 30.0<br><sub>-,21,25,32,31</sub> | 16.2<br><sub>-,4,19,20,22</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>-,3,8,7,0</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 4.1<br><sub>-,3,3,5,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>-,0,1,2,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.3 | 2.0 | 25.5 |
| Kel'el Ware | 99% | 27.7<br><sub>29,30,32,28,27</sub> | 12.5<br><sub>20,18,8,9,13</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 9.8<br><sub>11,13,9,10,9</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>5,2,1,1,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0<br><sub>2,0,0,3,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.9 | 1.6 | 1.5 | 23.9 |
| Ryan Rollins | 99% | 27.2<br><sub>34,33,29,17,20</sub> | 13.6<br><sub>21,13,12,4,5</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>7,0,5,1,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.9<br><sub>8,6,5,2,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>5,3,2,0,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.4 | 2.5 | 22.7 |
| Brayden Burries | 99% | 25.8<br><sub>15,19,22,26,25</sub> | 12.4<br><sub>7,10,7,13,14</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>5,9,3,8,1</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>3,1,5,2,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>0,1,1,1,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.0 | 0.2 | 1.7 | 21.5 |
| Pete Nance | 98% | 24.4<br><sub>19,18,13,22,29</sub> | 7.6<br><sub>7,8,5,10,12</sub> |  | 4.0<br><sub>5,5,2,3,3</sub> |  | 1.9<br><sub>3,2,0,1,3</sub> |  | 1.2<br><sub>1,2,1,2,4</sub> |  | 0.6 | 0.5 | 0.9 | 13.5 |
| Nate Ament | 98% | 20.8<br><sub>16,10,16,25,23</sub> | 7.1<br><sub>0,0,2,19,4</sub> |  | 3.8<br><sub>2,1,0,5,4</sub> |  | 1.0<br><sub>1,0,1,2,0</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.4 | 1.1 | 11.8 |
| Ousmane Dieng | 86% | 18.9<br><sub>31,23,26,11,17</sub> | 7.4<br><sub>17,7,9,4,2</sub> |  | 3.2<br><sub>7,3,6,1,1</sub> |  | 3.0<br><sub>7,4,6,1,5</sub> |  | 0.9<br><sub>3,1,1,1,0</sub> |  | 0.5 | 0.2 | 1.1 | 13.7 |
| AJ Green | 91% | 16.7<br><sub>23,20,17,15,15</sub> | 6.6<br><sub>17,12,13,5,6</sub> |  | 1.7<br><sub>3,4,2,1,1</sub> |  | 1.3<br><sub>2,2,1,1,2</sub> |  | 1.2<br><sub>5,4,4,1,2</sub> |  | 0.3 | 0.1 | 0.6 | 9.6 |
| Cormac Ryan | 58% | 14.1<br><sub>-,-,-,-,5</sub> | 6.0<br><sub>-,-,-,-,6</sub> |  | 1.8<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> |  | 0.6 | 0.2 | 1.0 | 8.9 |
| Jericho Sims | 52% | 13.1<br><sub>-,-,7,-,12</sub> | 2.8<br><sub>-,-,1,-,2</sub> |  | 3.4<br><sub>-,-,1,-,6</sub> |  | 1.0<br><sub>-,-,0,-,1</sub> |  | 0.0<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.2 | 0.7 | 7.2 |
| Gary Trent Jr. | 40% | 12.4<br><sub>-,-,-,-,-</sub> | 5.4<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 6.9 |
| Caris LeVert | 63% | 11.3<br><sub>16,-,4,-,5</sub> | 3.7<br><sub>6,-,0,-,0</sub> |  | 1.5<br><sub>1,-,0,-,0</sub> |  | 1.2<br><sub>1,-,0,-,1</sub> |  | 0.2<br><sub>0,-,0,-,0</sub> |  | 0.5 | 0.3 | 0.6 | 6.4 |

</details>

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 36.3<br><sub>42,31,40,41,37</sub> | 28.5<br><sub>34,17,28,38,25</sub> | 27.5 · –<br><sub>o 50% · u 50%</sub> | 7.3<br><sub>7,7,8,7,8</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 7.3<br><sub>8,5,10,8,10</sub> | 8.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>1,2,1,2,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.8 | 1.1 | 3.1 | 43.1 |
| P.J. Washington | 99% | 32.6<br><sub>25,21,44,39,28</sub> | 16.0<br><sub>7,11,19,18,15</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 7.2<br><sub>6,7,8,8,5</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>1,2,0,2,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>1,1,4,4,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.9 | 1.5 | 25.0 |
| Daniel Gafford | 99% | 28.2<br><sub>21,18,33,33,31</sub> | 13.8<br><sub>8,2,5,32,22</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 8.4<br><sub>8,1,8,11,9</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>1,3,0,5,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.3<br><sub>0,0,0,3,2</sub> |  | 1.1 | 1.9 | 1.3 | 24.5 |
| Zaccharie Risacher | 99% | 23.5<br><sub>31,25,22,23,15</sub> | 9.2<br><sub>10,3,6,6,3</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>6,2,2,4,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.3<br><sub>1,1,0,2,1</sub> |  | 1.0<br><sub>1,1,0,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.7 | 0.9 | 15.1 |
| Caleb Martin | 98% | 21.2<br><sub>14,-,-,-,16</sub> | 7.0<br><sub>5,-,-,-,7</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>3,-,-,-,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>4,-,-,-,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.9<br><sub>1,-,-,-,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.3 | 0.7 | 13.0 |
| Naji Marshall | 98% | 20.9<br><sub>31,20,19,5,19</sub> | 10.9<br><sub>14,9,4,0,9</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>2,1,5,1,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.7<br><sub>5,0,2,0,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.8<br><sub>2,0,0,0,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.1 | 1.2 | 16.6 |
| Max Christie | 99% | 18.9<br><sub>20,22,16,17,14</sub> | 8.2<br><sub>16,17,7,3,3</sub> |  | 2.3<br><sub>3,4,0,2,1</sub> |  | 1.3<br><sub>2,1,0,0,1</sub> |  | 1.3<br><sub>2,5,1,1,1</sub> |  | 0.5 | 0.3 | 0.8 | 11.8 |
| Morez Johnson Jr. | 99% | 17.6<br><sub>26,23,15,14,18</sub> | 7.3<br><sub>4,8,10,4,9</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.9<br><sub>4,4,3,2,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>4,2,1,1,2</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.2 | 1.1 | 13.0 |
| Santi Aldama | 98% | 17.5<br><sub>12,22,2,32,21</sub> | 8.4<br><sub>6,17,0,5,10</sub> |  | 4.2<br><sub>3,4,0,11,3</sub> |  | 1.4<br><sub>2,0,0,3,1</sub> |  | 1.0<br><sub>0,1,0,1,2</sub> |  | 0.5 | 0.4 | 0.8 | 14.1 |
| Walter Clayton Jr. | 98% | 16.4<br><sub>18,18,12,5,4</sub> | 6.9<br><sub>9,2,2,0,8</sub> |  | 2.2<br><sub>0,2,2,0,0</sub> |  | 2.8<br><sub>3,4,1,1,0</sub> |  | 0.9<br><sub>1,0,0,0,2</sub> |  | 0.5 | 0.1 | 1.2 | 12.0 |
| Marcus Sasser | 48% | 12.1<br><sub>-,1,-,-,-</sub> | 4.8<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 1.6<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.5 | 0.1 | 0.6 | 7.5 |
| Tobi Lawal | 28% | 6.7<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.5 |

</details>

<details><summary>if Kyle Kuzma plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 36.2<br><sub>42,31,40,41,37</sub> | 28.5<br><sub>34,17,28,38,25</sub> | 27.5 · –<br><sub>o 50% · u 50%</sub> | 7.3<br><sub>7,7,8,7,8</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 7.3<br><sub>8,5,10,8,10</sub> | 8.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>1,2,1,2,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.8 | 1.1 | 3.1 | 43.1 |
| P.J. Washington (DAL) | 99% | 32.6<br><sub>25,21,44,39,28</sub> | 16.1<br><sub>7,11,19,18,15</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 7.2<br><sub>6,7,8,8,5</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>1,2,0,2,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>1,1,4,4,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.9 | 1.5 | 25.1 |
| Daniel Gafford (DAL) | 99% | 28.1<br><sub>21,18,33,33,31</sub> | 13.8<br><sub>8,2,5,32,22</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 8.4<br><sub>8,1,8,11,9</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>1,3,0,5,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.3<br><sub>0,0,0,3,2</sub> |  | 1.1 | 1.9 | 1.3 | 24.5 |
| Zaccharie Risacher (DAL) | 99% | 23.6<br><sub>31,25,22,23,15</sub> | 9.3<br><sub>10,3,6,6,3</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>6,2,2,4,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.3<br><sub>1,1,0,2,1</sub> |  | 1.0<br><sub>1,1,0,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.7 | 0.9 | 15.2 |
| Caleb Martin (DAL) | 98% | 21.2<br><sub>14,-,-,-,16</sub> | 7.0<br><sub>5,-,-,-,7</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>3,-,-,-,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>4,-,-,-,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.9<br><sub>1,-,-,-,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.3 | 0.7 | 13.1 |
| Naji Marshall (DAL) | 98% | 20.9<br><sub>31,20,19,5,19</sub> | 10.9<br><sub>14,9,4,0,9</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>2,1,5,1,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.8<br><sub>5,0,2,0,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.8<br><sub>2,0,0,0,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.1 | 1.2 | 16.6 |
| Max Christie (DAL) | 99% | 18.9<br><sub>20,22,16,17,14</sub> | 8.2<br><sub>16,17,7,3,3</sub> |  | 2.3<br><sub>3,4,0,2,1</sub> |  | 1.3<br><sub>2,1,0,0,1</sub> |  | 1.3<br><sub>2,5,1,1,1</sub> |  | 0.5 | 0.3 | 0.8 | 11.8 |
| Morez Johnson Jr. (DAL) | 99% | 17.6<br><sub>26,23,15,14,18</sub> | 7.3<br><sub>4,8,10,4,9</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.9<br><sub>4,4,3,2,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>4,2,1,1,2</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.2 | 1.0 | 13.0 |
| Santi Aldama (DAL) | 98% | 17.5<br><sub>12,22,2,32,21</sub> | 8.4<br><sub>6,17,0,5,10</sub> |  | 4.2<br><sub>3,4,0,11,3</sub> |  | 1.5<br><sub>2,0,0,3,1</sub> |  | 1.0<br><sub>0,1,0,1,2</sub> |  | 0.6 | 0.4 | 0.8 | 14.1 |
| Walter Clayton Jr. (DAL) | 98% | 16.4<br><sub>18,18,12,5,4</sub> | 6.9<br><sub>9,2,2,0,8</sub> |  | 2.3<br><sub>0,2,2,0,0</sub> |  | 2.8<br><sub>3,4,1,1,0</sub> |  | 0.9<br><sub>1,0,0,0,2</sub> |  | 0.5 | 0.1 | 1.2 | 12.1 |
| Marcus Sasser (DAL) | 48% | 12.0<br><sub>-,1,-,-,-</sub> | 4.8<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 1.6<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.5 | 0.1 | 0.6 | 7.4 |
| Tobi Lawal (DAL) | 28% | 6.7<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.4 |
| Tyler Herro (MIL) | 99% | 33.0<br><sub>32,35,30,38,32</sub> | 21.1<br><sub>19,19,20,25,17</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>3,5,4,5,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>6,7,3,7,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>2,3,4,5,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.3 | 2.8 | 30.9 |
| Jaime Jaquez Jr. (MIL) | 99% | 27.6<br><sub>-,21,25,32,31</sub> | 14.5<br><sub>-,4,19,20,22</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>-,3,8,7,0</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 3.6<br><sub>-,3,3,5,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>-,0,1,2,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.3 | 1.8 | 22.9 |
| Kyle Kuzma (MIL) | 100% | 26.4<br><sub>26,30,16,26,-</sub> | 12.8<br><sub>18,23,4,10,-</sub> | 11.5 · – | 4.6<br><sub>9,8,0,2,-</sub> | 3.5 | 2.5<br><sub>2,4,0,2,-</sub> | 2.5 | 1.5<br><sub>2,3,0,1,-</sub> | 1.5 | 0.6 | 0.5 | 1.7 | 19.9 |
| Kel'el Ware (MIL) | 99% | 24.9<br><sub>29,30,32,28,27</sub> | 11.3<br><sub>20,18,8,9,13</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 8.7<br><sub>11,13,9,10,9</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>5,2,1,1,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.9<br><sub>2,0,0,3,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.8 | 1.4 | 1.4 | 21.4 |
| Ryan Rollins (MIL) | 99% | 24.8<br><sub>34,33,29,17,20</sub> | 11.9<br><sub>21,13,12,4,5</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>7,0,5,1,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.4<br><sub>8,6,5,2,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>5,3,2,0,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.3 | 2.2 | 20.1 |
| Brayden Burries (MIL) | 99% | 23.4<br><sub>15,19,22,26,25</sub> | 11.3<br><sub>7,10,7,13,14</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 5.4<br><sub>5,9,3,8,1</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>3,1,5,2,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1<br><sub>0,1,1,1,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.9 | 0.2 | 1.5 | 19.6 |
| Pete Nance (MIL) | 98% | 19.8<br><sub>19,18,13,22,29</sub> | 6.2<br><sub>7,8,5,10,12</sub> |  | 3.2<br><sub>5,5,2,3,3</sub> |  | 1.6<br><sub>3,2,0,1,3</sub> |  | 0.9<br><sub>1,2,1,2,4</sub> |  | 0.4 | 0.4 | 0.7 | 10.9 |
| Nate Ament (MIL) | 98% | 17.5<br><sub>16,10,16,25,23</sub> | 6.1<br><sub>0,0,2,19,4</sub> |  | 3.2<br><sub>2,1,0,5,4</sub> |  | 0.8<br><sub>1,0,1,2,0</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 0.5 | 0.3 | 1.0 | 10.1 |
| Ousmane Dieng (MIL) | 86% | 16.4<br><sub>31,23,26,11,17</sub> | 6.1<br><sub>17,7,9,4,2</sub> |  | 2.8<br><sub>7,3,6,1,1</sub> |  | 2.5<br><sub>7,4,6,1,5</sub> |  | 0.7<br><sub>3,1,1,1,0</sub> |  | 0.5 | 0.2 | 0.9 | 11.4 |
| AJ Green (MIL) | 91% | 14.9<br><sub>23,20,17,15,15</sub> | 5.6<br><sub>17,12,13,5,6</sub> |  | 1.6<br><sub>3,4,2,1,1</sub> |  | 1.1<br><sub>2,2,1,1,2</sub> |  | 1.0<br><sub>5,4,4,1,2</sub> |  | 0.3 | 0.1 | 0.5 | 8.3 |
| Cormac Ryan (MIL) | 58% | 13.3<br><sub>-,-,-,-,5</sub> | 5.8<br><sub>-,-,-,-,6</sub> |  | 1.7<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.7<br><sub>-,-,-,-,2</sub> |  | 0.6 | 0.2 | 0.9 | 8.6 |
| Jericho Sims (MIL) | 52% | 11.9<br><sub>-,-,7,-,12</sub> | 2.6<br><sub>-,-,1,-,2</sub> |  | 3.0<br><sub>-,-,1,-,6</sub> |  | 0.9<br><sub>-,-,0,-,1</sub> |  | 0.0<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.2 | 0.7 | 6.5 |
| Gary Trent Jr. (MIL) | 40% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.0 | 0.3 | 4.8 |
| Caris LeVert (MIL) | 63% | 8.2<br><sub>16,-,4,-,5</sub> | 2.6<br><sub>6,-,0,-,0</sub> |  | 1.1<br><sub>1,-,0,-,0</sub> |  | 0.9<br><sub>1,-,0,-,1</sub> |  | 0.1<br><sub>0,-,0,-,0</sub> |  | 0.3 | 0.2 | 0.5 | 4.6 |

</details>

<details><summary>if Kyrie Irving plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 34.1<br><sub>42,31,40,41,37</sub> | 25.6<br><sub>34,17,28,38,25</sub> | 27.5 · –<br><sub>o 50% · u 50%</sub> | 7.0<br><sub>7,7,8,7,8</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 6.9<br><sub>8,5,10,8,10</sub> | 8.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>1,2,1,2,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.7 | 1.0 | 2.8 | 39.6 |
| Kyrie Irving (DAL) | 100% | 32.0<br><sub>-,29,37,30,35</sub> | 20.7<br><sub>-,15,15,16,18</sub> |  | 4.1<br><sub>-,2,5,4,4</sub> |  | 5.1<br><sub>-,4,6,8,6</sub> |  | 2.8<br><sub>-,1,0,2,0</sub> |  | 1.2 | 0.5 | 1.8 | 30.0 |
| P.J. Washington (DAL) | 99% | 29.8<br><sub>25,21,44,39,28</sub> | 14.1<br><sub>7,11,19,18,15</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 6.7<br><sub>6,7,8,8,5</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>1,2,0,2,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>1,1,4,4,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.8 | 1.4 | 22.4 |
| Daniel Gafford (DAL) | 99% | 25.5<br><sub>21,18,33,33,31</sub> | 12.3<br><sub>8,2,5,32,22</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 7.6<br><sub>8,1,8,11,9</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>1,3,0,5,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.2<br><sub>0,0,0,3,2</sub> |  | 1.0 | 1.7 | 1.2 | 21.9 |
| Zaccharie Risacher (DAL) | 99% | 20.1<br><sub>31,25,22,23,15</sub> | 7.9<br><sub>10,3,6,6,3</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>6,2,2,4,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.1<br><sub>1,1,0,2,1</sub> |  | 0.8<br><sub>1,1,0,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.6 | 0.8 | 12.9 |
| Naji Marshall (DAL) | 98% | 19.0<br><sub>31,20,19,5,19</sub> | 9.5<br><sub>14,9,4,0,9</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>2,1,5,1,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>5,0,2,0,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.7<br><sub>2,0,0,0,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.1 | 1.1 | 14.8 |
| Caleb Martin (DAL) | 98% | 18.7<br><sub>14,-,-,-,16</sub> | 6.2<br><sub>5,-,-,-,7</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>3,-,-,-,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>4,-,-,-,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.8<br><sub>1,-,-,-,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.3 | 0.7 | 11.6 |
| Santi Aldama (DAL) | 98% | 15.5<br><sub>12,22,2,32,21</sub> | 7.2<br><sub>6,17,0,5,10</sub> |  | 3.8<br><sub>3,4,0,11,3</sub> |  | 1.4<br><sub>2,0,0,3,1</sub> |  | 0.8<br><sub>0,1,0,1,2</sub> |  | 0.5 | 0.3 | 0.7 | 12.3 |
| Max Christie (DAL) | 99% | 15.3<br><sub>20,22,16,17,14</sub> | 6.4<br><sub>16,17,7,3,3</sub> |  | 1.9<br><sub>3,4,0,2,1</sub> |  | 1.0<br><sub>2,1,0,0,1</sub> |  | 1.0<br><sub>2,5,1,1,1</sub> |  | 0.5 | 0.3 | 0.6 | 9.3 |
| Morez Johnson Jr. (DAL) | 99% | 15.3<br><sub>26,23,15,14,18</sub> | 6.3<br><sub>4,8,10,4,9</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.5<br><sub>4,4,3,2,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>4,2,1,1,2</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.9 | 11.3 |
| Walter Clayton Jr. (DAL) | 98% | 10.2<br><sub>18,18,12,5,4</sub> | 4.1<br><sub>9,2,2,0,8</sub> |  | 1.4<br><sub>0,2,2,0,0</sub> |  | 1.7<br><sub>3,4,1,1,0</sub> |  | 0.4<br><sub>1,0,0,0,2</sub> |  | 0.4 | 0.1 | 0.8 | 7.2 |
| Marcus Sasser (DAL) | 48% | 7.3<br><sub>-,1,-,-,-</sub> | 3.0<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 1.0<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.7 |
| Tobi Lawal (DAL) | 28% | 6.0<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.0 |
| Tyler Herro (MIL) | 99% | 34.6<br><sub>32,35,30,38,32</sub> | 22.8<br><sub>19,19,20,25,17</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>3,5,4,5,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.5<br><sub>6,7,3,7,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 3.0<br><sub>2,3,4,5,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.3 | 3.0 | 33.0 |
| Jaime Jaquez Jr. (MIL) | 99% | 29.9<br><sub>-,21,25,32,31</sub> | 16.2<br><sub>-,4,19,20,22</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>-,3,8,7,0</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 4.1<br><sub>-,3,3,5,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>-,0,1,2,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.3 | 2.0 | 25.5 |
| Kel'el Ware (MIL) | 99% | 27.7<br><sub>29,30,32,28,27</sub> | 12.5<br><sub>20,18,8,9,13</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 9.8<br><sub>11,13,9,10,9</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>5,2,1,1,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0<br><sub>2,0,0,3,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.9 | 1.6 | 1.5 | 23.9 |
| Ryan Rollins (MIL) | 99% | 27.2<br><sub>34,33,29,17,20</sub> | 13.6<br><sub>21,13,12,4,5</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>7,0,5,1,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.9<br><sub>8,6,5,2,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>5,3,2,0,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.4 | 2.5 | 22.7 |
| Brayden Burries (MIL) | 99% | 25.9<br><sub>15,19,22,26,25</sub> | 12.5<br><sub>7,10,7,13,14</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>5,9,3,8,1</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>3,1,5,2,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>0,1,1,1,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.0 | 0.2 | 1.7 | 21.7 |
| Pete Nance (MIL) | 98% | 24.3<br><sub>19,18,13,22,29</sub> | 7.7<br><sub>7,8,5,10,12</sub> |  | 4.0<br><sub>5,5,2,3,3</sub> |  | 2.0<br><sub>3,2,0,1,3</sub> |  | 1.1<br><sub>1,2,1,2,4</sub> |  | 0.6 | 0.5 | 0.9 | 13.6 |
| Nate Ament (MIL) | 98% | 20.8<br><sub>16,10,16,25,23</sub> | 7.1<br><sub>0,0,2,19,4</sub> |  | 3.8<br><sub>2,1,0,5,4</sub> |  | 1.0<br><sub>1,0,1,2,0</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.4 | 1.1 | 11.8 |
| Ousmane Dieng (MIL) | 86% | 19.0<br><sub>31,23,26,11,17</sub> | 7.4<br><sub>17,7,9,4,2</sub> |  | 3.2<br><sub>7,3,6,1,1</sub> |  | 3.1<br><sub>7,4,6,1,5</sub> |  | 0.9<br><sub>3,1,1,1,0</sub> |  | 0.5 | 0.2 | 1.1 | 13.8 |
| AJ Green (MIL) | 91% | 16.7<br><sub>23,20,17,15,15</sub> | 6.5<br><sub>17,12,13,5,6</sub> |  | 1.7<br><sub>3,4,2,1,1</sub> |  | 1.3<br><sub>2,2,1,1,2</sub> |  | 1.2<br><sub>5,4,4,1,2</sub> |  | 0.3 | 0.1 | 0.6 | 9.6 |
| Cormac Ryan (MIL) | 58% | 14.2<br><sub>-,-,-,-,5</sub> | 6.0<br><sub>-,-,-,-,6</sub> |  | 1.8<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> |  | 0.6 | 0.2 | 1.0 | 8.9 |
| Jericho Sims (MIL) | 52% | 13.0<br><sub>-,-,7,-,12</sub> | 2.8<br><sub>-,-,1,-,2</sub> |  | 3.4<br><sub>-,-,1,-,6</sub> |  | 1.0<br><sub>-,-,0,-,1</sub> |  | 0.0<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.2 | 0.7 | 7.2 |
| Gary Trent Jr. (MIL) | 40% | 12.4<br><sub>-,-,-,-,-</sub> | 5.4<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.0 | 0.5 | 6.9 |
| Caris LeVert (MIL) | 63% | 11.3<br><sub>16,-,4,-,5</sub> | 3.8<br><sub>6,-,0,-,0</sub> |  | 1.5<br><sub>1,-,0,-,0</sub> |  | 1.2<br><sub>1,-,0,-,1</sub> |  | 0.3<br><sub>0,-,0,-,0</sub> |  | 0.5 | 0.3 | 0.6 | 6.4 |

</details>


### GSW @ MEM
Out: Cameron Boozer (MEM), GG Jackson (MEM), Ty Jerome (MEM), Jimmy Butler III (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer AST under 7.5 | GSW @ MEM | draftkings | 2.03 | 2.03 | 1.67 | 59.8% | 46.0% | 49.3% | +0.1% | +21.4% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.8–112.1 | GSW 44% | 2.29 / 1.77 | MEM -2.5 | 221.5 | MEM +1.5 covers 59%; o223.5 46% |
| Expected (weighted by chance each plays) | 110.3–112.0 | GSW 46% | 2.19 / 1.84 | MEM -1.5 | 222.5 | MEM +1.5 covers 58%; o223.5 47% |
| if Draymond Green plays | 110.6–111.8 | GSW 47% | 2.13 / 1.89 | MEM -1.5 | 222.5 | MEM +1.5 covers 56%; o223.5 47% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Gary Payton II (GSW) | Questionable | 55% | 12.9 | 4.6 | 2.4 | 0.9 | 0.3 | 0.7 | 0.2 | 0.6 | 7.9 | small |
| Draymond Green (GSW) | Questionable | 55% | 23.6 | 5.7 | 4.5 | 4.7 | 0.7 | 0.8 | 0.7 | 2.0 | 14.9 | full tables below |

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 98% | 35.6<br><sub>34,36,37,33,37</sub> | 16.4<br><sub>24,21,12,23,24</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 5.4<br><sub>2,3,9,7,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>2,5,1,7,6</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>5,3,3,3,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.3 | 1.8 | 25.9 |
| Yaxel Lendeborg | 99% | 34.5<br><sub>38,34,26,33,36</sub> | 18.2<br><sub>26,22,8,25,27</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 8.0<br><sub>8,8,9,9,7</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>6,3,4,8,9</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>3,4,0,0,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.8 | 2.9 | 30.4 |
| Stephen Curry | 98% | 30.3<br><sub>-,-,31,27,30</sub> | 24.3<br><sub>-,-,47,23,24</sub> | 24.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>-,-,2,1,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 4.4<br><sub>-,-,3,6,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 4.1<br><sub>-,-,9,6,3</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.4 | 2.5 | 32.2 |
| De'Anthony Melton | 84% | 24.7<br><sub>30,24,22,-,24</sub> | 10.1<br><sub>3,13,6,-,10</sub> |  | 3.7<br><sub>6,1,5,-,3</sub> |  | 3.2<br><sub>9,3,3,-,3</sub> |  | 1.6<br><sub>1,1,0,-,2</sub> |  | 1.4 | 0.5 | 1.9 | 17.1 |
| Gui Santos | 98% | 23.0<br><sub>17,25,22,24,25</sub> | 8.8<br><sub>4,9,13,16,6</sub> | 9.5 · –<br><sub>o 44% · u 56%</sub> | 4.2<br><sub>0,5,8,1,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>2,3,1,6,4</sub> |  | 1.0<br><sub>0,1,2,4,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.9 | 0.4 | 1.4 | 15.4 |
| Charles Bassey | 99% | 20.7<br><sub>23,22,18,21,24</sub> | 9.2<br><sub>17,7,14,14,12</sub> | 10.5 · –<br><sub>o 42% · u 58%</sub> | 8.0<br><sub>12,6,11,9,7</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 1.1<br><sub>0,3,1,0,3</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.4 | 18.4 |
| Georges Niang | 99% | 19.3<br><sub>20,14,25,24,18</sub> | 6.8<br><sub>9,5,2,9,6</sub> |  | 2.7<br><sub>4,0,4,3,2</sub> |  | 1.1<br><sub>2,0,0,4,0</sub> |  | 1.1<br><sub>3,1,0,1,2</sub> |  | 0.4 | 0.2 | 0.9 | 10.7 |
| Al Horford | 99% | 17.5<br><sub>16,16,7,22,21</sub> | 4.7<br><sub>2,5,0,12,5</sub> |  | 4.0<br><sub>7,5,3,4,4</sub> |  | 1.9<br><sub>1,3,0,4,2</sub> |  | 0.7<br><sub>0,1,0,4,1</sub> |  | 0.4 | 0.9 | 0.5 | 10.7 |
| Brandon Williams | 96% | 16.0<br><sub>14,18,15,18,13</sub> | 8.7<br><sub>9,15,13,12,2</sub> |  | 2.1<br><sub>3,4,1,3,0</sub> |  | 2.4<br><sub>5,2,1,2,0</sub> |  | 0.5<br><sub>1,1,0,1,0</sub> |  | 0.6 | 0.3 | 1.2 | 13.1 |
| Will Richard | 76% | 15.5<br><sub>9,12,9,18,-</sub> | 4.1<br><sub>3,0,0,2,-</sub> |  | 2.0<br><sub>2,4,0,4,-</sub> |  | 1.0<br><sub>1,2,3,0,-</sub> |  | 0.4<br><sub>1,0,0,0,-</sub> |  | 0.7 | 0.1 | 0.5 | 7.1 |
| LJ Cryer | 52% | 9.5<br><sub>-,-,-,3,-</sub> | 4.3<br><sub>-,-,-,6,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.9<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,2,-</sub> |  | 0.2 | 0.0 | 0.4 | 6.0 |
| Graham Ike | 86% | 8.4<br><sub>-,-,2,-,2</sub> | 3.1<br><sub>-,-,0,-,0</sub> |  | 2.0<br><sub>-,-,1,-,0</sub> |  | 0.8<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.5 | 0.5 | 6.0 |
| Malevy Leons | 48% | 7.2<br><sub>-,-,-,3,-</sub> | 1.9<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,2,-</sub> |  | 0.5<br><sub>-,-,-,2,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.3 | 0.3 | 3.8 |

</details>

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 99% | 29.0<br><sub>29,32,28,34,30</sub> | 17.6<br><sub>24,12,9,17,25</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.3<br><sub>3,10,8,8,11</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>4,3,2,4,7</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>4,2,1,3,6</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.5 | 2.3 | 28.6 |
| Cam Spencer | 99% | 27.7<br><sub>27,28,32,37,29</sub> | 14.6<br><sub>21,10,24,15,25</sub> | 17.5 · –<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>0,7,5,6,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 7.0<br><sub>7,5,7,6,8</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>1,2,5,1,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.2 | 1.8 | 24.7 |
| Jaylen Wells | 99% | 24.0<br><sub>27,23,26,26,20</sub> | 10.9<br><sub>5,10,9,7,8</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>4,3,6,4,4</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.5<br><sub>0,2,1,1,3</sub> |  | 1.6<br><sub>1,2,2,1,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.7 | 0.2 | 0.8 | 15.5 |
| Kris Murray | 98% | 22.4<br><sub>30,30,27,23,28</sub> | 6.0<br><sub>7,3,9,5,8</sub> | 7.5 · –<br><sub>o 42% · u 58%</sub> | 3.6<br><sub>7,7,7,1,9</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>3,0,4,1,3</sub> |  | 0.6<br><sub>1,0,1,1,1</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.4 | 0.8 | 11.2 |
| Taylor Hendricks | 98% | 20.6<br><sub>23,22,18,28,21</sub> | 9.6<br><sub>13,12,8,10,6</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>6,4,5,7,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.2<br><sub>2,0,0,2,0</sub> |  | 1.1<br><sub>3,2,1,0,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.8 | 0.4 | 1.1 | 14.8 |
| Zach Edey | 96% | 20.0<br><sub>-,22,22,19,23</sub> | 9.1<br><sub>-,8,9,5,19</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 7.4<br><sub>-,5,7,11,8</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 1.0<br><sub>-,0,1,1,2</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.3 | 17.6 |
| Jerami Grant | 99% | 19.3<br><sub>-,-,-,-,17</sub> | 10.1<br><sub>-,-,-,-,7</sub> |  | 1.9<br><sub>-,-,-,-,1</sub> |  | 1.4<br><sub>-,-,-,-,2</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.5 | 0.4 | 1.1 | 13.3 |
| Isaiah Stewart | 99% | 17.8<br><sub>23,18,21,20,19</sub> | 9.0<br><sub>9,6,13,8,10</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>7,5,7,6,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 0.9<br><sub>0,0,2,0,0</sub> |  | 0.6<br><sub>1,0,0,0,1</sub> |  | 0.3 | 0.9 | 1.1 | 13.9 |
| Scotty Pippen Jr. | 98% | 16.9<br><sub>-,-,-,19,14</sub> | 8.6<br><sub>-,-,-,11,6</sub> |  | 2.3<br><sub>-,-,-,1,3</sub> |  | 3.1<br><sub>-,-,-,1,3</sub> |  | 0.8<br><sub>-,-,-,2,0</sub> |  | 1.0 | 0.2 | 1.8 | 14.1 |
| Javon Small | 98% | 16.9<br><sub>15,16,8,11,19</sub> | 8.2<br><sub>4,4,6,5,17</sub> |  | 2.7<br><sub>5,3,3,3,5</sub> |  | 3.6<br><sub>4,1,1,3,9</sub> |  | 0.9<br><sub>0,1,0,1,3</sub> |  | 0.7 | 0.1 | 1.2 | 14.5 |
| Jahmai Mashack | 88% | 12.6<br><sub>12,16,23,11,11</sub> | 3.1<br><sub>0,5,0,0,0</sub> |  | 1.7<br><sub>3,4,4,2,2</sub> |  | 1.5<br><sub>0,3,0,2,1</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.7 | 0.2 | 0.8 | 6.2 |
| Olivier-Maxence Prosper | 88% | 8.7<br><sub>12,-,6,12,4</sub> | 4.5<br><sub>0,-,0,8,3</sub> |  | 1.6<br><sub>1,-,2,1,0</sub> |  | 0.5<br><sub>2,-,0,0,0</sub> |  | 0.3<br><sub>0,-,0,1,0</sub> |  | 0.3 | 0.1 | 0.4 | 6.7 |
| Quinten Post | 67% | 6.4<br><sub>-,-,2,1,4</sub> | 2.7<br><sub>-,-,0,0,2</sub> |  | 1.5<br><sub>-,-,1,1,1</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.4 |
| Lawson Lovering | 80% | 6.0<br><sub>14,3,2,-,-</sub> | 1.8<br><sub>2,2,0,-,-</sub> |  | 1.4<br><sub>3,0,1,-,-</sub> |  | 0.3<br><sub>1,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.6 |

</details>

<details><summary>if Draymond Green plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 98% | 33.9<br><sub>34,36,37,33,37</sub> | 16.0<br><sub>24,21,12,23,24</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>2,3,9,7,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>2,5,1,7,6</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>5,3,3,3,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.3 | 1.6 | 24.9 |
| Yaxel Lendeborg (GSW) | 99% | 32.9<br><sub>38,34,26,33,36</sub> | 17.8<br><sub>26,22,8,25,27</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 7.6<br><sub>8,8,9,9,7</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>6,3,4,8,9</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>3,4,0,0,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.8 | 2.9 | 29.5 |
| Stephen Curry (GSW) | 98% | 28.7<br><sub>-,-,31,27,30</sub> | 23.2<br><sub>-,-,47,23,24</sub> | 24.5 · –<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>-,-,2,1,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 4.1<br><sub>-,-,3,6,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 3.9<br><sub>-,-,9,6,3</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.4 | 2.4 | 30.6 |
| Draymond Green (GSW) | 100% | 23.6<br><sub>26,24,26,-,-</sub> | 5.7<br><sub>6,7,5,-,-</sub> | 4.5 · – | 4.5<br><sub>5,0,10,-,-</sub> | 4.5 | 4.7<br><sub>2,1,9,-,-</sub> | 5.5 | 0.7<br><sub>2,1,0,-,-</sub> | 0.5 | 0.8 | 0.7 | 2.0 | 14.9 |
| De'Anthony Melton (GSW) | 84% | 22.5<br><sub>30,24,22,-,24</sub> | 9.7<br><sub>3,13,6,-,10</sub> |  | 3.4<br><sub>6,1,5,-,3</sub> |  | 2.9<br><sub>9,3,3,-,3</sub> |  | 1.5<br><sub>1,1,0,-,2</sub> |  | 1.3 | 0.5 | 1.7 | 16.0 |
| Gui Santos (GSW) | 98% | 20.0<br><sub>17,25,22,24,25</sub> | 8.0<br><sub>4,9,13,16,6</sub> | 9.5 · –<br><sub>o 44% · u 56%</sub> | 3.6<br><sub>0,5,8,1,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.1<br><sub>2,3,1,6,4</sub> |  | 0.9<br><sub>0,1,2,4,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.3 | 1.2 | 13.7 |
| Charles Bassey (GSW) | 99% | 18.3<br><sub>23,22,18,21,24</sub> | 8.6<br><sub>17,7,14,14,12</sub> | 10.5 · –<br><sub>o 42% · u 58%</sub> | 7.2<br><sub>12,6,11,9,7</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 1.0<br><sub>0,3,1,0,3</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.2 | 16.8 |
| Georges Niang (GSW) | 99% | 17.1<br><sub>20,14,25,24,18</sub> | 6.6<br><sub>9,5,2,9,6</sub> |  | 2.5<br><sub>4,0,4,3,2</sub> |  | 1.0<br><sub>2,0,0,4,0</sub> |  | 0.9<br><sub>3,1,0,1,2</sub> |  | 0.4 | 0.2 | 0.8 | 10.0 |
| Al Horford (GSW) | 99% | 15.5<br><sub>16,16,7,22,21</sub> | 4.6<br><sub>2,5,0,12,5</sub> |  | 3.6<br><sub>7,5,3,4,4</sub> |  | 1.7<br><sub>1,3,0,4,2</sub> |  | 0.6<br><sub>0,1,0,4,1</sub> |  | 0.4 | 0.8 | 0.5 | 9.9 |
| Brandon Williams (GSW) | 96% | 14.3<br><sub>14,18,15,18,13</sub> | 8.3<br><sub>9,15,13,12,2</sub> |  | 1.8<br><sub>3,4,1,3,0</sub> |  | 2.0<br><sub>5,2,1,2,0</sub> |  | 0.5<br><sub>1,1,0,1,0</sub> |  | 0.6 | 0.3 | 1.1 | 12.1 |
| Will Richard (GSW) | 76% | 12.1<br><sub>9,12,9,18,-</sub> | 3.4<br><sub>3,0,0,2,-</sub> |  | 1.5<br><sub>2,4,0,4,-</sub> |  | 0.7<br><sub>1,2,3,0,-</sub> |  | 0.3<br><sub>1,0,0,0,-</sub> |  | 0.6 | 0.1 | 0.5 | 5.7 |
| LJ Cryer (GSW) | 52% | 7.2<br><sub>-,-,-,3,-</sub> | 3.5<br><sub>-,-,-,6,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,2,-</sub> |  | 0.1 | 0.0 | 0.3 | 4.8 |
| Graham Ike (GSW) | 86% | 6.2<br><sub>-,-,2,-,2</sub> | 2.6<br><sub>-,-,0,-,0</sub> |  | 1.5<br><sub>-,-,1,-,0</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.3 | 0.4 | 4.7 |
| Malevy Leons (GSW) | 48% | 5.7<br><sub>-,-,-,3,-</sub> | 1.7<br><sub>-,-,-,0,-</sub> |  | 1.1<br><sub>-,-,-,2,-</sub> |  | 0.4<br><sub>-,-,-,2,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.2 |
| Cedric Coward (MEM) | 99% | 28.9<br><sub>29,32,28,34,30</sub> | 17.6<br><sub>24,12,9,17,25</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.2<br><sub>3,10,8,8,11</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>4,3,2,4,7</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>4,2,1,3,6</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.5 | 2.3 | 28.6 |
| Cam Spencer (MEM) | 99% | 27.7<br><sub>27,28,32,37,29</sub> | 14.5<br><sub>21,10,24,15,25</sub> | 17.5 · –<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>0,7,5,6,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 7.0<br><sub>7,5,7,6,8</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>1,2,5,1,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.2 | 1.8 | 24.7 |
| Jaylen Wells (MEM) | 99% | 24.0<br><sub>27,23,26,26,20</sub> | 10.9<br><sub>5,10,9,7,8</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>4,3,6,4,4</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.5<br><sub>0,2,1,1,3</sub> |  | 1.6<br><sub>1,2,2,1,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.7 | 0.2 | 0.8 | 15.5 |
| Kris Murray (MEM) | 98% | 22.5<br><sub>30,30,27,23,28</sub> | 6.0<br><sub>7,3,9,5,8</sub> | 7.5 · –<br><sub>o 42% · u 58%</sub> | 3.6<br><sub>7,7,7,1,9</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>3,0,4,1,3</sub> |  | 0.6<br><sub>1,0,1,1,1</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.4 | 0.8 | 11.2 |
| Taylor Hendricks (MEM) | 98% | 20.6<br><sub>23,22,18,28,21</sub> | 9.6<br><sub>13,12,8,10,6</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>6,4,5,7,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.2<br><sub>2,0,0,2,0</sub> |  | 1.1<br><sub>3,2,1,0,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.8 | 0.4 | 1.1 | 14.8 |
| Zach Edey (MEM) | 96% | 19.8<br><sub>-,22,22,19,23</sub> | 9.0<br><sub>-,8,9,5,19</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 7.4<br><sub>-,5,7,11,8</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 1.0<br><sub>-,0,1,1,2</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.3 | 17.4 |
| Jerami Grant (MEM) | 99% | 19.2<br><sub>-,-,-,-,17</sub> | 10.1<br><sub>-,-,-,-,7</sub> |  | 1.9<br><sub>-,-,-,-,1</sub> |  | 1.4<br><sub>-,-,-,-,2</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.5 | 0.4 | 1.1 | 13.4 |
| Isaiah Stewart (MEM) | 99% | 17.9<br><sub>23,18,21,20,19</sub> | 9.0<br><sub>9,6,13,8,10</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>7,5,7,6,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>0,0,2,0,0</sub> |  | 0.6<br><sub>1,0,0,0,1</sub> |  | 0.3 | 0.9 | 1.1 | 13.9 |
| Scotty Pippen Jr. (MEM) | 98% | 16.9<br><sub>-,-,-,19,14</sub> | 8.7<br><sub>-,-,-,11,6</sub> |  | 2.3<br><sub>-,-,-,1,3</sub> |  | 3.1<br><sub>-,-,-,1,3</sub> |  | 0.8<br><sub>-,-,-,2,0</sub> |  | 1.0 | 0.2 | 1.8 | 14.1 |
| Javon Small (MEM) | 98% | 16.9<br><sub>15,16,8,11,19</sub> | 8.3<br><sub>4,4,6,5,17</sub> |  | 2.7<br><sub>5,3,3,3,5</sub> |  | 3.6<br><sub>4,1,1,3,9</sub> |  | 0.9<br><sub>0,1,0,1,3</sub> |  | 0.7 | 0.1 | 1.2 | 14.7 |
| Jahmai Mashack (MEM) | 88% | 12.7<br><sub>12,16,23,11,11</sub> | 3.1<br><sub>0,5,0,0,0</sub> |  | 1.6<br><sub>3,4,4,2,2</sub> |  | 1.5<br><sub>0,3,0,2,1</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.7 | 0.2 | 0.8 | 6.2 |
| Olivier-Maxence Prosper (MEM) | 88% | 8.7<br><sub>12,-,6,12,4</sub> | 4.5<br><sub>0,-,0,8,3</sub> |  | 1.6<br><sub>1,-,2,1,0</sub> |  | 0.5<br><sub>2,-,0,0,0</sub> |  | 0.3<br><sub>0,-,0,1,0</sub> |  | 0.3 | 0.1 | 0.4 | 6.5 |
| Quinten Post (MEM) | 67% | 6.4<br><sub>-,-,2,1,4</sub> | 2.6<br><sub>-,-,0,0,2</sub> |  | 1.4<br><sub>-,-,1,1,1</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.3 |
| Lawson Lovering (MEM) | 80% | 6.1<br><sub>14,3,2,-,-</sub> | 1.8<br><sub>2,2,0,-,-</sub> |  | 1.4<br><sub>3,0,1,-,-</sub> |  | 0.3<br><sub>1,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.5 |

</details>


### NYK @ HOU
Out: Jordan Clarkson (NYK), Miles McBride (NYK)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tari Eason REB under 5.5 | NYK @ HOU | draftkings | 1.99 | 1.99 | 1.64 | 61.1% | 47.0% | 50.3% | +0.1% | +21.6% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 107.8–109.8 | NYK 44% | 2.26 / 1.80 | HOU -2.5 | 217.5 | HOU -4.5 covers 44%; o212.5 60% |
| Expected (weighted by chance each plays) | 108.9–109.5 | NYK 48% | 2.07 / 1.93 | HOU -1.5 | 218.5 | HOU -4.5 covers 40%; o212.5 62% |
| if Jalen Brunson plays | 109.9–109.3 | NYK 51% | 1.95 / 2.06 | HOU +0.5 | 218.5 | HOU -4.5 covers 37%; o212.5 64% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson (NYK) | Questionable | 55% | 35.7 | 26.0 | 3.1 | 6.2 | 2.3 | 1.0 | 0.1 | 2.6 | 35.3 | full tables below |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| OG Anunoby | 99% | 35.4<br><sub>35,37,-,-,26</sub> | 19.6<br><sub>17,20,-,-,21</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 5.6<br><sub>1,12,-,-,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>1,7,-,-,1</sub> |  | 2.2<br><sub>1,3,-,-,7</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.6 | 0.8 | 1.9 | 27.4 |
| Mikal Bridges | 99% | 34.8<br><sub>37,35,31,33,38</sub> | 15.9<br><sub>22,16,11,20,16</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>4,3,2,4,7</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>7,2,8,2,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>2,4,1,1,4</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.5 | 1.5 | 23.3 |
| Karl-Anthony Towns | 99% | 34.5<br><sub>32,-,33,38,31</sub> | 23.2<br><sub>23,-,20,33,15</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 12.2<br><sub>13,-,13,10,15</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>7,-,2,6,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.7<br><sub>2,-,1,3,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.8 | 3.0 | 40.0 |
| Josh Hart | 99% | 33.4<br><sub>-,35,34,27,32</sub> | 11.4<br><sub>-,17,15,11,2</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 6.7<br><sub>-,5,8,2,5</sub> | 7.5<br><sub>o 42% · u 58%</sub> | 5.1<br><sub>-,3,4,5,1</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>-,5,3,1,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.4 | 0.2 | 1.8 | 23.1 |
| Landry Shamet | 99% | 32.0<br><sub>28,28,34,35,26</sub> | 12.7<br><sub>7,11,15,15,3</sub> |  | 2.4<br><sub>5,3,2,7,2</sub> |  | 2.1<br><sub>5,3,2,1,1</sub> |  | 2.1<br><sub>2,2,3,4,1</sub> |  | 0.8 | 0.2 | 1.1 | 17.2 |
| Tyler Kolek | 63% | 16.7<br><sub>10,-,-,-,17</sub> | 6.6<br><sub>2,-,-,-,11</sub> |  | 2.0<br><sub>0,-,-,-,1</sub> |  | 4.1<br><sub>3,-,-,-,4</sub> |  | 0.7<br><sub>0,-,-,-,1</sub> |  | 0.6 | 0.1 | 1.1 | 12.7 |
| Jose Alvarado | 96% | 15.6<br><sub>12,10,9,11,6</sub> | 6.3<br><sub>7,0,0,5,0</sub> |  | 1.7<br><sub>2,1,0,0,0</sub> |  | 2.5<br><sub>1,2,0,2,0</sub> |  | 0.8<br><sub>1,0,0,1,0</sub> |  | 0.7 | 0.1 | 1.0 | 10.5 |
| Andre Drummond | 99% | 14.0<br><sub>-,-,13,10,12</sub> | 4.2<br><sub>-,-,6,0,2</sub> |  | 5.5<br><sub>-,-,5,1,5</sub> |  | 0.8<br><sub>-,-,1,0,0</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.5 | 0.5 | 0.8 | 10.6 |
| Mohamed Diawara | 88% | 13.7<br><sub>18,18,21,12,11</sub> | 4.8<br><sub>7,12,5,3,3</sub> |  | 2.0<br><sub>3,3,2,4,0</sub> |  | 1.3<br><sub>2,1,0,1,2</sub> |  | 0.6<br><sub>1,4,1,1,1</sub> |  | 0.3 | 0.2 | 0.6 | 8.1 |
| James Wiseman | 67% | 11.3<br><sub>13,19,2,-,6</sub> | 4.0<br><sub>2,6,0,-,1</sub> |  | 3.4<br><sub>3,3,1,-,3</sub> |  | 0.5<br><sub>0,1,0,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.2 | 0.5 | 0.7 | 7.8 |
| Pacome Dadiet | 52% | 10.3<br><sub>5,-,-,4,-</sub> | 3.9<br><sub>0,-,-,0,-</sub> |  | 1.4<br><sub>1,-,-,0,-</sub> |  | 0.8<br><sub>0,-,-,0,-</sub> |  | 0.3<br><sub>0,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.1 |
| Jaden Akins | 30% | 8.0<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 1.0 |
| Dalton Knecht | 48% | 7.5<br><sub>-,-,-,3,-</sub> | 3.0<br><sub>-,-,-,0,-</sub> |  | 1.3<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.7 |
| Tyler Nickel | 63% | 7.2<br><sub>-,-,6,-,-</sub> | 2.8<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.5 |

</details>

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 99% | 36.3<br><sub>32,39,30,34,38</sub> | 21.2<br><sub>15,23,15,33,26</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>4,6,1,3,3</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 4.5<br><sub>0,9,3,8,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.0<br><sub>2,3,0,5,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.9 | 2.7 | 31.0 |
| Alperen Sengun | 98% | 35.7<br><sub>36,39,37,33,33</sub> | 20.5<br><sub>27,19,35,21,18</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 9.3<br><sub>3,10,12,10,8</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 7.1<br><sub>8,8,8,11,11</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 0.7<br><sub>1,0,1,0,0</sub> | 0.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.9 | 3.0 | 37.0 |
| Amen Thompson | 96% | 35.2<br><sub>39,36,31,27,38</sub> | 16.7<br><sub>22,18,11,12,31</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>6,2,7,8,7</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>2,1,4,1,1</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 0.5<br><sub>2,1,0,0,2</sub> |  | 1.2 | 0.7 | 1.9 | 27.0 |
| Jabari Smith Jr. | 99% | 34.0<br><sub>36,24,36,30,34</sub> | 14.5<br><sub>18,14,20,17,9</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 6.4<br><sub>11,4,6,5,9</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>2,0,3,1,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>2,2,1,5,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.6 | 0.8 | 1.2 | 22.5 |
| Fred VanVleet | 88% | 31.7<br><sub>32,-,24,29,34</sub> | 11.8<br><sub>9,-,9,8,3</sub> |  | 2.7<br><sub>1,-,2,3,1</sub> |  | 5.4<br><sub>10,-,8,6,7</sub> |  | 2.0<br><sub>2,-,1,2,1</sub> |  | 1.1 | 0.4 | 1.3 | 19.9 |
| Tari Eason | 99% | 21.6<br><sub>14,26,19,23,23</sub> | 8.4<br><sub>2,13,8,11,10</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>4,11,6,6,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.2<br><sub>2,3,0,0,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9<br><sub>0,0,1,3,0</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 0.8 | 0.6 | 1.1 | 14.6 |
| Marcus Smart | 91% | 21.4<br><sub>25,28,25,19,23</sub> | 6.7<br><sub>2,11,2,3,10</sub> | 9.5 · –<br><sub>o 42% · u 58%</sub> | 2.2<br><sub>1,2,4,3,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>5,4,2,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>0,0,0,0,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.4 | 1.4 | 11.3 |
| Reed Sheppard | 98% | 16.9<br><sub>16,21,24,18,13</sub> | 7.4<br><sub>13,12,18,14,0</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>1,1,2,2,0</sub> | 2.5<br><sub>o 35% · u 65%</sub> | 1.9<br><sub>0,1,3,1,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>3,2,4,4,0</sub> | 2.5<br><sub>o 33% · u 67%</sub> | 0.9 | 0.3 | 0.8 | 10.8 |
| Steven Adams | 58% | 11.7<br><sub>-,16,9,15,-</sub> | 3.0<br><sub>-,1,3,6,-</sub> |  | 3.9<br><sub>-,3,2,6,-</sub> |  | 0.7<br><sub>-,1,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.3 | 0.6 | 7.5 |
| Bogdan Bogdanovic | 58% | 9.0<br><sub>-,12,-,10,-</sub> | 3.2<br><sub>-,8,-,2,-</sub> |  | 1.1<br><sub>-,1,-,2,-</sub> |  | 0.8<br><sub>-,0,-,2,-</sub> |  | 0.3<br><sub>-,2,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.0 |
| Quadir Copeland | 2% | 8.6 | 3.7 |  | 1.6 |  | 0.8 |  | 0.3 |  | 0.2 | 0.2 | 0.5 | 6.2 |
| Oscar Tshiebwe | 64% | 7.1<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.7 |
| Clint Capela | 58% | 7.0<br><sub>12,-,-,1,4</sub> | 1.8<br><sub>2,-,-,0,0</sub> |  | 2.4<br><sub>4,-,-,0,0</sub> |  | 0.5<br><sub>1,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.4 | 0.3 | 4.6 |
| Isaiah Crawford | 52% | 5.7<br><sub>-,-,2,1,-</sub> | 1.9<br><sub>-,-,0,0,-</sub> |  | 1.1<br><sub>-,-,0,0,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.1 | 0.1 | 0.2 | 3.3 |
| Jae'Sean Tate | 52% | 5.5<br><sub>-,-,2,1,-</sub> | 1.8<br><sub>-,-,0,0,-</sub> |  | 1.2<br><sub>-,-,0,0,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.3 |
| Julian Phillips | 3% | 5.4 | 1.7 |  | 0.6 |  | 0.2 |  | 0.1 |  | 0.2 | 0.1 | 0.2 | 2.5 |
| Bruce Thornton | 52% | 5.3<br><sub>-,-,2,1,-</sub> | 2.2<br><sub>-,-,0,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 2.8 |

</details>

<details><summary>if Jalen Brunson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant (HOU) | 99% | 36.3<br><sub>32,39,30,34,38</sub> | 21.2<br><sub>15,23,15,33,26</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>4,6,1,3,3</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 4.5<br><sub>0,9,3,8,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.0<br><sub>2,3,0,5,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.9 | 2.7 | 31.0 |
| Alperen Sengun (HOU) | 98% | 35.8<br><sub>36,39,37,33,33</sub> | 20.6<br><sub>27,19,35,21,18</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 9.3<br><sub>3,10,12,10,8</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 7.1<br><sub>8,8,8,11,11</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 0.7<br><sub>1,0,1,0,0</sub> | 0.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.9 | 3.0 | 37.0 |
| Amen Thompson (HOU) | 96% | 35.1<br><sub>39,36,31,27,38</sub> | 16.5<br><sub>22,18,11,12,31</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>6,2,7,8,7</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>2,1,4,1,1</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 0.5<br><sub>2,1,0,0,2</sub> |  | 1.2 | 0.7 | 1.9 | 26.8 |
| Jabari Smith Jr. (HOU) | 99% | 34.0<br><sub>36,24,36,30,34</sub> | 14.4<br><sub>18,14,20,17,9</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 6.4<br><sub>11,4,6,5,9</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>2,0,3,1,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>2,2,1,5,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.6 | 0.8 | 1.2 | 22.5 |
| Fred VanVleet (HOU) | 88% | 31.7<br><sub>32,-,24,29,34</sub> | 11.8<br><sub>9,-,9,8,3</sub> |  | 2.7<br><sub>1,-,2,3,1</sub> |  | 5.4<br><sub>10,-,8,6,7</sub> |  | 2.0<br><sub>2,-,1,2,1</sub> |  | 1.1 | 0.4 | 1.3 | 19.9 |
| Tari Eason (HOU) | 99% | 21.6<br><sub>14,26,19,23,23</sub> | 8.4<br><sub>2,13,8,11,10</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>4,11,6,6,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.2<br><sub>2,3,0,0,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9<br><sub>0,0,1,3,0</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 0.8 | 0.6 | 1.1 | 14.6 |
| Marcus Smart (HOU) | 91% | 21.5<br><sub>25,28,25,19,23</sub> | 6.7<br><sub>2,11,2,3,10</sub> | 9.5 · –<br><sub>o 42% · u 58%</sub> | 2.2<br><sub>1,2,4,3,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>5,4,2,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>0,0,0,0,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.4 | 1.4 | 11.3 |
| Reed Sheppard (HOU) | 98% | 16.8<br><sub>16,21,24,18,13</sub> | 7.3<br><sub>13,12,18,14,0</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>1,1,2,2,0</sub> | 2.5<br><sub>o 35% · u 65%</sub> | 1.9<br><sub>0,1,3,1,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>3,2,4,4,0</sub> | 2.5<br><sub>o 33% · u 67%</sub> | 0.8 | 0.4 | 0.8 | 10.7 |
| Steven Adams (HOU) | 58% | 11.6<br><sub>-,16,9,15,-</sub> | 2.9<br><sub>-,1,3,6,-</sub> |  | 3.9<br><sub>-,3,2,6,-</sub> |  | 0.6<br><sub>-,1,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.3 | 0.6 | 7.4 |
| Bogdan Bogdanovic (HOU) | 58% | 8.9<br><sub>-,12,-,10,-</sub> | 3.2<br><sub>-,8,-,2,-</sub> |  | 1.1<br><sub>-,1,-,2,-</sub> |  | 0.8<br><sub>-,0,-,2,-</sub> |  | 0.3<br><sub>-,2,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.0 |
| Quadir Copeland (HOU) | 2% | 8.5 | 3.7 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 6.1 |
| Clint Capela (HOU) | 58% | 7.1<br><sub>12,-,-,1,4</sub> | 1.8<br><sub>2,-,-,0,0</sub> |  | 2.4<br><sub>4,-,-,0,0</sub> |  | 0.5<br><sub>1,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.4 | 0.3 | 4.7 |
| Oscar Tshiebwe (HOU) | 64% | 7.1<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.8 |
| Isaiah Crawford (HOU) | 52% | 5.6<br><sub>-,-,2,1,-</sub> | 1.9<br><sub>-,-,0,0,-</sub> |  | 1.1<br><sub>-,-,0,0,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.1 | 0.1 | 0.2 | 3.3 |
| Julian Phillips (HOU) | 3% | 5.5 | 1.8 |  | 0.5 |  | 0.2 |  | 0.1 |  | 0.2 | 0.1 | 0.2 | 2.5 |
| Jae'Sean Tate (HOU) | 52% | 5.5<br><sub>-,-,2,1,-</sub> | 1.8<br><sub>-,-,0,0,-</sub> |  | 1.2<br><sub>-,-,0,0,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.3 |
| Bruce Thornton (HOU) | 52% | 5.3<br><sub>-,-,2,1,-</sub> | 2.2<br><sub>-,-,0,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 2.8 |
| Jalen Brunson (NYK) | 100% | 35.7<br><sub>35,38,38,37,37</sub> | 26.0<br><sub>27,13,37,22,24</sub> | 23.5 · – | 3.1<br><sub>4,3,3,1,3</sub> | 2.5 | 6.2<br><sub>6,9,7,5,6</sub> | 6.5 | 2.3<br><sub>1,1,3,1,2</sub> | 2.5 | 1.0 | 0.1 | 2.6 | 35.3 |
| OG Anunoby (NYK) | 99% | 33.3<br><sub>35,37,-,-,26</sub> | 16.1<br><sub>17,20,-,-,21</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 5.3<br><sub>1,12,-,-,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>1,7,-,-,1</sub> |  | 2.0<br><sub>1,3,-,-,7</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.5 | 0.8 | 1.5 | 23.3 |
| Karl-Anthony Towns (NYK) | 99% | 32.7<br><sub>32,-,33,38,31</sub> | 19.7<br><sub>23,-,20,33,15</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 11.6<br><sub>13,-,13,10,15</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>7,-,2,6,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.6<br><sub>2,-,1,3,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.7 | 2.7 | 35.3 |
| Mikal Bridges (NYK) | 99% | 31.8<br><sub>37,35,31,33,38</sub> | 12.3<br><sub>22,16,11,20,16</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>4,3,2,4,7</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>7,2,8,2,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.4<br><sub>2,4,1,1,4</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.5 | 1.1 | 18.7 |
| Josh Hart (NYK) | 99% | 30.7<br><sub>-,35,34,27,32</sub> | 9.3<br><sub>-,17,15,11,2</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 6.2<br><sub>-,5,8,2,5</sub> | 7.5<br><sub>o 42% · u 58%</sub> | 4.2<br><sub>-,3,4,5,1</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>-,5,3,1,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.3 | 0.2 | 1.4 | 19.8 |
| Landry Shamet (NYK) | 99% | 28.2<br><sub>28,28,34,35,26</sub> | 9.9<br><sub>7,11,15,15,3</sub> |  | 2.2<br><sub>5,3,2,7,2</sub> |  | 1.6<br><sub>5,3,2,1,1</sub> |  | 1.7<br><sub>2,2,3,4,1</sub> |  | 0.7 | 0.2 | 0.8 | 13.7 |
| Tyler Kolek (NYK) | 63% | 12.7<br><sub>10,-,-,-,17</sub> | 4.6<br><sub>2,-,-,-,11</sub> |  | 1.5<br><sub>0,-,-,-,1</sub> |  | 3.0<br><sub>3,-,-,-,4</sub> |  | 0.4<br><sub>0,-,-,-,1</sub> |  | 0.4 | 0.1 | 0.7 | 9.1 |
| Andre Drummond (NYK) | 99% | 12.2<br><sub>-,-,13,10,12</sub> | 3.5<br><sub>-,-,6,0,2</sub> |  | 4.8<br><sub>-,-,5,1,5</sub> |  | 0.7<br><sub>-,-,1,0,0</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.5 | 0.6 | 9.0 |
| Mohamed Diawara (NYK) | 88% | 11.2<br><sub>18,18,21,12,11</sub> | 3.8<br><sub>7,12,5,3,3</sub> |  | 1.7<br><sub>3,3,2,4,0</sub> |  | 1.0<br><sub>2,1,0,1,2</sub> |  | 0.4<br><sub>1,4,1,1,1</sub> |  | 0.3 | 0.1 | 0.4 | 6.5 |
| Jose Alvarado (NYK) | 96% | 10.0<br><sub>12,10,9,11,6</sub> | 3.8<br><sub>7,0,0,5,0</sub> |  | 1.1<br><sub>2,1,0,0,0</sub> |  | 1.4<br><sub>1,2,0,2,0</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 0.5 | 0.1 | 0.5 | 6.4 |
| James Wiseman (NYK) | 67% | 8.1<br><sub>13,19,2,-,6</sub> | 2.8<br><sub>2,6,0,-,1</sub> |  | 2.5<br><sub>3,3,1,-,3</sub> |  | 0.3<br><sub>0,1,0,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.1 | 0.4 | 0.5 | 5.6 |
| Jaden Akins (NYK) | 30% | 6.8<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 0.8 |
| Pacome Dadiet (NYK) | 52% | 6.5<br><sub>5,-,-,4,-</sub> | 2.5<br><sub>0,-,-,0,-</sub> |  | 0.9<br><sub>1,-,-,0,-</sub> |  | 0.4<br><sub>0,-,-,0,-</sub> |  | 0.2<br><sub>0,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.9 |
| Dalton Knecht (NYK) | 48% | 5.8<br><sub>-,-,-,3,-</sub> | 2.3<br><sub>-,-,-,0,-</sub> |  | 1.0<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.6 |
| Tyler Nickel (NYK) | 63% | 5.8<br><sub>-,-,6,-,-</sub> | 2.4<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 3.0 |

</details>


### ATL @ PHX
Out: Luke Kennard (PHX), Mark Williams (PHX), Mouhamed Gueye (ATL), Jalen Johnson (ATL), CJ McCollum (ATL), Asa Newell (ATL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 114.2–113.9 | ATL 51% | 1.95 / 2.05 | PHX +0.5 | 227.5 | PHX -1.5 covers 46%; o223.5 60% |
| Expected (weighted by chance each plays) | 114.0–113.9 | ATL 52% | 1.93 / 2.07 | PHX +1.5 | 228.5 | PHX -1.5 covers 46%; o223.5 59% |
| if Luguentz Dort plays | 114.8–113.5 | ATL 54% | 1.85 / 2.17 | PHX +1.5 | 228.5 | PHX -1.5 covers 43%; o223.5 60% |
| if Khaman Maluach plays | 113.8–114.0 | ATL 50% | 2.02 / 1.98 | PHX +0.5 | 227.5 | PHX -1.5 covers 47%; o223.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luguentz Dort (ATL) | Questionable | 55% | 23.9 | 9.6 | 3.0 | 1.2 | 1.5 | 1.0 | 0.2 | 0.9 | 13.8 | full tables below |
| Rafael Castro (ATL) | Doubtful | 20% | 8.6 | 3.7 | 1.6 | 0.8 | 0.2 | 0.3 | 0.2 | 0.4 | 6.0 | small |
| Khaman Maluach (PHX) | Questionable | 55% | 20.3 | 7.1 | 6.7 | 0.8 | 0.1 | 0.4 | 1.1 | 1.2 | 14.6 | full tables below |

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels | 99% | 35.6<br><sub>35,36,38,36,27</sub> | 13.6<br><sub>0,16,17,11,2</sub> | 10.5 · –<br><sub>o 55% · u 45%</sub> | 8.2<br><sub>10,7,10,10,4</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 6.0<br><sub>5,6,3,4,3</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 0.6<br><sub>0,0,1,0,0</sub> |  | 2.6 | 0.4 | 2.1 | 27.8 |
| Nickeil Alexander-Walker | 99% | 35.5<br><sub>31,32,31,36,34</sub> | 24.2<br><sub>17,9,21,20,24</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>2,2,3,6,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.5<br><sub>3,3,2,4,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.2<br><sub>2,0,3,1,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.5 | 2.4 | 31.4 |
| Onyeka Okongwu | 99% | 34.6<br><sub>34,31,28,37,25</sub> | 17.2<br><sub>15,11,10,19,22</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 8.3<br><sub>10,3,4,14,5</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>2,1,2,8,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>1,1,0,5,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.9 | 2.0 | 28.8 |
| Aaron Wiggins | 99% | 33.9<br><sub>21,26,31,34,35</sub> | 19.3<br><sub>11,16,18,16,12</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>3,4,7,0,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>1,1,3,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>2,3,2,4,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.4 | 2.0 | 26.3 |
| Kingston Flemings | 88% | 33.3<br><sub>21,25,31,25,39</sub> | 11.6<br><sub>2,11,4,5,16</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>4,5,6,0,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 6.6<br><sub>3,4,9,3,17</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>0,0,0,1,0</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 1.1 | 0.3 | 2.7 | 22.3 |
| Zuby Ejiofor | 96% | 26.2<br><sub>14,17,20,11,27</sub> | 8.8<br><sub>6,7,2,1,13</sub> |  | 5.7<br><sub>5,5,4,1,8</sub> |  | 2.1<br><sub>1,4,3,0,0</sub> |  | 0.8<br><sub>0,0,0,0,2</sub> |  | 0.8 | 0.4 | 1.1 | 16.6 |
| Corey Kispert | 91% | 25.0<br><sub>14,15,19,24,20</sub> | 12.7<br><sub>3,16,7,11,10</sub> |  | 4.1<br><sub>0,2,6,8,8</sub> |  | 1.8<br><sub>1,0,1,0,1</sub> |  | 2.0<br><sub>1,4,1,1,2</sub> |  | 0.5 | 0.2 | 1.1 | 18.6 |
| Jock Landale | 52% | 18.8<br><sub>-,-,4,-,23</sub> | 9.0<br><sub>-,-,2,-,19</sub> |  | 5.0<br><sub>-,-,0,-,8</sub> |  | 1.6<br><sub>-,-,0,-,2</sub> |  | 0.9<br><sub>-,-,0,-,5</sub> |  | 0.5 | 0.5 | 1.0 | 15.7 |
| Jalen Wilson | 23% | 15.5<br><sub>-,-,-,-,-</sub> | 6.4<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.8 | 10.3 |
| RayJ Dennis | 35% | 12.1<br><sub>-,-,-,-,-</sub> | 4.9<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.8 | 8.6 |
| Dorian Finney-Smith | 30% | 11.0<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.2 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 37.7<br><sub>36,35,35,39,36</sub> | 26.2<br><sub>13,31,31,19,22</sub> | 24.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>2,5,0,3,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 6.1<br><sub>6,4,5,7,3</sub> | 4.5<br><sub>o 61% · u 39%</sub> | 2.2<br><sub>2,3,1,1,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.3 | 3.5 | 35.6 |
| Dillon Brooks | 99% | 33.5<br><sub>31,27,36,36,31</sub> | 20.3<br><sub>25,20,32,33,28</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>4,3,2,3,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>0,2,0,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>3,2,3,5,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.2 | 1.9 | 26.7 |
| Miles Bridges | 99% | 31.0<br><sub>32,28,27,25,29</sub> | 15.0<br><sub>18,13,13,11,26</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 6.8<br><sub>6,4,8,3,6</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>4,4,2,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>2,1,3,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.5 | 1.3 | 24.7 |
| Collin Gillespie | 99% | 29.4<br><sub>18,29,32,27,27</sub> | 11.1<br><sub>5,17,12,3,6</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>1,8,6,0,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>0,4,8,3,8</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>1,3,3,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.2 | 1.7 | 19.4 |
| Dejounte Murray | 98% | 27.4<br><sub>-,-,-,18,20</sub> | 13.6<br><sub>-,-,-,12,8</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>-,-,-,2,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.8<br><sub>-,-,-,2,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>-,-,-,1,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.5 | 0.3 | 2.2 | 23.0 |
| Jordan Goodwin | 99% | 23.2<br><sub>17,27,16,24,22</sub> | 8.7<br><sub>0,5,0,14,10</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>2,7,4,8,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>1,7,1,0,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3<br><sub>0,1,0,2,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.2 | 1.0 | 15.7 |
| Oso Ighodaro | 99% | 22.8<br><sub>26,20,19,19,14</sub> | 6.3<br><sub>6,4,4,3,2</sub> |  | 5.0<br><sub>7,2,3,4,2</sub> |  | 2.6<br><sub>1,3,3,2,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.7 | 1.2 | 13.9 |
| Ryan Dunn | 99% | 17.8<br><sub>13,12,19,20,19</sub> | 4.8<br><sub>0,10,2,5,0</sub> |  | 4.0<br><sub>2,7,2,6,2</sub> |  | 1.2<br><sub>2,0,1,1,2</sub> |  | 0.5<br><sub>0,2,0,1,0</sub> |  | 0.7 | 0.5 | 0.6 | 10.0 |
| Koa Peat | 67% | 11.1<br><sub>-,2,2,1,14</sub> | 5.4<br><sub>-,0,2,0,8</sub> |  | 2.3<br><sub>-,1,0,0,2</sub> |  | 0.4<br><sub>-,0,0,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.4 | 0.6 | 8.1 |
| Jamaree Bouyea | 64% | 8.9<br><sub>-,3,12,1,3</sub> | 3.1<br><sub>-,0,0,0,7</sub> |  | 1.1<br><sub>-,0,1,0,0</sub> |  | 1.3<br><sub>-,0,1,0,1</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 5.5 |
| Drew Timme | 3% | 8.7 | 3.0 |  | 1.5 |  | 0.7 |  | 0.2 |  | 0.2 | 0.1 | 0.5 | 5.2 |
| Rasheer Fleming | 64% | 8.2<br><sub>-,2,2,1,3</sub> | 3.0<br><sub>-,0,2,0,2</sub> |  | 1.4<br><sub>-,1,0,0,0</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.8 |
| Pat Spencer | 63% | 7.9<br><sub>-,2,-,1,3</sub> | 2.6<br><sub>-,0,-,0,0</sub> |  | 1.1<br><sub>-,0,-,0,0</sub> |  | 1.2<br><sub>-,0,-,0,1</sub> |  | 0.2<br><sub>-,0,-,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.9 |
| Duop Reath | 52% | 7.5<br><sub>-,2,2,-,-</sub> | 3.0<br><sub>-,0,2,-,-</sub> |  | 1.7<br><sub>-,1,3,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.0 |

</details>

<details><summary>if Luguentz Dort plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels (ATL) | 99% | 34.6<br><sub>35,36,38,36,27</sub> | 12.3<br><sub>0,16,17,11,2</sub> | 10.5 · –<br><sub>o 55% · u 45%</sub> | 8.0<br><sub>10,7,10,10,4</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 5.8<br><sub>5,6,3,4,3</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 0.6<br><sub>0,0,1,0,0</sub> |  | 2.6 | 0.4 | 2.0 | 26.0 |
| Nickeil Alexander-Walker (ATL) | 99% | 34.2<br><sub>31,32,31,36,34</sub> | 23.1<br><sub>17,9,21,20,24</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>2,2,3,6,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.4<br><sub>3,3,2,4,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.0<br><sub>2,0,3,1,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.5 | 2.2 | 30.1 |
| Onyeka Okongwu (ATL) | 99% | 33.9<br><sub>34,31,28,37,25</sub> | 16.1<br><sub>15,11,10,19,22</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 8.2<br><sub>10,3,4,14,5</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>2,1,2,8,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,1,0,5,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.9 | 1.8 | 27.3 |
| Aaron Wiggins (ATL) | 99% | 30.9<br><sub>21,26,31,34,35</sub> | 17.2<br><sub>11,16,18,16,12</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,4,7,0,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>1,1,3,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>2,3,2,4,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.3 | 1.7 | 23.6 |
| Kingston Flemings (ATL) | 88% | 30.8<br><sub>21,25,31,25,39</sub> | 10.6<br><sub>2,11,4,5,16</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>4,5,6,0,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 6.0<br><sub>3,4,9,3,17</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 0.7<br><sub>0,0,0,1,0</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.3 | 2.5 | 20.4 |
| Luguentz Dort (ATL) | 100% | 23.9<br><sub>32,24,4,-,-</sub> | 9.6<br><sub>17,7,3,-,-</sub> | 8.5 · – | 3.0<br><sub>4,0,0,-,-</sub> | 3.5 | 1.2<br><sub>1,1,0,-,-</sub> | 1.5 | 1.5<br><sub>2,1,1,-,-</sub> | 1.5 | 1.0 | 0.2 | 0.9 | 13.8 |
| Zuby Ejiofor (ATL) | 96% | 23.0<br><sub>14,17,20,11,27</sub> | 7.8<br><sub>6,7,2,1,13</sub> |  | 5.0<br><sub>5,5,4,1,8</sub> |  | 1.8<br><sub>1,4,3,0,0</sub> |  | 0.7<br><sub>0,0,0,0,2</sub> |  | 0.7 | 0.3 | 1.0 | 14.6 |
| Corey Kispert (ATL) | 91% | 21.8<br><sub>14,15,19,24,20</sub> | 11.4<br><sub>3,16,7,11,10</sub> |  | 3.6<br><sub>0,2,6,8,8</sub> |  | 1.6<br><sub>1,0,1,0,1</sub> |  | 1.7<br><sub>1,4,1,1,2</sub> |  | 0.4 | 0.2 | 0.9 | 16.5 |
| Jock Landale (ATL) | 52% | 17.2<br><sub>-,-,4,-,23</sub> | 8.3<br><sub>-,-,2,-,19</sub> |  | 4.6<br><sub>-,-,0,-,8</sub> |  | 1.4<br><sub>-,-,0,-,2</sub> |  | 0.8<br><sub>-,-,0,-,5</sub> |  | 0.4 | 0.4 | 0.9 | 14.3 |
| Jalen Wilson (ATL) | 23% | 12.2<br><sub>-,-,-,-,-</sub> | 4.9<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 8.0 |
| RayJ Dennis (ATL) | 35% | 8.4<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 6.2 |
| Dorian Finney-Smith (ATL) | 30% | 7.6<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.7 |
| Devin Booker (PHX) | 99% | 37.7<br><sub>36,35,35,39,36</sub> | 26.2<br><sub>13,31,31,19,22</sub> | 24.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>2,5,0,3,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 6.1<br><sub>6,4,5,7,3</sub> | 4.5<br><sub>o 61% · u 39%</sub> | 2.2<br><sub>2,3,1,1,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.3 | 3.5 | 35.6 |
| Dillon Brooks (PHX) | 99% | 33.4<br><sub>31,27,36,36,31</sub> | 20.3<br><sub>25,20,32,33,28</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>4,3,2,3,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>0,2,0,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>3,2,3,5,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.2 | 1.9 | 26.7 |
| Miles Bridges (PHX) | 99% | 31.1<br><sub>32,28,27,25,29</sub> | 14.9<br><sub>18,13,13,11,26</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 6.8<br><sub>6,4,8,3,6</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>4,4,2,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>2,1,3,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.5 | 1.3 | 24.7 |
| Collin Gillespie (PHX) | 99% | 29.4<br><sub>18,29,32,27,27</sub> | 11.2<br><sub>5,17,12,3,6</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>1,8,6,0,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>0,4,8,3,8</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>1,3,3,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.2 | 1.7 | 19.4 |
| Dejounte Murray (PHX) | 98% | 27.4<br><sub>-,-,-,18,20</sub> | 13.7<br><sub>-,-,-,12,8</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>-,-,-,2,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.8<br><sub>-,-,-,2,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>-,-,-,1,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.5 | 0.3 | 2.2 | 23.1 |
| Jordan Goodwin (PHX) | 99% | 23.1<br><sub>17,27,16,24,22</sub> | 8.5<br><sub>0,5,0,14,10</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>2,7,4,8,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>1,7,1,0,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3<br><sub>0,1,0,2,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.2 | 1.0 | 15.5 |
| Oso Ighodaro (PHX) | 99% | 22.9<br><sub>26,20,19,19,14</sub> | 6.2<br><sub>6,4,4,3,2</sub> |  | 5.1<br><sub>7,2,3,4,2</sub> |  | 2.6<br><sub>1,3,3,2,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.7 | 1.2 | 14.0 |
| Ryan Dunn (PHX) | 99% | 17.7<br><sub>13,12,19,20,19</sub> | 4.8<br><sub>0,10,2,5,0</sub> |  | 4.0<br><sub>2,7,2,6,2</sub> |  | 1.2<br><sub>2,0,1,1,2</sub> |  | 0.5<br><sub>0,2,0,1,0</sub> |  | 0.7 | 0.5 | 0.6 | 9.9 |
| Koa Peat (PHX) | 67% | 11.0<br><sub>-,2,2,1,14</sub> | 5.4<br><sub>-,0,2,0,8</sub> |  | 2.3<br><sub>-,1,0,0,2</sub> |  | 0.4<br><sub>-,0,0,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.4 | 0.6 | 8.0 |
| Jamaree Bouyea (PHX) | 64% | 8.9<br><sub>-,3,12,1,3</sub> | 3.1<br><sub>-,0,0,0,7</sub> |  | 1.1<br><sub>-,0,1,0,0</sub> |  | 1.3<br><sub>-,0,1,0,1</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 5.5 |
| Drew Timme (PHX) | 3% | 8.7 | 3.2 |  | 1.4 |  | 0.8 |  | 0.2 |  | 0.3 | 0.1 | 0.5 | 5.5 |
| Rasheer Fleming (PHX) | 64% | 8.2<br><sub>-,2,2,1,3</sub> | 3.0<br><sub>-,0,2,0,2</sub> |  | 1.4<br><sub>-,1,0,0,0</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.8 |
| Pat Spencer (PHX) | 63% | 8.0<br><sub>-,2,-,1,3</sub> | 2.6<br><sub>-,0,-,0,0</sub> |  | 1.1<br><sub>-,0,-,0,0</sub> |  | 1.2<br><sub>-,0,-,0,1</sub> |  | 0.2<br><sub>-,0,-,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.9 |
| Duop Reath (PHX) | 52% | 7.4<br><sub>-,2,2,-,-</sub> | 3.0<br><sub>-,0,2,-,-</sub> |  | 1.6<br><sub>-,1,3,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.0 |

</details>

<details><summary>if Khaman Maluach plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels (ATL) | 99% | 35.6<br><sub>35,36,38,36,27</sub> | 13.5<br><sub>0,16,17,11,2</sub> | 10.5 · –<br><sub>o 55% · u 45%</sub> | 8.1<br><sub>10,7,10,10,4</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 6.1<br><sub>5,6,3,4,3</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 0.6<br><sub>0,0,1,0,0</sub> |  | 2.6 | 0.4 | 2.1 | 27.7 |
| Nickeil Alexander-Walker (ATL) | 99% | 35.4<br><sub>31,32,31,36,34</sub> | 24.0<br><sub>17,9,21,20,24</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>2,2,3,6,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.5<br><sub>3,3,2,4,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.2<br><sub>2,0,3,1,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.5 | 2.4 | 31.2 |
| Onyeka Okongwu (ATL) | 99% | 34.5<br><sub>34,31,28,37,25</sub> | 17.1<br><sub>15,11,10,19,22</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 8.3<br><sub>10,3,4,14,5</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>2,1,2,8,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>1,1,0,5,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.9 | 1.9 | 28.8 |
| Aaron Wiggins (ATL) | 99% | 33.8<br><sub>21,26,31,34,35</sub> | 19.2<br><sub>11,16,18,16,12</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>3,4,7,0,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>1,1,3,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>2,3,2,4,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.4 | 2.0 | 26.2 |
| Kingston Flemings (ATL) | 88% | 33.3<br><sub>21,25,31,25,39</sub> | 11.7<br><sub>2,11,4,5,16</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>4,5,6,0,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 6.6<br><sub>3,4,9,3,17</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>0,0,0,1,0</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 1.1 | 0.3 | 2.7 | 22.4 |
| Zuby Ejiofor (ATL) | 96% | 26.2<br><sub>14,17,20,11,27</sub> | 8.7<br><sub>6,7,2,1,13</sub> |  | 5.7<br><sub>5,5,4,1,8</sub> |  | 2.1<br><sub>1,4,3,0,0</sub> |  | 0.8<br><sub>0,0,0,0,2</sub> |  | 0.8 | 0.4 | 1.1 | 16.6 |
| Corey Kispert (ATL) | 91% | 25.1<br><sub>14,15,19,24,20</sub> | 12.7<br><sub>3,16,7,11,10</sub> |  | 4.1<br><sub>0,2,6,8,8</sub> |  | 1.8<br><sub>1,0,1,0,1</sub> |  | 2.0<br><sub>1,4,1,1,2</sub> |  | 0.5 | 0.2 | 1.1 | 18.7 |
| Jock Landale (ATL) | 52% | 18.7<br><sub>-,-,4,-,23</sub> | 8.9<br><sub>-,-,2,-,19</sub> |  | 5.0<br><sub>-,-,0,-,8</sub> |  | 1.6<br><sub>-,-,0,-,2</sub> |  | 0.8<br><sub>-,-,0,-,5</sub> |  | 0.5 | 0.5 | 1.0 | 15.4 |
| Jalen Wilson (ATL) | 23% | 15.3<br><sub>-,-,-,-,-</sub> | 6.4<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.8 | 10.2 |
| RayJ Dennis (ATL) | 35% | 11.9<br><sub>-,-,-,-,-</sub> | 4.9<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.8 | 8.5 |
| Dorian Finney-Smith (ATL) | 30% | 11.0<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.2 |
| Devin Booker (PHX) | 99% | 37.2<br><sub>36,35,35,39,36</sub> | 26.0<br><sub>13,31,31,19,22</sub> | 24.5 · –<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>2,5,0,3,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 6.0<br><sub>6,4,5,7,3</sub> | 4.5<br><sub>o 61% · u 39%</sub> | 2.1<br><sub>2,3,1,1,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.3 | 3.4 | 35.3 |
| Dillon Brooks (PHX) | 99% | 32.4<br><sub>31,27,36,36,31</sub> | 19.0<br><sub>25,20,32,33,28</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>4,3,2,3,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>0,2,0,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>3,2,3,5,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.2 | 1.9 | 25.1 |
| Miles Bridges (PHX) | 99% | 29.8<br><sub>32,28,27,25,29</sub> | 14.4<br><sub>18,13,13,11,26</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>6,4,8,3,6</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>4,4,2,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>2,1,3,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.5 | 1.3 | 23.7 |
| Collin Gillespie (PHX) | 99% | 27.1<br><sub>18,29,32,27,27</sub> | 10.5<br><sub>5,17,12,3,6</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>1,8,6,0,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>0,4,8,3,8</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>1,3,3,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.2 | 0.2 | 1.6 | 18.2 |
| Dejounte Murray (PHX) | 98% | 25.7<br><sub>-,-,-,18,20</sub> | 12.8<br><sub>-,-,-,12,8</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>-,-,-,2,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>-,-,-,2,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>-,-,-,1,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.3 | 2.2 | 21.7 |
| Jordan Goodwin (PHX) | 99% | 21.3<br><sub>17,27,16,24,22</sub> | 8.1<br><sub>0,5,0,14,10</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>2,7,4,8,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>1,7,1,0,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2<br><sub>0,1,0,2,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.2 | 1.0 | 14.7 |
| Khaman Maluach (PHX) | 100% | 20.3<br><sub>13,26,25,28,19</sub> | 7.1<br><sub>5,11,10,4,0</sub> | 8.5 · – | 6.7<br><sub>9,11,7,9,5</sub> | 7.5 | 0.8<br><sub>0,0,3,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.1 | 1.2 | 14.6 |
| Oso Ighodaro (PHX) | 99% | 20.0<br><sub>26,20,19,19,14</sub> | 5.6<br><sub>6,4,4,3,2</sub> |  | 4.5<br><sub>7,2,3,4,2</sub> |  | 2.4<br><sub>1,3,3,2,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.6 | 1.1 | 12.4 |
| Ryan Dunn (PHX) | 99% | 15.9<br><sub>13,12,19,20,19</sub> | 4.2<br><sub>0,10,2,5,0</sub> |  | 3.5<br><sub>2,7,2,6,2</sub> |  | 1.1<br><sub>2,0,1,1,2</sub> |  | 0.4<br><sub>0,2,0,1,0</sub> |  | 0.6 | 0.4 | 0.6 | 8.8 |
| Koa Peat (PHX) | 67% | 8.3<br><sub>-,2,2,1,14</sub> | 4.3<br><sub>-,0,2,0,8</sub> |  | 1.7<br><sub>-,1,0,0,2</sub> |  | 0.3<br><sub>-,0,0,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.2 | 0.3 | 0.5 | 6.3 |
| Pat Spencer (PHX) | 63% | 7.1<br><sub>-,2,-,1,3</sub> | 2.6<br><sub>-,0,-,0,0</sub> |  | 1.0<br><sub>-,0,-,0,0</sub> |  | 1.2<br><sub>-,0,-,0,1</sub> |  | 0.2<br><sub>-,0,-,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.8 |
| Drew Timme (PHX) | 3% | 7.1 | 2.5 |  | 1.1 |  | 0.6 |  | 0.1 |  | 0.2 | 0.1 | 0.5 | 4.3 |
| Jamaree Bouyea (PHX) | 64% | 7.0<br><sub>-,3,12,1,3</sub> | 2.7<br><sub>-,0,0,0,7</sub> |  | 0.9<br><sub>-,0,1,0,0</sub> |  | 1.1<br><sub>-,0,1,0,1</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.7 |
| Rasheer Fleming (PHX) | 64% | 6.7<br><sub>-,2,2,1,3</sub> | 2.5<br><sub>-,0,2,0,2</sub> |  | 1.2<br><sub>-,1,0,0,0</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.3 | 4.0 |
| Duop Reath (PHX) | 52% | 5.8<br><sub>-,2,2,-,-</sub> | 2.4<br><sub>-,0,2,-,-</sub> |  | 1.3<br><sub>-,1,3,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.0 |

</details>


### MIN @ UTA
Out: Josh Green (UTA), Donte DiVincenzo (MIN), Anthony Edwards (MIN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Lauri Markkanen 3PM under 2.5 | MIN @ UTA | draftkings | 2.02 | 2.02 | 1.66 | 60.1% | 46.3% | 49.5% | +0.1% | +21.4% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.5–114.3 | MIN 59% | 1.69 / 2.44 | UTA +3.5 | 231.5 | UTA +4.5 covers 53%; o225.5 63% |
| Expected (weighted by chance each plays) | 119.9–115.3 | MIN 62% | 1.60 / 2.67 | UTA +4.5 | 234.5 | UTA +4.5 covers 49%; o225.5 69% |
| if Terrence Shannon Jr. plays | 119.5–114.9 | MIN 63% | 1.59 / 2.69 | UTA +4.5 | 234.5 | UTA +4.5 covers 50%; o225.5 68% |
| if LaMelo Ball plays | 119.8–114.8 | MIN 64% | 1.56 / 2.78 | UTA +5.5 | 234.5 | UTA +4.5 covers 48%; o225.5 68% |
| if Jaren Jackson Jr. plays | 117.5–114.3 | MIN 59% | 1.69 / 2.44 | UTA +3.5 | 231.5 | UTA +4.5 covers 53%; o225.5 63% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Terrence Shannon Jr. (MIN) | Questionable | 55% | 29.4 | 16.5 | 3.5 | 3.3 | 1.6 | 0.8 | 0.1 | 1.7 | 23.3 | full tables below |
| Joan Beringer (MIN) | Questionable | 55% | 20.1 | 6.9 | 7.0 | 0.9 | 0.0 | 0.7 | 1.8 | 0.7 | 14.7 | small |
| LaMelo Ball (MIN) | Questionable | 55% | 28.6 | 19.2 | 4.4 | 5.3 | 3.4 | 1.5 | 0.2 | 2.8 | 28.9 | full tables below |
| Jaren Jackson Jr. (UTA) | Questionable | 55% | 22.0 | 13.5 | 4.4 | 1.6 | 1.1 | 0.9 | 1.1 | 2.0 | 19.5 | full tables below |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 36.2<br><sub>37,29,34,35,36</sub> | 22.4<br><sub>6,10,10,21,23</sub> | 16.5 · –<br><sub>o 54% · u 46%</sub> | 4.5<br><sub>4,2,2,5,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.1<br><sub>0,2,3,2,8</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>0,0,2,1,4</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.4 | 0.4 | 2.5 | 32.1 |
| Jaden McDaniels | 88% | 36.0<br><sub>30,37,-,39,30</sub> | 19.9<br><sub>17,11,-,7,11</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 6.5<br><sub>7,12,-,5,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>2,7,-,7,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>3,1,-,0,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.7 | 1.0 | 2.3 | 30.7 |
| Jonathan Kuminga | 96% | 35.3<br><sub>35,34,38,28,35</sub> | 18.9<br><sub>20,16,21,9,25</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 6.4<br><sub>7,9,5,4,6</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>4,4,3,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>2,2,1,1,5</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.7 | 2.1 | 28.5 |
| Bones Hyland | 99% | 33.0<br><sub>22,25,28,25,34</sub> | 24.7<br><sub>16,32,17,21,28</sub> |  | 3.9<br><sub>5,2,5,3,5</sub> |  | 5.7<br><sub>8,3,4,1,6</sub> |  | 4.3<br><sub>3,8,3,6,7</sub> |  | 1.4 | 0.4 | 2.7 | 34.4 |
| Rudy Gobert | 88% | 32.9<br><sub>29,-,32,36,35</sub> | 10.4<br><sub>13,-,9,11,12</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 10.9<br><sub>12,-,7,13,9</sub> | 11.5<br><sub>o 43% · u 57%</sub> | 2.7<br><sub>3,-,2,1,6</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.3 | 1.4 | 24.1 |
| Trey Lyles | 99% | 30.1<br><sub>24,20,36,23,29</sub> | 10.3<br><sub>11,5,17,10,2</sub> |  | 7.1<br><sub>9,3,10,7,6</sub> |  | 1.9<br><sub>3,0,0,1,0</sub> |  | 1.5<br><sub>3,1,3,2,0</sub> |  | 1.0 | 0.5 | 0.9 | 19.4 |
| Zyon Pullin | 88% | 24.6<br><sub>13,16,9,17,25</sub> | 10.9<br><sub>5,8,3,12,25</sub> |  | 3.0<br><sub>1,2,1,3,1</sub> |  | 3.3<br><sub>2,3,0,1,4</sub> |  | 0.6<br><sub>1,0,0,0,1</sub> |  | 0.8 | 0.2 | 1.2 | 17.2 |
| Jaylen Clark | 40% | 16.1<br><sub>-,-,-,-,-</sub> | 5.5<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 1.0 | 0.2 | 0.5 | 8.7 |
| Johni Broome | 52% | 12.7<br><sub>-,-,-,12,13</sub> | 4.5<br><sub>-,-,-,2,5</sub> |  | 3.5<br><sub>-,-,-,5,3</sub> |  | 0.7<br><sub>-,-,-,0,0</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.3 | 0.6 | 8.7 |
| Cody Williams | 63% | 11.0<br><sub>4,9,10,-,2</sub> | 0.7<br><sub>0,0,2,-,0</sub> |  | 1.3<br><sub>0,2,0,-,0</sub> |  | 0.5<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.4 | 0.3 | 0.4 | 2.5 |
| Isaiah Evans | 38% | 8.8<br><sub>-,-,-,-,2</sub> | 7.7<br><sub>-,-,-,-,0</sub> |  | 1.8<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.4 | 9.9 |

</details>

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 34.2<br><sub>40,40,36,36,32</sub> | 19.9<br><sub>18,19,22,26,12</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>4,3,5,4,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 6.2<br><sub>5,3,7,13,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,1,1,4,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.2 | 3.2 | 29.9 |
| Darryn Peterson | 99% | 31.8<br><sub>40,37,30,34,34</sub> | 15.4<br><sub>19,22,21,6,11</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>5,2,1,5,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 4.0<br><sub>4,3,6,5,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.9 | 2.2 | 23.4 |
| Lauri Markkanen | 98% | 28.8<br><sub>-,-,-,29,23</sub> | 18.4<br><sub>-,-,-,24,9</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 6.0<br><sub>-,-,-,5,4</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>-,-,-,0,2</sub> |  | 2.3<br><sub>-,-,-,3,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.5 | 1.5 | 25.8 |
| Ace Bailey | 99% | 28.0<br><sub>34,38,32,36,18</sub> | 12.1<br><sub>26,13,23,14,8</sub> |  | 4.6<br><sub>6,8,5,2,3</sub> |  | 1.6<br><sub>0,4,2,1,0</sub> |  | 1.4<br><sub>3,1,2,2,0</sub> |  | 1.0 | 0.8 | 1.5 | 18.3 |
| Brice Sensabaugh | 99% | 23.6<br><sub>34,28,34,24,30</sub> | 13.0<br><sub>18,12,19,13,35</sub> |  | 3.6<br><sub>4,0,4,3,9</sub> |  | 1.8<br><sub>6,3,0,3,0</sub> |  | 1.8<br><sub>4,2,3,3,6</sub> |  | 0.7 | 0.2 | 1.7 | 18.3 |
| Jusuf Nurkic | 96% | 22.7<br><sub>20,22,19,22,25</sub> | 9.3<br><sub>9,5,6,8,15</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 8.7<br><sub>7,4,8,11,11</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>9,2,7,6,6</sub> | 6.5<br><sub>o 40% · u 60%</sub> | 0.5<br><sub>1,0,0,0,1</sub> |  | 1.1 | 0.6 | 1.9 | 23.1 |
| Jaxson Hayes | 96% | 19.9<br><sub>28,25,26,26,19</sub> | 7.9<br><sub>6,16,18,19,5</sub> |  | 5.4<br><sub>10,10,9,2,9</sub> |  | 1.2<br><sub>3,3,2,4,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.0 | 1.0 | 14.6 |
| Svi Mykhailiuk | 67% | 17.5<br><sub>-,-,-,-,18</sub> | 6.3<br><sub>-,-,-,-,9</sub> |  | 2.0<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 0.9<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.1 | 0.8 | 9.6 |
| Josh Okogie | 99% | 12.9<br><sub>16,17,13,6,14</sub> | 2.9<br><sub>3,5,2,0,0</sub> |  | 1.8<br><sub>2,3,0,0,2</sub> |  | 0.8<br><sub>1,1,3,0,3</sub> |  | 0.2<br><sub>1,1,0,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 5.5 |
| Cam Thomas | 96% | 12.6<br><sub>16,19,14,18,9</sub> | 7.0<br><sub>5,17,4,8,7</sub> |  | 1.4<br><sub>1,0,2,4,1</sub> |  | 1.6<br><sub>2,2,3,3,1</sub> |  | 0.6<br><sub>1,2,1,0,1</sub> |  | 0.3 | 0.1 | 1.0 | 9.9 |
| Isaiah Collier | 52% | 12.4<br><sub>-,-,18,-,10</sub> | 5.7<br><sub>-,-,11,-,3</sub> |  | 1.8<br><sub>-,-,4,-,1</sub> |  | 3.1<br><sub>-,-,5,-,5</sub> |  | 0.3<br><sub>-,-,2,-,1</sub> |  | 0.5 | 0.1 | 1.1 | 10.6 |
| Kyle Filipowski | 91% | 9.6<br><sub>9,13,16,8,5</sub> | 5.0<br><sub>8,0,10,2,7</sub> |  | 3.1<br><sub>5,4,7,2,1</sub> |  | 1.1<br><sub>0,0,0,0,1</sub> |  | 0.3<br><sub>1,0,1,0,1</sub> |  | 0.4 | 0.2 | 0.7 | 9.3 |
| Mo Bamba | 64% | 8.7<br><sub>-,-,3,-,5</sub> | 2.9<br><sub>-,-,0,-,2</sub> |  | 2.8<br><sub>-,-,0,-,1</sub> |  | 0.4<br><sub>-,-,0,-,1</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.7 | 0.4 | 6.2 |

</details>

<details><summary>if Jaren Jackson Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu (MIN) | 99% | 36.2<br><sub>37,29,34,35,36</sub> | 22.4<br><sub>6,10,10,21,23</sub> | 16.5 · –<br><sub>o 54% · u 46%</sub> | 4.6<br><sub>4,2,2,5,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.1<br><sub>0,2,3,2,8</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>0,0,2,1,4</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.3 | 0.4 | 2.4 | 32.1 |
| Jaden McDaniels (MIN) | 88% | 36.0<br><sub>30,37,-,39,30</sub> | 19.9<br><sub>17,11,-,7,11</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 6.4<br><sub>7,12,-,5,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>2,7,-,7,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>3,1,-,0,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.7 | 1.0 | 2.3 | 30.7 |
| Jonathan Kuminga (MIN) | 96% | 35.3<br><sub>35,34,38,28,35</sub> | 19.0<br><sub>20,16,21,9,25</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 6.4<br><sub>7,9,5,4,6</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>4,4,3,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>2,2,1,1,5</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.7 | 2.0 | 28.6 |
| Rudy Gobert (MIN) | 88% | 33.0<br><sub>29,-,32,36,35</sub> | 10.5<br><sub>13,-,9,11,12</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 10.9<br><sub>12,-,7,13,9</sub> | 11.5<br><sub>o 43% · u 57%</sub> | 2.7<br><sub>3,-,2,1,6</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.3 | 1.4 | 24.1 |
| Bones Hyland (MIN) | 99% | 33.0<br><sub>22,25,28,25,34</sub> | 24.7<br><sub>16,32,17,21,28</sub> |  | 3.9<br><sub>5,2,5,3,5</sub> |  | 5.7<br><sub>8,3,4,1,6</sub> |  | 4.3<br><sub>3,8,3,6,7</sub> |  | 1.4 | 0.5 | 2.7 | 34.4 |
| Trey Lyles (MIN) | 99% | 30.1<br><sub>24,20,36,23,29</sub> | 10.3<br><sub>11,5,17,10,2</sub> |  | 7.1<br><sub>9,3,10,7,6</sub> |  | 1.9<br><sub>3,0,0,1,0</sub> |  | 1.5<br><sub>3,1,3,2,0</sub> |  | 1.0 | 0.5 | 0.9 | 19.3 |
| Zyon Pullin (MIN) | 88% | 24.7<br><sub>13,16,9,17,25</sub> | 10.9<br><sub>5,8,3,12,25</sub> |  | 3.0<br><sub>1,2,1,3,1</sub> |  | 3.3<br><sub>2,3,0,1,4</sub> |  | 0.6<br><sub>1,0,0,0,1</sub> |  | 0.8 | 0.2 | 1.2 | 17.2 |
| Jaylen Clark (MIN) | 40% | 16.0<br><sub>-,-,-,-,-</sub> | 5.4<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 1.0 | 0.2 | 0.5 | 8.6 |
| Johni Broome (MIN) | 52% | 12.8<br><sub>-,-,-,12,13</sub> | 4.6<br><sub>-,-,-,2,5</sub> |  | 3.5<br><sub>-,-,-,5,3</sub> |  | 0.7<br><sub>-,-,-,0,0</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.3 | 0.6 | 8.8 |
| Cody Williams (MIN) | 63% | 10.9<br><sub>4,9,10,-,2</sub> | 0.7<br><sub>0,0,2,-,0</sub> |  | 1.4<br><sub>0,2,0,-,0</sub> |  | 0.5<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.4 | 0.3 | 0.4 | 2.6 |
| Isaiah Evans (MIN) | 38% | 8.7<br><sub>-,-,-,-,2</sub> | 7.6<br><sub>-,-,-,-,0</sub> |  | 1.7<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.3 | 9.8 |
| Keyonte George (UTA) | 99% | 34.2<br><sub>40,40,36,36,32</sub> | 18.7<br><sub>18,19,22,26,12</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>4,3,5,4,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 6.1<br><sub>5,3,7,13,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,1,1,4,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.2 | 3.1 | 28.7 |
| Darryn Peterson (UTA) | 99% | 31.8<br><sub>40,37,30,34,34</sub> | 14.6<br><sub>19,22,21,6,11</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>5,2,1,5,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 4.0<br><sub>4,3,6,5,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.9 | 2.2 | 22.6 |
| Lauri Markkanen (UTA) | 98% | 28.8<br><sub>-,-,-,29,23</sub> | 17.3<br><sub>-,-,-,24,9</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 5.9<br><sub>-,-,-,5,4</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>-,-,-,0,2</sub> |  | 2.2<br><sub>-,-,-,3,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.5 | 1.6 | 24.7 |
| Ace Bailey (UTA) | 99% | 28.0<br><sub>34,38,32,36,18</sub> | 11.3<br><sub>26,13,23,14,8</sub> |  | 4.6<br><sub>6,8,5,2,3</sub> |  | 1.6<br><sub>0,4,2,1,0</sub> |  | 1.4<br><sub>3,1,2,2,0</sub> |  | 1.0 | 0.8 | 1.5 | 17.6 |
| Brice Sensabaugh (UTA) | 99% | 23.6<br><sub>34,28,34,24,30</sub> | 12.2<br><sub>18,12,19,13,35</sub> |  | 3.6<br><sub>4,0,4,3,9</sub> |  | 1.8<br><sub>6,3,0,3,0</sub> |  | 1.7<br><sub>4,2,3,3,6</sub> |  | 0.7 | 0.2 | 1.7 | 17.6 |
| Jusuf Nurkic (UTA) | 96% | 22.7<br><sub>20,22,19,22,25</sub> | 8.8<br><sub>9,5,6,8,15</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 8.8<br><sub>7,4,8,11,11</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 5.1<br><sub>9,2,7,6,6</sub> | 6.5<br><sub>o 40% · u 60%</sub> | 0.5<br><sub>1,0,0,0,1</sub> |  | 1.0 | 0.6 | 1.9 | 22.6 |
| Jaren Jackson Jr. (UTA) | 100% | 22.0<br><sub>-,-,-,-,-</sub> | 13.5<br><sub>-,-,-,-,-</sub> | 15.5 · – | 4.4<br><sub>-,-,-,-,-</sub> | 4.5 | 1.6<br><sub>-,-,-,-,-</sub> | 1.5 | 1.1<br><sub>-,-,-,-,-</sub> | 1.5 | 0.9 | 1.1 | 2.0 | 19.5 |
| Jaxson Hayes (UTA) | 96% | 19.9<br><sub>28,25,26,26,19</sub> | 7.5<br><sub>6,16,18,19,5</sub> |  | 5.4<br><sub>10,10,9,2,9</sub> |  | 1.2<br><sub>3,3,2,4,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.0 | 1.0 | 14.2 |
| Svi Mykhailiuk (UTA) | 67% | 17.6<br><sub>-,-,-,-,18</sub> | 6.0<br><sub>-,-,-,-,9</sub> |  | 2.0<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.9<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.1 | 0.8 | 9.3 |
| Josh Okogie (UTA) | 99% | 12.9<br><sub>16,17,13,6,14</sub> | 2.8<br><sub>3,5,2,0,0</sub> |  | 1.8<br><sub>2,3,0,0,2</sub> |  | 0.8<br><sub>1,1,3,0,3</sub> |  | 0.2<br><sub>1,1,0,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 5.3 |
| Cam Thomas (UTA) | 96% | 12.6<br><sub>16,19,14,18,9</sub> | 6.6<br><sub>5,17,4,8,7</sub> |  | 1.4<br><sub>1,0,2,4,1</sub> |  | 1.5<br><sub>2,2,3,3,1</sub> |  | 0.6<br><sub>1,2,1,0,1</sub> |  | 0.3 | 0.1 | 1.0 | 9.5 |
| Isaiah Collier (UTA) | 52% | 12.4<br><sub>-,-,18,-,10</sub> | 5.3<br><sub>-,-,11,-,3</sub> |  | 1.7<br><sub>-,-,4,-,1</sub> |  | 3.1<br><sub>-,-,5,-,5</sub> |  | 0.2<br><sub>-,-,2,-,1</sub> |  | 0.6 | 0.1 | 1.1 | 10.2 |
| Kyle Filipowski (UTA) | 91% | 9.7<br><sub>9,13,16,8,5</sub> | 4.7<br><sub>8,0,10,2,7</sub> |  | 3.2<br><sub>5,4,7,2,1</sub> |  | 1.1<br><sub>0,0,0,0,1</sub> |  | 0.3<br><sub>1,0,1,0,1</sub> |  | 0.4 | 0.2 | 0.7 | 9.0 |
| Mo Bamba (UTA) | 64% | 8.7<br><sub>-,-,3,-,5</sub> | 2.8<br><sub>-,-,0,-,2</sub> |  | 2.8<br><sub>-,-,0,-,1</sub> |  | 0.4<br><sub>-,-,0,-,1</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.7 | 0.4 | 6.0 |

</details>

<details><summary>if LaMelo Ball plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu (MIN) | 99% | 35.4<br><sub>37,29,34,35,36</sub> | 19.9<br><sub>6,10,10,21,23</sub> | 16.5 · –<br><sub>o 54% · u 46%</sub> | 4.4<br><sub>4,2,2,5,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.1<br><sub>0,2,3,2,8</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>0,0,2,1,4</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.3 | 0.4 | 2.0 | 28.4 |
| Jaden McDaniels (MIN) | 88% | 35.1<br><sub>30,37,-,39,30</sub> | 17.3<br><sub>17,11,-,7,11</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>7,12,-,5,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>2,7,-,7,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>3,1,-,0,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.6 | 0.9 | 1.9 | 27.2 |
| Jonathan Kuminga (MIN) | 96% | 34.2<br><sub>35,34,38,28,35</sub> | 16.3<br><sub>20,16,21,9,25</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>7,9,5,4,6</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>4,4,3,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>2,2,1,1,5</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.7 | 1.8 | 25.0 |
| Rudy Gobert (MIN) | 88% | 32.2<br><sub>29,-,32,36,35</sub> | 9.6<br><sub>13,-,9,11,12</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 10.5<br><sub>12,-,7,13,9</sub> | 11.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>3,-,2,1,6</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.3 | 1.3 | 22.4 |
| Bones Hyland (MIN) | 99% | 28.9<br><sub>22,25,28,25,34</sub> | 19.3<br><sub>16,32,17,21,28</sub> |  | 3.3<br><sub>5,2,5,3,5</sub> |  | 4.5<br><sub>8,3,4,1,6</sub> |  | 3.5<br><sub>3,8,3,6,7</sub> |  | 1.3 | 0.4 | 2.2 | 27.1 |
| LaMelo Ball (MIN) | 100% | 28.6<br><sub>-,-,-,-,-</sub> | 19.2<br><sub>-,-,-,-,-</sub> | 17.5 · – | 4.4<br><sub>-,-,-,-,-</sub> | 4.5 | 5.3<br><sub>-,-,-,-,-</sub> | 4.5 | 3.4<br><sub>-,-,-,-,-</sub> | 2.5 | 1.5 | 0.2 | 2.8 | 28.9 |
| Trey Lyles (MIN) | 99% | 27.6<br><sub>24,20,36,23,29</sub> | 9.0<br><sub>11,5,17,10,2</sub> |  | 6.5<br><sub>9,3,10,7,6</sub> |  | 1.5<br><sub>3,0,0,1,0</sub> |  | 1.3<br><sub>3,1,3,2,0</sub> |  | 0.9 | 0.5 | 0.7 | 17.0 |
| Zyon Pullin (MIN) | 88% | 19.1<br><sub>13,16,9,17,25</sub> | 8.4<br><sub>5,8,3,12,25</sub> |  | 2.4<br><sub>1,2,1,3,1</sub> |  | 2.3<br><sub>2,3,0,1,4</sub> |  | 0.3<br><sub>1,0,0,0,1</sub> |  | 0.7 | 0.1 | 0.9 | 13.0 |
| Jaylen Clark (MIN) | 40% | 11.9<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.1 | 0.3 | 6.3 |
| Johni Broome (MIN) | 52% | 11.6<br><sub>-,-,-,12,13</sub> | 4.1<br><sub>-,-,-,2,5</sub> |  | 3.1<br><sub>-,-,-,5,3</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.3 | 0.5 | 7.8 |
| Cody Williams (MIN) | 63% | 8.1<br><sub>4,9,10,-,2</sub> | 0.5<br><sub>0,0,2,-,0</sub> |  | 1.0<br><sub>0,2,0,-,0</sub> |  | 0.3<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 1.9 |
| Isaiah Evans (MIN) | 38% | 6.5<br><sub>-,-,-,-,2</sub> | 5.7<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 7.4 |
| Keyonte George (UTA) | 99% | 34.3<br><sub>40,40,36,36,32</sub> | 20.0<br><sub>18,19,22,26,12</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>4,3,5,4,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 6.1<br><sub>5,3,7,13,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,1,1,4,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.2 | 3.2 | 29.9 |
| Darryn Peterson (UTA) | 99% | 31.8<br><sub>40,37,30,34,34</sub> | 15.5<br><sub>19,22,21,6,11</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>5,2,1,5,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 4.0<br><sub>4,3,6,5,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.9 | 2.2 | 23.6 |
| Lauri Markkanen (UTA) | 98% | 28.7<br><sub>-,-,-,29,23</sub> | 18.5<br><sub>-,-,-,24,9</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 5.9<br><sub>-,-,-,5,4</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>-,-,-,0,2</sub> |  | 2.2<br><sub>-,-,-,3,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.5 | 1.6 | 25.9 |
| Ace Bailey (UTA) | 99% | 27.9<br><sub>34,38,32,36,18</sub> | 12.0<br><sub>26,13,23,14,8</sub> |  | 4.5<br><sub>6,8,5,2,3</sub> |  | 1.6<br><sub>0,4,2,1,0</sub> |  | 1.4<br><sub>3,1,2,2,0</sub> |  | 1.0 | 0.8 | 1.5 | 18.2 |
| Brice Sensabaugh (UTA) | 99% | 23.5<br><sub>34,28,34,24,30</sub> | 13.0<br><sub>18,12,19,13,35</sub> |  | 3.6<br><sub>4,0,4,3,9</sub> |  | 1.8<br><sub>6,3,0,3,0</sub> |  | 1.8<br><sub>4,2,3,3,6</sub> |  | 0.7 | 0.2 | 1.7 | 18.4 |
| Jusuf Nurkic (UTA) | 96% | 22.7<br><sub>20,22,19,22,25</sub> | 9.3<br><sub>9,5,6,8,15</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 8.7<br><sub>7,4,8,11,11</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>9,2,7,6,6</sub> | 6.5<br><sub>o 40% · u 60%</sub> | 0.5<br><sub>1,0,0,0,1</sub> |  | 1.1 | 0.6 | 1.9 | 23.0 |
| Jaxson Hayes (UTA) | 96% | 19.8<br><sub>28,25,26,26,19</sub> | 7.9<br><sub>6,16,18,19,5</sub> |  | 5.4<br><sub>10,10,9,2,9</sub> |  | 1.2<br><sub>3,3,2,4,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 1.0 | 14.5 |
| Svi Mykhailiuk (UTA) | 67% | 17.5<br><sub>-,-,-,-,18</sub> | 6.4<br><sub>-,-,-,-,9</sub> |  | 1.9<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.9<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.1 | 0.8 | 9.7 |
| Josh Okogie (UTA) | 99% | 12.9<br><sub>16,17,13,6,14</sub> | 2.9<br><sub>3,5,2,0,0</sub> |  | 1.8<br><sub>2,3,0,0,2</sub> |  | 0.8<br><sub>1,1,3,0,3</sub> |  | 0.2<br><sub>1,1,0,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 5.5 |
| Cam Thomas (UTA) | 96% | 12.6<br><sub>16,19,14,18,9</sub> | 7.0<br><sub>5,17,4,8,7</sub> |  | 1.4<br><sub>1,0,2,4,1</sub> |  | 1.6<br><sub>2,2,3,3,1</sub> |  | 0.6<br><sub>1,2,1,0,1</sub> |  | 0.3 | 0.1 | 1.0 | 9.9 |
| Isaiah Collier (UTA) | 52% | 12.4<br><sub>-,-,18,-,10</sub> | 5.7<br><sub>-,-,11,-,3</sub> |  | 1.7<br><sub>-,-,4,-,1</sub> |  | 3.2<br><sub>-,-,5,-,5</sub> |  | 0.3<br><sub>-,-,2,-,1</sub> |  | 0.5 | 0.2 | 1.1 | 10.6 |
| Kyle Filipowski (UTA) | 91% | 9.7<br><sub>9,13,16,8,5</sub> | 5.1<br><sub>8,0,10,2,7</sub> |  | 3.2<br><sub>5,4,7,2,1</sub> |  | 1.1<br><sub>0,0,0,0,1</sub> |  | 0.3<br><sub>1,0,1,0,1</sub> |  | 0.4 | 0.2 | 0.7 | 9.3 |
| Mo Bamba (UTA) | 64% | 8.7<br><sub>-,-,3,-,5</sub> | 2.9<br><sub>-,-,0,-,2</sub> |  | 2.8<br><sub>-,-,0,-,1</sub> |  | 0.4<br><sub>-,-,0,-,1</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.7 | 0.4 | 6.1 |

</details>

<details><summary>if Terrence Shannon Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu (MIN) | 99% | 35.1<br><sub>37,29,34,35,36</sub> | 20.6<br><sub>6,10,10,21,23</sub> | 16.5 · –<br><sub>o 54% · u 46%</sub> | 4.4<br><sub>4,2,2,5,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>0,2,3,2,8</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>0,0,2,1,4</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.3 | 0.4 | 2.1 | 29.5 |
| Jaden McDaniels (MIN) | 88% | 34.7<br><sub>30,37,-,39,30</sub> | 17.7<br><sub>17,11,-,7,11</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>7,12,-,5,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>2,7,-,7,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>3,1,-,0,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.6 | 0.9 | 2.0 | 27.8 |
| Jonathan Kuminga (MIN) | 96% | 33.8<br><sub>35,34,38,28,35</sub> | 16.9<br><sub>20,16,21,9,25</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>7,9,5,4,6</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>4,4,3,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>2,2,1,1,5</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.7 | 1.8 | 25.8 |
| Rudy Gobert (MIN) | 88% | 31.7<br><sub>29,-,32,36,35</sub> | 9.7<br><sub>13,-,9,11,12</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 10.3<br><sub>12,-,7,13,9</sub> | 11.5<br><sub>o 43% · u 57%</sub> | 2.4<br><sub>3,-,2,1,6</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.3 | 1.4 | 22.5 |
| Bones Hyland (MIN) | 99% | 30.1<br><sub>22,25,28,25,34</sub> | 20.9<br><sub>16,32,17,21,28</sub> |  | 3.5<br><sub>5,2,5,3,5</sub> |  | 5.0<br><sub>8,3,4,1,6</sub> |  | 3.8<br><sub>3,8,3,6,7</sub> |  | 1.4 | 0.4 | 2.3 | 29.4 |
| Terrence Shannon Jr. (MIN) | 100% | 29.4<br><sub>29,30,36,24,-</sub> | 16.5<br><sub>17,21,18,13,-</sub> |  | 3.5<br><sub>1,2,2,0,-</sub> |  | 3.3<br><sub>2,1,5,2,-</sub> |  | 1.6<br><sub>3,3,2,3,-</sub> |  | 0.8 | 0.1 | 1.7 | 23.3 |
| Trey Lyles (MIN) | 99% | 27.9<br><sub>24,20,36,23,29</sub> | 9.1<br><sub>11,5,17,10,2</sub> |  | 6.5<br><sub>9,3,10,7,6</sub> |  | 1.6<br><sub>3,0,0,1,0</sub> |  | 1.4<br><sub>3,1,3,2,0</sub> |  | 0.9 | 0.5 | 0.8 | 17.3 |
| Zyon Pullin (MIN) | 88% | 20.5<br><sub>13,16,9,17,25</sub> | 9.2<br><sub>5,8,3,12,25</sub> |  | 2.5<br><sub>1,2,1,3,1</sub> |  | 2.7<br><sub>2,3,0,1,4</sub> |  | 0.4<br><sub>1,0,0,0,1</sub> |  | 0.7 | 0.1 | 1.1 | 14.4 |
| Johni Broome (MIN) | 52% | 11.9<br><sub>-,-,-,12,13</sub> | 4.3<br><sub>-,-,-,2,5</sub> |  | 3.3<br><sub>-,-,-,5,3</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.3 | 0.6 | 8.2 |
| Jaylen Clark (MIN) | 40% | 11.7<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.1 | 0.4 | 6.2 |
| Cody Williams (MIN) | 63% | 8.4<br><sub>4,9,10,-,2</sub> | 0.5<br><sub>0,0,2,-,0</sub> |  | 1.1<br><sub>0,2,0,-,0</sub> |  | 0.3<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 1.9 |
| Isaiah Evans (MIN) | 38% | 6.6<br><sub>-,-,-,-,2</sub> | 5.7<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.3 | 7.4 |
| Keyonte George (UTA) | 99% | 34.2<br><sub>40,40,36,36,32</sub> | 19.9<br><sub>18,19,22,26,12</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>4,3,5,4,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 6.1<br><sub>5,3,7,13,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,1,1,4,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.2 | 3.2 | 29.9 |
| Darryn Peterson (UTA) | 99% | 31.8<br><sub>40,37,30,34,34</sub> | 15.5<br><sub>19,22,21,6,11</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>5,2,1,5,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 4.0<br><sub>4,3,6,5,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.9 | 2.2 | 23.5 |
| Lauri Markkanen (UTA) | 98% | 28.8<br><sub>-,-,-,29,23</sub> | 18.4<br><sub>-,-,-,24,9</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 5.9<br><sub>-,-,-,5,4</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>-,-,-,0,2</sub> |  | 2.2<br><sub>-,-,-,3,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.5 | 1.6 | 25.8 |
| Ace Bailey (UTA) | 99% | 27.9<br><sub>34,38,32,36,18</sub> | 12.1<br><sub>26,13,23,14,8</sub> |  | 4.5<br><sub>6,8,5,2,3</sub> |  | 1.6<br><sub>0,4,2,1,0</sub> |  | 1.4<br><sub>3,1,2,2,0</sub> |  | 1.0 | 0.8 | 1.5 | 18.3 |
| Brice Sensabaugh (UTA) | 99% | 23.7<br><sub>34,28,34,24,30</sub> | 13.1<br><sub>18,12,19,13,35</sub> |  | 3.6<br><sub>4,0,4,3,9</sub> |  | 1.8<br><sub>6,3,0,3,0</sub> |  | 1.8<br><sub>4,2,3,3,6</sub> |  | 0.7 | 0.2 | 1.7 | 18.5 |
| Jusuf Nurkic (UTA) | 96% | 22.7<br><sub>20,22,19,22,25</sub> | 9.3<br><sub>9,5,6,8,15</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 8.7<br><sub>7,4,8,11,11</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>9,2,7,6,6</sub> | 6.5<br><sub>o 40% · u 60%</sub> | 0.5<br><sub>1,0,0,0,1</sub> |  | 1.1 | 0.6 | 1.9 | 23.0 |
| Jaxson Hayes (UTA) | 96% | 19.8<br><sub>28,25,26,26,19</sub> | 7.8<br><sub>6,16,18,19,5</sub> |  | 5.4<br><sub>10,10,9,2,9</sub> |  | 1.2<br><sub>3,3,2,4,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 1.0 | 14.5 |
| Svi Mykhailiuk (UTA) | 67% | 17.6<br><sub>-,-,-,-,18</sub> | 6.3<br><sub>-,-,-,-,9</sub> |  | 1.9<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 1.0<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.1 | 0.8 | 9.7 |
| Josh Okogie (UTA) | 99% | 12.9<br><sub>16,17,13,6,14</sub> | 2.9<br><sub>3,5,2,0,0</sub> |  | 1.8<br><sub>2,3,0,0,2</sub> |  | 0.8<br><sub>1,1,3,0,3</sub> |  | 0.2<br><sub>1,1,0,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 5.5 |
| Cam Thomas (UTA) | 96% | 12.6<br><sub>16,19,14,18,9</sub> | 7.0<br><sub>5,17,4,8,7</sub> |  | 1.4<br><sub>1,0,2,4,1</sub> |  | 1.5<br><sub>2,2,3,3,1</sub> |  | 0.6<br><sub>1,2,1,0,1</sub> |  | 0.3 | 0.1 | 1.0 | 9.9 |
| Isaiah Collier (UTA) | 52% | 12.5<br><sub>-,-,18,-,10</sub> | 5.7<br><sub>-,-,11,-,3</sub> |  | 1.7<br><sub>-,-,4,-,1</sub> |  | 3.2<br><sub>-,-,5,-,5</sub> |  | 0.3<br><sub>-,-,2,-,1</sub> |  | 0.5 | 0.1 | 1.2 | 10.6 |
| Kyle Filipowski (UTA) | 91% | 9.7<br><sub>9,13,16,8,5</sub> | 5.1<br><sub>8,0,10,2,7</sub> |  | 3.2<br><sub>5,4,7,2,1</sub> |  | 1.1<br><sub>0,0,0,0,1</sub> |  | 0.3<br><sub>1,0,1,0,1</sub> |  | 0.4 | 0.2 | 0.7 | 9.4 |
| Mo Bamba (UTA) | 64% | 8.7<br><sub>-,-,3,-,5</sub> | 2.9<br><sub>-,-,0,-,2</sub> |  | 2.8<br><sub>-,-,0,-,1</sub> |  | 0.5<br><sub>-,-,0,-,1</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.7 | 0.4 | 6.2 |

</details>


### NOP @ LAL
Out: Luka Doncic (LAL), Bennedict Mathurin (NOP), Karlo Matkovic (NOP)

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. | 97% | 32.4<br><sub>-,-,-,42,34</sub> | 18.1<br><sub>-,-,-,21,28</sub> | 19.5 · –<br><sub>o 45% · u 55%</sub> | 6.0<br><sub>-,-,-,13,7</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>-,-,-,2,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.5<br><sub>-,-,-,3,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.3 | 2.2 | 25.9 |
| Zion Williamson | 93% | 31.7<br><sub>38,35,32,39,35</sub> | 20.1<br><sub>34,18,29,31,23</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 5.4<br><sub>12,5,9,5,3</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>5,5,3,6,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.3<br><sub>2,0,2,1,0</sub> |  | 1.4 | 0.7 | 2.5 | 28.6 |
| Jeremiah Fears | 99% | 27.4<br><sub>37,34,25,24,23</sub> | 13.7<br><sub>21,20,14,4,12</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>3,7,4,2,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>6,10,3,2,4</sub> | 5.5<br><sub>o 40% · u 60%</sub> | 1.1<br><sub>0,0,2,0,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.2 | 0.4 | 2.5 | 21.9 |
| Saddiq Bey | 99% | 26.0<br><sub>29,32,27,32,16</sub> | 12.2<br><sub>12,20,7,11,7</sub> |  | 4.0<br><sub>3,4,3,5,3</sub> |  | 1.9<br><sub>0,3,4,2,2</sub> |  | 1.5<br><sub>2,3,2,3,1</sub> |  | 0.8 | 0.2 | 0.9 | 18.1 |
| Jalen Green | 99% | 25.8<br><sub>-,-,28,31,26</sub> | 12.4<br><sub>-,-,19,12,4</sub> | 14.5 · –<br><sub>o 43% · u 57%</sub> | 3.2<br><sub>-,-,2,4,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>-,-,1,4,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.3<br><sub>-,-,3,2,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.2 | 2.0 | 18.1 |
| Herbert Jones | 99% | 22.6<br><sub>-,-,15,29,24</sub> | 6.4<br><sub>-,-,3,3,8</sub> |  | 2.5<br><sub>-,-,3,3,3</sub> |  | 1.8<br><sub>-,-,1,1,1</sub> |  | 0.8<br><sub>-,-,1,1,1</sub> |  | 1.2 | 0.3 | 1.2 | 10.7 |
| Derik Queen | 99% | 21.0<br><sub>19,20,15,24,28</sub> | 10.6<br><sub>7,12,7,14,14</sub> |  | 6.3<br><sub>4,10,4,5,10</sub> |  | 2.0<br><sub>3,1,2,1,5</sub> |  | 0.4<br><sub>1,0,0,0,0</sub> |  | 0.9 | 0.8 | 2.2 | 18.9 |
| Yves Missi | 98% | 17.2<br><sub>-,17,13,20,19</sub> | 4.9<br><sub>-,2,2,7,8</sub> | 4.5 · –<br><sub>o 49% · u 51%</sub> | 5.9<br><sub>-,9,5,5,10</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 0.9<br><sub>-,1,0,0,2</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.8 | 11.7 |
| Bryce McGowens | 71% | 15.9<br><sub>34,31,15,-,23</sub> | 6.3<br><sub>18,22,10,-,13</sub> |  | 1.7<br><sub>2,6,1,-,2</sub> |  | 1.0<br><sub>2,3,0,-,3</sub> |  | 0.6<br><sub>4,3,2,-,2</sub> |  | 0.7 | 0.2 | 0.5 | 9.1 |
| Trendon Watford | 93% | 12.7<br><sub>22,18,18,14,11</sub> | 4.2<br><sub>7,2,3,4,5</sub> |  | 2.5<br><sub>6,4,5,0,3</sub> |  | 1.1<br><sub>2,1,2,0,1</sub> |  | 0.1<br><sub>1,0,0,0,1</sub> |  | 0.4 | 0.3 | 0.9 | 7.8 |
| DeAndre Jordan | 26% | 8.1<br><sub>26,-,-,-,-</sub> | 2.1<br><sub>3,-,-,-,-</sub> |  | 3.1<br><sub>11,-,-,-,-</sub> |  | 0.4<br><sub>1,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 5.6 |
| Terance Mann | 48% | 7.5<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.6 |
| Jaron Pierre Jr. | 58% | 7.2<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 4.6 |
| AJ Johnson | 35% | 6.3<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.2 |
| Malik Dia | 48% | 6.2<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.2 |
| Julian Reese | 52% | 5.7<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 3.0 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 37.2<br><sub>37,40,38,39,35</sub> | 29.2<br><sub>27,18,19,26,34</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>8,0,4,5,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 6.5<br><sub>6,4,4,6,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>3,3,2,2,0</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.5 | 3.7 | 40.2 |
| Walker Kessler | 99% | 33.1<br><sub>35,32,32,33,35</sub> | 15.1<br><sub>11,10,11,6,12</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 13.1<br><sub>16,12,10,11,12</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>2,1,0,6,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.9 | 2.3 | 2.0 | 30.6 |
| Quentin Grimes | 99% | 32.8<br><sub>24,22,32,21,39</sub> | 16.9<br><sub>7,6,14,14,24</sub> | 17.5 · –<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>1,1,2,1,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>0,4,4,2,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>1,1,2,2,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.5 | 2.1 | 24.7 |
| Jake LaRavia | 99% | 25.8<br><sub>26,25,19,21,24</sub> | 7.7<br><sub>5,5,2,11,2</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>6,7,4,2,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>2,2,2,1,3</sub> |  | 0.8<br><sub>1,1,0,2,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.3 | 0.7 | 1.1 | 14.7 |
| Matisse Thybulle | 99% | 24.8<br><sub>23,22,11,25,26</sub> | 8.4<br><sub>3,14,2,3,10</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>2,4,1,3,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>0,0,0,2,3</sub> |  | 1.4<br><sub>1,2,0,1,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 2.3 | 0.9 | 1.2 | 12.7 |
| Ziaire Williams | 99% | 22.4<br><sub>20,17,25,26,21</sub> | 9.7<br><sub>5,7,20,17,5</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>4,5,4,3,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>0,0,1,2,0</sub> |  | 1.4<br><sub>1,1,5,5,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.3 | 1.0 | 14.1 |
| Collin Sexton | 99% | 20.1<br><sub>15,10,12,11,20</sub> | 13.6<br><sub>6,2,9,7,16</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>2,2,3,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.8<br><sub>1,0,2,0,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>0,0,0,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.8 | 0.2 | 1.8 | 18.7 |
| Sandro Mamukelashvili | 99% | 19.2<br><sub>16,28,17,14,17</sub> | 9.2<br><sub>1,17,7,6,10</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 4.4<br><sub>2,6,2,6,1</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>2,2,1,0,0</sub> |  | 1.2<br><sub>0,5,1,1,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.7 | 0.6 | 0.8 | 15.2 |
| Carson Cooper | 48% | 11.5<br><sub>-,-,-,-,13</sub> | 3.6<br><sub>-,-,-,-,4</sub> |  | 3.6<br><sub>-,-,-,-,4</sub> |  | 1.7<br><sub>-,-,-,-,4</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.4 | 0.7 | 8.8 |
| Jarred Vanderbilt | 76% | 11.4<br><sub>9,8,9,9,-</sub> | 2.6<br><sub>0,0,0,0,-</sub> |  | 3.3<br><sub>1,3,3,0,-</sub> |  | 0.9<br><sub>0,0,0,1,-</sub> |  | 0.1<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.3 | 0.5 | 6.9 |
| Cameron Carr | 38% | 9.1<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.5 |
| AK Okereke | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Kevon Looney | 16% | 8.7<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 3.3<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.3 | 6.0 |
| Arthur Kaluma | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Adou Thiero | 63% | 8.6<br><sub>-,-,6,4,9</sub> | 2.4<br><sub>-,-,0,0,2</sub> |  | 2.0<br><sub>-,-,0,1,2</sub> |  | 0.7<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.4 | 0.5 | 5.0 |
| Jaden Hardy | 23% | 7.2<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.2 |
| Chris Manon | 52% | 6.2<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.2 | 3.7 |
| Bronny James | 36% | 5.9<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 2.6 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-14/`._
