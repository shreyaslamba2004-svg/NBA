# NBA model · Mon 14 Dec 2026 (US date)

Updated **Mon 14 Dec, 10:40 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-14/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

2 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| TOR @ CHA | player minutes | Allen Graves projected 18 min; he's averaged 27 in his last 10 | minutes 18 vs 19 this season; teammates out: Murray-Boyles (~24 min a game) |
| MIN @ UTA | player points | Ayo Dosunmu projected 22.2 pts vs DraftKings line 16.5 | minutes 36 vs 33 this season; scoring 0.61/min vs 0.56 this season, 0.54 last season; teammates out: DiVincenzo, Edwards (~64 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Josh Giddey PA over 34.5 (35+) | MIA @ CHI | draftkings | 18.20 | 15.80 | 9.56 | 10.5% | 5.1% | 6.3% | +15.2% | +90.4% | 0.2% |
| Josh Giddey PTS over 24.5 (25+) | MIA @ CHI | draftkings | 23.00 | 20.58 | 13.10 | 7.6% | 4.1% | 4.9% | +11.9% | +75.6% | 0.1% |
| Josh Giddey PA over 29.5 (30+) | MIA @ CHI | draftkings | 7.60 | 6.81 | 4.36 | 22.9% | 12.3% | 14.7% | +11.6% | +74.4% | 0.4% |
| Devin Booker AST over 9.5 (10+) | ATL @ PHX | draftkings | 14.80 | 13.46 | 8.85 | 11.3% | 6.3% | 7.4% | +10.0% | +67.2% | 0.2% |
| Collin Gillespie AST over 7.5 (8+) | ATL @ PHX | draftkings | 19.00 | 17.30 | 11.38 | 8.8% | 4.9% | 5.8% | +9.9% | +66.9% | 0.1% |
| Josh Giddey PTS over 19.5 (20+) | MIA @ CHI | draftkings | 8.50 | 7.73 | 5.10 | 19.6% | 11.0% | 12.9% | +9.9% | +66.7% | 0.3% |
| Kevin Huerter AST over 5.5 (6+) | BKN @ DET | draftkings | 6.80 | 6.23 | 4.17 | 24.0% | 13.7% | 16.0% | +9.1% | +63.2% | 0.4% |
| Anthony Davis PTS over 39.5 (40+) | WAS @ BOS | draftkings | 29.00 | 26.60 | 17.84 | 5.6% | 3.2% | 3.8% | +8.9% | +62.6% | 0.1% |
| Kevin Huerter AST over 7.5 (8+) | BKN @ DET | draftkings | 21.00 | 19.34 | 13.06 | 7.7% | 4.5% | 5.2% | +8.6% | +60.8% | 0.1% |
| Bam Adebayo PRA over 44.5 (45+) | MIA @ CHI | draftkings | 9.90 | 9.17 | 6.27 | 16.0% | 9.4% | 10.9% | +7.9% | +58.0% | 0.2% |
| Alperen Sengun PTS over 34.5 (35+) | NYK @ HOU | draftkings | 22.00 | 20.41 | 13.93 | 7.2% | 4.2% | 4.9% | +7.9% | +58.0% | 0.1% |
| Anthony Davis PRA over 54.5 (55+) | WAS @ BOS | draftkings | 19.40 | 17.99 | 12.32 | 8.1% | 4.8% | 5.6% | +7.8% | +57.5% | 0.1% |
| Jusuf Nurkic PR over 24.5 (25+) | MIN @ UTA | draftkings | 9.30 | 8.63 | 5.91 | 16.9% | 10.1% | 11.6% | +7.7% | +57.2% | 0.2% |
| Bam Adebayo REB over 13.5 (14+) | MIA @ CHI | draftkings | 8.70 | 8.08 | 5.55 | 18.0% | 10.7% | 12.4% | +7.6% | +56.8% | 0.2% |
| Desmond Bane PTS over 34.5 (35+) | PHI @ ORL | draftkings | 16.80 | 15.62 | 10.75 | 9.3% | 5.6% | 6.4% | +7.5% | +56.3% | 0.1% |
| Bam Adebayo PRA over 49.5 (50+) | MIA @ CHI | draftkings | 19.00 | 17.73 | 12.32 | 8.1% | 4.9% | 5.6% | +7.1% | +54.3% | 0.1% |
| Collin Gillespie AST over 5.5 (6+) | ATL @ PHX | draftkings | 6.01 | 5.62 | 3.91 | 25.6% | 15.6% | 17.8% | +6.9% | +53.5% | 0.4% |
| Walker Kessler REB over 19.5 (20+) | NOP @ LAL | draftkings | 16.80 | 15.77 | 11.05 | 9.0% | 5.6% | 6.3% | +6.6% | +52.1% | 0.1% |
| Bam Adebayo REB over 15.5 (16+) | MIA @ CHI | draftkings | 18.00 | 16.89 | 11.85 | 8.4% | 5.2% | 5.9% | +6.5% | +51.9% | 0.1% |
| Wendell Carter Jr. AST over 3.5 (4+) | PHI @ ORL | draftkings | 6.95 | 6.53 | 4.58 | 21.8% | 13.5% | 15.3% | +6.5% | +51.7% | 0.3% |
| Walker Kessler REB over 17.5 (18+) | NOP @ LAL | draftkings | 9.00 | 8.46 | 5.95 | 16.8% | 10.4% | 11.8% | +6.4% | +51.2% | 0.2% |
| Devin Booker PRA over 49.5 (50+) | ATL @ PHX | draftkings | 13.60 | 12.80 | 9.03 | 11.1% | 6.9% | 7.8% | +6.2% | +50.5% | 0.1% |
| Devin Booker PRA over 54.5 (55+) | ATL @ PHX | draftkings | 25.00 | 23.53 | 16.64 | 6.0% | 3.7% | 4.2% | +6.2% | +50.3% | 0.1% |
| Giannis Antetokounmpo PTS over 49.5 (50+) | MIA @ CHI | draftkings | 27.00 | 25.51 | 18.13 | 5.5% | 3.5% | 3.9% | +5.9% | +48.9% | 0.1% |
| Dillon Brooks PR over 34.5 (35+) | ATL @ PHX | draftkings | 13.00 | 12.29 | 8.76 | 11.4% | 7.2% | 8.1% | +5.8% | +48.4% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Huerter AST over 4.5 (5+) | BKN @ DET | draftkings | 3.80 | 3.62 | 2.62 | 38.2% | 24.6% | 27.7% | +5.1% | +45.3% | 0.4% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Marcus Smart 3PM under 1.5 | NYK @ HOU | draftkings | 1.84 | 1.72 | 1.20 | 83.5% | 50.8% | 58.1% | +6.9% | +53.7% | 2.0% |
| Marcus Smart AST under 3.5 | NYK @ HOU | draftkings | 1.88 | 1.78 | 1.27 | 78.6% | 49.6% | 56.1% | +5.7% | +48.2% | 1.6% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| TOR @ CHA | Tue 15 Dec 11:00 | 110.9–109.6 | TOR 54% | 1.86 / 2.17 | CHA +1.5 | 220.5 | CHA +1.5 covers 49%; o212.5 66% |
| BKN @ DET | Tue 15 Dec 11:00 | 104.7–111.5 | BKN 31% | 3.18 / 1.46 | DET -6.5 | 216.5 | DET -8.5 covers 45%; o213.5 56% |
| PHI @ ORL | Tue 15 Dec 11:00 | 108.2–110.4 | PHI 44% | 2.27 / 1.79 | ORL -2.5 | 218.5 | ORL +2.5 covers 62%; o210.5 66% |
| WAS @ BOS | Tue 15 Dec 11:30 | 102.9–111.8 | WAS 26% | 3.81 / 1.36 | BOS -8.5 | 214.5 | BOS -10.5 covers 45%; o214.5 50% |
| MIA @ CHI | Tue 15 Dec 12:00 | 122.4–117.1 | MIA 64% | 1.55 / 2.81 | CHI +5.5 | 239.5 | CHI +7.5 covers 56%; o235.5 58% |
| MIL @ DAL | Tue 15 Dec 12:00 | 110.6–118.1 | MIL 30% | 3.35 / 1.43 | DAL -7.5 | 228.5 | DAL -7.5 covers 50%; o231.5 44% |
| GSW @ MEM | Tue 15 Dec 12:00 | 109.8–112.1 | GSW 44% | 2.29 / 1.78 | MEM -2.5 | 221.5 | MEM +1.5 covers 59%; o224.5 44% |
| NYK @ HOU | Tue 15 Dec 12:30 | 106.0–111.8 | NYK 34% | 2.93 / 1.52 | HOU -5.5 | 217.5 | HOU -4.5 covers 54%; o212.5 61% |
| ATL @ PHX | Tue 15 Dec 13:00 | 114.2–113.9 | ATL 51% | 1.95 / 2.05 | PHX +0.5 | 228.5 | PHX -2.5 covers 43%; o223.5 60% |
| MIN @ UTA | Tue 15 Dec 13:00 | 117.5–114.3 | MIN 59% | 1.69 / 2.44 | UTA +3.5 | 231.5 | UTA +4.5 covers 53%; o224.5 65% |
| NOP @ LAL | Tue 15 Dec 14:00 | 111.4–117.7 | NOP 33% | 3.04 / 1.49 | LAL -6.5 | 229.5 | LAL -6.5 covers 50%; o227.5 53% |

### TOR @ CHA
Out: PJ Hall (CHA), Kon Knueppel (CHA), Liam McNeeley (CHA), Hannes Steinbach (CHA), Trayce Jackson-Davis (TOR), Collin Murray-Boyles (TOR)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ja'Kobe Walter 3PM under 1.5 | TOR @ CHA | draftkings | 2.41 | 2.39 | 1.92 | 52.1% | 38.8% | 41.8% | +0.7% | +25.6% | 0.1% |

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scottie Barnes | 88% | 35.2<br><sub>38,38,-,39,38</sub> | 24.1<br><sub>41,39,-,54,27</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 6.5<br><sub>10,4,-,7,6</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>4,9,-,7,11</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.0<br><sub>2,2,-,1,0</sub> |  | 1.6 | 1.2 | 2.8 | 36.6 |
| RJ Barrett | 99% | 32.3<br><sub>-,-,-,-,23</sub> | 19.4<br><sub>-,-,-,-,17</sub> |  | 5.5<br><sub>-,-,-,-,3</sub> |  | 3.5<br><sub>-,-,-,-,3</sub> |  | 1.6<br><sub>-,-,-,-,2</sub> |  | 0.8 | 0.4 | 1.9 | 28.4 |
| Immanuel Quickley | 97% | 31.1<br><sub>33,33,-,32,35</sub> | 14.7<br><sub>18,15,-,8,16</sub> | 16.5 · –<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>1,3,-,4,7</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.5<br><sub>14,9,-,10,11</sub> | 7.5<br><sub>o 42% · u 58%</sub> | 2.2<br><sub>3,3,-,1,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.1 | 1.4 | 24.8 |
| Ja'Kobe Walter | 99% | 27.9<br><sub>36,34,20,30,33</sub> | 9.5<br><sub>15,12,8,5,5</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>4,2,2,4,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>2,1,0,1,3</sub> |  | 1.6<br><sub>3,1,1,1,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.2 | 0.8 | 14.3 |
| Kawhi Leonard | 67% | 25.8<br><sub>-,-,-,-,-</sub> | 20.5<br><sub>-,-,-,-,-</sub> |  | 5.5<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.5 | 0.4 | 1.8 | 28.4 |
| Jakob Poeltl | 98% | 24.4<br><sub>27,28,30,34,23</sub> | 9.6<br><sub>6,11,16,18,10</sub> | 11.5 · –<br><sub>o 44% · u 56%</sub> | 6.3<br><sub>7,8,10,10,9</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>3,2,5,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.9 | 1.2 | 17.8 |
| Jamal Shead | 99% | 19.7<br><sub>20,19,37,26,21</sub> | 6.7<br><sub>4,10,23,3,10</sub> |  | 1.5<br><sub>3,0,1,3,2</sub> |  | 4.6<br><sub>6,3,9,8,4</sub> |  | 0.7<br><sub>0,2,2,0,1</sub> |  | 0.8 | 0.2 | 1.2 | 12.8 |
| Jamison Battle | 99% | 18.1<br><sub>21,24,31,25,22</sub> | 7.0<br><sub>2,6,10,14,23</sub> |  | 2.5<br><sub>4,4,7,5,2</sub> |  | 0.5<br><sub>1,0,0,2,0</sub> |  | 1.1<br><sub>0,1,2,3,7</sub> |  | 0.3 | 0.1 | 0.5 | 10.0 |
| Allen Graves | 99% | 17.9<br><sub>23,29,37,20,16</sub> | 5.7<br><sub>7,12,25,0,2</sub> |  | 3.1<br><sub>3,7,8,4,3</sub> |  | 0.7<br><sub>1,0,3,0,1</sub> |  | 0.7<br><sub>1,2,3,0,0</sub> |  | 0.7 | 0.3 | 0.6 | 9.5 |
| Alijah Martin | 88% | 7.7<br><sub>5,-,32,19,5</sub> | 2.7<br><sub>0,-,12,9,5</sub> |  | 1.0<br><sub>0,-,3,1,1</sub> |  | 0.5<br><sub>0,-,3,1,0</sub> |  | 0.2<br><sub>0,-,0,0,1</sub> |  | 0.3 | 0.1 | 0.5 | 4.2 |
| Malachi Smith | 52% | 7.4<br><sub>-,-,16,-,-</sub> | 2.4<br><sub>-,-,10,-,-</sub> |  | 1.1<br><sub>-,-,3,-,-</sub> |  | 0.9<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.3 |
| Kyle Anderson | 38% | 7.0<br><sub>-,-,10,-,-</sub> | 2.0<br><sub>-,-,2,-,-</sub> |  | 1.2<br><sub>-,-,3,-,-</sub> |  | 1.2<br><sub>-,-,3,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.3 |
| Nate Bittle | 48% | 6.1<br><sub>-,-,9,-,-</sub> | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.1 | 0.3 | 0.5 | 0.5 |
| Jaden Bradley | 38% | 5.8<br><sub>-,-,13,-,-</sub> | 2.2<br><sub>-,-,3,-,-</sub> |  | 0.9<br><sub>-,-,1,-,-</sub> |  | 0.8<br><sub>-,-,1,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.9 |
| Kevin McCullar Jr. | 16% | 5.5<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.2 |

</details>

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 33.1<br><sub>29,32,40,36,32</sub> | 17.3<br><sub>16,9,24,22,8</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 7.9<br><sub>10,3,14,8,14</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>4,1,1,2,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 2.2<br><sub>2,1,3,4,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.9 | 0.8 | 2.5 | 27.5 |
| Brandon Miller | 99% | 33.1<br><sub>32,35,29,32,36</sub> | 20.4<br><sub>24,12,18,11,25</sub> | 17.5 · –<br><sub>o 54% · u 46%</sub> | 4.8<br><sub>3,3,4,5,9</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>6,3,2,3,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.9<br><sub>2,2,2,3,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.7 | 2.7 | 28.1 |
| Moussa Diabate | 91% | 30.5<br><sub>30,31,31,36,30</sub> | 10.0<br><sub>7,10,19,15,11</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 9.8<br><sub>7,9,11,9,10</sub> | 10.5<br><sub>o 44% · u 56%</sub> | 2.4<br><sub>6,3,2,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.0 | 1.6 | 22.1 |
| Coby White | 99% | 28.6<br><sub>31,30,31,33,33</sub> | 19.2<br><sub>32,25,20,21,16</sub> | 21.5 · –<br><sub>o 44% · u 55%</sub> | 3.2<br><sub>2,3,2,5,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 4.3<br><sub>2,4,3,9,8</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>7,4,4,4,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.2 | 2.9 | 26.8 |
| Grayson Allen | 98% | 27.8<br><sub>26,27,35,34,27</sub> | 13.5<br><sub>11,10,13,15,10</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>3,9,4,2,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.8<br><sub>3,3,3,3,1</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 2.2<br><sub>3,2,2,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.3 | 1.9 | 19.6 |
| Dennis Schroder | 80% | 19.7<br><sub>-,-,16,15,21</sub> | 7.3<br><sub>-,-,8,1,12</sub> | 5.5 · –<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>-,-,2,0,1</sub> |  | 2.9<br><sub>-,-,1,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.6<br><sub>-,-,1,0,2</sub> |  | 0.6 | 0.1 | 1.8 | 12.3 |
| Grant Williams | 96% | 19.4<br><sub>23,23,19,19,19</sub> | 7.0<br><sub>9,13,0,11,2</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>4,4,4,0,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>0,1,1,0,4</sub> |  | 1.0<br><sub>1,3,0,3,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.5 | 0.4 | 0.9 | 11.4 |
| Christian Anderson | 98% | 15.7<br><sub>23,22,9,7,21</sub> | 6.3<br><sub>7,4,3,2,10</sub> |  | 1.7<br><sub>3,5,0,0,4</sub> |  | 2.1<br><sub>6,3,0,0,1</sub> |  | 0.9<br><sub>1,0,1,0,2</sub> |  | 0.4 | 0.2 | 1.1 | 10.1 |
| Ryan Kalkbrenner | 99% | 14.8<br><sub>18,16,11,13,13</sub> | 3.9<br><sub>6,4,0,2,2</sub> |  | 4.0<br><sub>5,4,2,5,2</sub> |  | 0.8<br><sub>3,2,2,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.9 | 0.7 | 8.7 |
| Sion James | 99% | 14.4<br><sub>17,13,13,15,8</sub> | 3.6<br><sub>1,6,4,3,0</sub> |  | 2.3<br><sub>2,6,2,4,1</sub> |  | 1.3<br><sub>0,1,0,0,1</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.4 | 0.1 | 0.6 | 7.2 |
| Royce O'Neale | 48% | 13.4<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 6.7 |
| Tidjane Salaun | 58% | 7.9<br><sub>11,11,5,-,-</sub> | 2.8<br><sub>2,6,2,-,-</sub> |  | 1.9<br><sub>6,1,2,-,-</sub> |  | 0.3<br><sub>0,1,0,-,-</sub> |  | 0.2<br><sub>0,1,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.9 |

</details>


### BKN @ DET
Out: Cade Cunningham (DET), Jalen Duren (DET), Javonte Green (DET), Taurean Prince (DET), Paul Reed (DET), Grant Nelson (BKN), Nolan Traore (BKN), Moritz Wagner (BKN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Huerter AST over 3.5 (4+) | BKN @ DET | draftkings | 2.28 | 2.26 | 1.80 | 55.6% | 41.1% | 44.3% | +1.1% | +26.7% | 0.2% |

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 33.6<br><sub>35,35,37,31,42</sub> | 20.3<br><sub>28,20,18,24,32</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 6.2<br><sub>6,6,5,8,6</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 4.2<br><sub>3,4,7,4,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>3,4,0,2,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.3 | 3.5 | 30.7 |
| Trey Murphy III | 99% | 29.7<br><sub>35,-,35,30,34</sub> | 15.3<br><sub>30,-,21,12,22</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>5,-,6,2,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>3,-,3,2,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>4,-,3,1,5</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.4 | 0.4 | 1.7 | 22.4 |
| Mikel Brown Jr. | 99% | 26.6<br><sub>26,31,29,29,34</sub> | 12.8<br><sub>9,9,24,12,29</sub> | 15.5 · –<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>0,2,6,1,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>5,6,3,3,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>1,1,5,2,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.7 | 0.2 | 2.4 | 18.6 |
| Day'Ron Sharpe | 99% | 26.4<br><sub>29,28,28,28,34</sub> | 9.6<br><sub>19,15,8,4,2</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 8.6<br><sub>12,6,3,9,13</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>5,0,8,5,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.3<br><sub>1,0,0,0,0</sub> |  | 1.3 | 1.0 | 2.1 | 21.8 |
| Danny Wolf | 96% | 24.9<br><sub>24,25,27,26,33</sub> | 9.5<br><sub>3,3,11,22,21</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 5.9<br><sub>2,6,11,10,12</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>1,2,1,4,5</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.4<br><sub>1,1,2,6,6</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.5 | 0.6 | 1.6 | 17.6 |
| Noah Clowney | 99% | 24.3<br><sub>24,21,27,27,31</sub> | 8.9<br><sub>8,15,12,9,9</sub> |  | 4.0<br><sub>4,2,6,4,3</sub> |  | 1.3<br><sub>2,2,2,1,1</sub> |  | 1.3<br><sub>2,4,2,0,2</sub> |  | 0.6 | 0.5 | 1.2 | 14.2 |
| Jordan Poole | 96% | 20.7<br><sub>24,19,19,21,17</sub> | 10.9<br><sub>23,10,6,13,8</sub> |  | 1.7<br><sub>1,2,0,1,3</sub> |  | 2.6<br><sub>0,3,2,3,3</sub> |  | 1.5<br><sub>3,2,1,3,1</sub> |  | 0.8 | 0.3 | 1.6 | 15.3 |
| Egor Demin | 99% | 19.5<br><sub>22,20,18,20,17</sub> | 8.1<br><sub>16,9,3,6,5</sub> |  | 2.2<br><sub>2,2,1,3,0</sub> |  | 2.4<br><sub>3,3,6,3,2</sub> |  | 1.2<br><sub>4,1,1,0,0</sub> |  | 0.7 | 0.2 | 1.8 | 12.6 |
| Keon Ellis | 98% | 17.6<br><sub>24,21,24,18,16</sub> | 4.4<br><sub>6,4,8,9,0</sub> |  | 1.8<br><sub>4,1,4,0,4</sub> |  | 1.1<br><sub>4,1,2,0,1</sub> |  | 0.6<br><sub>1,1,2,1,0</sub> |  | 0.8 | 0.4 | 0.6 | 7.3 |
| Chaney Johnson | 52% | 8.4<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 4.4 |
| Ben Saraf | 48% | 8.1<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 1.0 | 5.1 |
| Josh Minott | 48% | 7.8<br><sub>-,-,-,5,-</sub> | 3.6<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 0.4<br><sub>-,-,-,1,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.4 |
| Drake Powell | 52% | 7.7<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.3 |
| Tyler Bilodeau | 67% | 6.5<br><sub>-,-,-,5,1</sub> | 2.2<br><sub>-,-,-,3,0</sub> |  | 1.2<br><sub>-,-,-,2,0</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,1,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |
| Joshua Jefferson | 52% | 6.2<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 1.0 |

</details>

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 33.1<br><sub>34,33,35,37,28</sub> | 16.1<br><sub>9,4,24,22,20</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>4,4,3,2,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 5.6<br><sub>4,2,4,3,6</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>1,0,2,4,4</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.2 | 2.5 | 25.5 |
| Ausar Thompson | 99% | 31.2<br><sub>36,29,33,35,29</sub> | 12.5<br><sub>11,10,11,18,12</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 8.0<br><sub>7,3,4,13,11</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 6.1<br><sub>7,6,6,10,7</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 2.0 | 1.3 | 2.1 | 26.6 |
| Kevin Huerter | 99% | 30.7<br><sub>27,-,26,31,31</sub> | 12.8<br><sub>12,-,6,9,9</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>2,-,8,4,7</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>3,-,5,3,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>2,-,0,1,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.6 | 1.8 | 20.8 |
| Duncan Robinson | 99% | 30.0<br><sub>-,21,27,30,30</sub> | 15.8<br><sub>-,6,12,10,15</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>-,2,1,1,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>-,2,1,3,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.9<br><sub>-,2,1,1,3</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.3 | 1.3 | 21.0 |
| Isaiah Joe | 98% | 29.7<br><sub>33,31,36,32,31</sub> | 16.4<br><sub>23,18,15,21,12</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>2,8,0,1,5</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.1<br><sub>4,10,1,0,8</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.1<br><sub>4,4,4,5,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.5 | 0.3 | 1.3 | 22.5 |
| John Collins | 99% | 27.2<br><sub>24,30,23,28,24</sub> | 14.1<br><sub>5,33,8,14,18</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 5.4<br><sub>3,4,3,3,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>1,1,1,0,1</sub> |  | 1.5<br><sub>0,6,0,2,4</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.8 | 1.6 | 20.7 |
| Ronald Holland II | 99% | 19.0<br><sub>20,22,13,14,19</sub> | 7.8<br><sub>16,3,6,6,8</sub> |  | 3.9<br><sub>3,2,3,3,1</sub> |  | 1.7<br><sub>0,6,2,1,2</sub> |  | 0.7<br><sub>2,0,0,0,0</sub> |  | 0.9 | 0.5 | 1.1 | 13.4 |
| Tolu Smith | 63% | 15.5<br><sub>7,18,-,4,24</sub> | 6.3<br><sub>0,10,-,1,11</sub> |  | 5.2<br><sub>3,8,-,1,10</sub> |  | 0.8<br><sub>0,1,-,0,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.5 | 0.9 | 0.9 | 12.3 |
| Elijah Harkless | 64% | 14.4<br><sub>12,16,14,13,-</sub> | 5.1<br><sub>0,3,6,0,-</sub> |  | 1.8<br><sub>2,3,1,1,-</sub> |  | 3.5<br><sub>5,6,2,2,-</sub> |  | 0.5<br><sub>0,1,1,0,-</sub> |  | 0.7 | 0.2 | 1.2 | 10.4 |
| Ebuka Okorie | 58% | 14.2<br><sub>-,-,-,-,20</sub> | 6.0<br><sub>-,-,-,-,5</sub> |  | 1.6<br><sub>-,-,-,-,1</sub> |  | 1.8<br><sub>-,-,-,-,2</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.1 | 1.1 | 9.3 |
| Chaz Lanier | 67% | 12.5<br><sub>-,20,-,2,4</sub> | 4.6<br><sub>-,11,-,0,0</sub> |  | 1.1<br><sub>-,0,-,0,1</sub> |  | 0.7<br><sub>-,1,-,0,0</sub> |  | 0.7<br><sub>-,3,-,0,0</sub> |  | 0.3 | 0.0 | 0.2 | 6.4 |
| Ugonna Onyenso | 2% | 8.7 | 3.9 |  | 1.5 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 6.2 |
| Isaac Jones | 25% | 6.1<br><sub>-,-,-,-,-</sub> | 7.4<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.3 | 9.4 |

</details>


### PHI @ ORL
Out: Paolo Banchero (ORL), Jonathan Isaac (ORL), Noah Penda (ORL), Franz Wagner (ORL), Jaylen Brown (PHI), Ariel Hukporti (PHI), Dean Wade (PHI)

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 96% | 36.3<br><sub>38,33,40,33,34</sub> | 23.4<br><sub>29,26,15,19,29</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>2,11,4,4,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 5.0<br><sub>4,7,4,4,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>2,1,0,0,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4 | 0.5 | 2.3 | 31.9 |
| VJ Edgecombe | 99% | 35.3<br><sub>34,32,36,30,38</sub> | 13.4<br><sub>11,26,15,7,9</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>6,3,6,3,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>6,4,6,3,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.7<br><sub>1,5,2,1,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.5 | 0.5 | 1.5 | 23.1 |
| LeBron James | 99% | 34.3<br><sub>38,-,36,32,33</sub> | 18.6<br><sub>20,-,28,12,16</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>7,-,4,8,4</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>7,-,4,4,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>2,-,5,1,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.6 | 2.7 | 30.8 |
| Joel Embiid | 99% | 33.5<br><sub>35,-,35,27,35</sub> | 22.4<br><sub>14,-,24,14,14</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 8.5<br><sub>11,-,7,8,11</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>9,-,9,2,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 0.9<br><sub>0,-,2,0,0</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 1.0 | 1.2 | 3.1 | 35.6 |
| Kentavious Caldwell-Pope | 99% | 26.0<br><sub>21,34,24,25,30</sub> | 6.3<br><sub>8,6,4,3,11</sub> | 6.5 · –<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>4,4,0,1,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.5<br><sub>0,0,0,1,2</sub> |  | 0.9<br><sub>1,2,1,1,3</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.9 | 0.3 | 0.8 | 10.3 |
| Anfernee Simons | 99% | 23.5<br><sub>20,23,20,28,24</sub> | 9.7<br><sub>0,13,0,6,9</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>1,0,0,3,2</sub> |  | 1.4<br><sub>1,1,2,1,0</sub> |  | 1.7<br><sub>0,3,0,0,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.5 | 0.1 | 0.8 | 12.9 |
| Dominick Barlow | 74% | 17.8<br><sub>30,-,25,23,14</sub> | 6.0<br><sub>16,-,8,12,6</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>9,-,5,5,2</sub> | 5.5<br><sub>o 39% · u 61%</sub> | 0.8<br><sub>1,-,0,2,1</sub> |  | 0.1<br><sub>0,-,0,0,0</sub> |  | 0.6 | 0.8 | 0.6 | 10.6 |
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
| Desmond Bane | 99% | 36.0<br><sub>34,36,35,34,36</sub> | 22.2<br><sub>27,22,20,19,20</sub> | 19.5 · –<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>6,2,3,2,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 3.8<br><sub>2,2,3,2,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.5<br><sub>4,7,3,5,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.5 | 2.4 | 30.4 |
| Wendell Carter Jr. | 99% | 33.4<br><sub>38,35,27,31,31</sub> | 13.2<br><sub>11,7,13,18,6</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 9.0<br><sub>10,9,7,11,10</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>2,2,2,0,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9<br><sub>0,0,1,0,0</sub> | 0.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.9 | 1.6 | 24.6 |
| Tristan da Silva | 97% | 31.9<br><sub>29,31,30,28,32</sub> | 14.8<br><sub>9,23,14,5,15</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>4,8,3,1,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>2,1,1,0,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>3,7,4,1,5</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.3 | 1.2 | 20.9 |
| Anthony Black | 99% | 31.4<br><sub>19,32,30,25,30</sub> | 15.1<br><sub>7,11,8,5,10</sub> | 12.5 · –<br><sub>o 54% · u 46%</sub> | 4.8<br><sub>2,8,8,4,8</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 5.0<br><sub>5,8,3,6,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>0,0,0,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.3 | 0.7 | 2.6 | 24.9 |
| Jalen Suggs | 99% | 28.8<br><sub>33,23,27,21,27</sub> | 13.9<br><sub>11,4,13,3,22</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>8,3,5,6,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.9<br><sub>6,4,1,3,4</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>3,1,1,1,5</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.4 | 0.6 | 2.9 | 23.4 |
| Goga Bitadze | 98% | 24.2<br><sub>25,18,29,26,28</sub> | 7.3<br><sub>4,5,8,6,6</sub> | 8.5 · –<br><sub>o 43% · u 57%</sub> | 8.0<br><sub>9,1,9,9,11</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>2,0,1,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.6 | 1.2 | 17.1 |
| Kevin Porter Jr. | 80% | 19.6<br><sub>-,13,14,22,17</sub> | 11.2<br><sub>-,0,5,24,14</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>-,5,4,5,1</sub> |  | 3.9<br><sub>-,3,2,3,2</sub> |  | 0.6<br><sub>-,0,0,3,0</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 1.1 | 0.3 | 1.9 | 18.6 |
| Nikola Vucevic | 88% | 13.6<br><sub>19,15,8,10,11</sub> | 5.3<br><sub>3,6,0,0,0</sub> |  | 3.9<br><sub>5,1,2,3,5</sub> |  | 1.4<br><sub>1,0,0,0,1</sub> |  | 0.5<br><sub>1,0,0,0,0</sub> |  | 0.2 | 0.3 | 0.6 | 10.7 |
| Jamal Cain | 63% | 11.2<br><sub>-,-,1,-,2</sub> | 4.4<br><sub>-,-,0,-,0</sub> |  | 2.0<br><sub>-,-,0,-,0</sub> |  | 0.5<br><sub>-,-,0,-,0</sub> |  | 0.4<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.2 | 0.5 | 6.9 |
| Jevon Carter | 88% | 11.2<br><sub>6,-,1,6,6</sub> | 4.7<br><sub>5,-,0,0,3</sub> |  | 1.1<br><sub>1,-,0,0,0</sub> |  | 1.2<br><sub>2,-,0,0,1</sub> |  | 0.7<br><sub>1,-,0,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 7.0 |
| Jase Richardson | 58% | 10.2<br><sub>-,-,1,-,2</sub> | 4.0<br><sub>-,-,0,-,4</sub> |  | 1.1<br><sub>-,-,0,-,0</sub> |  | 1.1<br><sub>-,-,0,-,0</sub> |  | 0.3<br><sub>-,-,0,-,0</sub> |  | 0.4 | 0.1 | 0.5 | 6.2 |
| Alex Morales | 52% | 8.3<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.9 |
| Colin Castleton | 48% | 6.7<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.5 | 4.5 |

</details>


### WAS @ BOS
Out: Paul George (BOS), Payton Pritchard (BOS), Neemias Queta (BOS), Justin Champagnie (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 102.9–111.8 | WAS 26% | 3.81 / 1.36 | BOS -8.5 | 214.5 | BOS -10.5 covers 45%; o214.5 50% |
| Expected (weighted by chance each plays) | 103.3–111.8 | WAS 27% | 3.70 / 1.37 | BOS -8.5 | 215.5 | BOS -10.5 covers 45%; o214.5 51% |
| if Kyshawn George plays | 103.4–111.8 | WAS 27% | 3.65 / 1.38 | BOS -8.5 | 215.5 | BOS -10.5 covers 44%; o214.5 51% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kyshawn George (WAS) | Questionable | 55% | 34.4 | 15.6 | 5.2 | 4.3 | 2.3 | 0.9 | 0.9 | 2.5 | 25.1 | full tables below |

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa | 99% | 37.5<br><sub>33,35,35,35,35</sub> | 17.7<br><sub>17,25,22,16,12</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 8.2<br><sub>6,14,8,10,10</sub> | 6.5<br><sub>o 58% · u 42%</sub> | 3.3<br><sub>4,3,2,2,1</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.4<br><sub>2,1,2,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.8 | 0.5 | 2.8 | 29.2 |
| Anthony Davis | 99% | 37.3<br><sub>38,37,40,33,32</sub> | 24.1<br><sub>20,19,37,15,12</sub> | 20.5 · –<br><sub>o 52% · u 48%</sub> | 11.7<br><sub>10,14,16,14,11</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>7,4,4,7,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.6<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.5 | 2.7 | 39.3 |
| Trae Young | 99% | 35.4<br><sub>31,30,35,33,34</sub> | 17.5<br><sub>26,12,15,26,16</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>2,2,2,5,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 9.2<br><sub>7,10,12,12,4</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>5,3,2,5,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.2 | 2.8 | 29.5 |
| Alex Sarr | 99% | 27.9<br><sub>21,29,19,29,27</sub> | 10.6<br><sub>9,4,2,6,13</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 6.3<br><sub>5,6,5,5,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>0,2,2,2,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>1,1,0,0,1</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 0.6 | 1.2 | 1.4 | 19.0 |
| Bilal Coulibaly | 99% | 26.2<br><sub>26,19,24,23,22</sub> | 8.6<br><sub>0,0,7,5,7</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 3.9<br><sub>3,1,3,2,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>1,2,0,1,0</sub> |  | 1.0<br><sub>0,0,1,1,1</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.7 | 1.1 | 14.0 |
| Khris Middleton | 91% | 20.3<br><sub>16,3,12,16,21</sub> | 6.0<br><sub>6,0,3,5,2</sub> |  | 3.1<br><sub>1,1,2,3,6</sub> |  | 1.8<br><sub>0,1,0,2,3</sub> |  | 0.7<br><sub>2,0,1,0,0</sub> |  | 0.5 | 0.1 | 1.3 | 10.8 |
| Tre Johnson | 98% | 19.1<br><sub>15,24,15,20,15</sub> | 7.7<br><sub>6,22,0,11,10</sub> |  | 1.9<br><sub>1,1,1,1,1</sub> |  | 1.0<br><sub>0,1,0,0,1</sub> |  | 1.2<br><sub>1,6,0,3,2</sub> |  | 0.4 | 0.1 | 0.8 | 10.5 |
| Will Riley | 97% | 18.4<br><sub>16,21,22,15,20</sub> | 7.0<br><sub>2,7,10,5,6</sub> |  | 2.2<br><sub>2,2,2,2,1</sub> |  | 1.3<br><sub>0,2,2,1,0</sub> |  | 0.8<br><sub>0,1,1,1,2</sub> |  | 0.5 | 0.2 | 0.8 | 10.4 |
| Deandre Ayton | 64% | 13.3<br><sub>10,10,-,-,-</sub> | 3.8<br><sub>4,4,-,-,-</sub> |  | 3.8<br><sub>2,2,-,-,-</sub> |  | 0.5<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 8.2 |
| Bub Carrington | 43% | 13.3<br><sub>-,-,-,-,-</sub> | 4.2<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.7 | 7.4 |
| Anthony Gill | 35% | 9.9<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.5 |
| John Ukomadu | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.8 |
| Felix Okpara | 52% | 8.4<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 5.2 |
| Tre Mann | 48% | 7.9<br><sub>-,2,-,-,-</sub> | 2.7<br><sub>-,0,-,-,-</sub> |  | 1.0<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.6 |

</details>

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 36.0<br><sub>33,38,37,37,41</sub> | 32.6<br><sub>22,17,27,33,14</sub> |  | 9.3<br><sub>7,11,6,10,18</sub> |  | 7.2<br><sub>10,7,6,3,7</sub> |  | 3.6<br><sub>2,0,4,7,0</sub> |  | 1.2 | 0.6 | 3.3 | 49.1 |
| Derrick White | 96% | 33.1<br><sub>28,28,34,32,36</sub> | 17.9<br><sub>12,18,12,16,19</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>2,2,6,1,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 5.9<br><sub>8,4,8,5,2</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>2,4,2,2,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.8 | 1.6 | 28.1 |
| Baylor Scheierman | 99% | 29.6<br><sub>21,16,16,19,28</sub> | 11.1<br><sub>19,2,4,2,14</sub> |  | 6.5<br><sub>6,3,5,2,10</sub> |  | 2.9<br><sub>3,0,3,2,2</sub> |  | 1.7<br><sub>3,0,0,0,4</sub> |  | 1.2 | 0.2 | 1.3 | 20.4 |
| Mitchell Robinson | 99% | 27.1<br><sub>20,18,22,21,26</sub> | 8.6<br><sub>5,2,4,7,6</sub> |  | 11.2<br><sub>8,5,5,15,6</sub> |  | 1.2<br><sub>0,1,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.2 | 1.2 | 1.2 | 20.9 |
| Sam Hauser | 99% | 25.2<br><sub>14,19,15,13,13</sub> | 10.4<br><sub>6,9,2,3,2</sub> |  | 4.1<br><sub>3,1,2,2,3</sub> |  | 1.5<br><sub>2,1,0,1,0</sub> |  | 2.1<br><sub>2,3,0,1,0</sub> |  | 0.7 | 0.3 | 0.4 | 16.0 |
| Jordan Walsh | 88% | 22.6<br><sub>17,18,19,13,9</sub> | 8.0<br><sub>17,2,17,2,3</sub> |  | 4.7<br><sub>3,5,5,0,0</sub> |  | 1.0<br><sub>0,0,0,0,1</sub> |  | 1.0<br><sub>2,0,3,0,1</sub> |  | 0.9 | 0.5 | 0.5 | 13.7 |
| Hugo Gonzalez | 76% | 22.1<br><sub>30,10,7,12,-</sub> | 7.7<br><sub>6,3,0,11,-</sub> |  | 4.6<br><sub>7,1,0,1,-</sub> |  | 1.3<br><sub>4,2,0,0,-</sub> |  | 0.9<br><sub>1,1,0,2,-</sub> |  | 0.9 | 0.6 | 1.0 | 13.6 |
| Luka Garza | 64% | 19.3<br><sub>7,6,4,-,-</sub> | 9.2<br><sub>2,0,2,-,-</sub> |  | 4.5<br><sub>1,0,0,-,-</sub> |  | 1.5<br><sub>0,0,0,-,-</sub> |  | 1.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.5 | 0.8 | 15.2 |
| Ron Harper Jr. | 52% | 17.2<br><sub>11,-,1,-,-</sub> | 6.8<br><sub>2,-,0,-,-</sub> |  | 2.2<br><sub>0,-,0,-,-</sub> |  | 1.0<br><sub>0,-,0,-,-</sub> |  | 0.9<br><sub>0,-,0,-,-</sub> |  | 0.6 | 0.3 | 0.5 | 10.0 |
| Mike Conley | 48% | 16.5<br><sub>11,5,-,-,-</sub> | 6.4<br><sub>5,3,-,-,-</sub> |  | 2.0<br><sub>0,1,-,-,-</sub> |  | 2.8<br><sub>5,1,-,-,-</sub> |  | 1.0<br><sub>1,1,-,-,-</sub> |  | 0.9 | 0.2 | 0.7 | 11.2 |
| Chris Cenac Jr. | 38% | 16.3<br><sub>-,-,-,-,-</sub> | 6.2<br><sub>-,-,-,-,-</sub> |  | 4.6<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.9 | 11.7 |
| Devin Carter | 52% | 16.0<br><sub>-,-,-,-,-</sub> | 7.0<br><sub>-,-,-,-,-</sub> |  | 3.0<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.2 | 1.0 | 12.1 |
| Dillon Mitchell | 35% | 11.9<br><sub>-,-,-,-,-</sub> | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.4 | 0.4 | 1.4 |
| Amari Williams | 23% | 10.9<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 3.3<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.7 | 0.7 | 7.1 |

</details>

<details><summary>if Kyshawn George plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 99% | 36.0<br><sub>33,38,37,37,41</sub> | 32.6<br><sub>22,17,27,33,14</sub> |  | 9.2<br><sub>7,11,6,10,18</sub> |  | 7.2<br><sub>10,7,6,3,7</sub> |  | 3.6<br><sub>2,0,4,7,0</sub> |  | 1.2 | 0.6 | 3.3 | 49.0 |
| Derrick White (BOS) | 96% | 33.1<br><sub>28,28,34,32,36</sub> | 17.9<br><sub>12,18,12,16,19</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>2,2,6,1,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 5.9<br><sub>8,4,8,5,2</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>2,4,2,2,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.8 | 1.7 | 28.0 |
| Baylor Scheierman (BOS) | 99% | 29.6<br><sub>21,16,16,19,28</sub> | 11.1<br><sub>19,2,4,2,14</sub> |  | 6.5<br><sub>6,3,5,2,10</sub> |  | 2.9<br><sub>3,0,3,2,2</sub> |  | 1.7<br><sub>3,0,0,0,4</sub> |  | 1.2 | 0.2 | 1.3 | 20.4 |
| Mitchell Robinson (BOS) | 99% | 27.1<br><sub>20,18,22,21,26</sub> | 8.6<br><sub>5,2,4,7,6</sub> |  | 11.1<br><sub>8,5,5,15,6</sub> |  | 1.2<br><sub>0,1,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.2 | 1.2 | 1.2 | 20.9 |
| Sam Hauser (BOS) | 99% | 25.2<br><sub>14,19,15,13,13</sub> | 10.4<br><sub>6,9,2,3,2</sub> |  | 4.1<br><sub>3,1,2,2,3</sub> |  | 1.5<br><sub>2,1,0,1,0</sub> |  | 2.1<br><sub>2,3,0,1,0</sub> |  | 0.7 | 0.3 | 0.3 | 16.0 |
| Jordan Walsh (BOS) | 88% | 22.6<br><sub>17,18,19,13,9</sub> | 8.0<br><sub>17,2,17,2,3</sub> |  | 4.7<br><sub>3,5,5,0,0</sub> |  | 1.0<br><sub>0,0,0,0,1</sub> |  | 1.0<br><sub>2,0,3,0,1</sub> |  | 0.9 | 0.4 | 0.5 | 13.7 |
| Hugo Gonzalez (BOS) | 76% | 22.1<br><sub>30,10,7,12,-</sub> | 7.6<br><sub>6,3,0,11,-</sub> |  | 4.6<br><sub>7,1,0,1,-</sub> |  | 1.3<br><sub>4,2,0,0,-</sub> |  | 0.9<br><sub>1,1,0,2,-</sub> |  | 0.8 | 0.6 | 1.0 | 13.5 |
| Luka Garza (BOS) | 64% | 19.3<br><sub>7,6,4,-,-</sub> | 9.1<br><sub>2,0,2,-,-</sub> |  | 4.5<br><sub>1,0,0,-,-</sub> |  | 1.5<br><sub>0,0,0,-,-</sub> |  | 1.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.5 | 0.9 | 15.1 |
| Ron Harper Jr. (BOS) | 52% | 17.2<br><sub>11,-,1,-,-</sub> | 6.9<br><sub>2,-,0,-,-</sub> |  | 2.2<br><sub>0,-,0,-,-</sub> |  | 1.0<br><sub>0,-,0,-,-</sub> |  | 0.9<br><sub>0,-,0,-,-</sub> |  | 0.6 | 0.3 | 0.5 | 10.0 |
| Mike Conley (BOS) | 48% | 16.5<br><sub>11,5,-,-,-</sub> | 6.4<br><sub>5,3,-,-,-</sub> |  | 2.0<br><sub>0,1,-,-,-</sub> |  | 2.8<br><sub>5,1,-,-,-</sub> |  | 1.0<br><sub>1,1,-,-,-</sub> |  | 0.9 | 0.2 | 0.7 | 11.2 |
| Chris Cenac Jr. (BOS) | 38% | 16.3<br><sub>-,-,-,-,-</sub> | 6.2<br><sub>-,-,-,-,-</sub> |  | 4.6<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.9 | 11.7 |
| Devin Carter (BOS) | 52% | 16.0<br><sub>-,-,-,-,-</sub> | 7.0<br><sub>-,-,-,-,-</sub> |  | 3.0<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.3 | 1.1 | 12.1 |
| Dillon Mitchell (BOS) | 35% | 11.9<br><sub>-,-,-,-,-</sub> | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.4 | 0.4 | 1.4 |
| Amari Williams (BOS) | 23% | 10.9<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 3.3<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.7 | 0.7 | 7.2 |
| Anthony Davis (WAS) | 99% | 36.1<br><sub>38,37,40,33,32</sub> | 21.9<br><sub>20,19,37,15,12</sub> | 20.5 · –<br><sub>o 52% · u 48%</sub> | 11.5<br><sub>10,14,16,14,11</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>7,4,4,7,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.6<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.5 | 2.4 | 36.6 |
| AJ Dybantsa (WAS) | 99% | 35.9<br><sub>33,35,35,35,35</sub> | 16.3<br><sub>17,25,22,16,12</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 8.1<br><sub>6,14,8,10,10</sub> | 6.5<br><sub>o 58% · u 42%</sub> | 3.1<br><sub>4,3,2,2,1</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.3<br><sub>2,1,2,0,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.8 | 0.5 | 2.6 | 27.5 |
| Kyshawn George (WAS) | 100% | 34.4<br><sub>33,30,38,36,33</sub> | 15.6<br><sub>13,28,19,17,12</sub> | 15.5 · – | 5.2<br><sub>4,6,3,8,7</sub> | 4.5 | 4.3<br><sub>5,7,5,2,5</sub> | 3.5 | 2.3<br><sub>1,5,4,3,2</sub> | 2.5 | 0.9 | 0.9 | 2.5 | 25.1 |
| Trae Young (WAS) | 99% | 34.3<br><sub>31,30,35,33,34</sub> | 16.4<br><sub>26,12,15,26,16</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>2,2,2,5,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 9.0<br><sub>7,10,12,12,4</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>5,3,2,5,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.2 | 2.6 | 28.0 |
| Alex Sarr (WAS) | 99% | 25.8<br><sub>21,29,19,29,27</sub> | 9.5<br><sub>9,4,2,6,13</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 5.6<br><sub>5,6,5,5,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>0,2,2,2,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1<br><sub>1,1,0,0,1</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 0.6 | 1.1 | 1.2 | 16.9 |
| Bilal Coulibaly (WAS) | 99% | 22.2<br><sub>26,19,24,23,22</sub> | 6.9<br><sub>0,0,7,5,7</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>3,1,3,2,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>1,2,0,1,0</sub> |  | 0.8<br><sub>0,0,1,1,1</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.7 | 0.6 | 1.0 | 11.5 |
| Tre Johnson (WAS) | 98% | 16.1<br><sub>15,24,15,20,15</sub> | 6.2<br><sub>6,22,0,11,10</sub> |  | 1.6<br><sub>1,1,1,1,1</sub> |  | 0.8<br><sub>0,1,0,0,1</sub> |  | 0.9<br><sub>1,6,0,3,2</sub> |  | 0.4 | 0.1 | 0.7 | 8.5 |
| Khris Middleton (WAS) | 91% | 15.6<br><sub>16,3,12,16,21</sub> | 4.3<br><sub>6,0,3,5,2</sub> |  | 2.4<br><sub>1,1,2,3,6</sub> |  | 1.3<br><sub>0,1,0,2,3</sub> |  | 0.4<br><sub>2,0,1,0,0</sub> |  | 0.4 | 0.1 | 0.9 | 8.0 |
| Will Riley (WAS) | 97% | 15.1<br><sub>16,21,22,15,20</sub> | 5.6<br><sub>2,7,10,5,6</sub> |  | 1.8<br><sub>2,2,2,2,1</sub> |  | 1.0<br><sub>0,2,2,1,0</sub> |  | 0.6<br><sub>0,1,1,1,2</sub> |  | 0.4 | 0.1 | 0.7 | 8.4 |
| Bub Carrington (WAS) | 43% | 9.6<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.6 | 5.2 |
| Deandre Ayton (WAS) | 64% | 9.3<br><sub>10,10,-,-,-</sub> | 2.7<br><sub>4,4,-,-,-</sub> |  | 2.6<br><sub>2,2,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.7 |
| John Ukomadu (WAS) | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.8 |
| Anthony Gill (WAS) | 35% | 6.7<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |
| Felix Okpara (WAS) | 52% | 6.1<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 4.1 |
| Tre Mann (WAS) | 48% | 6.0<br><sub>-,2,-,-,-</sub> | 2.4<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.9 |

</details>


### MIA @ CHI
Out: Leonard Miller (CHI), Norman Powell (CHI), Caleb Wilson (CHI)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 122.4–117.1 | MIA 64% | 1.55 / 2.81 | CHI +5.5 | 239.5 | CHI +7.5 covers 56%; o235.5 58% |
| Expected (weighted by chance each plays) | 122.5–117.3 | MIA 64% | 1.55 / 2.82 | CHI +5.5 | 239.5 | CHI +7.5 covers 56%; o235.5 58% |
| if Pelle Larsson plays | 122.7–117.5 | MIA 64% | 1.56 / 2.79 | CHI +5.5 | 239.5 | CHI +7.5 covers 57%; o235.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Pelle Larsson (MIA) | Questionable | 55% | 24.9 | 10.0 | 3.2 | 2.8 | 0.8 | 1.0 | 0.2 | 1.4 | 16.0 | full tables below |

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell | 99% | 37.0<br><sub>37,37,34,24,38</sub> | 15.2<br><sub>16,16,11,7,15</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>2,2,2,3,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 8.5<br><sub>9,12,8,5,7</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>3,2,1,1,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.4 | 0.4 | 2.4 | 26.8 |
| Bam Adebayo | 99% | 35.5<br><sub>36,35,34,23,31</sub> | 21.2<br><sub>8,23,20,20,11</sub> | 18.5 · –<br><sub>o 53% · u 47%</sub> | 10.3<br><sub>10,13,1,11,14</sub> | 8.5<br><sub>o 57% · u 43%</sub> | 3.9<br><sub>5,9,1,6,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>0,2,1,3,0</sub> | 0.5<br><sub>o 68% · u 32%</sub> | 1.6 | 0.7 | 1.8 | 35.4 |
| Giannis Antetokounmpo | 88% | 34.5<br><sub>32,34,-,27,33</sub> | 30.2<br><sub>27,29,-,21,23</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 12.7<br><sub>9,13,-,4,16</sub> | 12.5<br><sub>o 48% · u 52%</sub> | 5.9<br><sub>5,3,-,7,7</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 0.5<br><sub>2,1,-,0,1</sub> | 0.5<br><sub>o 42% · u 58%</sub> | 1.2 | 1.1 | 3.2 | 48.8 |
| Klay Thompson | 97% | 26.1<br><sub>28,29,19,23,22</sub> | 13.7<br><sub>27,18,6,12,15</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>3,4,1,4,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.0<br><sub>1,1,4,5,0</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 2.6<br><sub>7,3,0,4,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.7 | 0.6 | 1.0 | 17.9 |
| Ryan Conwell | 98% | 24.9<br><sub>23,27,20,19,28</sub> | 9.7<br><sub>4,13,8,19,17</sub> |  | 2.9<br><sub>5,2,3,0,4</sub> |  | 1.6<br><sub>2,3,1,1,0</sub> |  | 1.6<br><sub>0,3,2,5,4</sub> |  | 0.9 | 0.2 | 1.0 | 14.1 |
| Andrew Wiggins | 99% | 23.5<br><sub>23,18,21,22,19</sub> | 9.6<br><sub>5,8,10,12,5</sub> |  | 3.1<br><sub>4,1,5,3,0</sub> |  | 1.7<br><sub>1,0,2,3,0</sub> |  | 1.2<br><sub>1,1,2,2,1</sub> |  | 0.9 | 0.7 | 0.9 | 14.3 |
| Bobby Portis | 99% | 17.3<br><sub>17,14,17,21,15</sub> | 8.0<br><sub>2,8,11,10,12</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 4.9<br><sub>5,8,6,5,7</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 0.9<br><sub>1,1,0,0,0</sub> |  | 1.0<br><sub>0,2,1,2,4</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.6 | 0.2 | 0.6 | 13.9 |
| Myron Gardner | 91% | 15.5<br><sub>10,15,15,3,27</sub> | 4.7<br><sub>2,10,6,0,0</sub> |  | 3.6<br><sub>2,0,4,0,7</sub> |  | 1.2<br><sub>0,0,0,0,3</sub> |  | 0.5<br><sub>0,2,0,0,0</sub> |  | 0.6 | 0.4 | 0.6 | 9.5 |
| Nikola Jovic | 76% | 14.6<br><sub>5,13,27,13,17</sub> | 5.2<br><sub>1,0,12,8,6</sub> |  | 2.7<br><sub>2,1,5,2,4</sub> |  | 1.8<br><sub>0,3,9,3,1</sub> |  | 0.6<br><sub>0,0,2,2,2</sub> |  | 0.5 | 0.3 | 0.7 | 9.8 |
| Dru Smith | 58% | 12.2<br><sub>-,-,3,23,10</sub> | 3.7<br><sub>-,-,0,6,0</sub> |  | 1.8<br><sub>-,-,0,4,1</sub> |  | 1.9<br><sub>-,-,0,6,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 1.2 | 0.2 | 0.6 | 7.3 |
| Tim Hardaway Jr. | 35% | 12.1<br><sub>-,-,-,-,-</sub> | 4.7<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 6.6 |
| Simone Fontecchio | 52% | 11.0<br><sub>-,-,17,8,-</sub> | 5.0<br><sub>-,-,10,6,-</sub> |  | 1.9<br><sub>-,-,3,0,-</sub> |  | 0.8<br><sub>-,-,1,1,-</sub> |  | 0.6<br><sub>-,-,2,2,-</sub> |  | 0.4 | 0.1 | 0.4 | 7.8 |
| Keshad Johnson | 52% | 7.1<br><sub>-,-,-,6,-</sub> | 3.2<br><sub>-,-,-,0,-</sub> |  | 1.7<br><sub>-,-,-,2,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.2 |
| Nick Richards | 48% | 6.4<br><sub>-,-,4,7,-</sub> | 2.6<br><sub>-,-,2,8,-</sub> |  | 2.4<br><sub>-,-,2,3,-</sub> |  | 0.2<br><sub>-,-,0,1,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.1 | 0.3 | 0.5 | 5.2 |
| Vladislav Goldin | 38% | 6.3<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.5 | 0.4 | 4.6 |
| Tre Donaldson | 48% | 5.6<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.8 | 2.9 |

</details>

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Josh Giddey | 99% | 29.2<br><sub>-,31,26,-,32</sub> | 14.5<br><sub>-,6,12,-,18</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 7.0<br><sub>-,4,7,-,8</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 9.3<br><sub>-,12,5,-,4</sub> | 8.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>-,0,2,-,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.8 | 0.5 | 2.9 | 30.8 |
| Matas Buzelis | 99% | 28.8<br><sub>35,32,30,21,26</sub> | 18.4<br><sub>22,26,16,8,10</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>7,5,4,4,2</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>0,3,3,3,5</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.3<br><sub>2,3,1,2,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.6 | 1.0 | 2.1 | 26.1 |
| Isaac Okoro | 99% | 26.0<br><sub>24,27,18,19,34</sub> | 8.9<br><sub>4,2,5,1,9</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>2,5,0,4,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>1,2,3,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9<br><sub>0,0,1,0,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.8 | 0.4 | 0.9 | 13.8 |
| Jalen Smith | 99% | 25.1<br><sub>30,31,26,18,24</sub> | 13.4<br><sub>9,26,13,2,14</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 7.8<br><sub>12,1,10,5,9</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>3,4,4,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>2,6,2,0,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.5 | 0.8 | 1.5 | 23.3 |
| Buddy Hield | 96% | 22.1<br><sub>32,17,30,16,22</sub> | 12.3<br><sub>19,6,17,11,10</sub> |  | 3.2<br><sub>6,1,8,1,5</sub> |  | 1.9<br><sub>8,0,1,0,1</sub> |  | 2.2<br><sub>5,2,5,3,1</sub> |  | 0.8 | 0.2 | 1.2 | 17.4 |
| Tre Jones | 99% | 21.6<br><sub>36,20,19,24,20</sub> | 13.7<br><sub>19,16,13,10,17</sub> |  | 2.8<br><sub>2,3,4,5,3</sub> |  | 4.7<br><sub>8,7,1,6,1</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.9 | 0.2 | 1.5 | 21.2 |
| Nic Claxton | 98% | 20.4<br><sub>18,17,17,18,24</sub> | 7.8<br><sub>7,4,4,11,5</sub> |  | 5.2<br><sub>2,3,5,3,6</sub> |  | 1.7<br><sub>1,3,0,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 1.1 | 14.6 |
| Patrick Williams | 96% | 17.3<br><sub>24,17,14,18,18</sub> | 6.4<br><sub>5,8,6,5,0</sub> |  | 2.6<br><sub>4,6,1,1,1</sub> |  | 1.3<br><sub>1,0,0,2,3</sub> |  | 0.8<br><sub>1,2,2,1,0</sub> |  | 0.6 | 0.3 | 1.0 | 10.4 |
| Jordan Hawkins | 88% | 13.0<br><sub>16,31,21,12,-</sub> | 6.4<br><sub>10,18,0,3,-</sub> |  | 1.6<br><sub>3,4,1,1,-</sub> |  | 0.9<br><sub>0,3,2,3,-</sub> |  | 0.8<br><sub>1,5,0,0,-</sub> |  | 0.3 | 0.2 | 0.6 | 8.9 |
| Noa Essengue | 98% | 12.2<br><sub>13,17,25,19,13</sub> | 5.5<br><sub>6,11,9,6,9</sub> |  | 2.8<br><sub>3,5,4,3,2</sub> |  | 0.6<br><sub>1,1,0,1,0</sub> |  | 0.5<br><sub>0,2,1,2,1</sub> |  | 0.5 | 0.2 | 0.7 | 8.9 |
| Zach Collins | 52% | 9.4<br><sub>-,-,3,12,-</sub> | 4.1<br><sub>-,-,5,7,-</sub> |  | 2.5<br><sub>-,-,1,1,-</sub> |  | 1.0<br><sub>-,-,1,0,-</sub> |  | 0.3<br><sub>-,-,1,1,-</sub> |  | 0.2 | 0.2 | 0.6 | 7.6 |
| Jaylin Sellers | 88% | 8.9<br><sub>-,-,-,26,-</sub> | 4.1<br><sub>-,-,-,13,-</sub> |  | 0.9<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,3,-</sub> |  | 0.5<br><sub>-,-,-,3,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.4 |
| Dailyn Swain | 63% | 7.3<br><sub>12,-,3,24,-</sub> | 3.0<br><sub>7,-,0,12,-</sub> |  | 1.0<br><sub>1,-,0,2,-</sub> |  | 0.9<br><sub>1,-,1,3,-</sub> |  | 0.2<br><sub>1,-,0,2,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.9 |
| Orlando Robinson | 25% | 7.0<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.5 | 5.7 |
| Tobe Awaka | 48% | 6.5<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.4 | 4.9 |
| Drew Peterson | 3% | 5.6 | 1.5 |  | 1.1 |  | 0.4 |  | 0.1 |  | 0.2 | 0.1 | 0.2 | 3.0 |

</details>

<details><summary>if Pelle Larsson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Josh Giddey (CHI) | 99% | 29.2<br><sub>-,31,26,-,32</sub> | 14.4<br><sub>-,6,12,-,18</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 7.0<br><sub>-,4,7,-,8</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 9.4<br><sub>-,12,5,-,4</sub> | 8.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>-,0,2,-,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.8 | 0.5 | 2.9 | 30.8 |
| Matas Buzelis (CHI) | 99% | 28.8<br><sub>35,32,30,21,26</sub> | 18.4<br><sub>22,26,16,8,10</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>7,5,4,4,2</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>0,3,3,3,5</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.3<br><sub>2,3,1,2,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.6 | 1.0 | 2.1 | 26.1 |
| Isaac Okoro (CHI) | 99% | 26.0<br><sub>24,27,18,19,34</sub> | 9.0<br><sub>4,2,5,1,9</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>2,5,0,4,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>1,2,3,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9<br><sub>0,0,1,0,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.8 | 0.4 | 0.9 | 13.9 |
| Jalen Smith (CHI) | 99% | 25.1<br><sub>30,31,26,18,24</sub> | 13.5<br><sub>9,26,13,2,14</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 7.8<br><sub>12,1,10,5,9</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>3,4,4,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>2,6,2,0,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.5 | 0.8 | 1.5 | 23.4 |
| Buddy Hield (CHI) | 96% | 22.0<br><sub>32,17,30,16,22</sub> | 12.3<br><sub>19,6,17,11,10</sub> |  | 3.2<br><sub>6,1,8,1,5</sub> |  | 1.9<br><sub>8,0,1,0,1</sub> |  | 2.2<br><sub>5,2,5,3,1</sub> |  | 0.8 | 0.2 | 1.2 | 17.4 |
| Tre Jones (CHI) | 99% | 21.5<br><sub>36,20,19,24,20</sub> | 13.7<br><sub>19,16,13,10,17</sub> |  | 2.8<br><sub>2,3,4,5,3</sub> |  | 4.7<br><sub>8,7,1,6,1</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.9 | 0.2 | 1.5 | 21.1 |
| Nic Claxton (CHI) | 98% | 20.5<br><sub>18,17,17,18,24</sub> | 7.9<br><sub>7,4,4,11,5</sub> |  | 5.2<br><sub>2,3,5,3,6</sub> |  | 1.6<br><sub>1,3,0,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 1.1 | 14.8 |
| Patrick Williams (CHI) | 96% | 17.3<br><sub>24,17,14,18,18</sub> | 6.4<br><sub>5,8,6,5,0</sub> |  | 2.7<br><sub>4,6,1,1,1</sub> |  | 1.3<br><sub>1,0,0,2,3</sub> |  | 0.8<br><sub>1,2,2,1,0</sub> |  | 0.6 | 0.3 | 1.0 | 10.4 |
| Jordan Hawkins (CHI) | 88% | 13.0<br><sub>16,31,21,12,-</sub> | 6.4<br><sub>10,18,0,3,-</sub> |  | 1.6<br><sub>3,4,1,1,-</sub> |  | 0.9<br><sub>0,3,2,3,-</sub> |  | 0.8<br><sub>1,5,0,0,-</sub> |  | 0.3 | 0.2 | 0.6 | 8.9 |
| Noa Essengue (CHI) | 98% | 12.1<br><sub>13,17,25,19,13</sub> | 5.5<br><sub>6,11,9,6,9</sub> |  | 2.8<br><sub>3,5,4,3,2</sub> |  | 0.6<br><sub>1,1,0,1,0</sub> |  | 0.5<br><sub>0,2,1,2,1</sub> |  | 0.5 | 0.2 | 0.7 | 8.9 |
| Zach Collins (CHI) | 52% | 9.3<br><sub>-,-,3,12,-</sub> | 4.1<br><sub>-,-,5,7,-</sub> |  | 2.5<br><sub>-,-,1,1,-</sub> |  | 0.9<br><sub>-,-,1,0,-</sub> |  | 0.3<br><sub>-,-,1,1,-</sub> |  | 0.2 | 0.2 | 0.6 | 7.5 |
| Jaylin Sellers (CHI) | 88% | 8.9<br><sub>-,-,-,26,-</sub> | 4.1<br><sub>-,-,-,13,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,3,-</sub> |  | 0.5<br><sub>-,-,-,3,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.3 |
| Dailyn Swain (CHI) | 63% | 7.2<br><sub>12,-,3,24,-</sub> | 3.0<br><sub>7,-,0,12,-</sub> |  | 1.0<br><sub>1,-,0,2,-</sub> |  | 0.9<br><sub>1,-,1,3,-</sub> |  | 0.2<br><sub>1,-,0,2,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.9 |
| Orlando Robinson (CHI) | 25% | 6.9<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.5 | 5.6 |
| Tobe Awaka (CHI) | 48% | 6.5<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.4 | 5.0 |
| Drew Peterson (CHI) | 3% | 5.4 | 1.5 |  | 1.1 |  | 0.4 |  | 0.1 |  | 0.2 | 0.1 | 0.2 | 3.0 |
| Davion Mitchell (MIA) | 99% | 35.1<br><sub>37,37,34,24,38</sub> | 14.5<br><sub>16,16,11,7,15</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>2,2,2,3,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 8.3<br><sub>9,12,8,5,7</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>3,2,1,1,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.3 | 0.3 | 2.3 | 25.7 |
| Bam Adebayo (MIA) | 99% | 34.1<br><sub>36,35,34,23,31</sub> | 20.1<br><sub>8,23,20,20,11</sub> | 18.5 · –<br><sub>o 53% · u 47%</sub> | 10.0<br><sub>10,13,1,11,14</sub> | 8.5<br><sub>o 57% · u 43%</sub> | 3.9<br><sub>5,9,1,6,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>0,2,1,3,0</sub> | 0.5<br><sub>o 68% · u 32%</sub> | 1.5 | 0.7 | 1.7 | 34.0 |
| Giannis Antetokounmpo (MIA) | 88% | 32.8<br><sub>32,34,-,27,33</sub> | 29.2<br><sub>27,29,-,21,23</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 12.6<br><sub>9,13,-,4,16</sub> | 12.5<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>5,3,-,7,7</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 0.5<br><sub>2,1,-,0,1</sub> | 0.5<br><sub>o 42% · u 58%</sub> | 1.1 | 1.0 | 3.2 | 47.5 |
| Pelle Larsson (MIA) | 100% | 24.9<br><sub>29,17,29,23,-</sub> | 10.0<br><sub>13,0,14,10,-</sub> | 10.5 · – | 3.2<br><sub>1,1,6,1,-</sub> | 2.5 | 2.8<br><sub>3,2,2,1,-</sub> | 2.5 | 0.8<br><sub>1,0,0,0,-</sub> | 0.5 | 1.0 | 0.2 | 1.4 | 16.0 |
| Klay Thompson (MIA) | 97% | 22.7<br><sub>28,29,19,23,22</sub> | 11.9<br><sub>27,18,6,12,15</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>3,4,1,4,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.8<br><sub>1,1,4,5,0</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 2.3<br><sub>7,3,0,4,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.6 | 0.5 | 0.9 | 15.7 |
| Ryan Conwell (MIA) | 98% | 20.9<br><sub>23,27,20,19,28</sub> | 8.3<br><sub>4,13,8,19,17</sub> |  | 2.5<br><sub>5,2,3,0,4</sub> |  | 1.4<br><sub>2,3,1,1,0</sub> |  | 1.4<br><sub>0,3,2,5,4</sub> |  | 0.8 | 0.2 | 0.9 | 12.2 |
| Andrew Wiggins (MIA) | 99% | 20.7<br><sub>23,18,21,22,19</sub> | 8.7<br><sub>5,8,10,12,5</sub> |  | 2.7<br><sub>4,1,5,3,0</sub> |  | 1.5<br><sub>1,0,2,3,0</sub> |  | 1.1<br><sub>1,1,2,2,1</sub> |  | 0.8 | 0.6 | 0.8 | 12.9 |
| Bobby Portis (MIA) | 99% | 15.1<br><sub>17,14,17,21,15</sub> | 7.2<br><sub>2,8,11,10,12</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>5,8,6,5,7</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 0.9<br><sub>1,1,0,0,0</sub> |  | 0.9<br><sub>0,2,1,2,4</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.5 | 0.2 | 0.6 | 12.6 |
| Nikola Jovic (MIA) | 76% | 13.4<br><sub>5,13,27,13,17</sub> | 5.3<br><sub>1,0,12,8,6</sub> |  | 2.6<br><sub>2,1,5,2,4</sub> |  | 1.8<br><sub>0,3,9,3,1</sub> |  | 0.6<br><sub>0,0,2,2,2</sub> |  | 0.5 | 0.3 | 0.6 | 9.7 |
| Myron Gardner (MIA) | 91% | 12.6<br><sub>10,15,15,3,27</sub> | 4.0<br><sub>2,10,6,0,0</sub> |  | 3.0<br><sub>2,0,4,0,7</sub> |  | 1.0<br><sub>0,0,0,0,3</sub> |  | 0.4<br><sub>0,2,0,0,0</sub> |  | 0.5 | 0.3 | 0.5 | 8.1 |
| Dru Smith (MIA) | 58% | 9.3<br><sub>-,-,3,23,10</sub> | 3.1<br><sub>-,-,0,6,0</sub> |  | 1.4<br><sub>-,-,0,4,1</sub> |  | 1.5<br><sub>-,-,0,6,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.9 | 0.2 | 0.5 | 6.0 |
| Simone Fontecchio (MIA) | 52% | 8.2<br><sub>-,-,17,8,-</sub> | 4.2<br><sub>-,-,10,6,-</sub> |  | 1.5<br><sub>-,-,3,0,-</sub> |  | 0.7<br><sub>-,-,1,1,-</sub> |  | 0.5<br><sub>-,-,2,2,-</sub> |  | 0.3 | 0.1 | 0.3 | 6.3 |
| Tim Hardaway Jr. (MIA) | 35% | 8.0<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.7 |
| Keshad Johnson (MIA) | 52% | 6.0<br><sub>-,-,-,6,-</sub> | 2.9<br><sub>-,-,-,0,-</sub> |  | 1.5<br><sub>-,-,-,2,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.7 |
| Nick Richards (MIA) | 48% | 5.7<br><sub>-,-,4,7,-</sub> | 2.5<br><sub>-,-,2,8,-</sub> |  | 2.2<br><sub>-,-,2,3,-</sub> |  | 0.3<br><sub>-,-,0,1,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.1 | 0.2 | 0.4 | 5.0 |
| Tre Donaldson (MIA) | 48% | 5.2<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.9 | 3.0 |
| Vladislav Goldin (MIA) | 38% | 5.2<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.4 | 4.0 |

</details>


### MIL @ DAL
Out: Sergio de Larrea (DAL), Dereck Lively II (DAL), Kasparas Jakucionis (MIL), Kam Jones (MIL), Myles Turner (MIL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.6–118.1 | MIL 30% | 3.35 / 1.43 | DAL -7.5 | 228.5 | DAL -7.5 covers 50%; o231.5 44% |
| Expected (weighted by chance each plays) | 111.0–118.9 | MIL 29% | 3.47 / 1.41 | DAL -7.5 | 229.5 | DAL -7.5 covers 51%; o231.5 47% |
| if Kyrie Irving plays | 110.6–118.8 | MIL 28% | 3.52 / 1.40 | DAL -8.5 | 229.5 | DAL -7.5 covers 52%; o231.5 46% |
| if Kyle Kuzma plays | 111.0–118.8 | MIL 29% | 3.40 / 1.42 | DAL -7.5 | 229.5 | DAL -7.5 covers 51%; o231.5 47% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kyrie Irving (DAL) | Doubtful | 20% | 32.0 | 20.7 | 4.1 | 5.2 | 2.8 | 1.2 | 0.5 | 1.8 | 30.0 | full tables below |
| Moussa Cisse (DAL) | Questionable | 55% | 6.6 | 2.2 | 2.5 | 0.2 | 0.0 | 0.3 | 0.5 | 0.3 | 5.0 | small |
| Jett Howard (DAL) | Questionable | 55% | 7.0 | 3.3 | 0.8 | 0.5 | 0.3 | 0.1 | 0.1 | 0.3 | 4.6 | small |
| Kyle Kuzma (MIL) | Questionable | 55% | 26.5 | 12.9 | 4.6 | 2.5 | 1.5 | 0.6 | 0.5 | 1.7 | 20.0 | full tables below |

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 99% | 34.6<br><sub>32,35,30,38,32</sub> | 22.7<br><sub>19,19,20,25,17</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>3,5,4,5,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.5<br><sub>6,7,3,7,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>2,3,4,5,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.3 | 3.0 | 33.0 |
| Jaime Jaquez Jr. | 99% | 29.9<br><sub>-,21,25,32,31</sub> | 16.2<br><sub>-,4,19,20,22</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 5.2<br><sub>-,3,8,7,0</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>-,3,3,5,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>-,0,1,2,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.3 | 2.0 | 25.5 |
| Kel'el Ware | 99% | 27.7<br><sub>29,30,32,28,27</sub> | 12.4<br><sub>20,18,8,9,13</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 9.7<br><sub>11,13,9,10,9</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>5,2,1,1,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.0<br><sub>2,0,0,3,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 1.6 | 1.5 | 23.8 |
| Ryan Rollins | 99% | 27.2<br><sub>34,33,29,17,20</sub> | 13.7<br><sub>21,13,12,4,5</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>7,0,5,1,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.9<br><sub>8,6,5,2,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>5,3,2,0,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.4 | 2.5 | 22.7 |
| Brayden Burries | 99% | 25.9<br><sub>15,19,22,26,25</sub> | 12.4<br><sub>7,10,7,13,14</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>5,9,3,8,1</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>3,1,5,2,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>0,1,1,1,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.0 | 0.2 | 1.7 | 21.7 |
| Pete Nance | 98% | 24.3<br><sub>19,18,13,22,29</sub> | 7.6<br><sub>7,8,5,10,12</sub> |  | 4.0<br><sub>5,5,2,3,3</sub> |  | 1.9<br><sub>3,2,0,1,3</sub> |  | 1.2<br><sub>1,2,1,2,4</sub> |  | 0.6 | 0.5 | 0.9 | 13.5 |
| Nate Ament | 98% | 20.9<br><sub>16,10,16,25,23</sub> | 7.0<br><sub>0,0,2,19,4</sub> |  | 3.8<br><sub>2,1,0,5,4</sub> |  | 1.0<br><sub>1,0,1,2,0</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.4 | 1.1 | 11.8 |
| Ousmane Dieng | 86% | 19.0<br><sub>31,23,26,11,17</sub> | 7.3<br><sub>17,7,9,4,2</sub> |  | 3.2<br><sub>7,3,6,1,1</sub> |  | 3.0<br><sub>7,4,6,1,5</sub> |  | 0.9<br><sub>3,1,1,1,0</sub> |  | 0.5 | 0.2 | 1.1 | 13.6 |
| AJ Green | 91% | 16.6<br><sub>23,20,17,15,15</sub> | 6.5<br><sub>17,12,13,5,6</sub> |  | 1.7<br><sub>3,4,2,1,1</sub> |  | 1.3<br><sub>2,2,1,1,2</sub> |  | 1.2<br><sub>5,4,4,1,2</sub> |  | 0.3 | 0.1 | 0.6 | 9.5 |
| Cormac Ryan | 58% | 14.0<br><sub>-,-,-,-,5</sub> | 6.0<br><sub>-,-,-,-,6</sub> |  | 1.8<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> |  | 0.6 | 0.2 | 1.0 | 8.8 |
| Jericho Sims | 52% | 13.0<br><sub>-,-,7,-,12</sub> | 2.8<br><sub>-,-,1,-,2</sub> |  | 3.4<br><sub>-,-,1,-,6</sub> |  | 1.0<br><sub>-,-,0,-,1</sub> |  | 0.0<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.2 | 0.7 | 7.1 |
| Gary Trent Jr. | 40% | 12.4<br><sub>-,-,-,-,-</sub> | 5.4<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.0 | 0.5 | 6.9 |
| Caris LeVert | 63% | 11.3<br><sub>16,-,4,-,5</sub> | 3.8<br><sub>6,-,0,-,0</sub> |  | 1.5<br><sub>1,-,0,-,0</sub> |  | 1.2<br><sub>1,-,0,-,1</sub> |  | 0.3<br><sub>0,-,0,-,0</sub> |  | 0.5 | 0.3 | 0.6 | 6.5 |

</details>

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 36.3<br><sub>42,31,40,41,37</sub> | 28.6<br><sub>34,17,28,38,25</sub> | 28.5 · –<br><sub>o 47% · u 53%</sub> | 7.3<br><sub>7,7,8,7,8</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 7.3<br><sub>8,5,10,8,10</sub> | 8.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>1,2,1,2,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.8 | 1.1 | 3.1 | 43.1 |
| P.J. Washington | 99% | 32.6<br><sub>25,21,44,39,28</sub> | 16.0<br><sub>7,11,19,18,15</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 7.3<br><sub>6,7,8,8,5</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>1,2,0,2,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>1,1,4,4,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.9 | 1.4 | 25.1 |
| Daniel Gafford | 99% | 28.2<br><sub>21,18,33,33,31</sub> | 13.8<br><sub>8,2,5,32,22</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 8.3<br><sub>8,1,8,11,9</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>1,3,0,5,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.3<br><sub>0,0,0,3,2</sub> |  | 1.1 | 1.9 | 1.3 | 24.4 |
| Zaccharie Risacher | 99% | 23.5<br><sub>31,25,22,23,15</sub> | 9.2<br><sub>10,3,6,6,3</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>6,2,2,4,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.3<br><sub>1,1,0,2,1</sub> |  | 1.0<br><sub>1,1,0,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.7 | 1.0 | 15.2 |
| Caleb Martin | 98% | 21.2<br><sub>14,-,-,-,16</sub> | 7.0<br><sub>5,-,-,-,7</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>3,-,-,-,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>4,-,-,-,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.9<br><sub>1,-,-,-,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.3 | 0.7 | 13.0 |
| Naji Marshall | 98% | 20.9<br><sub>31,20,19,5,19</sub> | 10.9<br><sub>14,9,4,0,9</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>2,1,5,1,1</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 2.8<br><sub>5,0,2,0,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.8<br><sub>2,0,0,0,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.1 | 1.2 | 16.6 |
| Max Christie | 99% | 18.9<br><sub>20,22,16,17,14</sub> | 8.2<br><sub>16,17,7,3,3</sub> |  | 2.4<br><sub>3,4,0,2,1</sub> |  | 1.3<br><sub>2,1,0,0,1</sub> |  | 1.3<br><sub>2,5,1,1,1</sub> |  | 0.5 | 0.3 | 0.8 | 11.8 |
| Morez Johnson Jr. | 99% | 17.6<br><sub>26,23,15,14,18</sub> | 7.3<br><sub>4,8,10,4,9</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.9<br><sub>4,4,3,2,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>4,2,1,1,2</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.2 | 1.0 | 13.0 |
| Santi Aldama | 98% | 17.5<br><sub>12,22,2,32,21</sub> | 8.4<br><sub>6,17,0,5,10</sub> |  | 4.2<br><sub>3,4,0,11,3</sub> |  | 1.5<br><sub>2,0,0,3,1</sub> |  | 1.0<br><sub>0,1,0,1,2</sub> |  | 0.6 | 0.4 | 0.8 | 14.1 |
| Walter Clayton Jr. | 98% | 16.4<br><sub>18,18,12,5,4</sub> | 6.9<br><sub>9,2,2,0,8</sub> |  | 2.2<br><sub>0,2,2,0,0</sub> |  | 2.8<br><sub>3,4,1,1,0</sub> |  | 0.9<br><sub>1,0,0,0,2</sub> |  | 0.5 | 0.1 | 1.2 | 12.0 |
| Marcus Sasser | 48% | 12.1<br><sub>-,1,-,-,-</sub> | 4.8<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 1.6<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.5 | 0.1 | 0.6 | 7.5 |
| Tobi Lawal | 28% | 6.7<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.4 |

</details>

<details><summary>if Kyle Kuzma plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 36.3<br><sub>42,31,40,41,37</sub> | 28.7<br><sub>34,17,28,38,25</sub> | 28.5 · –<br><sub>o 47% · u 53%</sub> | 7.3<br><sub>7,7,8,7,8</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 7.3<br><sub>8,5,10,8,10</sub> | 8.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>1,2,1,2,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.8 | 1.1 | 3.1 | 43.3 |
| P.J. Washington (DAL) | 99% | 32.6<br><sub>25,21,44,39,28</sub> | 16.2<br><sub>7,11,19,18,15</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 7.2<br><sub>6,7,8,8,5</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>1,2,0,2,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>1,1,4,4,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.9 | 1.4 | 25.2 |
| Daniel Gafford (DAL) | 99% | 28.1<br><sub>21,18,33,33,31</sub> | 13.8<br><sub>8,2,5,32,22</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 8.3<br><sub>8,1,8,11,9</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>1,3,0,5,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.3<br><sub>0,0,0,3,2</sub> |  | 1.1 | 1.9 | 1.3 | 24.4 |
| Zaccharie Risacher (DAL) | 99% | 23.6<br><sub>31,25,22,23,15</sub> | 9.2<br><sub>10,3,6,6,3</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>6,2,2,4,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.3<br><sub>1,1,0,2,1</sub> |  | 1.0<br><sub>1,1,0,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.7 | 1.0 | 15.2 |
| Caleb Martin (DAL) | 98% | 21.2<br><sub>14,-,-,-,16</sub> | 7.0<br><sub>5,-,-,-,7</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>3,-,-,-,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>4,-,-,-,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.9<br><sub>1,-,-,-,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.3 | 0.8 | 13.1 |
| Naji Marshall (DAL) | 98% | 20.8<br><sub>31,20,19,5,19</sub> | 11.0<br><sub>14,9,4,0,9</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>2,1,5,1,1</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 2.8<br><sub>5,0,2,0,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.8<br><sub>2,0,0,0,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.1 | 1.2 | 16.6 |
| Max Christie (DAL) | 99% | 18.9<br><sub>20,22,16,17,14</sub> | 8.2<br><sub>16,17,7,3,3</sub> |  | 2.3<br><sub>3,4,0,2,1</sub> |  | 1.3<br><sub>2,1,0,0,1</sub> |  | 1.3<br><sub>2,5,1,1,1</sub> |  | 0.5 | 0.3 | 0.7 | 11.8 |
| Morez Johnson Jr. (DAL) | 99% | 17.6<br><sub>26,23,15,14,18</sub> | 7.3<br><sub>4,8,10,4,9</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.9<br><sub>4,4,3,2,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>4,2,1,1,2</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.2 | 1.0 | 13.1 |
| Santi Aldama (DAL) | 98% | 17.5<br><sub>12,22,2,32,21</sub> | 8.3<br><sub>6,17,0,5,10</sub> |  | 4.2<br><sub>3,4,0,11,3</sub> |  | 1.5<br><sub>2,0,0,3,1</sub> |  | 1.0<br><sub>0,1,0,1,2</sub> |  | 0.6 | 0.3 | 0.8 | 14.0 |
| Walter Clayton Jr. (DAL) | 98% | 16.5<br><sub>18,18,12,5,4</sub> | 6.9<br><sub>9,2,2,0,8</sub> |  | 2.3<br><sub>0,2,2,0,0</sub> |  | 2.8<br><sub>3,4,1,1,0</sub> |  | 0.9<br><sub>1,0,0,0,2</sub> |  | 0.6 | 0.1 | 1.2 | 12.0 |
| Marcus Sasser (DAL) | 48% | 12.0<br><sub>-,1,-,-,-</sub> | 4.7<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 1.6<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.5 | 0.1 | 0.6 | 7.4 |
| Tobi Lawal (DAL) | 28% | 6.6<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.4 |
| Tyler Herro (MIL) | 99% | 32.9<br><sub>32,35,30,38,32</sub> | 21.2<br><sub>19,19,20,25,17</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>3,5,4,5,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>6,7,3,7,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>2,3,4,5,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.3 | 2.8 | 31.0 |
| Jaime Jaquez Jr. (MIL) | 99% | 27.5<br><sub>-,21,25,32,31</sub> | 14.4<br><sub>-,4,19,20,22</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 4.7<br><sub>-,3,8,7,0</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>-,3,3,5,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>-,0,1,2,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.3 | 1.8 | 22.8 |
| Kyle Kuzma (MIL) | 100% | 26.5<br><sub>26,30,16,26,-</sub> | 12.9<br><sub>18,23,4,10,-</sub> | 11.5 · – | 4.6<br><sub>9,8,0,2,-</sub> | 3.5 | 2.5<br><sub>2,4,0,2,-</sub> | 2.5 | 1.5<br><sub>2,3,0,1,-</sub> | 1.5 | 0.6 | 0.5 | 1.7 | 20.0 |
| Ryan Rollins (MIL) | 99% | 24.8<br><sub>34,33,29,17,20</sub> | 11.9<br><sub>21,13,12,4,5</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>7,0,5,1,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.4<br><sub>8,6,5,2,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>5,3,2,0,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.4 | 2.2 | 20.1 |
| Kel'el Ware (MIL) | 99% | 24.8<br><sub>29,30,32,28,27</sub> | 11.1<br><sub>20,18,8,9,13</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 8.7<br><sub>11,13,9,10,9</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>5,2,1,1,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.9<br><sub>2,0,0,3,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.8 | 1.4 | 1.4 | 21.2 |
| Brayden Burries (MIL) | 99% | 23.4<br><sub>15,19,22,26,25</sub> | 11.3<br><sub>7,10,7,13,14</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 5.4<br><sub>5,9,3,8,1</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>3,1,5,2,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1<br><sub>0,1,1,1,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.9 | 0.2 | 1.5 | 19.6 |
| Pete Nance (MIL) | 98% | 19.8<br><sub>19,18,13,22,29</sub> | 6.3<br><sub>7,8,5,10,12</sub> |  | 3.2<br><sub>5,5,2,3,3</sub> |  | 1.5<br><sub>3,2,0,1,3</sub> |  | 0.9<br><sub>1,2,1,2,4</sub> |  | 0.4 | 0.4 | 0.7 | 11.0 |
| Nate Ament (MIL) | 98% | 17.6<br><sub>16,10,16,25,23</sub> | 6.1<br><sub>0,0,2,19,4</sub> |  | 3.2<br><sub>2,1,0,5,4</sub> |  | 0.8<br><sub>1,0,1,2,0</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 0.5 | 0.3 | 1.0 | 10.1 |
| Ousmane Dieng (MIL) | 86% | 16.4<br><sub>31,23,26,11,17</sub> | 6.1<br><sub>17,7,9,4,2</sub> |  | 2.8<br><sub>7,3,6,1,1</sub> |  | 2.6<br><sub>7,4,6,1,5</sub> |  | 0.7<br><sub>3,1,1,1,0</sub> |  | 0.4 | 0.2 | 1.0 | 11.4 |
| AJ Green (MIL) | 91% | 15.0<br><sub>23,20,17,15,15</sub> | 5.7<br><sub>17,12,13,5,6</sub> |  | 1.6<br><sub>3,4,2,1,1</sub> |  | 1.1<br><sub>2,2,1,1,2</sub> |  | 1.0<br><sub>5,4,4,1,2</sub> |  | 0.3 | 0.1 | 0.5 | 8.4 |
| Cormac Ryan (MIL) | 58% | 13.3<br><sub>-,-,-,-,5</sub> | 5.7<br><sub>-,-,-,-,6</sub> |  | 1.7<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.7<br><sub>-,-,-,-,2</sub> |  | 0.6 | 0.2 | 0.9 | 8.5 |
| Jericho Sims (MIL) | 52% | 11.8<br><sub>-,-,7,-,12</sub> | 2.5<br><sub>-,-,1,-,2</sub> |  | 3.0<br><sub>-,-,1,-,6</sub> |  | 0.9<br><sub>-,-,0,-,1</sub> |  | 0.0<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.2 | 0.7 | 6.4 |
| Gary Trent Jr. (MIL) | 40% | 8.8<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.0 | 0.3 | 4.9 |
| Caris LeVert (MIL) | 63% | 8.2<br><sub>16,-,4,-,5</sub> | 2.6<br><sub>6,-,0,-,0</sub> |  | 1.1<br><sub>1,-,0,-,0</sub> |  | 0.9<br><sub>1,-,0,-,1</sub> |  | 0.1<br><sub>0,-,0,-,0</sub> |  | 0.3 | 0.2 | 0.5 | 4.6 |

</details>

<details><summary>if Kyrie Irving plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 99% | 34.1<br><sub>42,31,40,41,37</sub> | 25.7<br><sub>34,17,28,38,25</sub> | 28.5 · –<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>7,7,8,7,8</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 6.9<br><sub>8,5,10,8,10</sub> | 8.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>1,2,1,2,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.7 | 1.0 | 2.8 | 39.6 |
| Kyrie Irving (DAL) | 100% | 32.0<br><sub>-,29,37,30,35</sub> | 20.7<br><sub>-,15,15,16,18</sub> |  | 4.1<br><sub>-,2,5,4,4</sub> |  | 5.2<br><sub>-,4,6,8,6</sub> |  | 2.8<br><sub>-,1,0,2,0</sub> |  | 1.2 | 0.5 | 1.8 | 30.0 |
| P.J. Washington (DAL) | 99% | 29.8<br><sub>25,21,44,39,28</sub> | 14.2<br><sub>7,11,19,18,15</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 6.6<br><sub>6,7,8,8,5</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>1,2,0,2,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>1,1,4,4,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.8 | 1.4 | 22.4 |
| Daniel Gafford (DAL) | 99% | 25.5<br><sub>21,18,33,33,31</sub> | 12.3<br><sub>8,2,5,32,22</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>8,1,8,11,9</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>1,3,0,5,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.2<br><sub>0,0,0,3,2</sub> |  | 1.0 | 1.7 | 1.2 | 22.0 |
| Zaccharie Risacher (DAL) | 99% | 20.1<br><sub>31,25,22,23,15</sub> | 7.8<br><sub>10,3,6,6,3</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>6,2,2,4,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.1<br><sub>1,1,0,2,1</sub> |  | 0.8<br><sub>1,1,0,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.6 | 0.8 | 12.9 |
| Naji Marshall (DAL) | 98% | 19.0<br><sub>31,20,19,5,19</sub> | 9.5<br><sub>14,9,4,0,9</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>2,1,5,1,1</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 2.6<br><sub>5,0,2,0,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.7<br><sub>2,0,0,0,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.1 | 1.1 | 14.7 |
| Caleb Martin (DAL) | 98% | 18.7<br><sub>14,-,-,-,16</sub> | 6.2<br><sub>5,-,-,-,7</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>3,-,-,-,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>4,-,-,-,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.8<br><sub>1,-,-,-,1</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.3 | 0.7 | 11.6 |
| Santi Aldama (DAL) | 98% | 15.5<br><sub>12,22,2,32,21</sub> | 7.2<br><sub>6,17,0,5,10</sub> |  | 3.8<br><sub>3,4,0,11,3</sub> |  | 1.4<br><sub>2,0,0,3,1</sub> |  | 0.8<br><sub>0,1,0,1,2</sub> |  | 0.5 | 0.3 | 0.7 | 12.3 |
| Max Christie (DAL) | 99% | 15.3<br><sub>20,22,16,17,14</sub> | 6.3<br><sub>16,17,7,3,3</sub> |  | 1.9<br><sub>3,4,0,2,1</sub> |  | 1.0<br><sub>2,1,0,0,1</sub> |  | 1.0<br><sub>2,5,1,1,1</sub> |  | 0.4 | 0.3 | 0.6 | 9.2 |
| Morez Johnson Jr. (DAL) | 99% | 15.3<br><sub>26,23,15,14,18</sub> | 6.3<br><sub>4,8,10,4,9</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.5<br><sub>4,4,3,2,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>4,2,1,1,2</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.9 | 11.3 |
| Walter Clayton Jr. (DAL) | 98% | 10.2<br><sub>18,18,12,5,4</sub> | 4.1<br><sub>9,2,2,0,8</sub> |  | 1.4<br><sub>0,2,2,0,0</sub> |  | 1.8<br><sub>3,4,1,1,0</sub> |  | 0.4<br><sub>1,0,0,0,2</sub> |  | 0.4 | 0.1 | 0.7 | 7.3 |
| Marcus Sasser (DAL) | 48% | 7.3<br><sub>-,1,-,-,-</sub> | 2.9<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 1.0<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.7 |
| Tobi Lawal (DAL) | 28% | 6.0<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.0 |
| Tyler Herro (MIL) | 99% | 34.6<br><sub>32,35,30,38,32</sub> | 22.8<br><sub>19,19,20,25,17</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>3,5,4,5,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.5<br><sub>6,7,3,7,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>2,3,4,5,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.3 | 3.0 | 33.1 |
| Jaime Jaquez Jr. (MIL) | 99% | 30.0<br><sub>-,21,25,32,31</sub> | 16.3<br><sub>-,4,19,20,22</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 5.2<br><sub>-,3,8,7,0</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>-,3,3,5,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>-,0,1,2,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.3 | 2.0 | 25.6 |
| Kel'el Ware (MIL) | 99% | 27.7<br><sub>29,30,32,28,27</sub> | 12.5<br><sub>20,18,8,9,13</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 9.7<br><sub>11,13,9,10,9</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>5,2,1,1,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.0<br><sub>2,0,0,3,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 1.6 | 1.5 | 23.9 |
| Ryan Rollins (MIL) | 99% | 27.3<br><sub>34,33,29,17,20</sub> | 13.6<br><sub>21,13,12,4,5</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>7,0,5,1,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.9<br><sub>8,6,5,2,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>5,3,2,0,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.4 | 2.5 | 22.7 |
| Brayden Burries (MIL) | 99% | 25.9<br><sub>15,19,22,26,25</sub> | 12.4<br><sub>7,10,7,13,14</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>5,9,3,8,1</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>3,1,5,2,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>0,1,1,1,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.0 | 0.2 | 1.7 | 21.6 |
| Pete Nance (MIL) | 98% | 24.3<br><sub>19,18,13,22,29</sub> | 7.6<br><sub>7,8,5,10,12</sub> |  | 4.0<br><sub>5,5,2,3,3</sub> |  | 1.9<br><sub>3,2,0,1,3</sub> |  | 1.2<br><sub>1,2,1,2,4</sub> |  | 0.6 | 0.5 | 0.9 | 13.5 |
| Nate Ament (MIL) | 98% | 20.8<br><sub>16,10,16,25,23</sub> | 7.1<br><sub>0,0,2,19,4</sub> |  | 3.7<br><sub>2,1,0,5,4</sub> |  | 1.0<br><sub>1,0,1,2,0</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.4 | 1.1 | 11.9 |
| Ousmane Dieng (MIL) | 86% | 19.0<br><sub>31,23,26,11,17</sub> | 7.4<br><sub>17,7,9,4,2</sub> |  | 3.3<br><sub>7,3,6,1,1</sub> |  | 3.1<br><sub>7,4,6,1,5</sub> |  | 0.9<br><sub>3,1,1,1,0</sub> |  | 0.5 | 0.2 | 1.1 | 13.7 |
| AJ Green (MIL) | 91% | 16.7<br><sub>23,20,17,15,15</sub> | 6.5<br><sub>17,12,13,5,6</sub> |  | 1.7<br><sub>3,4,2,1,1</sub> |  | 1.3<br><sub>2,2,1,1,2</sub> |  | 1.2<br><sub>5,4,4,1,2</sub> |  | 0.3 | 0.1 | 0.6 | 9.5 |
| Cormac Ryan (MIL) | 58% | 14.0<br><sub>-,-,-,-,5</sub> | 5.9<br><sub>-,-,-,-,6</sub> |  | 1.8<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> |  | 0.6 | 0.2 | 1.0 | 8.8 |
| Jericho Sims (MIL) | 52% | 13.0<br><sub>-,-,7,-,12</sub> | 2.8<br><sub>-,-,1,-,2</sub> |  | 3.4<br><sub>-,-,1,-,6</sub> |  | 1.0<br><sub>-,-,0,-,1</sub> |  | 0.0<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.2 | 0.7 | 7.1 |
| Gary Trent Jr. (MIL) | 40% | 12.5<br><sub>-,-,-,-,-</sub> | 5.5<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.0 | 0.5 | 7.0 |
| Caris LeVert (MIL) | 63% | 11.3<br><sub>16,-,4,-,5</sub> | 3.7<br><sub>6,-,0,-,0</sub> |  | 1.5<br><sub>1,-,0,-,0</sub> |  | 1.2<br><sub>1,-,0,-,1</sub> |  | 0.3<br><sub>0,-,0,-,0</sub> |  | 0.5 | 0.3 | 0.6 | 6.4 |

</details>


### GSW @ MEM
Out: Cameron Boozer (MEM), GG Jackson (MEM), Ty Jerome (MEM), Jimmy Butler III (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.8–112.1 | GSW 44% | 2.29 / 1.78 | MEM -2.5 | 221.5 | MEM +1.5 covers 59%; o224.5 44% |
| Expected (weighted by chance each plays) | 110.3–112.0 | GSW 46% | 2.20 / 1.84 | MEM -1.5 | 222.5 | MEM +1.5 covers 58%; o224.5 45% |
| if Draymond Green plays | 110.6–111.7 | GSW 47% | 2.13 / 1.89 | MEM -1.5 | 222.5 | MEM +1.5 covers 56%; o224.5 45% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Gary Payton II (GSW) | Questionable | 55% | 13.0 | 4.6 | 2.4 | 0.9 | 0.3 | 0.7 | 0.2 | 0.6 | 7.9 | small |
| Draymond Green (GSW) | Questionable | 55% | 23.7 | 5.7 | 4.5 | 4.7 | 0.7 | 0.8 | 0.7 | 2.0 | 14.9 | full tables below |

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 98% | 35.6<br><sub>34,36,37,33,37</sub> | 16.4<br><sub>24,21,12,23,24</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 5.4<br><sub>2,3,9,7,6</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 4.0<br><sub>2,5,1,7,6</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>5,3,3,3,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.3 | 1.8 | 25.8 |
| Yaxel Lendeborg | 99% | 34.5<br><sub>38,34,26,33,36</sub> | 18.2<br><sub>26,22,8,25,27</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 8.0<br><sub>8,8,9,9,7</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>6,3,4,8,9</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>3,4,0,0,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.8 | 2.9 | 30.4 |
| Stephen Curry | 98% | 30.3<br><sub>-,-,31,27,30</sub> | 24.4<br><sub>-,-,47,23,24</sub> | 24.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>-,-,2,1,4</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 4.4<br><sub>-,-,3,6,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.0<br><sub>-,-,9,6,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.4 | 2.6 | 32.3 |
| De'Anthony Melton | 84% | 24.8<br><sub>30,24,22,-,24</sub> | 10.1<br><sub>3,13,6,-,10</sub> |  | 3.7<br><sub>6,1,5,-,3</sub> |  | 3.3<br><sub>9,3,3,-,3</sub> |  | 1.6<br><sub>1,1,0,-,2</sub> |  | 1.5 | 0.5 | 1.9 | 17.1 |
| Gui Santos | 98% | 23.0<br><sub>17,25,22,24,25</sub> | 8.8<br><sub>4,9,13,16,6</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>0,5,8,1,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>2,3,1,6,4</sub> |  | 1.0<br><sub>0,1,2,4,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.9 | 0.4 | 1.4 | 15.4 |
| Charles Bassey | 99% | 20.7<br><sub>23,22,18,21,24</sub> | 9.2<br><sub>17,7,14,14,12</sub> | 10.5 · –<br><sub>o 43% · u 57%</sub> | 8.1<br><sub>12,6,11,9,7</sub> | 8.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>0,3,1,0,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.4 | 18.4 |
| Georges Niang | 99% | 19.3<br><sub>20,14,25,24,18</sub> | 6.8<br><sub>9,5,2,9,6</sub> |  | 2.7<br><sub>4,0,4,3,2</sub> |  | 1.1<br><sub>2,0,0,4,0</sub> |  | 1.1<br><sub>3,1,0,1,2</sub> |  | 0.4 | 0.2 | 0.9 | 10.6 |
| Al Horford | 99% | 17.5<br><sub>16,16,7,22,21</sub> | 4.7<br><sub>2,5,0,12,5</sub> |  | 4.0<br><sub>7,5,3,4,4</sub> |  | 1.9<br><sub>1,3,0,4,2</sub> |  | 0.7<br><sub>0,1,0,4,1</sub> |  | 0.4 | 0.9 | 0.5 | 10.7 |
| Brandon Williams | 96% | 16.0<br><sub>14,18,15,18,13</sub> | 8.6<br><sub>9,15,13,12,2</sub> |  | 2.0<br><sub>3,4,1,3,0</sub> |  | 2.3<br><sub>5,2,1,2,0</sub> |  | 0.5<br><sub>1,1,0,1,0</sub> |  | 0.6 | 0.3 | 1.2 | 13.0 |
| Will Richard | 76% | 15.6<br><sub>9,12,9,18,-</sub> | 4.1<br><sub>3,0,0,2,-</sub> |  | 2.0<br><sub>2,4,0,4,-</sub> |  | 1.0<br><sub>1,2,3,0,-</sub> |  | 0.4<br><sub>1,0,0,0,-</sub> |  | 0.7 | 0.2 | 0.5 | 7.1 |
| LJ Cryer | 52% | 9.6<br><sub>-,-,-,3,-</sub> | 4.4<br><sub>-,-,-,6,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.9<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,2,-</sub> |  | 0.2 | 0.0 | 0.4 | 6.0 |
| Graham Ike | 86% | 8.4<br><sub>-,-,2,-,2</sub> | 3.2<br><sub>-,-,0,-,0</sub> |  | 2.0<br><sub>-,-,1,-,0</sub> |  | 0.8<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.4 | 0.5 | 6.0 |
| Malevy Leons | 48% | 7.1<br><sub>-,-,-,3,-</sub> | 1.9<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,2,-</sub> |  | 0.5<br><sub>-,-,-,2,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.3 | 0.3 | 3.8 |

</details>

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 99% | 29.0<br><sub>29,32,28,34,30</sub> | 17.6<br><sub>24,12,9,17,25</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.2<br><sub>3,10,8,8,11</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>4,3,2,4,7</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>4,2,1,3,6</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.5 | 2.3 | 28.5 |
| Cam Spencer | 99% | 27.8<br><sub>27,28,32,37,29</sub> | 14.6<br><sub>21,10,24,15,25</sub> | 17.5 · –<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>0,7,5,6,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>7,5,7,6,8</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>1,2,5,1,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.2 | 1.8 | 24.8 |
| Jaylen Wells | 99% | 24.0<br><sub>27,23,26,26,20</sub> | 11.0<br><sub>5,10,9,7,8</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>4,3,6,4,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.5<br><sub>0,2,1,1,3</sub> |  | 1.6<br><sub>1,2,2,1,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.7 | 0.2 | 0.8 | 15.6 |
| Kris Murray | 98% | 22.5<br><sub>30,30,27,23,28</sub> | 6.0<br><sub>7,3,9,5,8</sub> | 7.5 · –<br><sub>o 42% · u 58%</sub> | 3.6<br><sub>7,7,7,1,9</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>3,0,4,1,3</sub> |  | 0.6<br><sub>1,0,1,1,1</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.4 | 0.8 | 11.2 |
| Taylor Hendricks | 98% | 20.5<br><sub>23,22,18,28,21</sub> | 9.6<br><sub>13,12,8,10,6</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>6,4,5,7,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>2,0,0,2,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.1<br><sub>3,2,1,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.8 | 0.4 | 1.1 | 14.8 |
| Zach Edey | 96% | 19.9<br><sub>-,22,22,19,23</sub> | 9.1<br><sub>-,8,9,5,19</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 7.4<br><sub>-,5,7,11,8</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.0<br><sub>-,0,1,1,2</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.3 | 17.5 |
| Jerami Grant | 99% | 19.3<br><sub>-,-,-,-,17</sub> | 10.2<br><sub>-,-,-,-,7</sub> |  | 1.9<br><sub>-,-,-,-,1</sub> |  | 1.4<br><sub>-,-,-,-,2</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.6 | 0.5 | 1.1 | 13.5 |
| Isaiah Stewart | 99% | 17.8<br><sub>23,18,21,20,19</sub> | 8.9<br><sub>9,6,13,8,10</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>7,5,7,6,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 0.9<br><sub>0,0,2,0,0</sub> |  | 0.6<br><sub>1,0,0,0,1</sub> |  | 0.3 | 0.9 | 1.1 | 13.8 |
| Scotty Pippen Jr. | 98% | 17.0<br><sub>-,-,-,19,14</sub> | 8.7<br><sub>-,-,-,11,6</sub> |  | 2.3<br><sub>-,-,-,1,3</sub> |  | 3.1<br><sub>-,-,-,1,3</sub> |  | 0.8<br><sub>-,-,-,2,0</sub> |  | 1.0 | 0.2 | 1.8 | 14.1 |
| Javon Small | 98% | 16.8<br><sub>15,16,8,11,19</sub> | 8.2<br><sub>4,4,6,5,17</sub> |  | 2.7<br><sub>5,3,3,3,5</sub> |  | 3.6<br><sub>4,1,1,3,9</sub> |  | 0.9<br><sub>0,1,0,1,3</sub> |  | 0.7 | 0.1 | 1.2 | 14.5 |
| Jahmai Mashack | 88% | 12.7<br><sub>12,16,23,11,11</sub> | 3.1<br><sub>0,5,0,0,0</sub> |  | 1.6<br><sub>3,4,4,2,2</sub> |  | 1.5<br><sub>0,3,0,2,1</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.7 | 0.2 | 0.8 | 6.2 |
| Olivier-Maxence Prosper | 88% | 8.6<br><sub>12,-,6,12,4</sub> | 4.5<br><sub>0,-,0,8,3</sub> |  | 1.6<br><sub>1,-,2,1,0</sub> |  | 0.5<br><sub>2,-,0,0,0</sub> |  | 0.3<br><sub>0,-,0,1,0</sub> |  | 0.3 | 0.1 | 0.4 | 6.6 |
| Quinten Post | 67% | 6.4<br><sub>-,-,2,1,4</sub> | 2.6<br><sub>-,-,0,0,2</sub> |  | 1.4<br><sub>-,-,1,1,1</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.3 |
| Lawson Lovering | 80% | 6.0<br><sub>14,3,2,-,-</sub> | 1.8<br><sub>2,2,0,-,-</sub> |  | 1.4<br><sub>3,0,1,-,-</sub> |  | 0.3<br><sub>1,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.6 |

</details>

<details><summary>if Draymond Green plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 98% | 33.8<br><sub>34,36,37,33,37</sub> | 16.1<br><sub>24,21,12,23,24</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>2,3,9,7,6</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>2,5,1,7,6</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>5,3,3,3,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.3 | 1.6 | 25.0 |
| Yaxel Lendeborg (GSW) | 99% | 32.8<br><sub>38,34,26,33,36</sub> | 17.8<br><sub>26,22,8,25,27</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 7.6<br><sub>8,8,9,9,7</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>6,3,4,8,9</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>3,4,0,0,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.8 | 2.8 | 29.4 |
| Stephen Curry (GSW) | 98% | 28.7<br><sub>-,-,31,27,30</sub> | 23.3<br><sub>-,-,47,23,24</sub> | 24.5 · –<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>-,-,2,1,4</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 4.0<br><sub>-,-,3,6,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 3.9<br><sub>-,-,9,6,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.4 | 2.5 | 30.6 |
| Draymond Green (GSW) | 100% | 23.7<br><sub>26,24,26,-,-</sub> | 5.7<br><sub>6,7,5,-,-</sub> | 4.5 · – | 4.5<br><sub>5,0,10,-,-</sub> | 4.5 | 4.7<br><sub>2,1,9,-,-</sub> | 5.5 | 0.7<br><sub>2,1,0,-,-</sub> | 0.5 | 0.8 | 0.7 | 2.0 | 14.9 |
| De'Anthony Melton (GSW) | 84% | 22.6<br><sub>30,24,22,-,24</sub> | 9.7<br><sub>3,13,6,-,10</sub> |  | 3.5<br><sub>6,1,5,-,3</sub> |  | 2.9<br><sub>9,3,3,-,3</sub> |  | 1.5<br><sub>1,1,0,-,2</sub> |  | 1.3 | 0.5 | 1.7 | 16.0 |
| Gui Santos (GSW) | 98% | 20.1<br><sub>17,25,22,24,25</sub> | 8.1<br><sub>4,9,13,16,6</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>0,5,8,1,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.1<br><sub>2,3,1,6,4</sub> |  | 0.9<br><sub>0,1,2,4,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.3 | 1.2 | 13.8 |
| Charles Bassey (GSW) | 99% | 18.2<br><sub>23,22,18,21,24</sub> | 8.6<br><sub>17,7,14,14,12</sub> | 10.5 · –<br><sub>o 43% · u 57%</sub> | 7.2<br><sub>12,6,11,9,7</sub> | 8.5<br><sub>o 43% · u 57%</sub> | 1.0<br><sub>0,3,1,0,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.2 | 16.8 |
| Georges Niang (GSW) | 99% | 17.1<br><sub>20,14,25,24,18</sub> | 6.5<br><sub>9,5,2,9,6</sub> |  | 2.5<br><sub>4,0,4,3,2</sub> |  | 1.0<br><sub>2,0,0,4,0</sub> |  | 0.9<br><sub>3,1,0,1,2</sub> |  | 0.4 | 0.2 | 0.8 | 10.0 |
| Al Horford (GSW) | 99% | 15.5<br><sub>16,16,7,22,21</sub> | 4.6<br><sub>2,5,0,12,5</sub> |  | 3.6<br><sub>7,5,3,4,4</sub> |  | 1.6<br><sub>1,3,0,4,2</sub> |  | 0.6<br><sub>0,1,0,4,1</sub> |  | 0.4 | 0.8 | 0.5 | 9.8 |
| Brandon Williams (GSW) | 96% | 14.4<br><sub>14,18,15,18,13</sub> | 8.4<br><sub>9,15,13,12,2</sub> |  | 1.8<br><sub>3,4,1,3,0</sub> |  | 2.0<br><sub>5,2,1,2,0</sub> |  | 0.5<br><sub>1,1,0,1,0</sub> |  | 0.6 | 0.2 | 1.2 | 12.3 |
| Will Richard (GSW) | 76% | 12.1<br><sub>9,12,9,18,-</sub> | 3.4<br><sub>3,0,0,2,-</sub> |  | 1.6<br><sub>2,4,0,4,-</sub> |  | 0.7<br><sub>1,2,3,0,-</sub> |  | 0.3<br><sub>1,0,0,0,-</sub> |  | 0.6 | 0.1 | 0.5 | 5.7 |
| LJ Cryer (GSW) | 52% | 7.1<br><sub>-,-,-,3,-</sub> | 3.5<br><sub>-,-,-,6,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,2,-</sub> |  | 0.2 | 0.0 | 0.3 | 4.7 |
| Graham Ike (GSW) | 86% | 6.1<br><sub>-,-,2,-,2</sub> | 2.6<br><sub>-,-,0,-,0</sub> |  | 1.5<br><sub>-,-,1,-,0</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.3 | 0.4 | 4.6 |
| Malevy Leons (GSW) | 48% | 5.7<br><sub>-,-,-,3,-</sub> | 1.6<br><sub>-,-,-,0,-</sub> |  | 1.1<br><sub>-,-,-,2,-</sub> |  | 0.4<br><sub>-,-,-,2,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.2 |
| Cedric Coward (MEM) | 99% | 29.0<br><sub>29,32,28,34,30</sub> | 17.6<br><sub>24,12,9,17,25</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.3<br><sub>3,10,8,8,11</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>4,3,2,4,7</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>4,2,1,3,6</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.5 | 2.3 | 28.6 |
| Cam Spencer (MEM) | 99% | 27.7<br><sub>27,28,32,37,29</sub> | 14.7<br><sub>21,10,24,15,25</sub> | 17.5 · –<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>0,7,5,6,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>7,5,7,6,8</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>1,2,5,1,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.2 | 1.8 | 24.9 |
| Jaylen Wells (MEM) | 99% | 24.0<br><sub>27,23,26,26,20</sub> | 10.9<br><sub>5,10,9,7,8</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>4,3,6,4,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.5<br><sub>0,2,1,1,3</sub> |  | 1.6<br><sub>1,2,2,1,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.7 | 0.2 | 0.8 | 15.5 |
| Kris Murray (MEM) | 98% | 22.5<br><sub>30,30,27,23,28</sub> | 6.0<br><sub>7,3,9,5,8</sub> | 7.5 · –<br><sub>o 42% · u 58%</sub> | 3.6<br><sub>7,7,7,1,9</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>3,0,4,1,3</sub> |  | 0.6<br><sub>1,0,1,1,1</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.4 | 0.8 | 11.2 |
| Taylor Hendricks (MEM) | 98% | 20.5<br><sub>23,22,18,28,21</sub> | 9.5<br><sub>13,12,8,10,6</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>6,4,5,7,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>2,0,0,2,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.1<br><sub>3,2,1,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.8 | 0.4 | 1.1 | 14.6 |
| Zach Edey (MEM) | 96% | 19.9<br><sub>-,22,22,19,23</sub> | 9.0<br><sub>-,8,9,5,19</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 7.5<br><sub>-,5,7,11,8</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.0<br><sub>-,0,1,1,2</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.3 | 17.5 |
| Jerami Grant (MEM) | 99% | 19.2<br><sub>-,-,-,-,17</sub> | 10.1<br><sub>-,-,-,-,7</sub> |  | 1.9<br><sub>-,-,-,-,1</sub> |  | 1.4<br><sub>-,-,-,-,2</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.5 | 0.5 | 1.1 | 13.4 |
| Isaiah Stewart (MEM) | 99% | 17.9<br><sub>23,18,21,20,19</sub> | 8.9<br><sub>9,6,13,8,10</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>7,5,7,6,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 0.8<br><sub>0,0,2,0,0</sub> |  | 0.6<br><sub>1,0,0,0,1</sub> |  | 0.3 | 0.9 | 1.1 | 13.8 |
| Scotty Pippen Jr. (MEM) | 98% | 17.0<br><sub>-,-,-,19,14</sub> | 8.7<br><sub>-,-,-,11,6</sub> |  | 2.3<br><sub>-,-,-,1,3</sub> |  | 3.1<br><sub>-,-,-,1,3</sub> |  | 0.8<br><sub>-,-,-,2,0</sub> |  | 1.0 | 0.2 | 1.8 | 14.1 |
| Javon Small (MEM) | 98% | 16.8<br><sub>15,16,8,11,19</sub> | 8.3<br><sub>4,4,6,5,17</sub> |  | 2.7<br><sub>5,3,3,3,5</sub> |  | 3.6<br><sub>4,1,1,3,9</sub> |  | 0.9<br><sub>0,1,0,1,3</sub> |  | 0.7 | 0.1 | 1.2 | 14.6 |
| Jahmai Mashack (MEM) | 88% | 12.7<br><sub>12,16,23,11,11</sub> | 3.1<br><sub>0,5,0,0,0</sub> |  | 1.7<br><sub>3,4,4,2,2</sub> |  | 1.5<br><sub>0,3,0,2,1</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.7 | 0.2 | 0.8 | 6.2 |
| Olivier-Maxence Prosper (MEM) | 88% | 8.6<br><sub>12,-,6,12,4</sub> | 4.5<br><sub>0,-,0,8,3</sub> |  | 1.6<br><sub>1,-,2,1,0</sub> |  | 0.5<br><sub>2,-,0,0,0</sub> |  | 0.3<br><sub>0,-,0,1,0</sub> |  | 0.3 | 0.1 | 0.4 | 6.5 |
| Quinten Post (MEM) | 67% | 6.4<br><sub>-,-,2,1,4</sub> | 2.7<br><sub>-,-,0,0,2</sub> |  | 1.4<br><sub>-,-,1,1,1</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.4 |
| Lawson Lovering (MEM) | 80% | 6.0<br><sub>14,3,2,-,-</sub> | 1.8<br><sub>2,2,0,-,-</sub> |  | 1.4<br><sub>3,0,1,-,-</sub> |  | 0.3<br><sub>1,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.6 |

</details>


### NYK @ HOU
Out: Jordan Clarkson (NYK), Miles McBride (NYK)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.0–111.8 | NYK 34% | 2.93 / 1.52 | HOU -5.5 | 217.5 | HOU -4.5 covers 54%; o212.5 61% |
| Expected (weighted by chance each plays) | 107.2–111.3 | NYK 38% | 2.60 / 1.63 | HOU -4.5 | 218.5 | HOU -4.5 covers 50%; o212.5 62% |
| if Jalen Brunson plays | 108.2–111.1 | NYK 42% | 2.39 / 1.72 | HOU -3.5 | 219.5 | HOU -4.5 covers 46%; o212.5 64% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson (NYK) | Questionable | 55% | 35.7 | 25.8 | 3.1 | 6.1 | 2.3 | 1.0 | 0.1 | 2.5 | 34.9 | full tables below |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| OG Anunoby | 99% | 35.4<br><sub>35,37,-,-,26</sub> | 19.6<br><sub>17,20,-,-,21</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>1,12,-,-,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>1,7,-,-,1</sub> |  | 2.1<br><sub>1,3,-,-,7</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.6 | 0.8 | 1.9 | 27.4 |
| Mikal Bridges | 99% | 34.8<br><sub>37,35,31,33,38</sub> | 15.6<br><sub>22,16,11,20,16</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>4,3,2,4,7</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>7,2,8,2,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.7<br><sub>2,4,1,1,4</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.5 | 1.5 | 23.1 |
| Karl-Anthony Towns | 99% | 34.5<br><sub>32,-,33,38,31</sub> | 23.1<br><sub>23,-,20,33,15</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 12.2<br><sub>13,-,13,10,15</sub> | 11.5<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>7,-,2,6,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.7<br><sub>2,-,1,3,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.8 | 3.0 | 39.9 |
| Josh Hart | 99% | 33.3<br><sub>-,35,34,27,32</sub> | 11.2<br><sub>-,17,15,11,2</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>-,5,8,2,5</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>-,3,4,5,1</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>-,5,3,1,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.2 | 1.8 | 22.9 |
| Landry Shamet | 99% | 31.9<br><sub>28,28,34,35,26</sub> | 12.4<br><sub>7,11,15,15,3</sub> |  | 2.4<br><sub>5,3,2,7,2</sub> |  | 2.0<br><sub>5,3,2,1,1</sub> |  | 2.1<br><sub>2,2,3,4,1</sub> |  | 0.8 | 0.2 | 1.1 | 16.8 |
| Tyler Kolek | 63% | 16.7<br><sub>10,-,-,-,17</sub> | 6.7<br><sub>2,-,-,-,11</sub> |  | 2.0<br><sub>0,-,-,-,1</sub> |  | 4.1<br><sub>3,-,-,-,4</sub> |  | 0.7<br><sub>0,-,-,-,1</sub> |  | 0.6 | 0.1 | 1.0 | 12.7 |
| Jose Alvarado | 96% | 15.5<br><sub>12,10,9,11,6</sub> | 6.2<br><sub>7,0,0,5,0</sub> |  | 1.7<br><sub>2,1,0,0,0</sub> |  | 2.5<br><sub>1,2,0,2,0</sub> |  | 0.8<br><sub>1,0,0,1,0</sub> |  | 0.7 | 0.1 | 0.9 | 10.4 |
| Andre Drummond | 99% | 14.0<br><sub>-,-,13,10,12</sub> | 4.2<br><sub>-,-,6,0,2</sub> |  | 5.5<br><sub>-,-,5,1,5</sub> |  | 0.8<br><sub>-,-,1,0,0</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.6 | 0.8 | 10.6 |
| Mohamed Diawara | 88% | 13.7<br><sub>18,18,21,12,11</sub> | 4.7<br><sub>7,12,5,3,3</sub> |  | 2.0<br><sub>3,3,2,4,0</sub> |  | 1.3<br><sub>2,1,0,1,2</sub> |  | 0.6<br><sub>1,4,1,1,1</sub> |  | 0.3 | 0.2 | 0.6 | 8.0 |
| James Wiseman | 67% | 11.3<br><sub>13,19,2,-,6</sub> | 4.0<br><sub>2,6,0,-,1</sub> |  | 3.4<br><sub>3,3,1,-,3</sub> |  | 0.5<br><sub>0,1,0,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.2 | 0.5 | 0.7 | 7.8 |
| Pacome Dadiet | 52% | 10.2<br><sub>5,-,-,4,-</sub> | 3.8<br><sub>0,-,-,0,-</sub> |  | 1.4<br><sub>1,-,-,0,-</sub> |  | 0.7<br><sub>0,-,-,0,-</sub> |  | 0.3<br><sub>0,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.9 |
| Jaden Akins | 30% | 7.9<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 1.0 |
| Dalton Knecht | 48% | 7.5<br><sub>-,-,-,3,-</sub> | 3.0<br><sub>-,-,-,0,-</sub> |  | 1.2<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.6 |
| Tyler Nickel | 63% | 7.1<br><sub>-,-,6,-,-</sub> | 2.7<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.4 |

</details>

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Alperen Sengun | 98% | 36.1<br><sub>31,36,39,37,33</sub> | 21.1<br><sub>21,27,19,35,21</sub> | 18.5 · –<br><sub>o 53% · u 47%</sub> | 9.5<br><sub>7,3,10,12,10</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 6.9<br><sub>4,8,8,8,11</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 0.8<br><sub>0,1,0,1,0</sub> | 0.5<br><sub>o 50% · u 50%</sub> | 1.1 | 1.0 | 3.0 | 37.5 |
| Kevin Durant | 99% | 36.0<br><sub>25,32,39,30,34</sub> | 21.3<br><sub>16,15,23,15,33</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 5.5<br><sub>2,4,6,1,3</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 4.4<br><sub>4,0,9,3,8</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>1,2,3,0,5</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.9 | 2.8 | 31.2 |
| Amen Thompson | 96% | 34.8<br><sub>26,39,36,31,27</sub> | 15.9<br><sub>20,22,18,11,12</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>5,6,2,7,8</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>5,2,1,4,1</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 0.3<br><sub>0,2,1,0,0</sub> |  | 1.3 | 0.7 | 1.8 | 26.3 |
| Jabari Smith Jr. | 99% | 33.8<br><sub>27,36,24,36,30</sub> | 14.4<br><sub>17,18,14,20,17</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>6,11,4,6,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>0,2,0,3,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>4,2,2,1,5</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.6 | 0.8 | 1.3 | 22.5 |
| Fred VanVleet | 86% | 31.4<br><sub>23,32,-,24,29</sub> | 12.1<br><sub>13,9,-,9,8</sub> |  | 2.8<br><sub>3,1,-,2,3</sub> |  | 5.3<br><sub>3,10,-,8,6</sub> |  | 2.1<br><sub>3,2,-,1,2</sub> |  | 1.1 | 0.4 | 1.3 | 20.1 |
| Tari Eason | 99% | 21.2<br><sub>23,14,26,19,23</sub> | 8.4<br><sub>15,2,13,8,11</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>4,4,11,6,6</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.2<br><sub>4,2,3,0,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.0<br><sub>3,0,0,1,3</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.9 | 0.6 | 1.0 | 14.7 |
| Marcus Smart | 91% | 20.4<br><sub>21,25,28,25,19</sub> | 6.3<br><sub>6,2,11,2,3</sub> | 9.5 · –<br><sub>o 41% · u 59%</sub> | 2.1<br><sub>3,1,2,4,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>6,5,4,2,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.8<br><sub>2,0,0,0,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.8 | 0.4 | 1.4 | 10.7 |
| Reed Sheppard | 98% | 18.6<br><sub>19,16,21,24,18</sub> | 8.6<br><sub>9,13,12,18,14</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>3,1,1,2,2</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 2.1<br><sub>6,0,1,3,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>2,3,2,4,4</sub> | 2.5<br><sub>o 34% · u 66%</sub> | 0.9 | 0.4 | 0.9 | 12.3 |
| Steven Adams | 67% | 13.3<br><sub>-,-,16,9,15</sub> | 3.4<br><sub>-,-,1,3,6</sub> |  | 4.4<br><sub>-,-,3,2,6</sub> |  | 0.7<br><sub>-,-,1,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.4 | 0.6 | 8.5 |
| Bogdan Bogdanovic | 67% | 9.7<br><sub>13,-,12,-,10</sub> | 3.5<br><sub>2,-,8,-,2</sub> |  | 1.1<br><sub>3,-,1,-,2</sub> |  | 0.9<br><sub>2,-,0,-,2</sub> |  | 0.4<br><sub>0,-,2,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 5.5 |
| Quadir Copeland | 2% | 8.5 | 3.6 |  | 1.6 |  | 0.7 |  | 0.3 |  | 0.2 | 0.2 | 0.5 | 5.9 |
| Clint Capela | 52% | 7.3<br><sub>8,12,-,-,1</sub> | 1.9<br><sub>2,2,-,-,0</sub> |  | 2.4<br><sub>3,4,-,-,0</sub> |  | 0.5<br><sub>2,1,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.2 | 0.4 | 0.3 | 4.8 |
| Oscar Tshiebwe | 64% | 7.1<br><sub>7,-,-,-,-</sub> | 2.6<br><sub>0,-,-,-,-</sub> |  | 2.6<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.6 |
| Isaiah Crawford | 58% | 5.6<br><sub>5,-,-,2,1</sub> | 1.9<br><sub>2,-,-,0,0</sub> |  | 1.1<br><sub>2,-,-,0,0</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.1 | 0.1 | 0.2 | 3.3 |
| Julian Phillips | 3% | 5.5 | 1.8 |  | 0.6 |  | 0.2 |  | 0.1 |  | 0.2 | 0.1 | 0.2 | 2.5 |
| Jae'Sean Tate | 58% | 5.3<br><sub>4,-,-,2,1</sub> | 1.7<br><sub>2,-,-,0,0</sub> |  | 1.2<br><sub>0,-,-,0,0</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.2 | 3.2 |
| Bruce Thornton | 63% | 5.2<br><sub>6,-,-,2,1</sub> | 2.1<br><sub>6,-,-,0,0</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>2,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.2 | 2.7 |

</details>

<details><summary>if Jalen Brunson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant (HOU) | 99% | 36.1<br><sub>25,32,39,30,34</sub> | 21.2<br><sub>16,15,23,15,33</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 5.4<br><sub>2,4,6,1,3</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 4.4<br><sub>4,0,9,3,8</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>1,2,3,0,5</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.9 | 2.8 | 31.0 |
| Alperen Sengun (HOU) | 98% | 36.1<br><sub>31,36,39,37,33</sub> | 21.0<br><sub>21,27,19,35,21</sub> | 18.5 · –<br><sub>o 53% · u 47%</sub> | 9.6<br><sub>7,3,10,12,10</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 6.9<br><sub>4,8,8,8,11</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 0.8<br><sub>0,1,0,1,0</sub> | 0.5<br><sub>o 50% · u 50%</sub> | 1.1 | 1.0 | 3.0 | 37.5 |
| Amen Thompson (HOU) | 96% | 34.7<br><sub>26,39,36,31,27</sub> | 16.0<br><sub>20,22,18,11,12</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>5,6,2,7,8</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>5,2,1,4,1</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 0.3<br><sub>0,2,1,0,0</sub> |  | 1.3 | 0.7 | 1.8 | 26.4 |
| Jabari Smith Jr. (HOU) | 99% | 33.8<br><sub>27,36,24,36,30</sub> | 14.4<br><sub>17,18,14,20,17</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>6,11,4,6,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>0,2,0,3,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>4,2,2,1,5</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.6 | 0.8 | 1.2 | 22.5 |
| Fred VanVleet (HOU) | 86% | 31.4<br><sub>23,32,-,24,29</sub> | 12.1<br><sub>13,9,-,9,8</sub> |  | 2.8<br><sub>3,1,-,2,3</sub> |  | 5.3<br><sub>3,10,-,8,6</sub> |  | 2.1<br><sub>3,2,-,1,2</sub> |  | 1.1 | 0.4 | 1.3 | 20.2 |
| Tari Eason (HOU) | 99% | 21.3<br><sub>23,14,26,19,23</sub> | 8.4<br><sub>15,2,13,8,11</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>4,4,11,6,6</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.2<br><sub>4,2,3,0,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.0<br><sub>3,0,0,1,3</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.9 | 0.6 | 1.0 | 14.7 |
| Marcus Smart (HOU) | 91% | 20.4<br><sub>21,25,28,25,19</sub> | 6.3<br><sub>6,2,11,2,3</sub> | 9.5 · –<br><sub>o 41% · u 59%</sub> | 2.1<br><sub>3,1,2,4,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>6,5,4,2,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.8<br><sub>2,0,0,0,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.8 | 0.4 | 1.4 | 10.7 |
| Reed Sheppard (HOU) | 98% | 18.6<br><sub>19,16,21,24,18</sub> | 8.5<br><sub>9,13,12,18,14</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>3,1,1,2,2</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 2.1<br><sub>6,0,1,3,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>2,3,2,4,4</sub> | 2.5<br><sub>o 34% · u 66%</sub> | 0.9 | 0.4 | 0.9 | 12.3 |
| Steven Adams (HOU) | 67% | 13.3<br><sub>-,-,16,9,15</sub> | 3.4<br><sub>-,-,1,3,6</sub> |  | 4.4<br><sub>-,-,3,2,6</sub> |  | 0.7<br><sub>-,-,1,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.4 | 0.7 | 8.5 |
| Bogdan Bogdanovic (HOU) | 67% | 9.8<br><sub>13,-,12,-,10</sub> | 3.5<br><sub>2,-,8,-,2</sub> |  | 1.1<br><sub>3,-,1,-,2</sub> |  | 0.9<br><sub>2,-,0,-,2</sub> |  | 0.4<br><sub>0,-,2,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.5 |
| Quadir Copeland (HOU) | 2% | 8.5 | 3.4 |  | 1.5 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 5.7 |
| Clint Capela (HOU) | 52% | 7.3<br><sub>8,12,-,-,1</sub> | 1.9<br><sub>2,2,-,-,0</sub> |  | 2.4<br><sub>3,4,-,-,0</sub> |  | 0.5<br><sub>2,1,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.2 | 0.4 | 0.3 | 4.8 |
| Oscar Tshiebwe (HOU) | 64% | 7.0<br><sub>7,-,-,-,-</sub> | 2.6<br><sub>0,-,-,-,-</sub> |  | 2.7<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.6 |
| Isaiah Crawford (HOU) | 58% | 5.6<br><sub>5,-,-,2,1</sub> | 1.8<br><sub>2,-,-,0,0</sub> |  | 1.1<br><sub>2,-,-,0,0</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.1 | 0.1 | 0.2 | 3.2 |
| Julian Phillips (HOU) | 3% | 5.4 | 1.7 |  | 0.5 |  | 0.2 |  | 0.1 |  | 0.2 | 0.1 | 0.2 | 2.5 |
| Jae'Sean Tate (HOU) | 58% | 5.3<br><sub>4,-,-,2,1</sub> | 1.7<br><sub>2,-,-,0,0</sub> |  | 1.1<br><sub>0,-,-,0,0</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.2 | 3.1 |
| Bruce Thornton (HOU) | 63% | 5.3<br><sub>6,-,-,2,1</sub> | 2.2<br><sub>6,-,-,0,0</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>2,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.2 | 2.8 |
| Jalen Brunson (NYK) | 100% | 35.7<br><sub>35,38,38,37,37</sub> | 25.8<br><sub>27,13,37,22,24</sub> | 24.5 · – | 3.1<br><sub>4,3,3,1,3</sub> | 2.5 | 6.1<br><sub>6,9,7,5,6</sub> | 6.5 | 2.3<br><sub>1,1,3,1,2</sub> | 2.5 | 1.0 | 0.1 | 2.5 | 34.9 |
| OG Anunoby (NYK) | 99% | 33.3<br><sub>35,37,-,-,26</sub> | 16.0<br><sub>17,20,-,-,21</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>1,12,-,-,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>1,7,-,-,1</sub> |  | 1.9<br><sub>1,3,-,-,7</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.6 | 0.8 | 1.5 | 23.1 |
| Karl-Anthony Towns (NYK) | 99% | 32.8<br><sub>32,-,33,38,31</sub> | 19.6<br><sub>23,-,20,33,15</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 11.5<br><sub>13,-,13,10,15</sub> | 11.5<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>7,-,2,6,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.6<br><sub>2,-,1,3,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.7 | 2.7 | 35.1 |
| Mikal Bridges (NYK) | 99% | 31.8<br><sub>37,35,31,33,38</sub> | 12.1<br><sub>22,16,11,20,16</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>4,3,2,4,7</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>7,2,8,2,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.4<br><sub>2,4,1,1,4</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.5 | 1.1 | 18.5 |
| Josh Hart (NYK) | 99% | 30.8<br><sub>-,35,34,27,32</sub> | 9.2<br><sub>-,17,15,11,2</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>-,5,8,2,5</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>-,3,4,5,1</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>-,5,3,1,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.2 | 1.4 | 19.6 |
| Landry Shamet (NYK) | 99% | 28.1<br><sub>28,28,34,35,26</sub> | 9.7<br><sub>7,11,15,15,3</sub> |  | 2.2<br><sub>5,3,2,7,2</sub> |  | 1.6<br><sub>5,3,2,1,1</sub> |  | 1.6<br><sub>2,2,3,4,1</sub> |  | 0.7 | 0.2 | 0.8 | 13.4 |
| Tyler Kolek (NYK) | 63% | 12.6<br><sub>10,-,-,-,17</sub> | 4.5<br><sub>2,-,-,-,11</sub> |  | 1.5<br><sub>0,-,-,-,1</sub> |  | 3.0<br><sub>3,-,-,-,4</sub> |  | 0.4<br><sub>0,-,-,-,1</sub> |  | 0.4 | 0.1 | 0.7 | 9.1 |
| Andre Drummond (NYK) | 99% | 12.1<br><sub>-,-,13,10,12</sub> | 3.5<br><sub>-,-,6,0,2</sub> |  | 4.8<br><sub>-,-,5,1,5</sub> |  | 0.7<br><sub>-,-,1,0,0</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.5 | 0.6 | 8.9 |
| Mohamed Diawara (NYK) | 88% | 11.3<br><sub>18,18,21,12,11</sub> | 3.8<br><sub>7,12,5,3,3</sub> |  | 1.7<br><sub>3,3,2,4,0</sub> |  | 1.0<br><sub>2,1,0,1,2</sub> |  | 0.4<br><sub>1,4,1,1,1</sub> |  | 0.3 | 0.1 | 0.4 | 6.5 |
| Jose Alvarado (NYK) | 96% | 10.0<br><sub>12,10,9,11,6</sub> | 3.8<br><sub>7,0,0,5,0</sub> |  | 1.1<br><sub>2,1,0,0,0</sub> |  | 1.4<br><sub>1,2,0,2,0</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 0.5 | 0.1 | 0.5 | 6.3 |
| James Wiseman (NYK) | 67% | 8.1<br><sub>13,19,2,-,6</sub> | 2.8<br><sub>2,6,0,-,1</sub> |  | 2.5<br><sub>3,3,1,-,3</sub> |  | 0.3<br><sub>0,1,0,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.1 | 0.4 | 0.5 | 5.6 |
| Jaden Akins (NYK) | 30% | 6.7<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 0.8 |
| Pacome Dadiet (NYK) | 52% | 6.5<br><sub>5,-,-,4,-</sub> | 2.4<br><sub>0,-,-,0,-</sub> |  | 0.9<br><sub>1,-,-,0,-</sub> |  | 0.4<br><sub>0,-,-,0,-</sub> |  | 0.2<br><sub>0,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.8 |
| Dalton Knecht (NYK) | 48% | 5.8<br><sub>-,-,-,3,-</sub> | 2.3<br><sub>-,-,-,0,-</sub> |  | 1.0<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.6 |
| Tyler Nickel (NYK) | 63% | 5.8<br><sub>-,-,6,-,-</sub> | 2.3<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 2.9 |

</details>


### ATL @ PHX
Out: Luke Kennard (PHX), Mark Williams (PHX), Mouhamed Gueye (ATL), Jalen Johnson (ATL), CJ McCollum (ATL), Asa Newell (ATL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Collin Gillespie AST over 3.5 (4+) | ATL @ PHX | draftkings | 2.14 | 2.13 | 1.75 | 57.2% | 44.0% | 46.9% | +0.5% | +22.4% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 114.2–113.9 | ATL 51% | 1.95 / 2.05 | PHX +0.5 | 228.5 | PHX -2.5 covers 43%; o223.5 60% |
| Expected (weighted by chance each plays) | 114.0–113.9 | ATL 52% | 1.93 / 2.07 | PHX +1.5 | 228.5 | PHX -2.5 covers 43%; o223.5 59% |
| if Luguentz Dort plays | 114.8–113.5 | ATL 54% | 1.86 / 2.17 | PHX +1.5 | 228.5 | PHX -2.5 covers 40%; o223.5 60% |
| if Khaman Maluach plays | 113.8–114.1 | ATL 50% | 2.02 / 1.98 | PHX +0.5 | 227.5 | PHX -2.5 covers 44%; o223.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luguentz Dort (ATL) | Questionable | 55% | 24.0 | 9.7 | 3.0 | 1.2 | 1.5 | 1.0 | 0.2 | 0.9 | 13.9 | full tables below |
| Rafael Castro (ATL) | Doubtful | 20% | 8.6 | 3.6 | 1.5 | 0.8 | 0.2 | 0.3 | 0.2 | 0.4 | 5.9 | small |
| Khaman Maluach (PHX) | Questionable | 55% | 20.2 | 7.1 | 6.7 | 0.8 | 0.1 | 0.4 | 1.1 | 1.2 | 14.6 | full tables below |

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels | 99% | 35.6<br><sub>35,36,38,36,27</sub> | 13.5<br><sub>0,16,17,11,2</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 8.2<br><sub>10,7,10,10,4</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 6.0<br><sub>5,6,3,4,3</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 0.6<br><sub>0,0,1,0,0</sub> |  | 2.6 | 0.4 | 2.1 | 27.7 |
| Nickeil Alexander-Walker | 99% | 35.5<br><sub>31,32,31,36,34</sub> | 24.3<br><sub>17,9,21,20,24</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>2,2,3,6,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 3.5<br><sub>3,3,2,4,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.2<br><sub>2,0,3,1,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.5 | 2.4 | 31.5 |
| Onyeka Okongwu | 99% | 34.6<br><sub>34,31,28,37,25</sub> | 17.1<br><sub>15,11,10,19,22</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 8.3<br><sub>10,3,4,14,5</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>2,1,2,8,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>1,1,0,5,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.9 | 2.0 | 28.8 |
| Aaron Wiggins | 99% | 34.0<br><sub>21,26,31,34,35</sub> | 19.3<br><sub>11,16,18,16,12</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>3,4,7,0,7</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.7<br><sub>1,1,3,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>2,3,2,4,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.4 | 2.0 | 26.3 |
| Kingston Flemings | 88% | 33.3<br><sub>21,25,31,25,39</sub> | 11.6<br><sub>2,11,4,5,16</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>4,5,6,0,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 6.6<br><sub>3,4,9,3,17</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>0,0,0,1,0</sub> | 0.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.3 | 2.7 | 22.3 |
| Zuby Ejiofor | 96% | 26.3<br><sub>14,17,20,11,27</sub> | 8.8<br><sub>6,7,2,1,13</sub> |  | 5.7<br><sub>5,5,4,1,8</sub> |  | 2.1<br><sub>1,4,3,0,0</sub> |  | 0.8<br><sub>0,0,0,0,2</sub> |  | 0.8 | 0.4 | 1.1 | 16.7 |
| Corey Kispert | 91% | 25.1<br><sub>14,15,19,24,20</sub> | 12.8<br><sub>3,16,7,11,10</sub> |  | 4.1<br><sub>0,2,6,8,8</sub> |  | 1.8<br><sub>1,0,1,0,1</sub> |  | 2.0<br><sub>1,4,1,1,2</sub> |  | 0.5 | 0.2 | 1.1 | 18.7 |
| Jock Landale | 52% | 18.8<br><sub>-,-,4,-,23</sub> | 9.0<br><sub>-,-,2,-,19</sub> |  | 5.0<br><sub>-,-,0,-,8</sub> |  | 1.6<br><sub>-,-,0,-,2</sub> |  | 0.9<br><sub>-,-,0,-,5</sub> |  | 0.5 | 0.4 | 1.0 | 15.5 |
| Jalen Wilson | 23% | 15.4<br><sub>-,-,-,-,-</sub> | 6.5<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.8 | 10.3 |
| RayJ Dennis | 35% | 11.9<br><sub>-,-,-,-,-</sub> | 4.9<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.8 | 8.5 |
| Dorian Finney-Smith | 30% | 10.9<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.2 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 37.7<br><sub>36,35,35,39,36</sub> | 26.1<br><sub>13,31,31,19,22</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>2,5,0,3,0</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 6.1<br><sub>6,4,5,7,3</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>2,3,1,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.3 | 3.5 | 35.5 |
| Dillon Brooks | 99% | 33.4<br><sub>31,27,36,36,31</sub> | 20.3<br><sub>25,20,32,33,28</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>4,3,2,3,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>0,2,0,2,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>3,2,3,5,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.2 | 1.9 | 26.7 |
| Miles Bridges | 99% | 31.0<br><sub>32,28,27,25,29</sub> | 14.9<br><sub>18,13,13,11,26</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 6.8<br><sub>6,4,8,3,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>4,4,2,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>2,1,3,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.5 | 1.3 | 24.7 |
| Collin Gillespie | 99% | 29.4<br><sub>18,29,32,27,27</sub> | 11.2<br><sub>5,17,12,3,6</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>1,8,6,0,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>0,4,8,3,8</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>1,3,3,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.2 | 1.7 | 19.4 |
| Dejounte Murray | 98% | 27.5<br><sub>-,-,-,18,20</sub> | 13.7<br><sub>-,-,-,12,8</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>-,-,-,2,6</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>-,-,-,2,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>-,-,-,1,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.5 | 0.3 | 2.2 | 23.1 |
| Jordan Goodwin | 99% | 23.1<br><sub>17,27,16,24,22</sub> | 8.6<br><sub>0,5,0,14,10</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>2,7,4,8,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>1,7,1,0,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3<br><sub>0,1,0,2,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.2 | 1.0 | 15.6 |
| Oso Ighodaro | 99% | 22.8<br><sub>26,20,19,19,14</sub> | 6.2<br><sub>6,4,4,3,2</sub> |  | 5.0<br><sub>7,2,3,4,2</sub> |  | 2.6<br><sub>1,3,3,2,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.7 | 1.2 | 13.9 |
| Ryan Dunn | 99% | 17.8<br><sub>13,12,19,20,19</sub> | 4.8<br><sub>0,10,2,5,0</sub> |  | 4.0<br><sub>2,7,2,6,2</sub> |  | 1.2<br><sub>2,0,1,1,2</sub> |  | 0.5<br><sub>0,2,0,1,0</sub> |  | 0.7 | 0.5 | 0.6 | 10.0 |
| Koa Peat | 67% | 11.0<br><sub>-,2,2,1,14</sub> | 5.4<br><sub>-,0,2,0,8</sub> |  | 2.2<br><sub>-,1,0,0,2</sub> |  | 0.4<br><sub>-,0,0,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.4 | 0.6 | 8.0 |
| Jamaree Bouyea | 64% | 8.9<br><sub>-,3,12,1,3</sub> | 3.1<br><sub>-,0,0,0,7</sub> |  | 1.1<br><sub>-,0,1,0,0</sub> |  | 1.3<br><sub>-,0,1,0,1</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 5.6 |
| Drew Timme | 3% | 8.9 | 3.3 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.2 | 0.1 | 0.5 | 5.6 |
| Rasheer Fleming | 64% | 8.1<br><sub>-,2,2,1,3</sub> | 2.9<br><sub>-,0,2,0,2</sub> |  | 1.4<br><sub>-,1,0,0,0</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.7 |
| Pat Spencer | 63% | 7.9<br><sub>-,2,-,1,3</sub> | 2.5<br><sub>-,0,-,0,0</sub> |  | 1.1<br><sub>-,0,-,0,0</sub> |  | 1.2<br><sub>-,0,-,0,1</sub> |  | 0.2<br><sub>-,0,-,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.9 |
| Duop Reath | 52% | 7.5<br><sub>-,2,2,-,-</sub> | 3.0<br><sub>-,0,2,-,-</sub> |  | 1.7<br><sub>-,1,3,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.0 |

</details>

<details><summary>if Luguentz Dort plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels (ATL) | 99% | 34.5<br><sub>35,36,38,36,27</sub> | 12.2<br><sub>0,16,17,11,2</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 8.0<br><sub>10,7,10,10,4</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 5.7<br><sub>5,6,3,4,3</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 0.6<br><sub>0,0,1,0,0</sub> |  | 2.6 | 0.4 | 2.0 | 25.9 |
| Nickeil Alexander-Walker (ATL) | 99% | 34.2<br><sub>31,32,31,36,34</sub> | 23.0<br><sub>17,9,21,20,24</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>2,2,3,6,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 3.3<br><sub>3,3,2,4,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.0<br><sub>2,0,3,1,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.5 | 2.2 | 30.1 |
| Onyeka Okongwu (ATL) | 99% | 33.8<br><sub>34,31,28,37,25</sub> | 16.1<br><sub>15,11,10,19,22</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 8.1<br><sub>10,3,4,14,5</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>2,1,2,8,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,1,0,5,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.9 | 1.8 | 27.2 |
| Aaron Wiggins (ATL) | 99% | 30.9<br><sub>21,26,31,34,35</sub> | 17.2<br><sub>11,16,18,16,12</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>3,4,7,0,7</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.5<br><sub>1,1,3,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>2,3,2,4,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.3 | 1.7 | 23.6 |
| Kingston Flemings (ATL) | 88% | 30.8<br><sub>21,25,31,25,39</sub> | 10.6<br><sub>2,11,4,5,16</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>4,5,6,0,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 6.0<br><sub>3,4,9,3,17</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>0,0,0,1,0</sub> | 0.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.3 | 2.5 | 20.4 |
| Luguentz Dort (ATL) | 100% | 24.0<br><sub>32,24,4,-,-</sub> | 9.7<br><sub>17,7,3,-,-</sub> | 8.5 · – | 3.0<br><sub>4,0,0,-,-</sub> | 3.5 | 1.2<br><sub>1,1,0,-,-</sub> | 1.5 | 1.5<br><sub>2,1,1,-,-</sub> | 1.5 | 1.0 | 0.2 | 0.9 | 13.9 |
| Zuby Ejiofor (ATL) | 96% | 22.9<br><sub>14,17,20,11,27</sub> | 7.8<br><sub>6,7,2,1,13</sub> |  | 5.0<br><sub>5,5,4,1,8</sub> |  | 1.8<br><sub>1,4,3,0,0</sub> |  | 0.7<br><sub>0,0,0,0,2</sub> |  | 0.7 | 0.3 | 1.0 | 14.6 |
| Corey Kispert (ATL) | 91% | 21.8<br><sub>14,15,19,24,20</sub> | 11.5<br><sub>3,16,7,11,10</sub> |  | 3.6<br><sub>0,2,6,8,8</sub> |  | 1.6<br><sub>1,0,1,0,1</sub> |  | 1.7<br><sub>1,4,1,1,2</sub> |  | 0.4 | 0.2 | 0.9 | 16.6 |
| Jock Landale (ATL) | 52% | 17.2<br><sub>-,-,4,-,23</sub> | 8.2<br><sub>-,-,2,-,19</sub> |  | 4.5<br><sub>-,-,0,-,8</sub> |  | 1.4<br><sub>-,-,0,-,2</sub> |  | 0.8<br><sub>-,-,0,-,5</sub> |  | 0.4 | 0.4 | 0.9 | 14.2 |
| Jalen Wilson (ATL) | 23% | 12.3<br><sub>-,-,-,-,-</sub> | 5.0<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.7 | 8.2 |
| RayJ Dennis (ATL) | 35% | 8.3<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 6.0 |
| Dorian Finney-Smith (ATL) | 30% | 7.6<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.7 |
| Devin Booker (PHX) | 99% | 37.7<br><sub>36,35,35,39,36</sub> | 26.4<br><sub>13,31,31,19,22</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>2,5,0,3,0</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 6.1<br><sub>6,4,5,7,3</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>2,3,1,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.3 | 3.5 | 35.8 |
| Dillon Brooks (PHX) | 99% | 33.4<br><sub>31,27,36,36,31</sub> | 20.2<br><sub>25,20,32,33,28</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>4,3,2,3,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>0,2,0,2,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>3,2,3,5,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.2 | 1.9 | 26.6 |
| Miles Bridges (PHX) | 99% | 31.1<br><sub>32,28,27,25,29</sub> | 14.9<br><sub>18,13,13,11,26</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 6.8<br><sub>6,4,8,3,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>4,4,2,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>2,1,3,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.5 | 1.3 | 24.7 |
| Collin Gillespie (PHX) | 99% | 29.4<br><sub>18,29,32,27,27</sub> | 11.2<br><sub>5,17,12,3,6</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>1,8,6,0,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>0,4,8,3,8</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>1,3,3,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.2 | 1.7 | 19.4 |
| Dejounte Murray (PHX) | 98% | 27.4<br><sub>-,-,-,18,20</sub> | 13.7<br><sub>-,-,-,12,8</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>-,-,-,2,6</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>-,-,-,2,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>-,-,-,1,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.5 | 0.3 | 2.2 | 23.1 |
| Jordan Goodwin (PHX) | 99% | 23.1<br><sub>17,27,16,24,22</sub> | 8.6<br><sub>0,5,0,14,10</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>2,7,4,8,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>1,7,1,0,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3<br><sub>0,1,0,2,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.2 | 1.0 | 15.6 |
| Oso Ighodaro (PHX) | 99% | 22.8<br><sub>26,20,19,19,14</sub> | 6.3<br><sub>6,4,4,3,2</sub> |  | 5.1<br><sub>7,2,3,4,2</sub> |  | 2.6<br><sub>1,3,3,2,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.7 | 1.2 | 14.0 |
| Ryan Dunn (PHX) | 99% | 17.8<br><sub>13,12,19,20,19</sub> | 4.8<br><sub>0,10,2,5,0</sub> |  | 4.0<br><sub>2,7,2,6,2</sub> |  | 1.2<br><sub>2,0,1,1,2</sub> |  | 0.5<br><sub>0,2,0,1,0</sub> |  | 0.7 | 0.5 | 0.6 | 10.0 |
| Koa Peat (PHX) | 67% | 11.0<br><sub>-,2,2,1,14</sub> | 5.3<br><sub>-,0,2,0,8</sub> |  | 2.2<br><sub>-,1,0,0,2</sub> |  | 0.4<br><sub>-,0,0,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.4 | 0.6 | 7.9 |
| Jamaree Bouyea (PHX) | 64% | 9.0<br><sub>-,3,12,1,3</sub> | 3.1<br><sub>-,0,0,0,7</sub> |  | 1.1<br><sub>-,0,1,0,0</sub> |  | 1.3<br><sub>-,0,1,0,1</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 5.6 |
| Drew Timme (PHX) | 3% | 8.9 | 3.1 |  | 1.5 |  | 0.7 |  | 0.2 |  | 0.3 | 0.1 | 0.6 | 5.4 |
| Rasheer Fleming (PHX) | 64% | 8.2<br><sub>-,2,2,1,3</sub> | 3.0<br><sub>-,0,2,0,2</sub> |  | 1.5<br><sub>-,1,0,0,0</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.8 |
| Pat Spencer (PHX) | 63% | 7.9<br><sub>-,2,-,1,3</sub> | 2.6<br><sub>-,0,-,0,0</sub> |  | 1.1<br><sub>-,0,-,0,0</sub> |  | 1.2<br><sub>-,0,-,0,1</sub> |  | 0.2<br><sub>-,0,-,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.9 |
| Duop Reath (PHX) | 52% | 7.4<br><sub>-,2,2,-,-</sub> | 2.9<br><sub>-,0,2,-,-</sub> |  | 1.6<br><sub>-,1,3,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.9 |

</details>

<details><summary>if Khaman Maluach plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels (ATL) | 99% | 35.6<br><sub>35,36,38,36,27</sub> | 13.4<br><sub>0,16,17,11,2</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 8.2<br><sub>10,7,10,10,4</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 6.1<br><sub>5,6,3,4,3</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 0.6<br><sub>0,0,1,0,0</sub> |  | 2.6 | 0.5 | 2.1 | 27.7 |
| Nickeil Alexander-Walker (ATL) | 99% | 35.4<br><sub>31,32,31,36,34</sub> | 24.0<br><sub>17,9,21,20,24</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>2,2,3,6,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 3.5<br><sub>3,3,2,4,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.2<br><sub>2,0,3,1,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.5 | 2.4 | 31.2 |
| Onyeka Okongwu (ATL) | 99% | 34.5<br><sub>34,31,28,37,25</sub> | 17.1<br><sub>15,11,10,19,22</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 8.3<br><sub>10,3,4,14,5</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 3.3<br><sub>2,1,2,8,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>1,1,0,5,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.9 | 1.9 | 28.7 |
| Aaron Wiggins (ATL) | 99% | 33.9<br><sub>21,26,31,34,35</sub> | 19.2<br><sub>11,16,18,16,12</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>3,4,7,0,7</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>1,1,3,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>2,3,2,4,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.4 | 2.0 | 26.2 |
| Kingston Flemings (ATL) | 88% | 33.3<br><sub>21,25,31,25,39</sub> | 11.7<br><sub>2,11,4,5,16</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>4,5,6,0,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 6.6<br><sub>3,4,9,3,17</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>0,0,0,1,0</sub> | 0.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.3 | 2.7 | 22.4 |
| Zuby Ejiofor (ATL) | 96% | 26.2<br><sub>14,17,20,11,27</sub> | 8.8<br><sub>6,7,2,1,13</sub> |  | 5.7<br><sub>5,5,4,1,8</sub> |  | 2.1<br><sub>1,4,3,0,0</sub> |  | 0.8<br><sub>0,0,0,0,2</sub> |  | 0.8 | 0.4 | 1.1 | 16.6 |
| Corey Kispert (ATL) | 91% | 25.2<br><sub>14,15,19,24,20</sub> | 12.8<br><sub>3,16,7,11,10</sub> |  | 4.1<br><sub>0,2,6,8,8</sub> |  | 1.8<br><sub>1,0,1,0,1</sub> |  | 2.0<br><sub>1,4,1,1,2</sub> |  | 0.5 | 0.2 | 1.1 | 18.7 |
| Jock Landale (ATL) | 52% | 18.8<br><sub>-,-,4,-,23</sub> | 9.0<br><sub>-,-,2,-,19</sub> |  | 5.0<br><sub>-,-,0,-,8</sub> |  | 1.6<br><sub>-,-,0,-,2</sub> |  | 0.9<br><sub>-,-,0,-,5</sub> |  | 0.5 | 0.4 | 1.0 | 15.5 |
| Jalen Wilson (ATL) | 23% | 15.5<br><sub>-,-,-,-,-</sub> | 6.5<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.8 | 10.4 |
| RayJ Dennis (ATL) | 35% | 11.9<br><sub>-,-,-,-,-</sub> | 4.9<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.8 | 8.5 |
| Dorian Finney-Smith (ATL) | 30% | 11.0<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.2 |
| Devin Booker (PHX) | 99% | 37.3<br><sub>36,35,35,39,36</sub> | 26.0<br><sub>13,31,31,19,22</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>2,5,0,3,0</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 6.1<br><sub>6,4,5,7,3</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>2,3,1,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.3 | 3.4 | 35.3 |
| Dillon Brooks (PHX) | 99% | 32.5<br><sub>31,27,36,36,31</sub> | 19.1<br><sub>25,20,32,33,28</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>4,3,2,3,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>0,2,0,2,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.3<br><sub>3,2,3,5,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.2 | 1.9 | 25.2 |
| Miles Bridges (PHX) | 99% | 29.9<br><sub>32,28,27,25,29</sub> | 14.5<br><sub>18,13,13,11,26</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>6,4,8,3,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>4,4,2,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>2,1,3,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.5 | 1.3 | 23.9 |
| Collin Gillespie (PHX) | 99% | 27.1<br><sub>18,29,32,27,27</sub> | 10.5<br><sub>5,17,12,3,6</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>1,8,6,0,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>0,4,8,3,8</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>1,3,3,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.2 | 0.2 | 1.6 | 18.2 |
| Dejounte Murray (PHX) | 98% | 25.7<br><sub>-,-,-,18,20</sub> | 12.8<br><sub>-,-,-,12,8</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>-,-,-,2,6</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>-,-,-,2,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>-,-,-,1,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.3 | 2.2 | 21.7 |
| Jordan Goodwin (PHX) | 99% | 21.3<br><sub>17,27,16,24,22</sub> | 8.1<br><sub>0,5,0,14,10</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>2,7,4,8,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,7,1,0,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2<br><sub>0,1,0,2,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.2 | 1.0 | 14.7 |
| Khaman Maluach (PHX) | 100% | 20.2<br><sub>13,26,25,28,19</sub> | 7.1<br><sub>5,11,10,4,0</sub> | 8.5 · – | 6.7<br><sub>9,11,7,9,5</sub> | 7.5 | 0.8<br><sub>0,0,3,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.1 | 1.2 | 14.6 |
| Oso Ighodaro (PHX) | 99% | 19.9<br><sub>26,20,19,19,14</sub> | 5.6<br><sub>6,4,4,3,2</sub> |  | 4.4<br><sub>7,2,3,4,2</sub> |  | 2.3<br><sub>1,3,3,2,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.6 | 1.1 | 12.3 |
| Ryan Dunn (PHX) | 99% | 15.9<br><sub>13,12,19,20,19</sub> | 4.2<br><sub>0,10,2,5,0</sub> |  | 3.5<br><sub>2,7,2,6,2</sub> |  | 1.1<br><sub>2,0,1,1,2</sub> |  | 0.4<br><sub>0,2,0,1,0</sub> |  | 0.6 | 0.4 | 0.6 | 8.8 |
| Koa Peat (PHX) | 67% | 8.2<br><sub>-,2,2,1,14</sub> | 4.3<br><sub>-,0,2,0,8</sub> |  | 1.7<br><sub>-,1,0,0,2</sub> |  | 0.3<br><sub>-,0,0,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.2 | 0.3 | 0.5 | 6.3 |
| Jamaree Bouyea (PHX) | 64% | 7.0<br><sub>-,3,12,1,3</sub> | 2.7<br><sub>-,0,0,0,7</sub> |  | 0.9<br><sub>-,0,1,0,0</sub> |  | 1.1<br><sub>-,0,1,0,1</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.7 |
| Pat Spencer (PHX) | 63% | 7.0<br><sub>-,2,-,1,3</sub> | 2.6<br><sub>-,0,-,0,0</sub> |  | 0.9<br><sub>-,0,-,0,0</sub> |  | 1.2<br><sub>-,0,-,0,1</sub> |  | 0.2<br><sub>-,0,-,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.7 |
| Drew Timme (PHX) | 3% | 7.0 | 2.6 |  | 1.3 |  | 0.6 |  | 0.2 |  | 0.2 | 0.1 | 0.4 | 4.6 |
| Rasheer Fleming (PHX) | 64% | 6.7<br><sub>-,2,2,1,3</sub> | 2.6<br><sub>-,0,2,0,2</sub> |  | 1.2<br><sub>-,1,0,0,0</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.3 | 4.0 |
| Duop Reath (PHX) | 52% | 5.8<br><sub>-,2,2,-,-</sub> | 2.5<br><sub>-,0,2,-,-</sub> |  | 1.3<br><sub>-,1,3,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.1 |

</details>


### MIN @ UTA
Out: Josh Green (UTA), Donte DiVincenzo (MIN), Anthony Edwards (MIN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.5–114.3 | MIN 59% | 1.69 / 2.44 | UTA +3.5 | 231.5 | UTA +4.5 covers 53%; o224.5 65% |
| Expected (weighted by chance each plays) | 119.9–115.3 | MIN 62% | 1.60 / 2.67 | UTA +4.5 | 234.5 | UTA +4.5 covers 49%; o224.5 71% |
| if Terrence Shannon Jr. plays | 119.5–114.9 | MIN 63% | 1.59 / 2.69 | UTA +4.5 | 234.5 | UTA +4.5 covers 50%; o224.5 70% |
| if LaMelo Ball plays | 119.8–114.8 | MIN 64% | 1.56 / 2.78 | UTA +5.5 | 234.5 | UTA +4.5 covers 48%; o224.5 70% |
| if Jaren Jackson Jr. plays | 117.5–114.3 | MIN 59% | 1.69 / 2.44 | UTA +3.5 | 231.5 | UTA +4.5 covers 53%; o224.5 65% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Terrence Shannon Jr. (MIN) | Questionable | 55% | 29.4 | 16.3 | 3.5 | 3.3 | 1.6 | 0.8 | 0.1 | 1.7 | 23.2 | full tables below |
| Joan Beringer (MIN) | Questionable | 55% | 20.1 | 6.9 | 7.0 | 0.9 | 0.0 | 0.7 | 1.8 | 0.7 | 14.7 | small |
| LaMelo Ball (MIN) | Questionable | 55% | 28.6 | 19.2 | 4.4 | 5.3 | 3.4 | 1.5 | 0.2 | 2.8 | 28.9 | full tables below |
| Jaren Jackson Jr. (UTA) | Questionable | 55% | 22.0 | 13.5 | 4.4 | 1.6 | 1.1 | 0.9 | 1.1 | 2.0 | 19.5 | full tables below |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 36.2<br><sub>37,29,34,35,36</sub> | 22.2<br><sub>6,10,10,21,23</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 4.6<br><sub>4,2,2,5,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.1<br><sub>0,2,3,2,8</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>0,0,2,1,4</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.4 | 0.4 | 2.5 | 31.9 |
| Jaden McDaniels | 88% | 36.0<br><sub>30,37,-,39,30</sub> | 19.8<br><sub>17,11,-,7,11</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 6.4<br><sub>7,12,-,5,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>2,7,-,7,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>3,1,-,0,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.7 | 1.0 | 2.3 | 30.6 |
| Jonathan Kuminga | 96% | 35.3<br><sub>35,34,38,28,35</sub> | 18.9<br><sub>20,16,21,9,25</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 6.4<br><sub>7,9,5,4,6</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>4,4,3,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>2,2,1,1,5</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.7 | 2.1 | 28.5 |
| Bones Hyland | 99% | 33.1<br><sub>22,25,28,25,34</sub> | 24.8<br><sub>16,32,17,21,28</sub> |  | 3.9<br><sub>5,2,5,3,5</sub> |  | 5.7<br><sub>8,3,4,1,6</sub> |  | 4.3<br><sub>3,8,3,6,7</sub> |  | 1.4 | 0.4 | 2.7 | 34.5 |
| Rudy Gobert | 88% | 33.0<br><sub>29,-,32,36,35</sub> | 10.5<br><sub>13,-,9,11,12</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 10.9<br><sub>12,-,7,13,9</sub> | 11.5<br><sub>o 42% · u 58%</sub> | 2.7<br><sub>3,-,2,1,6</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.3 | 1.4 | 24.2 |
| Trey Lyles | 99% | 30.1<br><sub>24,20,36,23,29</sub> | 10.3<br><sub>11,5,17,10,2</sub> |  | 7.1<br><sub>9,3,10,7,6</sub> |  | 1.9<br><sub>3,0,0,1,0</sub> |  | 1.5<br><sub>3,1,3,2,0</sub> |  | 1.0 | 0.5 | 0.9 | 19.3 |
| Zyon Pullin | 88% | 24.6<br><sub>13,16,9,17,25</sub> | 10.8<br><sub>5,8,3,12,25</sub> |  | 3.0<br><sub>1,2,1,3,1</sub> |  | 3.3<br><sub>2,3,0,1,4</sub> |  | 0.6<br><sub>1,0,0,0,1</sub> |  | 0.8 | 0.2 | 1.2 | 17.2 |
| Jaylen Clark | 40% | 15.9<br><sub>-,-,-,-,-</sub> | 5.3<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 1.0 | 0.2 | 0.5 | 8.5 |
| Johni Broome | 52% | 12.7<br><sub>-,-,-,12,13</sub> | 4.5<br><sub>-,-,-,2,5</sub> |  | 3.5<br><sub>-,-,-,5,3</sub> |  | 0.7<br><sub>-,-,-,0,0</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.3 | 0.6 | 8.7 |
| Cody Williams | 63% | 11.0<br><sub>4,9,10,-,2</sub> | 0.7<br><sub>0,0,2,-,0</sub> |  | 1.3<br><sub>0,2,0,-,0</sub> |  | 0.5<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.4 | 0.3 | 0.4 | 2.5 |
| Isaiah Evans | 38% | 8.7<br><sub>-,-,-,-,2</sub> | 7.6<br><sub>-,-,-,-,0</sub> |  | 1.7<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.4 | 9.8 |

</details>

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 34.2<br><sub>40,40,36,36,32</sub> | 19.9<br><sub>18,19,22,26,12</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>4,3,5,4,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 6.2<br><sub>5,3,7,13,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,1,1,4,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.2 | 3.2 | 29.8 |
| Darryn Peterson | 99% | 31.8<br><sub>40,37,30,34,34</sub> | 15.4<br><sub>19,22,21,6,11</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>5,2,1,5,1</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 4.0<br><sub>4,3,6,5,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.5<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.9 | 2.2 | 23.4 |
| Lauri Markkanen | 98% | 28.8<br><sub>-,-,-,29,23</sub> | 18.4<br><sub>-,-,-,24,9</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 5.9<br><sub>-,-,-,5,4</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>-,-,-,0,2</sub> |  | 2.2<br><sub>-,-,-,3,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.5 | 1.6 | 25.8 |
| Ace Bailey | 99% | 28.0<br><sub>34,38,32,36,18</sub> | 12.1<br><sub>26,13,23,14,8</sub> |  | 4.6<br><sub>6,8,5,2,3</sub> |  | 1.7<br><sub>0,4,2,1,0</sub> |  | 1.4<br><sub>3,1,2,2,0</sub> |  | 1.0 | 0.8 | 1.5 | 18.3 |
| Brice Sensabaugh | 99% | 23.6<br><sub>34,28,34,24,30</sub> | 13.0<br><sub>18,12,19,13,35</sub> |  | 3.6<br><sub>4,0,4,3,9</sub> |  | 1.8<br><sub>6,3,0,3,0</sub> |  | 1.8<br><sub>4,2,3,3,6</sub> |  | 0.7 | 0.2 | 1.7 | 18.3 |
| Jusuf Nurkic | 96% | 22.7<br><sub>20,22,19,22,25</sub> | 9.3<br><sub>9,5,6,8,15</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 8.8<br><sub>7,4,8,11,11</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>9,2,7,6,6</sub> | 6.5<br><sub>o 40% · u 60%</sub> | 0.5<br><sub>1,0,0,0,1</sub> |  | 1.1 | 0.6 | 1.9 | 23.1 |
| Jaxson Hayes | 96% | 19.9<br><sub>28,25,26,26,19</sub> | 7.9<br><sub>6,16,18,19,5</sub> |  | 5.4<br><sub>10,10,9,2,9</sub> |  | 1.2<br><sub>3,3,2,4,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.0 | 1.0 | 14.6 |
| Svi Mykhailiuk | 67% | 17.5<br><sub>-,-,-,-,18</sub> | 6.3<br><sub>-,-,-,-,9</sub> |  | 1.9<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 0.9<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.1 | 0.8 | 9.6 |
| Josh Okogie | 99% | 12.9<br><sub>16,17,13,6,14</sub> | 2.9<br><sub>3,5,2,0,0</sub> |  | 1.8<br><sub>2,3,0,0,2</sub> |  | 0.8<br><sub>1,1,3,0,3</sub> |  | 0.2<br><sub>1,1,0,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 5.5 |
| Cam Thomas | 96% | 12.6<br><sub>16,19,14,18,9</sub> | 7.0<br><sub>5,17,4,8,7</sub> |  | 1.4<br><sub>1,0,2,4,1</sub> |  | 1.5<br><sub>2,2,3,3,1</sub> |  | 0.6<br><sub>1,2,1,0,1</sub> |  | 0.3 | 0.1 | 1.0 | 9.9 |
| Isaiah Collier | 52% | 12.4<br><sub>-,-,18,-,10</sub> | 5.7<br><sub>-,-,11,-,3</sub> |  | 1.7<br><sub>-,-,4,-,1</sub> |  | 3.1<br><sub>-,-,5,-,5</sub> |  | 0.3<br><sub>-,-,2,-,1</sub> |  | 0.6 | 0.1 | 1.1 | 10.6 |
| Kyle Filipowski | 91% | 9.6<br><sub>9,13,16,8,5</sub> | 5.0<br><sub>8,0,10,2,7</sub> |  | 3.1<br><sub>5,4,7,2,1</sub> |  | 1.1<br><sub>0,0,0,0,1</sub> |  | 0.3<br><sub>1,0,1,0,1</sub> |  | 0.4 | 0.2 | 0.7 | 9.3 |
| Mo Bamba | 64% | 8.7<br><sub>-,-,3,-,5</sub> | 2.9<br><sub>-,-,0,-,2</sub> |  | 2.8<br><sub>-,-,0,-,1</sub> |  | 0.4<br><sub>-,-,0,-,1</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.7 | 0.4 | 6.2 |

</details>

<details><summary>if Jaren Jackson Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu (MIN) | 99% | 36.2<br><sub>37,29,34,35,36</sub> | 22.4<br><sub>6,10,10,21,23</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 4.6<br><sub>4,2,2,5,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.1<br><sub>0,2,3,2,8</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>0,0,2,1,4</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3 | 0.4 | 2.4 | 32.1 |
| Jaden McDaniels (MIN) | 88% | 36.0<br><sub>30,37,-,39,30</sub> | 19.9<br><sub>17,11,-,7,11</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 6.4<br><sub>7,12,-,5,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>2,7,-,7,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>3,1,-,0,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.7 | 1.0 | 2.3 | 30.7 |
| Jonathan Kuminga (MIN) | 96% | 35.3<br><sub>35,34,38,28,35</sub> | 19.0<br><sub>20,16,21,9,25</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 6.4<br><sub>7,9,5,4,6</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.3<br><sub>4,4,3,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>2,2,1,1,5</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.7 | 2.1 | 28.6 |
| Rudy Gobert (MIN) | 88% | 33.0<br><sub>29,-,32,36,35</sub> | 10.5<br><sub>13,-,9,11,12</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 10.9<br><sub>12,-,7,13,9</sub> | 11.5<br><sub>o 42% · u 58%</sub> | 2.7<br><sub>3,-,2,1,6</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.3 | 1.4 | 24.1 |
| Bones Hyland (MIN) | 99% | 33.0<br><sub>22,25,28,25,34</sub> | 24.7<br><sub>16,32,17,21,28</sub> |  | 3.9<br><sub>5,2,5,3,5</sub> |  | 5.7<br><sub>8,3,4,1,6</sub> |  | 4.3<br><sub>3,8,3,6,7</sub> |  | 1.4 | 0.4 | 2.7 | 34.4 |
| Trey Lyles (MIN) | 99% | 30.1<br><sub>24,20,36,23,29</sub> | 10.3<br><sub>11,5,17,10,2</sub> |  | 7.1<br><sub>9,3,10,7,6</sub> |  | 1.9<br><sub>3,0,0,1,0</sub> |  | 1.5<br><sub>3,1,3,2,0</sub> |  | 1.0 | 0.5 | 0.9 | 19.3 |
| Zyon Pullin (MIN) | 88% | 24.7<br><sub>13,16,9,17,25</sub> | 10.9<br><sub>5,8,3,12,25</sub> |  | 3.0<br><sub>1,2,1,3,1</sub> |  | 3.3<br><sub>2,3,0,1,4</sub> |  | 0.6<br><sub>1,0,0,0,1</sub> |  | 0.8 | 0.2 | 1.2 | 17.2 |
| Jaylen Clark (MIN) | 40% | 16.0<br><sub>-,-,-,-,-</sub> | 5.4<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 1.0 | 0.2 | 0.5 | 8.6 |
| Johni Broome (MIN) | 52% | 12.8<br><sub>-,-,-,12,13</sub> | 4.6<br><sub>-,-,-,2,5</sub> |  | 3.5<br><sub>-,-,-,5,3</sub> |  | 0.7<br><sub>-,-,-,0,0</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.3 | 0.6 | 8.8 |
| Cody Williams (MIN) | 63% | 10.9<br><sub>4,9,10,-,2</sub> | 0.7<br><sub>0,0,2,-,0</sub> |  | 1.4<br><sub>0,2,0,-,0</sub> |  | 0.5<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.4 | 0.3 | 0.4 | 2.6 |
| Isaiah Evans (MIN) | 38% | 8.7<br><sub>-,-,-,-,2</sub> | 7.6<br><sub>-,-,-,-,0</sub> |  | 1.7<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.4 | 9.8 |
| Keyonte George (UTA) | 99% | 34.2<br><sub>40,40,36,36,32</sub> | 18.7<br><sub>18,19,22,26,12</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>4,3,5,4,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 6.2<br><sub>5,3,7,13,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,1,1,4,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.2 | 3.1 | 28.7 |
| Darryn Peterson (UTA) | 99% | 31.8<br><sub>40,37,30,34,34</sub> | 14.6<br><sub>19,22,21,6,11</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>5,2,1,5,1</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 4.0<br><sub>4,3,6,5,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.5<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.9 | 2.2 | 22.6 |
| Lauri Markkanen (UTA) | 98% | 28.8<br><sub>-,-,-,29,23</sub> | 17.3<br><sub>-,-,-,24,9</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 5.9<br><sub>-,-,-,5,4</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>-,-,-,0,2</sub> |  | 2.2<br><sub>-,-,-,3,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.5 | 1.6 | 24.7 |
| Ace Bailey (UTA) | 99% | 28.0<br><sub>34,38,32,36,18</sub> | 11.3<br><sub>26,13,23,14,8</sub> |  | 4.5<br><sub>6,8,5,2,3</sub> |  | 1.7<br><sub>0,4,2,1,0</sub> |  | 1.4<br><sub>3,1,2,2,0</sub> |  | 1.0 | 0.8 | 1.5 | 17.6 |
| Brice Sensabaugh (UTA) | 99% | 23.6<br><sub>34,28,34,24,30</sub> | 12.2<br><sub>18,12,19,13,35</sub> |  | 3.6<br><sub>4,0,4,3,9</sub> |  | 1.8<br><sub>6,3,0,3,0</sub> |  | 1.7<br><sub>4,2,3,3,6</sub> |  | 0.7 | 0.2 | 1.7 | 17.6 |
| Jusuf Nurkic (UTA) | 96% | 22.7<br><sub>20,22,19,22,25</sub> | 8.8<br><sub>9,5,6,8,15</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 8.8<br><sub>7,4,8,11,11</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>9,2,7,6,6</sub> | 6.5<br><sub>o 40% · u 60%</sub> | 0.5<br><sub>1,0,0,0,1</sub> |  | 1.1 | 0.6 | 1.9 | 22.6 |
| Jaren Jackson Jr. (UTA) | 100% | 22.0<br><sub>-,-,-,-,-</sub> | 13.5<br><sub>-,-,-,-,-</sub> | 15.5 · – | 4.4<br><sub>-,-,-,-,-</sub> | 4.5 | 1.6<br><sub>-,-,-,-,-</sub> | 1.5 | 1.1<br><sub>-,-,-,-,-</sub> | 1.5 | 0.9 | 1.1 | 2.0 | 19.5 |
| Jaxson Hayes (UTA) | 96% | 19.9<br><sub>28,25,26,26,19</sub> | 7.5<br><sub>6,16,18,19,5</sub> |  | 5.4<br><sub>10,10,9,2,9</sub> |  | 1.3<br><sub>3,3,2,4,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.0 | 1.0 | 14.2 |
| Svi Mykhailiuk (UTA) | 67% | 17.6<br><sub>-,-,-,-,18</sub> | 6.0<br><sub>-,-,-,-,9</sub> |  | 2.0<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 0.9<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.1 | 0.8 | 9.3 |
| Josh Okogie (UTA) | 99% | 12.9<br><sub>16,17,13,6,14</sub> | 2.8<br><sub>3,5,2,0,0</sub> |  | 1.8<br><sub>2,3,0,0,2</sub> |  | 0.8<br><sub>1,1,3,0,3</sub> |  | 0.2<br><sub>1,1,0,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 5.3 |
| Cam Thomas (UTA) | 96% | 12.6<br><sub>16,19,14,18,9</sub> | 6.6<br><sub>5,17,4,8,7</sub> |  | 1.4<br><sub>1,0,2,4,1</sub> |  | 1.5<br><sub>2,2,3,3,1</sub> |  | 0.6<br><sub>1,2,1,0,1</sub> |  | 0.3 | 0.1 | 1.0 | 9.5 |
| Isaiah Collier (UTA) | 52% | 12.4<br><sub>-,-,18,-,10</sub> | 5.3<br><sub>-,-,11,-,3</sub> |  | 1.8<br><sub>-,-,4,-,1</sub> |  | 3.1<br><sub>-,-,5,-,5</sub> |  | 0.2<br><sub>-,-,2,-,1</sub> |  | 0.5 | 0.1 | 1.1 | 10.2 |
| Kyle Filipowski (UTA) | 91% | 9.7<br><sub>9,13,16,8,5</sub> | 4.7<br><sub>8,0,10,2,7</sub> |  | 3.2<br><sub>5,4,7,2,1</sub> |  | 1.1<br><sub>0,0,0,0,1</sub> |  | 0.3<br><sub>1,0,1,0,1</sub> |  | 0.4 | 0.2 | 0.7 | 9.0 |
| Mo Bamba (UTA) | 64% | 8.7<br><sub>-,-,3,-,5</sub> | 2.8<br><sub>-,-,0,-,2</sub> |  | 2.8<br><sub>-,-,0,-,1</sub> |  | 0.5<br><sub>-,-,0,-,1</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.7 | 0.4 | 6.1 |

</details>

<details><summary>if LaMelo Ball plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu (MIN) | 99% | 35.4<br><sub>37,29,34,35,36</sub> | 19.8<br><sub>6,10,10,21,23</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>4,2,2,5,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.0<br><sub>0,2,3,2,8</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>0,0,2,1,4</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3 | 0.4 | 2.0 | 28.2 |
| Jaden McDaniels (MIN) | 88% | 35.1<br><sub>30,37,-,39,30</sub> | 17.5<br><sub>17,11,-,7,11</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 6.2<br><sub>7,12,-,5,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>2,7,-,7,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>3,1,-,0,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.6 | 0.9 | 1.9 | 27.4 |
| Jonathan Kuminga (MIN) | 96% | 34.2<br><sub>35,34,38,28,35</sub> | 16.4<br><sub>20,16,21,9,25</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 6.0<br><sub>7,9,5,4,6</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>4,4,3,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>2,2,1,1,5</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.7 | 1.8 | 25.1 |
| Rudy Gobert (MIN) | 88% | 32.2<br><sub>29,-,32,36,35</sub> | 9.6<br><sub>13,-,9,11,12</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 10.5<br><sub>12,-,7,13,9</sub> | 11.5<br><sub>o 42% · u 58%</sub> | 2.3<br><sub>3,-,2,1,6</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.3 | 1.3 | 22.4 |
| Bones Hyland (MIN) | 99% | 28.9<br><sub>22,25,28,25,34</sub> | 19.3<br><sub>16,32,17,21,28</sub> |  | 3.4<br><sub>5,2,5,3,5</sub> |  | 4.5<br><sub>8,3,4,1,6</sub> |  | 3.5<br><sub>3,8,3,6,7</sub> |  | 1.2 | 0.4 | 2.2 | 27.1 |
| LaMelo Ball (MIN) | 100% | 28.6<br><sub>-,-,-,-,-</sub> | 19.2<br><sub>-,-,-,-,-</sub> | 16.5 · – | 4.4<br><sub>-,-,-,-,-</sub> | 4.5 | 5.3<br><sub>-,-,-,-,-</sub> | 5.5 | 3.4<br><sub>-,-,-,-,-</sub> | 2.5 | 1.5 | 0.2 | 2.8 | 28.9 |
| Trey Lyles (MIN) | 99% | 27.6<br><sub>24,20,36,23,29</sub> | 9.0<br><sub>11,5,17,10,2</sub> |  | 6.5<br><sub>9,3,10,7,6</sub> |  | 1.5<br><sub>3,0,0,1,0</sub> |  | 1.3<br><sub>3,1,3,2,0</sub> |  | 0.9 | 0.5 | 0.7 | 17.0 |
| Zyon Pullin (MIN) | 88% | 19.1<br><sub>13,16,9,17,25</sub> | 8.4<br><sub>5,8,3,12,25</sub> |  | 2.3<br><sub>1,2,1,3,1</sub> |  | 2.3<br><sub>2,3,0,1,4</sub> |  | 0.3<br><sub>1,0,0,0,1</sub> |  | 0.6 | 0.1 | 1.0 | 13.1 |
| Jaylen Clark (MIN) | 40% | 12.0<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.1 | 0.3 | 6.3 |
| Johni Broome (MIN) | 52% | 11.5<br><sub>-,-,-,12,13</sub> | 4.0<br><sub>-,-,-,2,5</sub> |  | 3.1<br><sub>-,-,-,5,3</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.3 | 0.5 | 7.8 |
| Cody Williams (MIN) | 63% | 8.0<br><sub>4,9,10,-,2</sub> | 0.5<br><sub>0,0,2,-,0</sub> |  | 1.0<br><sub>0,2,0,-,0</sub> |  | 0.4<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 1.9 |
| Isaiah Evans (MIN) | 38% | 6.4<br><sub>-,-,-,-,2</sub> | 5.8<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.3 | 7.5 |
| Keyonte George (UTA) | 99% | 34.3<br><sub>40,40,36,36,32</sub> | 20.0<br><sub>18,19,22,26,12</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>4,3,5,4,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 6.2<br><sub>5,3,7,13,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,1,1,4,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.2 | 3.2 | 29.9 |
| Darryn Peterson (UTA) | 99% | 31.8<br><sub>40,37,30,34,34</sub> | 15.5<br><sub>19,22,21,6,11</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>5,2,1,5,1</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 4.0<br><sub>4,3,6,5,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.5<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.9 | 2.2 | 23.6 |
| Lauri Markkanen (UTA) | 98% | 28.7<br><sub>-,-,-,29,23</sub> | 18.5<br><sub>-,-,-,24,9</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 5.9<br><sub>-,-,-,5,4</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>-,-,-,0,2</sub> |  | 2.2<br><sub>-,-,-,3,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.5 | 1.6 | 25.9 |
| Ace Bailey (UTA) | 99% | 27.9<br><sub>34,38,32,36,18</sub> | 12.0<br><sub>26,13,23,14,8</sub> |  | 4.5<br><sub>6,8,5,2,3</sub> |  | 1.6<br><sub>0,4,2,1,0</sub> |  | 1.4<br><sub>3,1,2,2,0</sub> |  | 1.0 | 0.8 | 1.5 | 18.2 |
| Brice Sensabaugh (UTA) | 99% | 23.5<br><sub>34,28,34,24,30</sub> | 13.0<br><sub>18,12,19,13,35</sub> |  | 3.5<br><sub>4,0,4,3,9</sub> |  | 1.8<br><sub>6,3,0,3,0</sub> |  | 1.8<br><sub>4,2,3,3,6</sub> |  | 0.7 | 0.2 | 1.7 | 18.4 |
| Jusuf Nurkic (UTA) | 96% | 22.7<br><sub>20,22,19,22,25</sub> | 9.3<br><sub>9,5,6,8,15</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 8.7<br><sub>7,4,8,11,11</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>9,2,7,6,6</sub> | 6.5<br><sub>o 40% · u 60%</sub> | 0.5<br><sub>1,0,0,0,1</sub> |  | 1.0 | 0.6 | 1.9 | 23.0 |
| Jaxson Hayes (UTA) | 96% | 19.8<br><sub>28,25,26,26,19</sub> | 7.9<br><sub>6,16,18,19,5</sub> |  | 5.4<br><sub>10,10,9,2,9</sub> |  | 1.3<br><sub>3,3,2,4,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.0 | 1.0 | 14.5 |
| Svi Mykhailiuk (UTA) | 67% | 17.5<br><sub>-,-,-,-,18</sub> | 6.4<br><sub>-,-,-,-,9</sub> |  | 1.9<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 0.9<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.1 | 0.8 | 9.7 |
| Josh Okogie (UTA) | 99% | 12.9<br><sub>16,17,13,6,14</sub> | 2.9<br><sub>3,5,2,0,0</sub> |  | 1.8<br><sub>2,3,0,0,2</sub> |  | 0.8<br><sub>1,1,3,0,3</sub> |  | 0.2<br><sub>1,1,0,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 5.5 |
| Cam Thomas (UTA) | 96% | 12.6<br><sub>16,19,14,18,9</sub> | 7.0<br><sub>5,17,4,8,7</sub> |  | 1.4<br><sub>1,0,2,4,1</sub> |  | 1.6<br><sub>2,2,3,3,1</sub> |  | 0.6<br><sub>1,2,1,0,1</sub> |  | 0.3 | 0.1 | 1.0 | 9.9 |
| Isaiah Collier (UTA) | 52% | 12.4<br><sub>-,-,18,-,10</sub> | 5.7<br><sub>-,-,11,-,3</sub> |  | 1.7<br><sub>-,-,4,-,1</sub> |  | 3.1<br><sub>-,-,5,-,5</sub> |  | 0.3<br><sub>-,-,2,-,1</sub> |  | 0.5 | 0.2 | 1.1 | 10.5 |
| Kyle Filipowski (UTA) | 91% | 9.7<br><sub>9,13,16,8,5</sub> | 5.1<br><sub>8,0,10,2,7</sub> |  | 3.2<br><sub>5,4,7,2,1</sub> |  | 1.1<br><sub>0,0,0,0,1</sub> |  | 0.3<br><sub>1,0,1,0,1</sub> |  | 0.4 | 0.2 | 0.7 | 9.3 |
| Mo Bamba (UTA) | 64% | 8.7<br><sub>-,-,3,-,5</sub> | 2.9<br><sub>-,-,0,-,2</sub> |  | 2.8<br><sub>-,-,0,-,1</sub> |  | 0.4<br><sub>-,-,0,-,1</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.7 | 0.4 | 6.2 |

</details>

<details><summary>if Terrence Shannon Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu (MIN) | 99% | 35.1<br><sub>37,29,34,35,36</sub> | 20.4<br><sub>6,10,10,21,23</sub> | 16.5 · –<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>4,2,2,5,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.5<br><sub>0,2,3,2,8</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>0,0,2,1,4</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3 | 0.4 | 2.1 | 29.4 |
| Jaden McDaniels (MIN) | 88% | 34.6<br><sub>30,37,-,39,30</sub> | 17.7<br><sub>17,11,-,7,11</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 6.2<br><sub>7,12,-,5,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.9<br><sub>2,7,-,7,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>3,1,-,0,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.6 | 0.9 | 2.0 | 27.8 |
| Jonathan Kuminga (MIN) | 96% | 33.8<br><sub>35,34,38,28,35</sub> | 16.9<br><sub>20,16,21,9,25</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 6.0<br><sub>7,9,5,4,6</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.9<br><sub>4,4,3,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>2,2,1,1,5</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.7 | 1.8 | 25.7 |
| Rudy Gobert (MIN) | 88% | 31.7<br><sub>29,-,32,36,35</sub> | 9.7<br><sub>13,-,9,11,12</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 10.3<br><sub>12,-,7,13,9</sub> | 11.5<br><sub>o 42% · u 58%</sub> | 2.5<br><sub>3,-,2,1,6</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.3 | 1.4 | 22.4 |
| Bones Hyland (MIN) | 99% | 30.1<br><sub>22,25,28,25,34</sub> | 21.0<br><sub>16,32,17,21,28</sub> |  | 3.5<br><sub>5,2,5,3,5</sub> |  | 5.0<br><sub>8,3,4,1,6</sub> |  | 3.9<br><sub>3,8,3,6,7</sub> |  | 1.4 | 0.4 | 2.3 | 29.5 |
| Terrence Shannon Jr. (MIN) | 100% | 29.4<br><sub>29,30,36,24,-</sub> | 16.3<br><sub>17,21,18,13,-</sub> |  | 3.5<br><sub>1,2,2,0,-</sub> |  | 3.3<br><sub>2,1,5,2,-</sub> |  | 1.6<br><sub>3,3,2,3,-</sub> |  | 0.8 | 0.1 | 1.7 | 23.2 |
| Trey Lyles (MIN) | 99% | 27.8<br><sub>24,20,36,23,29</sub> | 9.2<br><sub>11,5,17,10,2</sub> |  | 6.5<br><sub>9,3,10,7,6</sub> |  | 1.6<br><sub>3,0,0,1,0</sub> |  | 1.4<br><sub>3,1,3,2,0</sub> |  | 0.9 | 0.5 | 0.8 | 17.4 |
| Zyon Pullin (MIN) | 88% | 20.5<br><sub>13,16,9,17,25</sub> | 9.3<br><sub>5,8,3,12,25</sub> |  | 2.5<br><sub>1,2,1,3,1</sub> |  | 2.7<br><sub>2,3,0,1,4</sub> |  | 0.4<br><sub>1,0,0,0,1</sub> |  | 0.7 | 0.1 | 1.1 | 14.4 |
| Johni Broome (MIN) | 52% | 11.8<br><sub>-,-,-,12,13</sub> | 4.3<br><sub>-,-,-,2,5</sub> |  | 3.3<br><sub>-,-,-,5,3</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.3 | 0.5 | 8.2 |
| Jaylen Clark (MIN) | 40% | 11.8<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.1 | 0.4 | 6.3 |
| Cody Williams (MIN) | 63% | 8.4<br><sub>4,9,10,-,2</sub> | 0.5<br><sub>0,0,2,-,0</sub> |  | 1.1<br><sub>0,2,0,-,0</sub> |  | 0.4<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 2.0 |
| Isaiah Evans (MIN) | 38% | 6.7<br><sub>-,-,-,-,2</sub> | 5.9<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.3 | 7.5 |
| Keyonte George (UTA) | 99% | 34.2<br><sub>40,40,36,36,32</sub> | 19.9<br><sub>18,19,22,26,12</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>4,3,5,4,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 6.2<br><sub>5,3,7,13,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,1,1,4,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.2 | 3.1 | 29.9 |
| Darryn Peterson (UTA) | 99% | 31.8<br><sub>40,37,30,34,34</sub> | 15.5<br><sub>19,22,21,6,11</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>5,2,1,5,1</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 4.0<br><sub>4,3,6,5,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.5<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.9 | 2.2 | 23.6 |
| Lauri Markkanen (UTA) | 98% | 28.8<br><sub>-,-,-,29,23</sub> | 18.4<br><sub>-,-,-,24,9</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>-,-,-,5,4</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>-,-,-,0,2</sub> |  | 2.3<br><sub>-,-,-,3,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.5 | 1.5 | 25.8 |
| Ace Bailey (UTA) | 99% | 27.9<br><sub>34,38,32,36,18</sub> | 12.1<br><sub>26,13,23,14,8</sub> |  | 4.5<br><sub>6,8,5,2,3</sub> |  | 1.6<br><sub>0,4,2,1,0</sub> |  | 1.4<br><sub>3,1,2,2,0</sub> |  | 1.0 | 0.9 | 1.5 | 18.3 |
| Brice Sensabaugh (UTA) | 99% | 23.7<br><sub>34,28,34,24,30</sub> | 13.1<br><sub>18,12,19,13,35</sub> |  | 3.6<br><sub>4,0,4,3,9</sub> |  | 1.8<br><sub>6,3,0,3,0</sub> |  | 1.8<br><sub>4,2,3,3,6</sub> |  | 0.8 | 0.2 | 1.7 | 18.4 |
| Jusuf Nurkic (UTA) | 96% | 22.7<br><sub>20,22,19,22,25</sub> | 9.3<br><sub>9,5,6,8,15</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 8.7<br><sub>7,4,8,11,11</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>9,2,7,6,6</sub> | 6.5<br><sub>o 40% · u 60%</sub> | 0.5<br><sub>1,0,0,0,1</sub> |  | 1.1 | 0.6 | 1.9 | 23.0 |
| Jaxson Hayes (UTA) | 96% | 19.8<br><sub>28,25,26,26,19</sub> | 7.8<br><sub>6,16,18,19,5</sub> |  | 5.4<br><sub>10,10,9,2,9</sub> |  | 1.2<br><sub>3,3,2,4,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.0 | 1.0 | 14.5 |
| Svi Mykhailiuk (UTA) | 67% | 17.6<br><sub>-,-,-,-,18</sub> | 6.3<br><sub>-,-,-,-,9</sub> |  | 1.9<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 1.0<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.1 | 0.8 | 9.7 |
| Josh Okogie (UTA) | 99% | 12.9<br><sub>16,17,13,6,14</sub> | 2.9<br><sub>3,5,2,0,0</sub> |  | 1.8<br><sub>2,3,0,0,2</sub> |  | 0.8<br><sub>1,1,3,0,3</sub> |  | 0.2<br><sub>1,1,0,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 5.5 |
| Cam Thomas (UTA) | 96% | 12.6<br><sub>16,19,14,18,9</sub> | 7.0<br><sub>5,17,4,8,7</sub> |  | 1.4<br><sub>1,0,2,4,1</sub> |  | 1.5<br><sub>2,2,3,3,1</sub> |  | 0.6<br><sub>1,2,1,0,1</sub> |  | 0.3 | 0.1 | 1.0 | 9.9 |
| Isaiah Collier (UTA) | 52% | 12.5<br><sub>-,-,18,-,10</sub> | 5.7<br><sub>-,-,11,-,3</sub> |  | 1.7<br><sub>-,-,4,-,1</sub> |  | 3.2<br><sub>-,-,5,-,5</sub> |  | 0.3<br><sub>-,-,2,-,1</sub> |  | 0.5 | 0.1 | 1.1 | 10.6 |
| Kyle Filipowski (UTA) | 91% | 9.7<br><sub>9,13,16,8,5</sub> | 5.1<br><sub>8,0,10,2,7</sub> |  | 3.2<br><sub>5,4,7,2,1</sub> |  | 1.1<br><sub>0,0,0,0,1</sub> |  | 0.3<br><sub>1,0,1,0,1</sub> |  | 0.4 | 0.2 | 0.7 | 9.4 |
| Mo Bamba (UTA) | 64% | 8.7<br><sub>-,-,3,-,5</sub> | 2.9<br><sub>-,-,0,-,2</sub> |  | 2.8<br><sub>-,-,0,-,1</sub> |  | 0.5<br><sub>-,-,0,-,1</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.7 | 0.4 | 6.2 |

</details>


### NOP @ LAL
Out: Luka Doncic (LAL), Bennedict Mathurin (NOP), Karlo Matkovic (NOP)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson AST under 3.5 | NOP @ LAL | draftkings | 2.08 | 2.08 | 1.69 | 59.0% | 44.9% | 48.1% | +0.0% | +22.8% | 0.0% |

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 91% | 32.5<br><sub>-,38,35,32,39</sub> | 21.6<br><sub>-,34,18,29,31</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>-,12,5,9,5</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>-,5,5,3,6</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 0.4<br><sub>-,2,0,2,1</sub> |  | 1.4 | 0.7 | 2.5 | 30.7 |
| Saddiq Bey | 99% | 28.8<br><sub>31,29,32,27,32</sub> | 13.7<br><sub>6,12,20,7,11</sub> |  | 4.3<br><sub>7,3,4,3,5</sub> |  | 2.2<br><sub>5,0,3,4,2</sub> |  | 1.8<br><sub>0,2,3,2,3</sub> |  | 0.9 | 0.2 | 1.1 | 20.3 |
| Michael Porter Jr. | 96% | 28.5<br><sub>37,38,41,32,42</sub> | 15.7<br><sub>23,24,35,21,21</sub> | 19.5 · –<br><sub>o 42% · u 58%</sub> | 5.3<br><sub>7,8,6,6,13</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>3,5,2,1,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.1<br><sub>4,6,6,5,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.3 | 1.8 | 22.9 |
| Jeremiah Fears | 99% | 28.3<br><sub>37,37,34,25,24</sub> | 14.5<br><sub>11,21,20,14,4</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>2,3,7,4,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.8<br><sub>5,6,10,3,2</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>1,0,0,2,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.3 | 0.4 | 2.7 | 23.1 |
| Jalen Green | 99% | 26.2<br><sub>-,-,-,28,31</sub> | 13.0<br><sub>-,-,-,19,12</sub> | 14.5 · –<br><sub>o 44% · u 56%</sub> | 3.3<br><sub>-,-,-,2,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>-,-,-,1,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>-,-,-,3,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.2 | 2.1 | 18.9 |
| Herbert Jones | 99% | 23.2<br><sub>32,-,-,15,29</sub> | 6.1<br><sub>2,-,-,3,3</sub> |  | 2.8<br><sub>5,-,-,3,3</sub> |  | 1.8<br><sub>2,-,-,1,1</sub> |  | 0.8<br><sub>0,-,-,1,1</sub> |  | 1.2 | 0.3 | 1.2 | 10.7 |
| Derik Queen | 99% | 19.6<br><sub>31,19,20,15,24</sub> | 10.3<br><sub>22,7,12,7,14</sub> |  | 6.1<br><sub>12,4,10,4,5</sub> |  | 1.9<br><sub>1,3,1,2,1</sub> |  | 0.4<br><sub>2,1,0,0,0</sub> |  | 0.9 | 0.8 | 2.0 | 18.2 |
| Yves Missi | 98% | 16.6<br><sub>12,-,17,13,20</sub> | 4.5<br><sub>2,-,2,2,7</sub> | 4.5 · –<br><sub>o 48% · u 52%</sub> | 5.6<br><sub>5,-,9,5,5</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 0.8<br><sub>0,-,1,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.3 | 0.8 | 0.8 | 10.9 |
| Trendon Watford | 91% | 12.9<br><sub>24,22,18,18,14</sub> | 4.2<br><sub>10,7,2,3,4</sub> |  | 2.5<br><sub>3,6,4,5,0</sub> |  | 1.1<br><sub>1,2,1,2,0</sub> |  | 0.1<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.3 | 0.9 | 7.8 |
| Bryce McGowens | 66% | 9.0<br><sub>11,34,31,15,-</sub> | 3.5<br><sub>3,18,22,10,-</sub> |  | 1.1<br><sub>3,2,6,1,-</sub> |  | 0.5<br><sub>1,2,3,0,-</sub> |  | 0.3<br><sub>0,4,3,2,-</sub> |  | 0.4 | 0.1 | 0.3 | 5.1 |
| DeAndre Jordan | 35% | 8.3<br><sub>-,26,-,-,-</sub> | 2.1<br><sub>-,3,-,-,-</sub> |  | 3.2<br><sub>-,11,-,-,-</sub> |  | 0.4<br><sub>-,1,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 5.7 |
| Terance Mann | 52% | 7.3<br><sub>-,-,-,5,-</sub> | 2.0<br><sub>-,-,-,2,-</sub> |  | 0.9<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |
| Jaron Pierre Jr. | 58% | 7.1<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 4.4 |
| AJ Johnson | 35% | 5.9<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.1 |
| Malik Dia | 48% | 5.6<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 3.8 |
| Julian Reese | 52% | 5.6<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 2.9 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 37.2<br><sub>37,40,38,39,35</sub> | 29.0<br><sub>27,18,19,26,34</sub> | 29.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>8,0,4,5,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 6.5<br><sub>6,4,4,6,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>3,3,2,2,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.5 | 3.7 | 39.9 |
| Walker Kessler | 99% | 33.1<br><sub>35,32,32,33,35</sub> | 15.0<br><sub>11,10,11,6,12</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 13.2<br><sub>16,12,10,11,12</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>2,1,0,6,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.9 | 2.4 | 2.0 | 30.5 |
| Quentin Grimes | 99% | 32.8<br><sub>24,22,32,21,39</sub> | 16.8<br><sub>7,6,14,14,24</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>1,1,2,1,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>0,4,4,2,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>1,1,2,2,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.9 | 0.4 | 2.1 | 24.6 |
| Jake LaRavia | 99% | 25.7<br><sub>26,25,19,21,24</sub> | 7.7<br><sub>5,5,2,11,2</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>6,7,4,2,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>2,2,2,1,3</sub> |  | 0.8<br><sub>1,1,0,2,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.3 | 0.7 | 1.1 | 14.6 |
| Matisse Thybulle | 99% | 24.7<br><sub>23,22,11,25,26</sub> | 8.4<br><sub>3,14,2,3,10</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>2,4,1,3,5</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>0,0,0,2,3</sub> |  | 1.4<br><sub>1,2,0,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 2.4 | 0.9 | 1.2 | 12.7 |
| Ziaire Williams | 99% | 22.4<br><sub>20,17,25,26,21</sub> | 9.7<br><sub>5,7,20,17,5</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>4,5,4,3,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>0,0,1,2,0</sub> |  | 1.4<br><sub>1,1,5,5,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.3 | 1.0 | 14.1 |
| Collin Sexton | 99% | 20.1<br><sub>15,10,12,11,20</sub> | 13.5<br><sub>6,2,9,7,16</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>2,2,3,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.8<br><sub>1,0,2,0,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>0,0,0,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.8 | 0.2 | 1.8 | 18.6 |
| Sandro Mamukelashvili | 99% | 19.2<br><sub>16,28,17,14,17</sub> | 9.2<br><sub>1,17,7,6,10</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>2,6,2,6,1</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>2,2,1,0,0</sub> |  | 1.2<br><sub>0,5,1,1,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.7 | 0.6 | 0.8 | 15.3 |
| Carson Cooper | 48% | 11.5<br><sub>-,-,-,-,13</sub> | 3.6<br><sub>-,-,-,-,4</sub> |  | 3.6<br><sub>-,-,-,-,4</sub> |  | 1.8<br><sub>-,-,-,-,4</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.3 | 0.7 | 8.9 |
| Jarred Vanderbilt | 76% | 11.3<br><sub>9,8,9,9,-</sub> | 2.6<br><sub>0,0,0,0,-</sub> |  | 3.3<br><sub>1,3,3,0,-</sub> |  | 0.9<br><sub>0,0,0,1,-</sub> |  | 0.1<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.3 | 0.5 | 6.9 |
| Cameron Carr | 38% | 9.0<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 5.3 |
| Kevon Looney | 16% | 8.8<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 3.3<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.3 | 6.0 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Adou Thiero | 63% | 8.6<br><sub>-,-,6,4,9</sub> | 2.4<br><sub>-,-,0,0,2</sub> |  | 2.1<br><sub>-,-,0,1,2</sub> |  | 0.7<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.4 | 0.5 | 5.1 |
| AK Okereke | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Jaden Hardy | 23% | 7.2<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.0 | 0.5 | 5.2 |
| Chris Manon | 52% | 6.2<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.2 | 3.4 |
| Bronny James | 36% | 5.8<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 2.5 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-14/`._
