# NBA model · Mon 14 Dec 2026 (US date)

Updated **Tue 15 Dec, 11:54 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-14/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kel'el Ware PTS under 14.5 | MIL @ DAL | pointsbetau | 2.00 | 1.90 | 1.66 | 60.2% | 50.3% | 52.6% | +5.2% | +20.3% | 1.3% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant AST over 9.5 (10+) | NYK @ HOU | draftkings | 26.00 | 18.35 | 8.73 | 11.5% | 3.6% | 5.5% | +41.7% | +197.8% | 0.4% |
| Devin Booker AST over 9.5 (10+) | ATL @ PHX | draftkings | 17.00 | 14.79 | 9.21 | 10.9% | 5.5% | 6.8% | +15.0% | +84.7% | 0.2% |
| Devin Booker PA over 44.5 (45+) | ATL @ PHX | draftkings | 13.80 | 12.03 | 7.52 | 13.3% | 6.8% | 8.3% | +14.7% | +83.5% | 0.3% |
| Devin Booker PA over 49.5 (50+) | ATL @ PHX | draftkings | 24.00 | 21.32 | 13.79 | 7.2% | 3.9% | 4.7% | +12.5% | +74.0% | 0.1% |
| Amen Thompson AST over 7.5 (8+) | NYK @ HOU | draftkings | 13.20 | 11.83 | 7.77 | 12.9% | 7.1% | 8.5% | +11.5% | +70.0% | 0.2% |
| Bones Hyland PTS over 29.5 (30+) | MIN @ UTA | draftkings | 16.80 | 15.11 | 9.95 | 10.1% | 5.6% | 6.6% | +11.2% | +68.8% | 0.2% |
| Reed Sheppard AST over 5.5 (6+) | NYK @ HOU | draftkings | 9.80 | 8.83 | 5.83 | 17.2% | 9.5% | 11.3% | +11.1% | +68.1% | 0.3% |
| Devin Booker PTS over 39.5 (40+) | ATL @ PHX | draftkings | 15.60 | 14.08 | 9.36 | 10.7% | 6.0% | 7.1% | +10.7% | +66.6% | 0.2% |
| Jalen Brunson PTS over 39.5 (40+) | NYK @ HOU | draftkings | 17.00 | 15.50 | 10.47 | 9.6% | 5.5% | 6.5% | +9.7% | +62.4% | 0.1% |
| Devin Booker AST over 7.5 (8+) | ATL @ PHX | draftkings | 5.96 | 5.44 | 3.69 | 27.1% | 15.7% | 18.4% | +9.6% | +61.7% | 0.5% |
| Amen Thompson PTS over 29.5 (30+) | NYK @ HOU | draftkings | 15.60 | 14.33 | 9.81 | 10.2% | 6.0% | 7.0% | +8.9% | +59.0% | 0.1% |
| Bones Hyland PTS over 24.5 (25+) | MIN @ UTA | draftkings | 7.50 | 6.92 | 4.78 | 20.9% | 12.5% | 14.4% | +8.4% | +56.8% | 0.3% |
| Austin Reaves PTS over 49.5 (50+) | NOP @ LAL | draftkings | 26.00 | 24.04 | 16.67 | 6.0% | 3.6% | 4.2% | +8.2% | +55.9% | 0.1% |
| Jalen Brunson PR over 44.5 (45+) | NYK @ HOU | draftkings | 19.00 | 17.73 | 12.53 | 8.0% | 4.9% | 5.6% | +7.2% | +51.6% | 0.1% |
| Austin Reaves PTS over 44.5 (45+) | NOP @ LAL | draftkings | 14.00 | 13.07 | 9.26 | 10.8% | 6.7% | 7.6% | +7.1% | +51.2% | 0.1% |
| Devin Booker PA over 39.5 (40+) | ATL @ PHX | draftkings | 6.38 | 6.01 | 4.34 | 23.0% | 14.6% | 16.6% | +6.1% | +47.0% | 0.3% |
| Nickeil Alexander-Walker PA over 39.5 (40+) | ATL @ PHX | draftkings | 14.00 | 13.19 | 9.53 | 10.5% | 6.7% | 7.6% | +6.1% | +46.9% | 0.1% |
| Dejounte Murray 3PM over 1.5 (2+) | ATL @ PHX | draftkings | 4.50 | 4.25 | 3.09 | 32.4% | 20.8% | 23.5% | +5.8% | +45.8% | 0.4% |
| Jusuf Nurkic PR over 24.5 (25+) | MIN @ UTA | draftkings | 9.00 | 8.55 | 6.27 | 16.0% | 10.4% | 11.7% | +5.3% | +43.6% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant AST over 5.5 (6+) | NYK @ HOU | draftkings | 3.16 | 2.82 | 1.83 | 54.8% | 29.6% | 35.5% | +12.2% | +73.1% | 1.4% |
| HOU to win | NYK @ HOU | draftkings | 1.87 | 1.73 | 2.44 | 41.0% | 57.7% | 57.7% | +7.9% | -23.4% | 2.0% |
| Kevin Durant AST over 4.5 (5+) | NYK @ HOU | draftkings | 2.07 | 1.97 | 1.44 | 69.5% | 45.1% | 50.9% | +5.3% | +43.8% | 1.2% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| MIA @ CHI | Tue 15 Dec 12:00 | 121.7–118.6 | MIA 59% | 1.71 / 2.41 | CHI +3.5 | 240.5 | CHI +8.5 covers 65%; o234.5 62% |
| MIL @ DAL | Tue 15 Dec 12:00 | 109.9–117.3 | MIL 30% | 3.32 / 1.43 | DAL -7.5 | 227.5 | DAL -7.5 covers 50%; o232.5 39% |
| GSW @ MEM | Tue 15 Dec 12:00 | 111.1–113.0 | GSW 45% | 2.24 / 1.81 | MEM -2.5 | 223.5 | MEM +1.5 covers 58%; o224.5 49% |
| NYK @ HOU | Tue 15 Dec 12:30 | 110.4–107.1 | NYK 59% | 1.69 / 2.44 | HOU +3.5 | 217.5 | HOU -1.5 covers 38%; o217.5 50% |
| ATL @ PHX | Tue 15 Dec 13:00 | 114.7–113.9 | ATL 52% | 1.91 / 2.10 | PHX +1.5 | 228.5 | PHX -1.5 covers 45%; o221.5 65% |
| MIN @ UTA | Tue 15 Dec 13:00 | 119.7–114.7 | MIN 64% | 1.56 / 2.78 | UTA +5.5 | 234.5 | UTA +6.5 covers 54%; o228.5 62% |
| NOP @ LAL | Tue 15 Dec 14:00 | 111.7–119.9 | NOP 29% | 3.50 / 1.40 | LAL -8.5 | 231.5 | LAL -7.5 covers 52%; o225.5 63% |

### MIA @ CHI
Out: Tobe Awaka (CHI), Leonard Miller (CHI), Jaylin Sellers (CHI), Caleb Wilson (CHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Pelle Larsson PTS under 10.5 | MIA @ CHI | pointsbetau | 2.05 | 1.96 | 1.68 | 59.7% | 48.3% | 51.0% | +4.5% | +22.3% | 1.1% |
| Giannis Antetokounmpo PTS under 29.5 | MIA @ CHI | betright | 2.00 | 1.93 | 1.69 | 59.0% | 49.7% | 51.9% | +3.8% | +18.0% | 0.9% |
| Klay Thompson PTS under 13.5 | MIA @ CHI | draftkings | 1.86 | 1.82 | 1.56 | 64.2% | 51.9% | 54.8% | +2.1% | +19.5% | 0.6% |
| Norman Powell PTS over 17.5 (18+) | MIA @ CHI | sportsbet | 2.00 | 1.99 | 1.84 | 54.2% | 49.1% | 50.3% | +0.7% | +8.5% | 0.2% |

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell | 100% | 34.7<br><sub>37,37,34,24,38</sub> | 13.8<br><sub>16,16,11,7,15</sub> | 13.5 · 14.5<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>2,2,2,3,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 8.6<br><sub>9,12,8,5,7</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>3,2,1,1,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.4 | 0.3 | 2.2 | 25.0 |
| Bam Adebayo | 100% | 33.5<br><sub>36,35,34,23,31</sub> | 19.4<br><sub>8,23,20,20,11</sub> | 18.5 · 19.5<br><sub>o 48% · u 52%</sub> | 9.9<br><sub>10,13,1,11,14</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>5,9,1,6,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.3<br><sub>0,2,1,3,0</sub> |  | 1.4 | 0.7 | 1.6 | 33.2 |
| Giannis Antetokounmpo | 100% | 32.5<br><sub>32,34,-,27,33</sub> | 28.5<br><sub>27,29,-,21,23</sub> | 29.5 · 29.5<br><sub>o 48% · u 52%</sub> | 12.2<br><sub>9,13,-,4,16</sub> | 12.5<br><sub>o 46% · u 54%</sub> | 5.6<br><sub>5,3,-,7,7</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 0.5<br><sub>2,1,-,0,1</sub> | 0.5<br><sub>o 40% · u 60%</sub> | 1.1 | 1.0 | 3.1 | 46.4 |
| Pelle Larsson | 100% | 25.6<br><sub>29,17,29,23,-</sub> | 10.0<br><sub>13,0,14,10,-</sub> | 11.5 · 10.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>1,1,6,1,-</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.9<br><sub>3,2,2,1,-</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.9<br><sub>1,0,0,0,-</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.2 | 1.5 | 16.0 |
| Klay Thompson | 100% | 23.5<br><sub>28,29,19,23,22</sub> | 12.1<br><sub>27,18,6,12,15</sub> | 13.5 · 13.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>3,4,1,4,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.9<br><sub>1,1,4,5,0</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 2.4<br><sub>7,3,0,4,3</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.6 | 0.6 | 0.8 | 16.1 |
| Ryan Conwell | 98% | 21.1<br><sub>23,27,20,19,28</sub> | 8.4<br><sub>4,13,8,19,17</sub> | 7.5 · 7.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>5,2,3,0,4</sub> |  | 1.4<br><sub>2,3,1,1,0</sub> |  | 1.3<br><sub>0,3,2,5,4</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.2 | 0.9 | 12.3 |
| Andrew Wiggins | 99% | 20.7<br><sub>23,18,21,22,19</sub> | 8.4<br><sub>5,8,10,12,5</sub> | 7.5 · 7.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>4,1,5,3,0</sub> |  | 1.5<br><sub>1,0,2,3,0</sub> |  | 1.1<br><sub>1,1,2,2,1</sub> |  | 0.8 | 0.6 | 0.8 | 12.6 |
| Bobby Portis | 99% | 15.0<br><sub>17,14,17,21,15</sub> | 7.0<br><sub>2,8,11,10,12</sub> | 7.5 · 7.5<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>5,8,6,5,7</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 0.8<br><sub>1,1,0,0,0</sub> |  | 0.9<br><sub>0,2,1,2,4</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.5 | 0.2 | 0.6 | 12.3 |
| Nikola Jovic | 76% | 12.9<br><sub>5,13,27,13,17</sub> | 5.0<br><sub>1,0,12,8,6</sub> |  | 2.6<br><sub>2,1,5,2,4</sub> |  | 1.8<br><sub>0,3,9,3,1</sub> |  | 0.6<br><sub>0,0,2,2,2</sub> |  | 0.5 | 0.3 | 0.7 | 9.4 |
| Myron Gardner | 91% | 12.5<br><sub>10,15,15,3,27</sub> | 4.0<br><sub>2,10,6,0,0</sub> |  | 2.9<br><sub>2,0,4,0,7</sub> |  | 1.0<br><sub>0,0,0,0,3</sub> |  | 0.4<br><sub>0,2,0,0,0</sub> |  | 0.4 | 0.3 | 0.5 | 8.0 |
| Dru Smith | 58% | 9.2<br><sub>-,-,3,23,10</sub> | 2.8<br><sub>-,-,0,6,0</sub> |  | 1.4<br><sub>-,-,0,4,1</sub> |  | 1.5<br><sub>-,-,0,6,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.9 | 0.2 | 0.5 | 5.7 |
| Tim Hardaway Jr. | 35% | 8.2<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.8 |
| Simone Fontecchio | 52% | 8.0<br><sub>-,-,17,8,-</sub> | 4.1<br><sub>-,-,10,6,-</sub> |  | 1.5<br><sub>-,-,3,0,-</sub> |  | 0.6<br><sub>-,-,1,1,-</sub> |  | 0.5<br><sub>-,-,2,2,-</sub> |  | 0.3 | 0.1 | 0.3 | 6.2 |
| Keshad Johnson | 52% | 6.0<br><sub>-,-,-,6,-</sub> | 2.9<br><sub>-,-,-,0,-</sub> |  | 1.5<br><sub>-,-,-,2,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.7 |
| Nick Richards | 48% | 5.7<br><sub>-,-,4,7,-</sub> | 2.4<br><sub>-,-,2,8,-</sub> |  | 2.3<br><sub>-,-,2,3,-</sub> |  | 0.3<br><sub>-,-,0,1,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.1 | 0.3 | 0.5 | 5.0 |
| Vladislav Goldin | 38% | 5.3<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.5 | 0.5 | 4.2 |
| Tre Donaldson | 48% | 5.3<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.9 | 3.0 |

</details>

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matas Buzelis | 100% | 28.3<br><sub>32,30,21,26,37</sub> | 16.5<br><sub>26,16,8,10,18</sub> | 15.5 · 15.5<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>5,4,4,2,8</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>3,3,3,5,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.2<br><sub>3,1,2,2,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.7 | 1.0 | 2.0 | 23.9 |
| Norman Powell | 100% | 27.5<br><sub>-,-,-,26,-</sub> | 19.5<br><sub>-,-,-,14,-</sub> | 17.5 · 17.5<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>-,-,-,1,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>-,-,-,2,-</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 2.2<br><sub>-,-,-,1,-</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.0 | 0.2 | 1.9 | 24.7 |
| Josh Giddey | 100% | 26.5<br><sub>31,26,-,32,26</sub> | 11.6<br><sub>6,12,-,18,9</sub> | 11.5 · 11.5<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>4,7,-,8,3</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 8.0<br><sub>12,5,-,4,11</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>0,2,-,3,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.8 | 0.5 | 2.5 | 25.8 |
| Isaac Okoro | 100% | 25.0<br><sub>27,18,19,34,28</sub> | 8.3<br><sub>2,5,1,9,18</sub> | 8.5 · 8.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>5,0,4,3,7</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>2,3,2,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0<br><sub>0,1,0,1,3</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.8 | 0.4 | 0.8 | 13.0 |
| Jalen Smith | 100% | 24.1<br><sub>31,26,18,24,24</sub> | 11.9<br><sub>26,13,2,14,4</sub> | 11.5 · 11.5<br><sub>o 51% · u 49%</sub> | 7.5<br><sub>1,10,5,9,10</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>4,4,1,1,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>6,2,0,3,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.6 | 0.7 | 1.2 | 21.3 |
| Tre Jones | 99% | 20.1<br><sub>20,19,24,20,25</sub> | 11.8<br><sub>16,13,10,17,11</sub> | 11.5 · 11.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>3,4,5,3,0</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 4.3<br><sub>7,1,6,1,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 0.4<br><sub>0,0,0,1,0</sub> |  | 0.9 | 0.2 | 1.2 | 18.6 |
| Nic Claxton | 98% | 19.3<br><sub>17,17,18,24,24</sub> | 7.6<br><sub>4,4,11,5,15</sub> | 6.5 · 6.5<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>3,5,3,6,5</sub> | 5.5<br><sub>o 42% · u 57%</sub> | 1.5<br><sub>3,0,0,2,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.7 | 1.0 | 13.8 |
| Buddy Hield | 96% | 18.7<br><sub>17,30,16,22,18</sub> | 9.7<br><sub>6,17,11,10,14</sub> |  | 2.8<br><sub>1,8,1,5,3</sub> |  | 1.6<br><sub>0,1,0,1,1</sub> |  | 1.7<br><sub>2,5,3,1,4</sub> |  | 0.7 | 0.2 | 0.9 | 14.1 |
| Patrick Williams | 97% | 16.0<br><sub>17,14,18,18,16</sub> | 5.4<br><sub>8,6,5,0,3</sub> |  | 2.3<br><sub>6,1,1,1,0</sub> |  | 1.2<br><sub>0,0,2,3,2</sub> |  | 0.7<br><sub>2,2,1,0,1</sub> |  | 0.5 | 0.3 | 0.8 | 9.0 |
| Jordan Hawkins | 91% | 15.5<br><sub>31,21,12,-,28</sub> | 7.4<br><sub>18,0,3,-,19</sub> |  | 1.8<br><sub>4,1,1,-,1</sub> |  | 1.1<br><sub>3,2,3,-,0</sub> |  | 1.0<br><sub>5,0,0,-,3</sub> |  | 0.4 | 0.2 | 0.6 | 10.3 |
| Noa Essengue | 98% | 12.1<br><sub>17,25,19,13,15</sub> | 5.6<br><sub>11,9,6,9,4</sub> |  | 2.7<br><sub>5,4,3,2,3</sub> |  | 0.7<br><sub>1,0,1,0,1</sub> |  | 0.6<br><sub>2,1,2,1,0</sub> |  | 0.5 | 0.2 | 0.8 | 9.0 |
| Zach Collins | 52% | 8.8<br><sub>-,3,12,-,-</sub> | 3.8<br><sub>-,5,7,-,-</sub> |  | 2.3<br><sub>-,1,1,-,-</sub> |  | 1.0<br><sub>-,1,0,-,-</sub> |  | 0.3<br><sub>-,1,1,-,-</sub> |  | 0.2 | 0.3 | 0.6 | 7.1 |
| Orlando Robinson | 25% | 6.6<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.2 |
| Dailyn Swain | 52% | 6.6<br><sub>-,3,24,-,-</sub> | 2.8<br><sub>-,0,12,-,-</sub> |  | 0.9<br><sub>-,0,2,-,-</sub> |  | 0.9<br><sub>-,1,3,-,-</sub> |  | 0.2<br><sub>-,0,2,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.6 |
| Drew Peterson | 52% | 5.5<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.0 |

</details>


### MIL @ DAL
Out: Sergio de Larrea (DAL), Kyrie Irving (DAL), Dereck Lively II (DAL), Kasparas Jakucionis (MIL), Jaime Jaquez Jr. (MIL), Kam Jones (MIL), Kyle Kuzma (MIL), Myles Turner (MIL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kel'el Ware PTS under 14.5 | MIL @ DAL | pointsbetau | 2.00 | 1.90 | 1.66 | 60.2% | 50.3% | 52.6% | +5.2% | +20.3% | 1.3% |
| Daniel Gafford PTS over 11.5 (12+) | MIL @ DAL | betright | 1.88 | 1.87 | 1.71 | 58.4% | 51.9% | 53.5% | +0.4% | +9.7% | 0.1% |

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 100% | 34.9<br><sub>32,35,30,38,32</sub> | 23.5<br><sub>19,19,20,25,17</sub> | 22.5 · 22.5<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>3,5,4,5,1</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>6,7,3,7,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>2,3,4,5,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.3 | 3.3 | 34.1 |
| Kel'el Ware | 100% | 29.6<br><sub>29,30,32,28,27</sub> | 13.8<br><sub>20,18,8,9,13</sub> | 14.5 · 14.5<br><sub>o 47% · u 53%</sub> | 10.6<br><sub>11,13,9,10,9</sub> | 10.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>5,2,1,1,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>2,0,0,3,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.9 | 1.5 | 1.7 | 26.1 |
| Ryan Rollins | 100% | 28.9<br><sub>34,33,29,17,20</sub> | 14.8<br><sub>21,13,12,4,5</sub> | 13.5 · 13.5<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>7,0,5,1,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.1<br><sub>8,6,5,2,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>5,3,2,0,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.3 | 0.4 | 2.6 | 24.3 |
| Nate Ament | 100% | 27.2<br><sub>16,10,16,25,23</sub> | 9.5<br><sub>0,0,2,19,4</sub> | 8.5 · 8.5<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>2,1,0,5,4</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 1.2<br><sub>1,0,1,2,0</sub> |  | 0.9<br><sub>0,0,0,1,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.8 | 0.5 | 1.4 | 15.5 |
| Brayden Burries | 99% | 26.9<br><sub>15,19,22,26,25</sub> | 13.3<br><sub>7,10,7,13,14</sub> | 13.5 · 12.5<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>5,9,3,8,1</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>3,1,5,2,4</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.3<br><sub>0,1,1,1,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.2 | 1.7 | 22.8 |
| Pete Nance | 98% | 26.8<br><sub>19,18,13,22,29</sub> | 8.6<br><sub>7,8,5,10,12</sub> |  | 4.4<br><sub>5,5,2,3,3</sub> |  | 2.1<br><sub>3,2,0,1,3</sub> |  | 1.4<br><sub>1,2,1,2,4</sub> |  | 0.7 | 0.5 | 0.9 | 15.1 |
| Caris LeVert | 100% | 22.2<br><sub>16,-,4,-,5</sub> | 7.6<br><sub>6,-,0,-,0</sub> |  | 2.9<br><sub>1,-,0,-,0</sub> |  | 2.4<br><sub>1,-,0,-,1</sub> |  | 0.7<br><sub>0,-,0,-,0</sub> |  | 1.0 | 0.6 | 1.1 | 12.8 |
| Ousmane Dieng | 86% | 22.0<br><sub>31,23,26,11,17</sub> | 8.5<br><sub>17,7,9,4,2</sub> | 8.5 · 8.5<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>7,3,6,1,1</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>7,4,6,1,5</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.1<br><sub>3,1,1,1,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.6 | 0.3 | 1.3 | 15.9 |
| AJ Green | 91% | 18.7<br><sub>23,20,17,15,15</sub> | 7.1<br><sub>17,12,13,5,6</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>3,4,2,1,1</sub> |  | 1.4<br><sub>2,2,1,1,2</sub> |  | 1.4<br><sub>5,4,4,1,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.4 | 0.1 | 0.6 | 10.5 |
| Cormac Ryan | 58% | 18.3<br><sub>-,-,-,-,5</sub> | 8.0<br><sub>-,-,-,-,6</sub> |  | 2.4<br><sub>-,-,-,-,2</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 1.2<br><sub>-,-,-,-,2</sub> |  | 0.7 | 0.2 | 1.2 | 11.8 |
| Jericho Sims | 52% | 15.2<br><sub>-,-,7,-,12</sub> | 2.9<br><sub>-,-,1,-,2</sub> |  | 4.1<br><sub>-,-,1,-,6</sub> |  | 1.2<br><sub>-,-,0,-,1</sub> |  | 0.0<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.3 | 0.9 | 8.2 |
| Gary Trent Jr. | 43% | 15.2<br><sub>-,-,-,-,-</sub> | 6.3<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.1 | 0.6 | 8.3 |

</details>

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 100% | 36.5<br><sub>42,31,40,41,37</sub> | 28.3<br><sub>34,17,28,38,25</sub> | 28.5 · 28.5<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>7,7,8,7,8</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 7.8<br><sub>8,5,10,8,10</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>1,2,1,2,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.8 | 1.1 | 3.1 | 43.3 |
| P.J. Washington | 100% | 32.6<br><sub>25,21,44,39,28</sub> | 15.9<br><sub>7,11,19,18,15</sub> | 15.5 · 15.5<br><sub>o 50% · u 50%</sub> | 7.3<br><sub>6,7,8,8,5</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>1,2,0,2,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>1,1,4,4,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.9 | 1.6 | 25.0 |
| Daniel Gafford | 100% | 27.9<br><sub>21,18,33,33,31</sub> | 13.7<br><sub>8,2,5,32,22</sub> | 12.5 · 11.5<br><sub>o 53% · u 47%</sub> | 8.3<br><sub>8,1,8,11,9</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>1,3,0,5,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.3<br><sub>0,0,0,3,2</sub> | 0.5<br><sub>o 19% · u 81%</sub> | 1.1 | 1.8 | 1.4 | 24.3 |
| Zaccharie Risacher | 99% | 23.2<br><sub>31,25,22,23,15</sub> | 8.9<br><sub>10,3,6,6,3</sub> | 9.5 · 8.5<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>6,2,2,4,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.3<br><sub>1,1,0,2,1</sub> |  | 1.0<br><sub>1,1,0,0,1</sub> |  | 1.0 | 0.7 | 0.9 | 14.8 |
| Caleb Martin | 100% | 22.7<br><sub>14,-,-,-,16</sub> | 7.3<br><sub>5,-,-,-,7</sub> | 6.5 · 6.5<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>3,-,-,-,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>4,-,-,-,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.9<br><sub>1,-,-,-,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.1 | 0.3 | 0.8 | 13.7 |
| Santi Aldama | 100% | 22.7<br><sub>12,22,2,32,21</sub> | 10.7<br><sub>6,17,0,5,10</sub> | 10.5 · 9.5<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>3,4,0,11,3</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>2,0,0,3,1</sub> |  | 1.3<br><sub>0,1,0,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.5 | 1.0 | 18.1 |
| Naji Marshall | 98% | 20.7<br><sub>31,20,19,5,19</sub> | 10.8<br><sub>14,9,4,0,9</sub> | 12.5 · 12.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>2,1,5,1,1</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.7<br><sub>5,0,2,0,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 0.8<br><sub>2,0,0,0,1</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.1 | 1.2 | 16.3 |
| Max Christie | 99% | 18.6<br><sub>20,22,16,17,14</sub> | 7.9<br><sub>16,17,7,3,3</sub> |  | 2.2<br><sub>3,4,0,2,1</sub> |  | 1.3<br><sub>2,1,0,0,1</sub> |  | 1.3<br><sub>2,5,1,1,1</sub> |  | 0.5 | 0.3 | 0.8 | 11.4 |
| Morez Johnson Jr. | 99% | 17.0<br><sub>26,23,15,14,18</sub> | 7.0<br><sub>4,8,10,4,9</sub> | 7.5 · 6.5<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>4,4,3,2,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>4,2,1,1,2</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.2 | 1.0 | 12.4 |
| Walter Clayton Jr. | 98% | 16.0<br><sub>18,18,12,5,4</sub> | 6.5<br><sub>9,2,2,0,8</sub> |  | 2.1<br><sub>0,2,2,0,0</sub> |  | 2.9<br><sub>3,4,1,1,0</sub> |  | 0.8<br><sub>1,0,0,0,2</sub> |  | 0.5 | 0.2 | 1.2 | 11.5 |
| Marcus Sasser | 48% | 11.9<br><sub>-,1,-,-,-</sub> | 5.0<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 1.6<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 7.6 |
| Moussa Cisse | 52% | 6.7<br><sub>-,5,-,-,2</sub> | 2.2<br><sub>-,0,-,-,0</sub> |  | 2.5<br><sub>-,0,-,-,1</sub> |  | 0.2<br><sub>-,0,-,-,0</sub> |  | 0.0<br><sub>-,0,-,-,0</sub> |  | 0.3 | 0.5 | 0.3 | 5.0 |

</details>


### GSW @ MEM
Out: Cameron Boozer (MEM), GG Jackson (MEM), Ty Jerome (MEM), Jimmy Butler III (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Draymond Green PTS over 4.5 (5+) | GSW @ MEM | draftkings | 2.02 | 1.92 | 1.71 | 58.5% | 50.0% | 52.0% | +5.0% | +18.2% | 1.2% |
| Stephen Curry PTS under 24.5 | GSW @ MEM | draftkings | 1.93 | 1.86 | 1.59 | 62.9% | 50.9% | 53.8% | +3.5% | +21.1% | 0.9% |
| Cedric Coward PTS under 18.5 | GSW @ MEM | sportsbet | 1.96 | 1.92 | 1.59 | 63.1% | 48.7% | 52.1% | +2.2% | +23.7% | 0.6% |
| Cam Spencer PTS under 16.5 | GSW @ MEM | pointsbetau | 1.95 | 1.92 | 1.61 | 62.0% | 48.9% | 52.0% | +1.5% | +21.0% | 0.4% |
| Yaxel Lendeborg PTS under 18.5 | GSW @ MEM | betright | 1.88 | 1.86 | 1.58 | 63.1% | 50.9% | 53.8% | +1.0% | +18.5% | 0.3% |
| Yaxel Lendeborg PTS under 17.5 | GSW @ MEM | pointsbetau | 2.00 | 1.99 | 1.72 | 58.1% | 47.8% | 50.3% | +0.5% | +16.3% | 0.1% |
| Gui Santos PTS over 8.5 (9+) | GSW @ MEM | pointsbetau | 2.05 | 2.04 | 1.98 | 50.5% | 48.4% | 48.9% | +0.2% | +3.6% | 0.1% |

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 100% | 32.4<br><sub>34,36,37,33,37</sub> | 15.2<br><sub>24,21,12,23,24</sub> | 14.5 · 14.5<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>2,3,9,7,6</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.8<br><sub>2,5,1,7,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>5,3,3,3,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.3 | 1.6 | 23.9 |
| Yaxel Lendeborg | 100% | 31.4<br><sub>38,34,26,33,36</sub> | 17.0<br><sub>26,22,8,25,27</sub> | 18.5 · 18.5<br><sub>o 46% · u 54%</sub> | 7.1<br><sub>8,8,9,9,7</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>6,3,4,8,9</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>3,4,0,0,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.8 | 2.8 | 28.1 |
| Stephen Curry | 100% | 27.8<br><sub>-,-,31,27,30</sub> | 22.6<br><sub>-,-,47,23,24</sub> | 24.5 · 24.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>-,-,2,1,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 4.1<br><sub>-,-,3,6,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 3.9<br><sub>-,-,9,6,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.3 | 2.2 | 30.1 |
| Draymond Green | 100% | 23.7<br><sub>26,24,26,-,-</sub> | 5.6<br><sub>6,7,5,-,-</sub> | 4.5 · 4.5<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>5,0,10,-,-</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>2,1,9,-,-</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 0.7<br><sub>2,1,0,-,-</sub> | 0.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.7 | 2.1 | 15.1 |
| Gui Santos | 100% | 22.7<br><sub>17,25,22,24,25</sub> | 9.2<br><sub>4,9,13,16,6</sub> | 8.5 · 8.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>0,5,8,1,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>2,3,1,6,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0<br><sub>0,1,2,4,0</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.8 | 0.4 | 1.6 | 15.8 |
| De'Anthony Melton | 84% | 21.3<br><sub>30,24,22,-,24</sub> | 8.7<br><sub>3,13,6,-,10</sub> | 6.5 · 7.5<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>6,1,5,-,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.8<br><sub>9,3,3,-,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>1,1,0,-,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.5 | 1.6 | 14.6 |
| Charles Bassey | 99% | 17.6<br><sub>23,22,18,21,24</sub> | 8.4<br><sub>17,7,14,14,12</sub> | 8.5 · 8.5<br><sub>o 46% · u 54%</sub> | 7.0<br><sub>12,6,11,9,7</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 0.9<br><sub>0,3,1,0,3</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.3 | 16.4 |
| Georges Niang | 99% | 16.1<br><sub>20,14,25,24,18</sub> | 6.1<br><sub>9,5,2,9,6</sub> |  | 2.2<br><sub>4,0,4,3,2</sub> |  | 1.0<br><sub>2,0,0,4,0</sub> |  | 0.9<br><sub>3,1,0,1,2</sub> |  | 0.3 | 0.2 | 0.8 | 9.3 |
| Al Horford | 99% | 14.7<br><sub>16,16,7,22,21</sub> | 4.6<br><sub>2,5,0,12,5</sub> |  | 3.4<br><sub>7,5,3,4,4</sub> |  | 1.7<br><sub>1,3,0,4,2</sub> |  | 0.6<br><sub>0,1,0,4,1</sub> |  | 0.3 | 0.8 | 0.5 | 9.8 |
| Brandon Williams | 96% | 14.3<br><sub>14,18,15,18,13</sub> | 8.3<br><sub>9,15,13,12,2</sub> |  | 1.9<br><sub>3,4,1,3,0</sub> |  | 2.2<br><sub>5,2,1,2,0</sub> |  | 0.5<br><sub>1,1,0,1,0</sub> |  | 0.5 | 0.2 | 1.1 | 12.4 |
| Gary Payton II | 96% | 12.2<br><sub>12,14,-,14,10</sub> | 4.8<br><sub>2,6,-,0,0</sub> |  | 2.3<br><sub>1,2,-,3,4</sub> |  | 0.9<br><sub>1,0,-,1,2</sub> |  | 0.3<br><sub>0,0,-,0,0</sub> |  | 0.6 | 0.2 | 0.6 | 8.0 |
| Will Richard | 76% | 9.8<br><sub>9,12,9,18,-</sub> | 2.9<br><sub>3,0,0,2,-</sub> |  | 1.3<br><sub>2,4,0,4,-</sub> |  | 0.6<br><sub>1,2,3,0,-</sub> |  | 0.2<br><sub>1,0,0,0,-</sub> |  | 0.5 | 0.1 | 0.3 | 4.8 |
| LJ Cryer | 52% | 6.6<br><sub>-,-,-,3,-</sub> | 3.3<br><sub>-,-,-,6,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,2,-</sub> |  | 0.1 | 0.0 | 0.3 | 4.5 |
| Graham Ike | 86% | 6.0<br><sub>-,-,2,-,2</sub> | 2.5<br><sub>-,-,0,-,0</sub> |  | 1.4<br><sub>-,-,1,-,0</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.3 | 0.3 | 4.5 |
| Malevy Leons | 48% | 5.6<br><sub>-,-,-,3,-</sub> | 1.9<br><sub>-,-,-,0,-</sub> |  | 1.1<br><sub>-,-,-,2,-</sub> |  | 0.4<br><sub>-,-,-,2,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.3 |

</details>

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 100% | 29.0<br><sub>29,32,28,34,30</sub> | 17.0<br><sub>24,12,9,17,25</sub> | 18.5 · 18.5<br><sub>o 48% · u 52%</sub> | 7.3<br><sub>3,10,8,8,11</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>4,3,2,4,7</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>4,2,1,3,6</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.5 | 2.3 | 28.0 |
| Cam Spencer | 100% | 28.8<br><sub>27,28,32,37,29</sub> | 15.4<br><sub>21,10,24,15,25</sub> | 16.5 · 16.5<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>0,7,5,6,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 7.2<br><sub>7,5,7,6,8</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>1,2,5,1,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.2 | 1.9 | 25.9 |
| Jaylen Wells | 100% | 24.4<br><sub>27,23,26,26,20</sub> | 10.8<br><sub>5,10,9,7,8</sub> | 9.5 · 10.5<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>4,3,6,4,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>0,2,1,1,3</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>1,2,2,1,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.2 | 0.8 | 15.5 |
| Kris Murray | 100% | 24.0<br><sub>30,30,27,23,28</sub> | 6.3<br><sub>7,3,9,5,8</sub> | 5.5 · 5.5<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>7,7,7,1,9</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>3,0,4,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.6<br><sub>1,0,1,1,1</sub> | 0.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.5 | 0.9 | 12.0 |
| Zach Edey | 100% | 20.9<br><sub>-,22,22,19,23</sub> | 9.7<br><sub>-,8,9,5,19</sub> | 10.5 · 10.5<br><sub>o 46% · u 54%</sub> | 7.7<br><sub>-,5,7,11,8</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.0<br><sub>-,0,1,1,2</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.4 | 18.4 |
| Taylor Hendricks | 98% | 20.2<br><sub>23,22,18,28,21</sub> | 9.3<br><sub>13,12,8,10,6</sub> | 8.5 · 8.5<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>6,4,5,7,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>2,0,0,2,0</sub> |  | 1.1<br><sub>3,2,1,0,0</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.8 | 0.4 | 1.1 | 14.5 |
| Jerami Grant | 99% | 19.3<br><sub>-,-,-,-,17</sub> | 10.0<br><sub>-,-,-,-,7</sub> |  | 1.8<br><sub>-,-,-,-,1</sub> |  | 1.4<br><sub>-,-,-,-,2</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.5 | 0.4 | 1.1 | 13.3 |
| Isaiah Stewart | 99% | 18.0<br><sub>23,18,21,20,19</sub> | 9.0<br><sub>9,6,13,8,10</sub> | 9.5 · 9.5<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>7,5,7,6,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 0.8<br><sub>0,0,2,0,0</sub> |  | 0.6<br><sub>1,0,0,0,1</sub> | 0.5<br><sub>o 50% · u 50%</sub> | 0.3 | 1.0 | 1.1 | 14.0 |
| Javon Small | 98% | 16.9<br><sub>15,16,8,11,19</sub> | 8.3<br><sub>4,4,6,5,17</sub> |  | 2.7<br><sub>5,3,3,3,5</sub> |  | 3.5<br><sub>4,1,1,3,9</sub> |  | 0.9<br><sub>0,1,0,1,3</sub> |  | 0.7 | 0.1 | 1.2 | 14.5 |
| Scotty Pippen Jr. | 98% | 16.7<br><sub>-,-,-,19,14</sub> | 8.3<br><sub>-,-,-,11,6</sub> |  | 2.2<br><sub>-,-,-,1,3</sub> |  | 3.0<br><sub>-,-,-,1,3</sub> |  | 0.8<br><sub>-,-,-,2,0</sub> |  | 1.0 | 0.2 | 1.8 | 13.5 |
| Jahmai Mashack | 88% | 13.1<br><sub>12,16,23,11,11</sub> | 3.1<br><sub>0,5,0,0,0</sub> |  | 1.8<br><sub>3,4,4,2,2</sub> |  | 1.5<br><sub>0,3,0,2,1</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.7 | 0.3 | 0.8 | 6.4 |
| Olivier-Maxence Prosper | 88% | 8.9<br><sub>12,-,6,12,4</sub> | 4.7<br><sub>0,-,0,8,3</sub> |  | 1.7<br><sub>1,-,2,1,0</sub> |  | 0.5<br><sub>2,-,0,0,0</sub> |  | 0.3<br><sub>0,-,0,1,0</sub> |  | 0.3 | 0.1 | 0.4 | 6.8 |
| Quinten Post | 67% | 6.2<br><sub>-,-,2,1,4</sub> | 2.5<br><sub>-,-,0,0,2</sub> |  | 1.4<br><sub>-,-,1,1,1</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.2 |
| Lawson Lovering | 80% | 6.0<br><sub>14,3,2,-,-</sub> | 1.8<br><sub>2,2,0,-,-</sub> |  | 1.4<br><sub>3,0,1,-,-</sub> |  | 0.3<br><sub>1,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 3.5 |

</details>


### NYK @ HOU
Out: Alperen Sengun (HOU), Fred VanVleet (HOU), Jordan Clarkson (NYK), Miles McBride (NYK)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Reed Sheppard PTS over 10.5 (11+) | NYK @ HOU | draftkings | 1.96 | 1.89 | 1.60 | 62.5% | 50.1% | 53.0% | +4.0% | +22.6% | 1.1% |
| Karl-Anthony Towns PTS under 20.5 | NYK @ HOU | pointsbetau | 1.95 | 1.91 | 1.73 | 57.9% | 50.8% | 52.5% | +2.5% | +13.0% | 0.7% |
| Marcus Smart PTS under 10.5 | NYK @ HOU | sportsbet | 1.96 | 1.94 | 1.75 | 57.0% | 49.9% | 51.6% | +1.2% | +11.8% | 0.3% |
| Reed Sheppard PR over 12.5 (13+) | NYK @ HOU | draftkings | 1.89 | 1.89 | 1.56 | 64.2% | 49.4% | 52.9% | +0.1% | +21.5% | 0.0% |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 35.8<br><sub>35,38,38,37,37</sub> | 25.6<br><sub>27,13,37,22,24</sub> | 23.5 · 24.5<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>4,3,3,1,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 6.2<br><sub>6,9,7,5,6</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>1,1,3,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.1 | 2.6 | 35.0 |
| OG Anunoby | 99% | 33.3<br><sub>35,37,-,-,26</sub> | 16.2<br><sub>17,20,-,-,21</sub> | 15.5 · 14.5<br><sub>o 52% · u 48%</sub> | 5.3<br><sub>1,12,-,-,8</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>1,7,-,-,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>1,3,-,-,7</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.6 | 0.8 | 1.6 | 23.4 |
| Karl-Anthony Towns | 99% | 32.8<br><sub>32,-,33,38,31</sub> | 20.0<br><sub>23,-,20,33,15</sub> | 20.5 · 19.5<br><sub>o 47% · u 53%</sub> | 11.2<br><sub>13,-,13,10,15</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>7,-,2,6,1</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>2,-,1,3,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.8 | 2.7 | 35.2 |
| Mikal Bridges | 99% | 31.9<br><sub>37,35,31,33,38</sub> | 12.7<br><sub>22,16,11,20,16</sub> | 11.5 · 11.5<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>4,3,2,4,7</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 3.1<br><sub>7,2,8,2,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>2,4,1,1,4</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.5 | 1.2 | 19.2 |
| Josh Hart | 99% | 31.1<br><sub>-,35,34,27,32</sub> | 9.4<br><sub>-,17,15,11,2</sub> | 9.5 · 9.5<br><sub>o 47% · u 53%</sub> | 6.1<br><sub>-,5,8,2,5</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>-,3,4,5,1</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>-,5,3,1,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.3 | 0.2 | 1.4 | 19.6 |
| Landry Shamet | 99% | 27.9<br><sub>28,28,34,35,26</sub> | 9.9<br><sub>7,11,15,15,3</sub> | 8.5 · 8.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>5,3,2,7,2</sub> |  | 1.5<br><sub>5,3,2,1,1</sub> |  | 1.7<br><sub>2,2,3,4,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.1 | 0.8 | 13.6 |
| Tyler Kolek | 63% | 12.7<br><sub>10,-,-,-,17</sub> | 4.5<br><sub>2,-,-,-,11</sub> |  | 1.6<br><sub>0,-,-,-,1</sub> |  | 3.0<br><sub>3,-,-,-,4</sub> |  | 0.4<br><sub>0,-,-,-,1</sub> |  | 0.4 | 0.1 | 0.7 | 9.1 |
| Andre Drummond | 99% | 12.2<br><sub>-,-,13,10,12</sub> | 3.6<br><sub>-,-,6,0,2</sub> |  | 4.8<br><sub>-,-,5,1,5</sub> |  | 0.7<br><sub>-,-,1,0,0</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.5 | 0.7 | 9.1 |
| Mohamed Diawara | 88% | 11.2<br><sub>18,18,21,12,11</sub> | 3.7<br><sub>7,12,5,3,3</sub> |  | 1.7<br><sub>3,3,2,4,0</sub> |  | 1.0<br><sub>2,1,0,1,2</sub> |  | 0.4<br><sub>1,4,1,1,1</sub> |  | 0.3 | 0.1 | 0.4 | 6.4 |
| Jose Alvarado | 96% | 10.0<br><sub>12,10,9,11,6</sub> | 3.9<br><sub>7,0,0,5,0</sub> |  | 1.1<br><sub>2,1,0,0,0</sub> |  | 1.4<br><sub>1,2,0,2,0</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 0.5 | 0.1 | 0.5 | 6.4 |
| James Wiseman | 67% | 8.0<br><sub>13,19,2,-,6</sub> | 2.8<br><sub>2,6,0,-,1</sub> |  | 2.4<br><sub>3,3,1,-,3</sub> |  | 0.3<br><sub>0,1,0,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.1 | 0.4 | 0.5 | 5.5 |
| Jaden Akins | 30% | 6.8<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.4 | 0.9 |
| Pacome Dadiet | 52% | 6.4<br><sub>5,-,-,4,-</sub> | 2.4<br><sub>0,-,-,0,-</sub> |  | 1.0<br><sub>1,-,-,0,-</sub> |  | 0.4<br><sub>0,-,-,0,-</sub> |  | 0.2<br><sub>0,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.8 |
| Dalton Knecht | 48% | 5.8<br><sub>-,-,-,3,-</sub> | 2.3<br><sub>-,-,-,0,-</sub> |  | 1.1<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.1 | 0.1 | 0.2 | 3.6 |
| Tyler Nickel | 63% | 5.5<br><sub>-,-,6,-,-</sub> | 2.3<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 2.9 |

</details>

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 99% | 36.2<br><sub>32,39,30,34,38</sub> | 23.8<br><sub>15,23,15,33,26</sub> | 23.5 · 22.5<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>4,6,1,3,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 6.1<br><sub>0,9,3,8,6</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>2,3,0,5,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.7 | 0.8 | 3.2 | 35.2 |
| Amen Thompson | 96% | 36.1<br><sub>39,36,31,27,38</sub> | 19.1<br><sub>22,18,11,12,31</sub> | 17.5 · 17.5<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>6,2,7,8,7</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 4.7<br><sub>2,1,4,1,1</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 0.6<br><sub>2,1,0,0,2</sub> |  | 1.2 | 0.6 | 2.2 | 30.9 |
| Jabari Smith Jr. | 99% | 34.7<br><sub>36,24,36,30,34</sub> | 16.8<br><sub>18,14,20,17,9</sub> | 15.5 · 15.5<br><sub>o 50% · u 50%</sub> | 6.7<br><sub>11,4,6,5,9</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>2,0,3,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>2,2,1,5,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.6 | 0.8 | 1.5 | 25.6 |
| Marcus Smart | 91% | 29.6<br><sub>25,28,25,19,23</sub> | 10.3<br><sub>2,11,2,3,10</sub> | 10.5 · 10.5<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>1,2,4,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 4.2<br><sub>5,4,2,3,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>0,0,0,0,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.5 | 2.1 | 17.6 |
| Tari Eason | 99% | 27.7<br><sub>14,26,19,23,23</sub> | 12.3<br><sub>2,13,8,11,10</sub> | 11.5 · 11.5<br><sub>o 50% · u 50%</sub> | 6.3<br><sub>4,11,6,6,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>2,3,0,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.3<br><sub>0,0,1,3,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.7 | 1.5 | 20.5 |
| Reed Sheppard | 98% | 26.5<br><sub>16,21,24,18,13</sub> | 13.2<br><sub>13,12,18,14,0</sub> | 10.5 · 10.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>1,1,2,2,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 3.5<br><sub>0,1,3,1,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>3,2,4,4,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.4 | 0.5 | 1.3 | 19.2 |
| Steven Adams | 58% | 20.4<br><sub>-,16,9,15,-</sub> | 4.9<br><sub>-,1,3,6,-</sub> |  | 6.8<br><sub>-,3,2,6,-</sub> |  | 1.3<br><sub>-,1,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.5 | 0.6 | 1.0 | 13.0 |
| Bogdan Bogdanovic | 58% | 17.3<br><sub>-,12,-,10,-</sub> | 6.2<br><sub>-,8,-,2,-</sub> |  | 2.0<br><sub>-,1,-,2,-</sub> |  | 1.9<br><sub>-,0,-,2,-</sub> |  | 0.8<br><sub>-,2,-,0,-</sub> |  | 0.5 | 0.1 | 0.7 | 10.2 |
| Clint Capela | 58% | 16.1<br><sub>12,-,-,1,4</sub> | 4.1<br><sub>2,-,-,0,0</sub> |  | 5.3<br><sub>4,-,-,0,0</sub> |  | 1.1<br><sub>1,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.5 | 0.9 | 0.7 | 10.6 |
| Oscar Tshiebwe | 64% | 15.2<br><sub>-,-,-,-,-</sub> | 5.3<br><sub>-,-,-,-,-</sub> |  | 5.8<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.4 | 0.7 | 12.1 |
| Isaiah Crawford | 52% | 12.6<br><sub>-,-,2,1,-</sub> | 3.8<br><sub>-,-,0,0,-</sub> |  | 2.5<br><sub>-,-,0,0,-</sub> |  | 0.6<br><sub>-,-,0,0,-</sub> |  | 0.4<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.3 | 0.4 | 6.9 |
| Bruce Thornton | 52% | 12.3<br><sub>-,-,2,1,-</sub> | 4.5<br><sub>-,-,0,0,-</sub> |  | 0.5<br><sub>-,-,0,0,-</sub> |  | 0.7<br><sub>-,-,0,0,-</sub> |  | 0.5<br><sub>-,-,0,0,-</sub> |  | 0.4 | 0.1 | 0.5 | 5.7 |
| Jae'Sean Tate | 52% | 12.1<br><sub>-,-,2,1,-</sub> | 3.4<br><sub>-,-,0,0,-</sub> |  | 2.6<br><sub>-,-,0,0,-</sub> |  | 0.8<br><sub>-,-,0,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.4 | 0.1 | 0.4 | 6.7 |

</details>


### ATL @ PHX
Out: Luke Kennard (PHX), Mark Williams (PHX), Mouhamed Gueye (ATL), Jalen Johnson (ATL), CJ McCollum (ATL), Asa Newell (ATL)

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels | 99% | 34.7<br><sub>35,36,38,36,27</sub> | 12.0<br><sub>0,16,17,11,2</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 8.0<br><sub>10,7,10,10,4</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 5.9<br><sub>5,6,3,4,3</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 0.6<br><sub>0,0,1,0,0</sub> |  | 2.6 | 0.4 | 1.9 | 25.9 |
| Nickeil Alexander-Walker | 99% | 34.3<br><sub>31,32,31,36,34</sub> | 23.5<br><sub>17,9,21,20,24</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>2,2,3,6,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>3,3,2,4,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.1<br><sub>2,0,3,1,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1 | 0.5 | 2.2 | 30.6 |
| Onyeka Okongwu | 99% | 33.8<br><sub>34,31,28,37,25</sub> | 16.3<br><sub>15,11,10,19,22</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 8.3<br><sub>10,3,4,14,5</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>2,1,2,8,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,1,0,5,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.1 | 1.0 | 1.8 | 27.7 |
| Kingston Flemings | 88% | 30.8<br><sub>21,25,31,25,39</sub> | 10.7<br><sub>2,11,4,5,16</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>4,5,6,0,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 6.1<br><sub>3,4,9,3,17</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 0.7<br><sub>0,0,0,1,0</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.3 | 2.5 | 20.5 |
| Aaron Wiggins | 99% | 30.8<br><sub>21,26,31,34,35</sub> | 17.1<br><sub>11,16,18,16,12</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>3,4,7,0,7</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>1,1,3,2,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>2,3,2,4,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.4 | 1.8 | 23.5 |
| Luguentz Dort | 99% | 23.4<br><sub>32,24,4,-,-</sub> | 9.4<br><sub>17,7,3,-,-</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>4,0,0,-,-</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.2<br><sub>1,1,0,-,-</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>2,1,1,-,-</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.2 | 0.9 | 13.5 |
| Zuby Ejiofor | 96% | 22.9<br><sub>14,17,20,11,27</sub> | 7.7<br><sub>6,7,2,1,13</sub> |  | 5.1<br><sub>5,5,4,1,8</sub> |  | 1.8<br><sub>1,4,3,0,0</sub> |  | 0.7<br><sub>0,0,0,0,2</sub> |  | 0.7 | 0.3 | 0.9 | 14.5 |
| Corey Kispert | 91% | 21.7<br><sub>14,15,19,24,20</sub> | 11.3<br><sub>3,16,7,11,10</sub> |  | 3.6<br><sub>0,2,6,8,8</sub> |  | 1.6<br><sub>1,0,1,0,1</sub> |  | 1.7<br><sub>1,4,1,1,2</sub> |  | 0.4 | 0.2 | 0.9 | 16.5 |
| Jock Landale | 52% | 17.4<br><sub>-,-,4,-,23</sub> | 8.5<br><sub>-,-,2,-,19</sub> |  | 4.7<br><sub>-,-,0,-,8</sub> |  | 1.5<br><sub>-,-,0,-,2</sub> |  | 0.8<br><sub>-,-,0,-,5</sub> |  | 0.4 | 0.4 | 0.9 | 14.7 |
| Jalen Wilson | 23% | 12.7<br><sub>-,-,-,-,-</sub> | 5.1<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.7 | 8.2 |
| RayJ Dennis | 35% | 8.1<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 6.0 |
| Dorian Finney-Smith | 30% | 7.6<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.7 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 37.5<br><sub>36,35,35,39,36</sub> | 26.2<br><sub>13,31,31,19,22</sub> | 24.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>2,5,0,3,0</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 6.0<br><sub>6,4,5,7,3</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 2.1<br><sub>2,3,1,1,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.3 | 3.4 | 35.4 |
| Dillon Brooks | 99% | 32.8<br><sub>31,27,36,36,31</sub> | 19.5<br><sub>25,20,32,33,28</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>4,3,2,3,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>0,2,0,2,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>3,2,3,5,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.2 | 1.9 | 25.6 |
| Miles Bridges | 99% | 30.1<br><sub>32,28,27,25,29</sub> | 14.4<br><sub>18,13,13,11,26</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 6.5<br><sub>6,4,8,3,6</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>4,4,2,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>2,1,3,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.5 | 1.3 | 23.7 |
| Collin Gillespie | 99% | 27.5<br><sub>18,29,32,27,27</sub> | 10.7<br><sub>5,17,12,3,6</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>1,8,6,0,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>0,4,8,3,8</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>1,3,3,1,2</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.2 | 0.2 | 1.5 | 18.4 |
| Dejounte Murray | 98% | 25.2<br><sub>-,-,-,18,20</sub> | 12.2<br><sub>-,-,-,12,8</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>-,-,-,2,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.4<br><sub>-,-,-,2,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.2<br><sub>-,-,-,1,0</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 1.4 | 0.3 | 2.2 | 20.9 |
| Jordan Goodwin | 99% | 21.8<br><sub>17,27,16,24,22</sub> | 8.5<br><sub>0,5,0,14,10</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>2,7,4,8,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,7,1,0,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>0,1,0,2,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.2 | 0.9 | 15.0 |
| Khaman Maluach | 99% | 20.7<br><sub>13,26,25,28,19</sub> | 7.3<br><sub>5,11,10,4,0</sub> | 8.5 · –<br><sub>o 43% · u 57%</sub> | 7.0<br><sub>9,11,7,9,5</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 0.8<br><sub>0,0,3,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.1 | 1.2 | 15.0 |
| Oso Ighodaro | 99% | 20.5<br><sub>26,20,19,19,14</sub> | 5.8<br><sub>6,4,4,3,2</sub> |  | 4.7<br><sub>7,2,3,4,2</sub> |  | 2.4<br><sub>1,3,3,2,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.6 | 1.1 | 12.8 |
| Ryan Dunn | 99% | 16.5<br><sub>13,12,19,20,19</sub> | 4.5<br><sub>0,10,2,5,0</sub> |  | 3.6<br><sub>2,7,2,6,2</sub> |  | 1.1<br><sub>2,0,1,1,2</sub> |  | 0.5<br><sub>0,2,0,1,0</sub> |  | 0.7 | 0.4 | 0.5 | 9.2 |
| Drew Timme | 3% | 7.7 | 3.1 |  | 1.4 |  | 0.7 |  | 0.2 |  | 0.2 | 0.1 | 0.5 | 5.2 |
| Jamaree Bouyea | 64% | 7.2<br><sub>-,3,12,1,3</sub> | 2.9<br><sub>-,0,0,0,7</sub> |  | 0.9<br><sub>-,0,1,0,0</sub> |  | 1.1<br><sub>-,0,1,0,1</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.9 |
| Pat Spencer | 63% | 7.1<br><sub>-,2,-,1,3</sub> | 2.7<br><sub>-,0,-,0,0</sub> |  | 1.0<br><sub>-,0,-,0,0</sub> |  | 1.2<br><sub>-,0,-,0,1</sub> |  | 0.2<br><sub>-,0,-,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.8 |
| Rasheer Fleming | 64% | 6.8<br><sub>-,2,2,1,3</sub> | 2.6<br><sub>-,0,2,0,2</sub> |  | 1.2<br><sub>-,1,0,0,0</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.3 | 4.1 |
| Duop Reath | 52% | 6.0<br><sub>-,2,2,-,-</sub> | 2.5<br><sub>-,0,2,-,-</sub> |  | 1.3<br><sub>-,1,3,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.2 |

</details>


### MIN @ UTA
Out: Josh Green (UTA), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Terrence Shannon Jr. (MIN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jusuf Nurkic AST under 5.5 | MIN @ UTA | draftkings | 1.96 | 1.96 | 1.60 | 62.4% | 47.6% | 51.1% | +0.3% | +22.3% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 119.7–114.7 | MIN 64% | 1.56 / 2.78 | UTA +5.5 | 234.5 | UTA +6.5 covers 54%; o228.5 62% |
| Expected (weighted by chance each plays) | 119.7–114.7 | MIN 64% | 1.56 / 2.79 | UTA +5.5 | 234.5 | UTA +6.5 covers 54%; o228.5 62% |
| if Jaren Jackson Jr. plays | 119.7–114.7 | MIN 64% | 1.56 / 2.78 | UTA +5.5 | 234.5 | UTA +6.5 covers 54%; o228.5 62% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaren Jackson Jr. (UTA) | Questionable | 55% | 22.2 | 13.7 | 4.4 | 1.7 | 1.1 | 0.9 | 1.1 | 2.1 | 19.9 | full tables below |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 34.4<br><sub>37,29,34,35,36</sub> | 19.6<br><sub>6,10,10,21,23</sub> | 16.5 · –<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>4,2,2,5,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.0<br><sub>0,2,3,2,8</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>0,0,2,1,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.4 | 2.0 | 27.7 |
| Jaden McDaniels | 88% | 33.5<br><sub>30,37,-,39,30</sub> | 16.4<br><sub>17,11,-,7,11</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>7,12,-,5,4</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>2,7,-,7,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>3,1,-,0,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.6 | 0.9 | 1.9 | 25.8 |
| Jonathan Kuminga | 96% | 32.8<br><sub>35,34,38,28,35</sub> | 15.8<br><sub>20,16,21,9,25</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>7,9,5,4,6</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>4,4,3,2,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.3<br><sub>2,2,1,1,5</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.6 | 1.7 | 24.1 |
| Rudy Gobert | 88% | 31.5<br><sub>29,-,32,36,35</sub> | 9.7<br><sub>13,-,9,11,12</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 9.9<br><sub>12,-,7,13,9</sub> | 10.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>3,-,2,1,6</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.4 | 1.2 | 21.9 |
| LaMelo Ball | 99% | 27.5<br><sub>-,-,-,-,-</sub> | 19.2<br><sub>-,-,-,-,-</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 5.1<br><sub>-,-,-,-,-</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 3.1<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.4 | 0.2 | 2.7 | 28.5 |
| Bones Hyland | 99% | 26.8<br><sub>22,25,28,25,34</sub> | 18.4<br><sub>16,32,17,21,28</sub> | 14.5 · –<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>5,2,5,3,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>8,3,4,1,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 3.2<br><sub>3,8,3,6,7</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.4 | 2.0 | 25.8 |
| Trey Lyles | 99% | 25.5<br><sub>24,20,36,23,29</sub> | 8.2<br><sub>11,5,17,10,2</sub> |  | 5.9<br><sub>9,3,10,7,6</sub> |  | 1.4<br><sub>3,0,0,1,0</sub> |  | 1.2<br><sub>3,1,3,2,0</sub> |  | 0.8 | 0.4 | 0.7 | 15.5 |
| Zyon Pullin | 88% | 17.2<br><sub>13,16,9,17,25</sub> | 8.1<br><sub>5,8,3,12,25</sub> |  | 2.1<br><sub>1,2,1,3,1</sub> |  | 2.1<br><sub>2,3,0,1,4</sub> |  | 0.3<br><sub>1,0,0,0,1</sub> |  | 0.6 | 0.1 | 0.9 | 12.3 |
| Joan Beringer | 64% | 16.9<br><sub>18,40,16,-,-</sub> | 5.5<br><sub>8,21,8,-,-</sub> |  | 5.8<br><sub>7,12,8,-,-</sub> |  | 0.6<br><sub>0,4,1,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.6 | 1.6 | 0.6 | 11.9 |
| Johni Broome | 52% | 10.3<br><sub>-,-,-,12,13</sub> | 3.5<br><sub>-,-,-,2,5</sub> |  | 2.7<br><sub>-,-,-,5,3</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.3 | 0.5 | 6.9 |
| Cody Williams | 63% | 6.7<br><sub>4,9,10,-,2</sub> | 0.5<br><sub>0,0,2,-,0</sub> |  | 0.8<br><sub>0,2,0,-,0</sub> |  | 0.2<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 1.5 |
| Isaiah Evans | 38% | 5.6<br><sub>-,-,-,-,2</sub> | 5.0<br><sub>-,-,-,-,0</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 6.3 |

</details>

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 34.4<br><sub>40,40,36,36,32</sub> | 19.9<br><sub>18,19,22,26,12</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>4,3,5,4,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 6.2<br><sub>5,3,7,13,8</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>2,1,1,4,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.2 | 3.2 | 29.9 |
| Darryn Peterson | 99% | 31.8<br><sub>40,37,30,34,34</sub> | 15.3<br><sub>19,22,21,6,11</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>5,2,1,5,1</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.1<br><sub>4,3,6,5,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.9 | 2.2 | 23.3 |
| Lauri Markkanen | 98% | 28.7<br><sub>-,-,-,29,23</sub> | 18.7<br><sub>-,-,-,24,9</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 5.9<br><sub>-,-,-,5,4</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.5<br><sub>-,-,-,0,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>-,-,-,3,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.5 | 1.6 | 26.1 |
| Ace Bailey | 99% | 28.2<br><sub>34,38,32,36,18</sub> | 12.1<br><sub>26,13,23,14,8</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>6,8,5,2,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>0,4,2,1,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>3,1,2,2,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.8 | 1.6 | 18.4 |
| Brice Sensabaugh | 99% | 23.4<br><sub>34,28,34,24,30</sub> | 12.9<br><sub>18,12,19,13,35</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 3.5<br><sub>4,0,4,3,9</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>6,3,0,3,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>4,2,3,3,6</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.3 | 1.7 | 18.3 |
| Jusuf Nurkic | 96% | 22.7<br><sub>20,22,19,22,25</sub> | 9.0<br><sub>9,5,6,8,15</sub> | 6.5 · –<br><sub>o 55% · u 45%</sub> | 8.8<br><sub>7,4,8,11,11</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 5.0<br><sub>9,2,7,6,6</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.5<br><sub>1,0,0,0,1</sub> |  | 1.0 | 0.6 | 2.0 | 22.7 |
| Jaxson Hayes | 96% | 20.1<br><sub>28,25,26,26,19</sub> | 7.9<br><sub>6,16,18,19,5</sub> |  | 5.5<br><sub>10,10,9,2,9</sub> |  | 1.3<br><sub>3,3,2,4,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 1.0 | 14.7 |
| Svi Mykhailiuk | 67% | 18.4<br><sub>-,-,-,-,18</sub> | 6.8<br><sub>-,-,-,-,9</sub> |  | 2.1<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 1.1<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.1 | 0.9 | 10.3 |
| Josh Okogie | 99% | 13.1<br><sub>16,17,13,6,14</sub> | 3.1<br><sub>3,5,2,0,0</sub> |  | 2.0<br><sub>2,3,0,0,2</sub> |  | 0.8<br><sub>1,1,3,0,3</sub> |  | 0.2<br><sub>1,1,0,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 5.9 |
| Cam Thomas | 96% | 12.6<br><sub>16,19,14,18,9</sub> | 7.2<br><sub>5,17,4,8,7</sub> |  | 1.3<br><sub>1,0,2,4,1</sub> |  | 1.6<br><sub>2,2,3,3,1</sub> |  | 0.6<br><sub>1,2,1,0,1</sub> |  | 0.3 | 0.1 | 1.0 | 10.0 |
| Isaiah Collier | 52% | 12.2<br><sub>-,-,18,-,10</sub> | 5.3<br><sub>-,-,11,-,3</sub> |  | 1.8<br><sub>-,-,4,-,1</sub> |  | 3.1<br><sub>-,-,5,-,5</sub> |  | 0.2<br><sub>-,-,2,-,1</sub> |  | 0.5 | 0.2 | 1.1 | 10.2 |
| Kyle Filipowski | 91% | 9.4<br><sub>9,13,16,8,5</sub> | 4.9<br><sub>8,0,10,2,7</sub> |  | 3.1<br><sub>5,4,7,2,1</sub> |  | 1.0<br><sub>0,0,0,0,1</sub> |  | 0.3<br><sub>1,0,1,0,1</sub> |  | 0.4 | 0.2 | 0.7 | 9.1 |
| Mo Bamba | 64% | 8.7<br><sub>-,-,3,-,5</sub> | 2.8<br><sub>-,-,0,-,2</sub> |  | 2.8<br><sub>-,-,0,-,1</sub> |  | 0.5<br><sub>-,-,0,-,1</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.7 | 0.4 | 6.1 |

</details>

<details><summary>if Jaren Jackson Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu (MIN) | 99% | 34.4<br><sub>37,29,34,35,36</sub> | 19.7<br><sub>6,10,10,21,23</sub> | 16.5 · –<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>4,2,2,5,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.0<br><sub>0,2,3,2,8</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>0,0,2,1,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.4 | 2.0 | 27.7 |
| Jaden McDaniels (MIN) | 88% | 33.5<br><sub>30,37,-,39,30</sub> | 16.4<br><sub>17,11,-,7,11</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>7,12,-,5,4</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>2,7,-,7,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>3,1,-,0,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.6 | 0.9 | 1.9 | 25.8 |
| Jonathan Kuminga (MIN) | 96% | 32.8<br><sub>35,34,38,28,35</sub> | 15.8<br><sub>20,16,21,9,25</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>7,9,5,4,6</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>4,4,3,2,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.3<br><sub>2,2,1,1,5</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.6 | 1.7 | 24.1 |
| Rudy Gobert (MIN) | 88% | 31.5<br><sub>29,-,32,36,35</sub> | 9.7<br><sub>13,-,9,11,12</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 10.0<br><sub>12,-,7,13,9</sub> | 10.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>3,-,2,1,6</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.4 | 1.2 | 21.9 |
| LaMelo Ball (MIN) | 99% | 27.5<br><sub>-,-,-,-,-</sub> | 19.1<br><sub>-,-,-,-,-</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 5.1<br><sub>-,-,-,-,-</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 3.1<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.4 | 0.2 | 2.7 | 28.4 |
| Bones Hyland (MIN) | 99% | 26.8<br><sub>22,25,28,25,34</sub> | 18.3<br><sub>16,32,17,21,28</sub> | 14.5 · –<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>5,2,5,3,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>8,3,4,1,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 3.2<br><sub>3,8,3,6,7</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.3 | 1.9 | 25.7 |
| Trey Lyles (MIN) | 99% | 25.6<br><sub>24,20,36,23,29</sub> | 8.2<br><sub>11,5,17,10,2</sub> |  | 6.0<br><sub>9,3,10,7,6</sub> |  | 1.4<br><sub>3,0,0,1,0</sub> |  | 1.2<br><sub>3,1,3,2,0</sub> |  | 0.8 | 0.4 | 0.7 | 15.6 |
| Zyon Pullin (MIN) | 88% | 17.2<br><sub>13,16,9,17,25</sub> | 8.1<br><sub>5,8,3,12,25</sub> |  | 2.1<br><sub>1,2,1,3,1</sub> |  | 2.1<br><sub>2,3,0,1,4</sub> |  | 0.2<br><sub>1,0,0,0,1</sub> |  | 0.6 | 0.1 | 0.9 | 12.3 |
| Joan Beringer (MIN) | 64% | 17.0<br><sub>18,40,16,-,-</sub> | 5.5<br><sub>8,21,8,-,-</sub> |  | 5.8<br><sub>7,12,8,-,-</sub> |  | 0.6<br><sub>0,4,1,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.7 | 1.6 | 0.6 | 11.9 |
| Johni Broome (MIN) | 52% | 10.2<br><sub>-,-,-,12,13</sub> | 3.5<br><sub>-,-,-,2,5</sub> |  | 2.7<br><sub>-,-,-,5,3</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.3 | 0.5 | 6.8 |
| Cody Williams (MIN) | 63% | 6.8<br><sub>4,9,10,-,2</sub> | 0.5<br><sub>0,0,2,-,0</sub> |  | 0.8<br><sub>0,2,0,-,0</sub> |  | 0.3<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 1.5 |
| Isaiah Evans (MIN) | 38% | 5.5<br><sub>-,-,-,-,2</sub> | 5.0<br><sub>-,-,-,-,0</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 6.3 |
| Keyonte George (UTA) | 99% | 34.5<br><sub>40,40,36,36,32</sub> | 18.6<br><sub>18,19,22,26,12</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>4,3,5,4,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 6.2<br><sub>5,3,7,13,8</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>2,1,1,4,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.2 | 3.2 | 28.6 |
| Darryn Peterson (UTA) | 99% | 31.7<br><sub>40,37,30,34,34</sub> | 14.4<br><sub>19,22,21,6,11</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>5,2,1,5,1</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.0<br><sub>4,3,6,5,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.9 | 2.2 | 22.4 |
| Lauri Markkanen (UTA) | 98% | 28.7<br><sub>-,-,-,29,23</sub> | 17.6<br><sub>-,-,-,24,9</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 6.0<br><sub>-,-,-,5,4</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.5<br><sub>-,-,-,0,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>-,-,-,3,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.5 | 1.5 | 25.1 |
| Ace Bailey (UTA) | 99% | 28.2<br><sub>34,38,32,36,18</sub> | 11.4<br><sub>26,13,23,14,8</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>6,8,5,2,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>0,4,2,1,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>3,1,2,2,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.8 | 1.6 | 17.6 |
| Brice Sensabaugh (UTA) | 99% | 23.4<br><sub>34,28,34,24,30</sub> | 12.2<br><sub>18,12,19,13,35</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 3.5<br><sub>4,0,4,3,9</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>6,3,0,3,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>4,2,3,3,6</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.2 | 1.7 | 17.6 |
| Jusuf Nurkic (UTA) | 96% | 22.7<br><sub>20,22,19,22,25</sub> | 8.6<br><sub>9,5,6,8,15</sub> | 6.5 · –<br><sub>o 55% · u 45%</sub> | 8.7<br><sub>7,4,8,11,11</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 5.0<br><sub>9,2,7,6,6</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.5<br><sub>1,0,0,0,1</sub> |  | 1.0 | 0.6 | 2.0 | 22.3 |
| Jaren Jackson Jr. (UTA) | 100% | 22.2<br><sub>-,-,-,-,-</sub> | 13.7<br><sub>-,-,-,-,-</sub> | 12.5 · – | 4.4<br><sub>-,-,-,-,-</sub> | 3.5 | 1.7<br><sub>-,-,-,-,-</sub> | 1.5 | 1.1<br><sub>-,-,-,-,-</sub> | 1.5 | 0.9 | 1.1 | 2.1 | 19.9 |
| Jaxson Hayes (UTA) | 96% | 20.0<br><sub>28,25,26,26,19</sub> | 7.4<br><sub>6,16,18,19,5</sub> |  | 5.4<br><sub>10,10,9,2,9</sub> |  | 1.3<br><sub>3,3,2,4,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 1.0 | 14.1 |
| Svi Mykhailiuk (UTA) | 67% | 18.5<br><sub>-,-,-,-,18</sub> | 6.5<br><sub>-,-,-,-,9</sub> |  | 2.1<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 1.0<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.1 | 0.9 | 10.0 |
| Josh Okogie (UTA) | 99% | 13.1<br><sub>16,17,13,6,14</sub> | 3.0<br><sub>3,5,2,0,0</sub> |  | 2.0<br><sub>2,3,0,0,2</sub> |  | 0.8<br><sub>1,1,3,0,3</sub> |  | 0.2<br><sub>1,1,0,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 5.7 |
| Cam Thomas (UTA) | 96% | 12.7<br><sub>16,19,14,18,9</sub> | 6.7<br><sub>5,17,4,8,7</sub> |  | 1.4<br><sub>1,0,2,4,1</sub> |  | 1.6<br><sub>2,2,3,3,1</sub> |  | 0.6<br><sub>1,2,1,0,1</sub> |  | 0.3 | 0.1 | 1.0 | 9.6 |
| Isaiah Collier (UTA) | 52% | 12.2<br><sub>-,-,18,-,10</sub> | 5.0<br><sub>-,-,11,-,3</sub> |  | 1.8<br><sub>-,-,4,-,1</sub> |  | 3.1<br><sub>-,-,5,-,5</sub> |  | 0.2<br><sub>-,-,2,-,1</sub> |  | 0.5 | 0.2 | 1.1 | 9.9 |
| Kyle Filipowski (UTA) | 91% | 9.5<br><sub>9,13,16,8,5</sub> | 4.7<br><sub>8,0,10,2,7</sub> |  | 3.1<br><sub>5,4,7,2,1</sub> |  | 1.0<br><sub>0,0,0,0,1</sub> |  | 0.3<br><sub>1,0,1,0,1</sub> |  | 0.4 | 0.2 | 0.7 | 8.8 |
| Mo Bamba (UTA) | 64% | 8.7<br><sub>-,-,3,-,5</sub> | 2.6<br><sub>-,-,0,-,2</sub> |  | 2.8<br><sub>-,-,0,-,1</sub> |  | 0.5<br><sub>-,-,0,-,1</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.7 | 0.4 | 5.9 |

</details>


### NOP @ LAL
Out: Luka Doncic (LAL), Bennedict Mathurin (NOP), Karlo Matkovic (NOP), Jaron Pierre Jr. (NOP)

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. | 97% | 34.4<br><sub>-,-,-,42,34</sub> | 20.0<br><sub>-,-,-,21,28</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>-,-,-,13,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>-,-,-,2,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.7<br><sub>-,-,-,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.3 | 2.4 | 28.8 |
| Zion Williamson | 93% | 32.8<br><sub>38,35,32,39,35</sub> | 20.9<br><sub>34,18,29,31,23</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 5.6<br><sub>12,5,9,5,3</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>5,5,3,6,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.5<br><sub>2,0,2,1,0</sub> |  | 1.4 | 0.7 | 2.7 | 29.8 |
| Jeremiah Fears | 99% | 28.9<br><sub>37,34,25,24,23</sub> | 14.2<br><sub>21,20,14,4,12</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>3,7,4,2,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.9<br><sub>6,10,3,2,4</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.2<br><sub>0,0,2,0,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.3 | 0.4 | 2.6 | 23.0 |
| Jalen Green | 99% | 27.4<br><sub>-,-,28,31,26</sub> | 13.2<br><sub>-,-,19,12,4</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>-,-,2,4,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.8<br><sub>-,-,1,4,2</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 1.5<br><sub>-,-,3,2,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.2 | 2.1 | 19.3 |
| Saddiq Bey | 99% | 27.2<br><sub>29,32,27,32,16</sub> | 12.9<br><sub>12,20,7,11,7</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>3,4,3,5,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>0,3,4,2,2</sub> |  | 1.7<br><sub>2,3,2,3,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.2 | 1.0 | 19.1 |
| Herbert Jones | 99% | 23.5<br><sub>-,-,15,29,24</sub> | 6.8<br><sub>-,-,3,3,8</sub> |  | 2.7<br><sub>-,-,3,3,3</sub> |  | 1.9<br><sub>-,-,1,1,1</sub> |  | 0.8<br><sub>-,-,1,1,1</sub> |  | 1.3 | 0.3 | 1.1 | 11.4 |
| Derik Queen | 99% | 22.3<br><sub>19,20,15,24,28</sub> | 11.1<br><sub>7,12,7,14,14</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 6.8<br><sub>4,10,4,5,10</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>3,1,2,1,5</sub> |  | 0.4<br><sub>1,0,0,0,0</sub> |  | 1.0 | 0.8 | 2.2 | 20.0 |
| Yves Missi | 98% | 18.2<br><sub>-,17,13,20,19</sub> | 5.3<br><sub>-,2,2,7,8</sub> | 4.5 · –<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>-,9,5,5,10</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 0.9<br><sub>-,1,0,0,2</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.8 | 12.5 |
| Bryce McGowens | 71% | 17.3<br><sub>34,31,15,-,23</sub> | 6.5<br><sub>18,22,10,-,13</sub> |  | 1.9<br><sub>2,6,1,-,2</sub> |  | 1.1<br><sub>2,3,0,-,3</sub> |  | 0.7<br><sub>4,3,2,-,2</sub> |  | 0.8 | 0.2 | 0.7 | 9.5 |
| Trendon Watford | 93% | 13.5<br><sub>22,18,18,14,11</sub> | 4.3<br><sub>7,2,3,4,5</sub> |  | 2.6<br><sub>6,4,5,0,3</sub> |  | 1.1<br><sub>2,1,2,0,1</sub> |  | 0.2<br><sub>1,0,0,0,1</sub> |  | 0.4 | 0.3 | 0.9 | 8.1 |
| DeAndre Jordan | 26% | 9.2<br><sub>26,-,-,-,-</sub> | 2.4<br><sub>3,-,-,-,-</sub> |  | 3.6<br><sub>11,-,-,-,-</sub> |  | 0.5<br><sub>1,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 6.5 |
| Terance Mann | 48% | 8.1<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.9 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 37.5<br><sub>37,40,38,39,35</sub> | 29.9<br><sub>27,18,19,26,34</sub> | 29.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>8,0,4,5,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 6.7<br><sub>6,4,4,6,7</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>3,3,2,2,0</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.5 | 4.0 | 41.0 |
| Walker Kessler | 99% | 33.3<br><sub>35,32,32,33,35</sub> | 14.7<br><sub>11,10,11,6,12</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 13.4<br><sub>16,12,10,11,12</sub> | 11.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>2,1,0,6,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.0 | 2.3 | 2.0 | 30.5 |
| Quentin Grimes | 99% | 33.0<br><sub>24,22,32,21,39</sub> | 17.2<br><sub>7,6,14,14,24</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>1,1,2,1,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>0,4,4,2,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>1,1,2,2,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.4 | 2.2 | 24.8 |
| Jake LaRavia | 99% | 25.7<br><sub>26,25,19,21,24</sub> | 7.2<br><sub>5,5,2,11,2</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>6,7,4,2,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>2,2,2,1,3</sub> |  | 0.7<br><sub>1,1,0,2,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.3 | 0.6 | 1.1 | 14.2 |
| Matisse Thybulle | 99% | 25.0<br><sub>23,22,11,25,26</sub> | 8.2<br><sub>3,14,2,3,10</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>2,4,1,3,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>0,0,0,2,3</sub> |  | 1.3<br><sub>1,2,0,1,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 2.2 | 0.8 | 1.2 | 12.8 |
| Ziaire Williams | 99% | 22.5<br><sub>20,17,25,26,21</sub> | 9.9<br><sub>5,7,20,17,5</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>4,5,4,3,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>0,0,1,2,0</sub> |  | 1.4<br><sub>1,1,5,5,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.3 | 1.1 | 14.3 |
| Collin Sexton | 99% | 20.2<br><sub>15,10,12,11,20</sub> | 13.8<br><sub>6,2,9,7,16</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>2,2,3,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.7<br><sub>1,0,2,0,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>0,0,0,1,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.2 | 1.9 | 18.7 |
| Sandro Mamukelashvili | 99% | 19.4<br><sub>16,28,17,14,17</sub> | 9.4<br><sub>1,17,7,6,10</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>2,6,2,6,1</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,2,1,0,0</sub> |  | 1.1<br><sub>0,5,1,1,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.7 | 0.5 | 0.8 | 15.4 |
| Jarred Vanderbilt | 76% | 11.7<br><sub>9,8,9,9,-</sub> | 2.8<br><sub>0,0,0,0,-</sub> |  | 3.4<br><sub>1,3,3,0,-</sub> |  | 1.0<br><sub>0,0,0,1,-</sub> |  | 0.1<br><sub>0,0,0,0,-</sub> |  | 0.6 | 0.2 | 0.5 | 7.2 |
| Carson Cooper | 48% | 11.6<br><sub>-,-,-,-,13</sub> | 3.8<br><sub>-,-,-,-,4</sub> |  | 3.7<br><sub>-,-,-,-,4</sub> |  | 1.9<br><sub>-,-,-,-,4</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.3 | 0.7 | 9.4 |
| Cameron Carr | 38% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.2 |
| Kevon Looney | 16% | 8.6<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 3.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.3 | 5.9 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Adou Thiero | 63% | 8.4<br><sub>-,-,6,4,9</sub> | 2.5<br><sub>-,-,0,0,2</sub> |  | 2.0<br><sub>-,-,0,1,2</sub> |  | 0.7<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.3 | 0.5 | 5.2 |
| Jaden Hardy | 23% | 7.6<br><sub>-,-,-,-,-</sub> | 4.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.7 |
| Chris Manon | 52% | 6.3<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 3.5 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-14/`._
