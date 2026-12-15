# NBA model · Mon 14 Dec 2026 (US date)

Updated **Tue 15 Dec, 12:33 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-14/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

2 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| NYK @ HOU | player minutes | Tari Eason projected 32 min; most in his last 10 games is 26 | minutes 32 vs 24 this season; teammates out: Sengun, VanVleet (~63 min a game) |
| NYK @ HOU | player minutes | Marcus Smart projected 33 min; most in his last 10 games is 28 | minutes 33 vs 22 this season; new team (was LAL last season); teammates out: Sengun, VanVleet (~63 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luguentz Dort PTS over 9.5 (10+) | ATL @ PHX | sportsbet | 2.05 | 1.93 | 1.66 | 60.3% | 49.1% | 51.7% | +6.0% | +23.5% | 1.4% |
| Steven Adams REB over 7.5 (8+) | NYK @ HOU | draftkings | 3.80 | 3.59 | 2.61 | 38.3% | 24.6% | 27.8% | +5.8% | +45.7% | 0.5% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant AST over 9.5 (10+) | NYK @ HOU | draftkings | 20.40 | 16.16 | 8.77 | 11.4% | 4.6% | 6.2% | +26.3% | +132.7% | 0.3% |
| Kevin Durant AST over 7.5 (8+) | NYK @ HOU | draftkings | 7.00 | 5.97 | 3.60 | 27.8% | 13.4% | 16.8% | +17.2% | +94.3% | 0.7% |
| Collin Gillespie AST over 7.5 (8+) | ATL @ PHX | draftkings | 15.20 | 13.33 | 8.42 | 11.9% | 6.2% | 7.5% | +14.0% | +80.6% | 0.2% |
| Jaren Jackson Jr. PRA over 29.5 (30+) | MIN @ UTA | draftkings | 12.80 | 11.30 | 7.21 | 13.9% | 7.3% | 8.8% | +13.3% | +77.5% | 0.3% |
| Jaren Jackson Jr. PRA over 24.5 (25+) | MIN @ UTA | draftkings | 6.32 | 5.60 | 3.60 | 27.8% | 14.8% | 17.9% | +12.8% | +75.6% | 0.6% |
| Jaren Jackson Jr. PR over 24.5 (25+) | MIN @ UTA | draftkings | 8.20 | 7.28 | 4.69 | 21.3% | 11.4% | 13.7% | +12.7% | +74.9% | 0.4% |
| Devin Booker AST over 9.5 (10+) | ATL @ PHX | draftkings | 15.00 | 13.33 | 8.60 | 11.6% | 6.2% | 7.5% | +12.6% | +74.4% | 0.2% |
| Jaren Jackson Jr. PTS over 19.5 (20+) | MIN @ UTA | draftkings | 8.40 | 7.56 | 4.99 | 20.0% | 11.1% | 13.2% | +11.1% | +68.2% | 0.4% |
| Jaren Jackson Jr. PA over 24.5 (25+) | MIN @ UTA | draftkings | 13.40 | 12.08 | 8.01 | 12.5% | 7.0% | 8.3% | +10.9% | +67.3% | 0.2% |
| Bones Hyland PTS over 29.5 (30+) | MIN @ UTA | draftkings | 16.80 | 15.20 | 10.13 | 9.9% | 5.6% | 6.6% | +10.5% | +65.8% | 0.2% |
| Devin Booker PA over 44.5 (45+) | ATL @ PHX | draftkings | 13.40 | 12.12 | 8.09 | 12.4% | 7.0% | 8.2% | +10.5% | +65.7% | 0.2% |
| Jaren Jackson Jr. PA over 19.5 (20+) | MIN @ UTA | draftkings | 6.03 | 5.46 | 3.64 | 27.5% | 15.5% | 18.3% | +10.5% | +65.5% | 0.5% |
| Jaren Jackson Jr. PR over 29.5 (30+) | MIN @ UTA | draftkings | 16.80 | 15.22 | 10.18 | 9.8% | 5.6% | 6.6% | +10.4% | +65.1% | 0.2% |
| Jaren Jackson Jr. PTS over 24.5 (25+) | MIN @ UTA | draftkings | 19.40 | 17.61 | 11.80 | 8.5% | 4.8% | 5.7% | +10.2% | +64.4% | 0.1% |
| Devin Booker PA over 49.5 (50+) | ATL @ PHX | draftkings | 25.00 | 22.73 | 15.29 | 6.5% | 3.7% | 4.4% | +10.0% | +63.5% | 0.1% |
| Jaren Jackson Jr. REB over 7.5 (8+) | MIN @ UTA | draftkings | 14.00 | 12.74 | 8.58 | 11.7% | 6.7% | 7.8% | +9.9% | +63.1% | 0.2% |
| Devin Booker PTS over 39.5 (40+) | ATL @ PHX | draftkings | 16.60 | 15.27 | 10.49 | 9.5% | 5.6% | 6.6% | +8.7% | +58.2% | 0.1% |
| Bones Hyland PTS over 24.5 (25+) | MIN @ UTA | draftkings | 7.50 | 6.93 | 4.80 | 20.8% | 12.5% | 14.4% | +8.3% | +56.2% | 0.3% |
| Austin Reaves PTS over 49.5 (50+) | NOP @ LAL | draftkings | 26.00 | 24.04 | 16.67 | 6.0% | 3.6% | 4.2% | +8.2% | +55.9% | 0.1% |
| Jaren Jackson Jr. REB over 5.5 (6+) | MIN @ UTA | draftkings | 5.19 | 4.80 | 3.34 | 30.0% | 18.0% | 20.8% | +8.1% | +55.6% | 0.5% |
| Devin Booker AST over 7.5 (8+) | ATL @ PHX | draftkings | 5.43 | 5.03 | 3.49 | 28.6% | 17.2% | 19.9% | +8.1% | +55.4% | 0.5% |
| Austin Reaves PRA over 59.5 (60+) | NOP @ LAL | draftkings | 18.20 | 16.86 | 11.77 | 8.5% | 5.1% | 5.9% | +7.9% | +54.7% | 0.1% |
| Collin Gillespie AST over 5.5 (6+) | ATL @ PHX | draftkings | 4.81 | 4.47 | 3.15 | 31.8% | 19.4% | 22.4% | +7.5% | +52.9% | 0.5% |
| Steven Adams REB over 9.5 (10+) | NYK @ HOU | draftkings | 7.20 | 6.74 | 4.81 | 20.8% | 13.0% | 14.8% | +6.8% | +49.8% | 0.3% |
| Austin Reaves PTS over 44.5 (45+) | NOP @ LAL | draftkings | 13.80 | 12.95 | 9.26 | 10.8% | 6.8% | 7.7% | +6.6% | +49.0% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaren Jackson Jr. PR over 19.5 (20+) | MIN @ UTA | draftkings | 3.99 | 3.65 | 2.48 | 40.3% | 23.4% | 27.4% | +9.3% | +60.7% | 0.8% |
| Jaren Jackson Jr. PRA over 19.5 (20+) | MIN @ UTA | draftkings | 3.25 | 2.99 | 2.05 | 48.8% | 28.8% | 33.5% | +8.8% | +58.7% | 1.0% |
| HOU to win | NYK @ HOU | draftkings | 1.87 | 1.73 | 2.44 | 41.0% | 57.7% | 57.7% | +7.9% | -23.4% | 2.0% |
| Jaren Jackson Jr. PTS over 14.5 (15+) | MIN @ UTA | draftkings | 3.55 | 3.33 | 2.37 | 42.1% | 26.3% | 30.0% | +6.7% | +49.5% | 0.7% |
| Jaren Jackson Jr. PA over 14.5 (15+) | MIN @ UTA | draftkings | 2.78 | 2.64 | 1.93 | 51.9% | 33.6% | 37.9% | +5.4% | +44.2% | 0.8% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| NYK @ HOU | Tue 15 Dec 12:30 | 110.4–107.1 | NYK 59% | 1.69 / 2.44 | HOU +3.5 | 217.5 | HOU -1.5 covers 38%; o214.5 56% |
| ATL @ PHX | Tue 15 Dec 13:00 | 115.1–113.1 | ATL 56% | 1.79 / 2.27 | PHX +2.5 | 228.5 | PHX -1.5 covers 41%; o221.5 64% |
| MIN @ UTA | Tue 15 Dec 13:00 | 119.7–115.0 | MIN 63% | 1.58 / 2.73 | UTA +4.5 | 234.5 | UTA +5.5 covers 52%; o228.5 63% |
| NOP @ LAL | Tue 15 Dec 14:00 | 111.7–119.9 | NOP 29% | 3.50 / 1.40 | LAL -8.5 | 231.5 | LAL -7.5 covers 52%; o225.5 63% |

### NYK @ HOU
Out: Alperen Sengun (HOU), Fred VanVleet (HOU), Jordan Clarkson (NYK), Miles McBride (NYK)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Karl-Anthony Towns PTS under 20.5 | NYK @ HOU | pointsbetau | 1.95 | 1.90 | 1.71 | 58.6% | 50.8% | 52.7% | +2.8% | +14.4% | 0.7% |
| Josh Hart REB under 6.5 | NYK @ HOU | draftkings | 2.08 | 2.07 | 1.67 | 59.7% | 44.9% | 48.4% | +0.7% | +24.2% | 0.2% |
| Tari Eason PTS over 11.5 (12+) | NYK @ HOU | unibet | 1.93 | 1.92 | 1.67 | 59.9% | 49.5% | 52.0% | +0.1% | +15.3% | 0.0% |
| Landry Shamet PTS over 8.5 (9+) | NYK @ HOU | pointsbetau | 1.90 | 1.90 | 1.76 | 56.9% | 51.3% | 52.6% | +0.1% | +8.1% | 0.0% |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 100% | 35.5<br><sub>35,38,38,37,37</sub> | 25.2<br><sub>27,13,37,22,24</sub> | 23.5 · 24.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>4,3,3,1,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 6.2<br><sub>6,9,7,5,6</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>1,1,3,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.1 | 2.6 | 34.6 |
| OG Anunoby | 100% | 33.1<br><sub>35,37,-,-,26</sub> | 16.2<br><sub>17,20,-,-,21</sub> | 15.5 · 14.5<br><sub>o 52% · u 48%</sub> | 5.2<br><sub>1,12,-,-,8</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>1,7,-,-,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>1,3,-,-,7</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.6 | 0.8 | 1.6 | 23.3 |
| Karl-Anthony Towns | 100% | 32.6<br><sub>32,-,33,38,31</sub> | 19.8<br><sub>23,-,20,33,15</sub> | 20.5 · 19.5<br><sub>o 47% · u 53%</sub> | 11.2<br><sub>13,-,13,10,15</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>7,-,2,6,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>2,-,1,3,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.8 | 2.7 | 34.9 |
| Mikal Bridges | 100% | 31.7<br><sub>37,35,31,33,38</sub> | 12.5<br><sub>22,16,11,20,16</sub> | 11.5 · 11.5<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>4,3,2,4,7</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>7,2,8,2,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>2,4,1,1,4</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.5 | 1.1 | 18.9 |
| Josh Hart | 100% | 31.0<br><sub>-,35,34,27,32</sub> | 9.4<br><sub>-,17,15,11,2</sub> | 9.5 · 9.5<br><sub>o 47% · u 53%</sub> | 6.1<br><sub>-,5,8,2,5</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>-,3,4,5,1</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>-,5,3,1,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.3 | 0.2 | 1.4 | 19.6 |
| Landry Shamet | 99% | 27.9<br><sub>28,28,34,35,26</sub> | 9.9<br><sub>7,11,15,15,3</sub> | 8.5 · 8.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>5,3,2,7,2</sub> |  | 1.5<br><sub>5,3,2,1,1</sub> |  | 1.6<br><sub>2,2,3,4,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.1 | 0.8 | 13.6 |
| Tyler Kolek | 63% | 12.6<br><sub>10,-,-,-,17</sub> | 4.5<br><sub>2,-,-,-,11</sub> |  | 1.6<br><sub>0,-,-,-,1</sub> |  | 3.0<br><sub>3,-,-,-,4</sub> |  | 0.4<br><sub>0,-,-,-,1</sub> |  | 0.4 | 0.1 | 0.7 | 9.1 |
| Andre Drummond | 99% | 12.2<br><sub>-,-,13,10,12</sub> | 3.6<br><sub>-,-,6,0,2</sub> |  | 4.8<br><sub>-,-,5,1,5</sub> |  | 0.7<br><sub>-,-,1,0,0</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.5 | 0.7 | 9.1 |
| Mohamed Diawara | 88% | 11.2<br><sub>18,18,21,12,11</sub> | 3.7<br><sub>7,12,5,3,3</sub> |  | 1.7<br><sub>3,3,2,4,0</sub> |  | 1.0<br><sub>2,1,0,1,2</sub> |  | 0.4<br><sub>1,4,1,1,1</sub> |  | 0.3 | 0.1 | 0.4 | 6.4 |
| Jose Alvarado | 96% | 10.0<br><sub>12,10,9,11,6</sub> | 3.9<br><sub>7,0,0,5,0</sub> |  | 1.1<br><sub>2,1,0,0,0</sub> |  | 1.5<br><sub>1,2,0,2,0</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 0.5 | 0.1 | 0.5 | 6.4 |
| James Wiseman | 67% | 7.9<br><sub>13,19,2,-,6</sub> | 2.8<br><sub>2,6,0,-,1</sub> |  | 2.4<br><sub>3,3,1,-,3</sub> |  | 0.3<br><sub>0,1,0,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.1 | 0.4 | 0.5 | 5.5 |
| Jaden Akins | 30% | 6.8<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.4 | 0.8 |
| Pacome Dadiet | 52% | 6.2<br><sub>5,-,-,4,-</sub> | 2.3<br><sub>0,-,-,0,-</sub> |  | 0.9<br><sub>1,-,-,0,-</sub> |  | 0.4<br><sub>0,-,-,0,-</sub> |  | 0.2<br><sub>0,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.7 |
| Dalton Knecht | 48% | 5.8<br><sub>-,-,-,3,-</sub> | 2.3<br><sub>-,-,-,0,-</sub> |  | 1.0<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.6 |
| Tyler Nickel | 63% | 5.5<br><sub>-,-,6,-,-</sub> | 2.3<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 2.9 |

</details>

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 100% | 36.2<br><sub>32,39,30,34,38</sub> | 23.4<br><sub>15,23,15,33,26</sub> | 21.5 · 22.5<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>4,6,1,3,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 6.0<br><sub>0,9,3,8,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>2,3,0,5,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.7 | 0.8 | 3.1 | 34.8 |
| Amen Thompson | 100% | 36.2<br><sub>39,36,31,27,38</sub> | 18.8<br><sub>22,18,11,12,31</sub> | 17.5 · 17.5<br><sub>o 51% · u 49%</sub> | 7.1<br><sub>6,2,7,8,7</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>2,1,4,1,1</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 0.6<br><sub>2,1,0,0,2</sub> |  | 1.2 | 0.6 | 2.2 | 30.6 |
| Jabari Smith Jr. | 100% | 34.9<br><sub>36,24,36,30,34</sub> | 16.4<br><sub>18,14,20,17,9</sub> | 15.5 · 15.5<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>11,4,6,5,9</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>2,0,3,1,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 2.3<br><sub>2,2,1,5,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.6 | 0.8 | 1.5 | 25.2 |
| Marcus Smart | 100% | 33.1<br><sub>25,28,25,19,23</sub> | 11.3<br><sub>2,11,2,3,10</sub> | 9.5 · 10.5<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>1,2,4,3,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 4.7<br><sub>5,4,2,3,3</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 1.6<br><sub>0,0,0,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.4 | 0.5 | 2.4 | 19.4 |
| Tari Eason | 100% | 32.2<br><sub>14,26,19,23,23</sub> | 13.7<br><sub>2,13,8,11,10</sub> | 12.5 · 11.5<br><sub>o 50% · u 50%</sub> | 7.4<br><sub>4,11,6,6,4</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>2,3,0,0,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>0,0,1,3,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.3 | 0.8 | 1.7 | 23.3 |
| Reed Sheppard | 98% | 25.8<br><sub>16,21,24,18,13</sub> | 12.4<br><sub>13,12,18,14,0</sub> | 11.5 · 10.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>1,1,2,2,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 3.5<br><sub>0,1,3,1,2</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 2.1<br><sub>3,2,4,4,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.5 | 1.3 | 18.2 |
| Steven Adams | 58% | 20.5<br><sub>-,16,9,15,-</sub> | 4.9<br><sub>-,1,3,6,-</sub> | 3.5 · –<br><sub>o 54% · u 46%</sub> | 6.8<br><sub>-,3,2,6,-</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 1.3<br><sub>-,1,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.5 | 0.6 | 1.0 | 13.1 |
| Bogdan Bogdanovic | 58% | 16.8<br><sub>-,12,-,10,-</sub> | 6.0<br><sub>-,8,-,2,-</sub> |  | 1.9<br><sub>-,1,-,2,-</sub> |  | 1.8<br><sub>-,0,-,2,-</sub> |  | 0.8<br><sub>-,2,-,0,-</sub> |  | 0.5 | 0.1 | 0.7 | 9.8 |
| Clint Capela | 58% | 15.3<br><sub>12,-,-,1,4</sub> | 3.8<br><sub>2,-,-,0,0</sub> |  | 5.0<br><sub>4,-,-,0,0</sub> |  | 1.1<br><sub>1,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.5 | 0.8 | 0.7 | 9.9 |
| Oscar Tshiebwe | 64% | 14.1<br><sub>-,-,-,-,-</sub> | 4.8<br><sub>-,-,-,-,-</sub> |  | 5.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.4 | 0.6 | 11.1 |
| Isaiah Crawford | 52% | 11.6<br><sub>-,-,2,1,-</sub> | 3.4<br><sub>-,-,0,0,-</sub> |  | 2.2<br><sub>-,-,0,0,-</sub> |  | 0.6<br><sub>-,-,0,0,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.3 | 0.3 | 6.2 |
| Bruce Thornton | 52% | 11.5<br><sub>-,-,2,1,-</sub> | 4.2<br><sub>-,-,0,0,-</sub> |  | 0.5<br><sub>-,-,0,0,-</sub> |  | 0.6<br><sub>-,-,0,0,-</sub> |  | 0.5<br><sub>-,-,0,0,-</sub> |  | 0.4 | 0.1 | 0.5 | 5.2 |
| Jae'Sean Tate | 52% | 11.4<br><sub>-,-,2,1,-</sub> | 3.1<br><sub>-,-,0,0,-</sub> |  | 2.4<br><sub>-,-,0,0,-</sub> |  | 0.7<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.4 | 0.1 | 0.4 | 6.2 |

</details>


### ATL @ PHX
Out: Luke Kennard (PHX), Pat Spencer (PHX), Mark Williams (PHX), Mouhamed Gueye (ATL), Jalen Johnson (ATL), CJ McCollum (ATL), Asa Newell (ATL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luguentz Dort PTS over 9.5 (10+) | ATL @ PHX | sportsbet | 2.05 | 1.93 | 1.66 | 60.3% | 49.1% | 51.7% | +6.0% | +23.5% | 1.4% |
| Collin Gillespie RA over 7.5 (8+) | ATL @ PHX | draftkings | 2.12 | 2.11 | 1.71 | 58.4% | 44.1% | 47.5% | +0.7% | +23.7% | 0.2% |
| Collin Gillespie AST over 3.5 (4+) | ATL @ PHX | draftkings | 1.91 | 1.90 | 1.57 | 63.9% | 49.3% | 52.7% | +0.6% | +21.9% | 0.2% |
| Collin Gillespie PTS over 10.5 (11+) | ATL @ PHX | sportsbet | 2.05 | 2.04 | 1.87 | 53.5% | 47.6% | 49.0% | +0.5% | +9.8% | 0.1% |

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels | 100% | 34.6<br><sub>35,36,38,36,27</sub> | 11.8<br><sub>0,16,17,11,2</sub> | 10.5 · 11.5<br><sub>o 49% · u 51%</sub> | 7.9<br><sub>10,7,10,10,4</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 5.8<br><sub>5,6,3,4,3</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 0.6<br><sub>0,0,1,0,0</sub> |  | 2.6 | 0.4 | 1.9 | 25.5 |
| Nickeil Alexander-Walker | 100% | 33.8<br><sub>31,32,31,36,34</sub> | 22.3<br><sub>17,9,21,20,24</sub> | 21.5 · 22.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>2,2,3,6,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>3,3,2,4,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.1<br><sub>2,0,3,1,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.5 | 2.2 | 29.3 |
| Onyeka Okongwu | 100% | 33.2<br><sub>34,31,28,37,25</sub> | 15.8<br><sub>15,11,10,19,22</sub> | 14.5 · 14.5<br><sub>o 50% · u 50%</sub> | 8.1<br><sub>10,3,4,14,5</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>2,1,2,8,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,1,0,5,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 1.0 | 1.8 | 27.0 |
| Kingston Flemings | 100% | 31.0<br><sub>21,25,31,25,39</sub> | 10.6<br><sub>2,11,4,5,16</sub> | 10.5 · 10.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>4,5,6,0,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.1<br><sub>3,4,9,3,17</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 0.7<br><sub>0,0,0,1,0</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.3 | 2.5 | 20.5 |
| Aaron Wiggins | 99% | 30.6<br><sub>21,26,31,34,35</sub> | 16.7<br><sub>11,16,18,16,12</sub> | 16.5 · 16.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>3,4,7,0,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>1,1,3,2,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>2,3,2,4,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.4 | 1.8 | 23.0 |
| Luguentz Dort | 100% | 29.1<br><sub>32,24,4,-,-</sub> | 11.6<br><sub>17,7,3,-,-</sub> | 9.5 · 9.5<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>4,0,0,-,-</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>1,1,0,-,-</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>2,1,1,-,-</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.3 | 1.1 | 16.7 |
| Zuby Ejiofor | 96% | 22.6<br><sub>14,17,20,11,27</sub> | 7.6<br><sub>6,7,2,1,13</sub> |  | 5.0<br><sub>5,5,4,1,8</sub> |  | 1.8<br><sub>1,4,3,0,0</sub> |  | 0.7<br><sub>0,0,0,0,2</sub> |  | 0.7 | 0.3 | 1.0 | 14.4 |
| Corey Kispert | 91% | 21.1<br><sub>14,15,19,24,20</sub> | 10.9<br><sub>3,16,7,11,10</sub> |  | 3.6<br><sub>0,2,6,8,8</sub> |  | 1.6<br><sub>1,0,1,0,1</sub> |  | 1.6<br><sub>1,4,1,1,2</sub> |  | 0.4 | 0.2 | 0.9 | 16.0 |
| Jock Landale | 52% | 17.1<br><sub>-,-,4,-,23</sub> | 8.2<br><sub>-,-,2,-,19</sub> |  | 4.7<br><sub>-,-,0,-,8</sub> |  | 1.5<br><sub>-,-,0,-,2</sub> |  | 0.8<br><sub>-,-,0,-,5</sub> |  | 0.4 | 0.4 | 1.0 | 14.3 |
| Jalen Wilson | 23% | 11.9<br><sub>-,-,-,-,-</sub> | 4.8<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 7.7 |
| RayJ Dennis | 35% | 8.1<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 6.0 |
| Dorian Finney-Smith | 30% | 7.3<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.6 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 100% | 37.3<br><sub>36,35,35,39,36</sub> | 25.7<br><sub>13,31,31,19,22</sub> | 24.5 · 24.5<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>2,5,0,3,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 6.1<br><sub>6,4,5,7,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>2,3,1,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.3 | 3.4 | 35.0 |
| Dillon Brooks | 100% | 32.8<br><sub>31,27,36,36,31</sub> | 19.2<br><sub>25,20,32,33,28</sub> | 18.5 · 18.5<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>4,3,2,3,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>0,2,0,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>3,2,3,5,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.2 | 1.9 | 25.3 |
| Miles Bridges | 100% | 30.2<br><sub>32,28,27,25,29</sub> | 14.4<br><sub>18,13,13,11,26</sub> | 14.5 · 14.5<br><sub>o 51% · u 49%</sub> | 6.5<br><sub>6,4,8,3,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>4,4,2,2,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>2,1,3,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.5 | 1.3 | 23.7 |
| Collin Gillespie | 100% | 30.2<br><sub>18,29,32,27,27</sub> | 11.7<br><sub>5,17,12,3,6</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>1,8,6,0,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>0,4,8,3,8</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>1,3,3,1,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.2 | 1.8 | 20.2 |
| Dejounte Murray | 98% | 25.3<br><sub>-,-,-,18,20</sub> | 12.1<br><sub>-,-,-,12,8</sub> | 11.5 · 11.5<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>-,-,-,2,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>-,-,-,2,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.1<br><sub>-,-,-,1,0</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 1.4 | 0.3 | 2.2 | 20.8 |
| Khaman Maluach | 100% | 23.8<br><sub>13,26,25,28,19</sub> | 8.3<br><sub>5,11,10,4,0</sub> | 8.5 · 7.5<br><sub>o 46% · u 54%</sub> | 8.1<br><sub>9,11,7,9,5</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 0.9<br><sub>0,0,3,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.2 | 1.4 | 17.3 |
| Jordan Goodwin | 99% | 22.7<br><sub>17,27,16,24,22</sub> | 8.8<br><sub>0,5,0,14,10</sub> | 7.5 · 7.5<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>2,7,4,8,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.4<br><sub>1,7,1,0,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3<br><sub>0,1,0,2,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.2 | 1.0 | 15.6 |
| Oso Ighodaro | 99% | 20.8<br><sub>26,20,19,19,14</sub> | 5.9<br><sub>6,4,4,3,2</sub> |  | 4.7<br><sub>7,2,3,4,2</sub> |  | 2.4<br><sub>1,3,3,2,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.6 | 1.1 | 13.0 |
| Ryan Dunn | 99% | 16.6<br><sub>13,12,19,20,19</sub> | 4.6<br><sub>0,10,2,5,0</sub> |  | 3.6<br><sub>2,7,2,6,2</sub> |  | 1.1<br><sub>2,0,1,1,2</sub> |  | 0.5<br><sub>0,2,0,1,0</sub> |  | 0.7 | 0.4 | 0.5 | 9.3 |
| Drew Timme | 3% | 7.9 | 3.0 |  | 1.5 |  | 0.7 |  | 0.2 |  | 0.2 | 0.1 | 0.5 | 5.1 |
| Jamaree Bouyea | 64% | 7.5<br><sub>-,3,12,1,3</sub> | 3.0<br><sub>-,0,0,0,7</sub> |  | 0.9<br><sub>-,0,1,0,0</sub> |  | 1.1<br><sub>-,0,1,0,1</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 5.0 |
| Rasheer Fleming | 64% | 7.0<br><sub>-,2,2,1,3</sub> | 2.7<br><sub>-,0,2,0,2</sub> |  | 1.2<br><sub>-,1,0,0,0</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.3 | 4.2 |

</details>


### MIN @ UTA
Out: Josh Green (UTA), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Terrence Shannon Jr. (MIN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bones Hyland PTS over 14.5 (15+) | MIN @ UTA | sportsbet | 1.96 | 1.88 | 1.56 | 64.2% | 49.8% | 53.2% | +4.3% | +26.0% | 1.1% |
| Darryn Peterson PTS under 14.5 | MIN @ UTA | sportsbet | 1.96 | 1.90 | 1.64 | 60.9% | 50.0% | 52.6% | +3.1% | +19.4% | 0.8% |
| Lauri Markkanen PTS over 17.5 (18+) | MIN @ UTA | draftkings | 2.20 | 2.15 | 2.37 | 42.2% | 47.9% | 46.5% | +2.3% | -7.1% | 0.5% |
| Keyonte George PTS under 18.5 | MIN @ UTA | betright | 2.00 | 1.99 | 1.70 | 58.8% | 47.7% | 50.3% | +0.7% | +17.7% | 0.2% |
| Jaden McDaniels STL over 1.5 (2+) | MIN @ UTA | draftkings | 2.60 | 2.59 | 2.15 | 46.5% | 36.2% | 38.6% | +0.3% | +20.9% | 0.1% |
| Bones Hyland PR over 17.5 (18+) | MIN @ UTA | draftkings | 1.93 | 1.92 | 1.58 | 63.5% | 48.5% | 52.1% | +0.3% | +22.3% | 0.1% |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 34.3<br><sub>37,29,34,35,36</sub> | 19.7<br><sub>6,10,10,21,23</sub> | 16.5 · 16.5<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>4,2,2,5,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.0<br><sub>0,2,3,2,8</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>0,0,2,1,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.4 | 2.0 | 27.7 |
| Jaden McDaniels | 88% | 33.4<br><sub>30,37,-,39,30</sub> | 16.4<br><sub>17,11,-,7,11</sub> | 17.5 · 16.5<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>7,12,-,5,4</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>2,7,-,7,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>3,1,-,0,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.6 | 0.9 | 1.9 | 25.7 |
| Jonathan Kuminga | 96% | 32.8<br><sub>35,34,38,28,35</sub> | 15.8<br><sub>20,16,21,9,25</sub> | 14.5 · 14.5<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>7,9,5,4,6</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>4,4,3,2,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.3<br><sub>2,2,1,1,5</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.6 | 1.7 | 24.1 |
| Rudy Gobert | 88% | 31.5<br><sub>29,-,32,36,35</sub> | 9.7<br><sub>13,-,9,11,12</sub> | 9.5 · 9.5<br><sub>o 49% · u 51%</sub> | 10.0<br><sub>12,-,7,13,9</sub> | 10.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>3,-,2,1,6</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.9 | 1.4 | 1.2 | 21.9 |
| LaMelo Ball | 99% | 27.5<br><sub>-,-,-,-,-</sub> | 19.2<br><sub>-,-,-,-,-</sub> | 16.5 · 16.5<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 5.1<br><sub>-,-,-,-,-</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 3.1<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.4 | 0.2 | 2.7 | 28.5 |
| Bones Hyland | 99% | 26.8<br><sub>22,25,28,25,34</sub> | 18.4<br><sub>16,32,17,21,28</sub> | 14.5 · 14.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>5,2,5,3,5</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>8,3,4,1,6</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>3,8,3,6,7</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.4 | 1.9 | 25.6 |
| Trey Lyles | 99% | 25.6<br><sub>24,20,36,23,29</sub> | 8.2<br><sub>11,5,17,10,2</sub> |  | 5.9<br><sub>9,3,10,7,6</sub> |  | 1.4<br><sub>3,0,0,1,0</sub> |  | 1.2<br><sub>3,1,3,2,0</sub> |  | 0.8 | 0.4 | 0.7 | 15.5 |
| Zyon Pullin | 88% | 17.1<br><sub>13,16,9,17,25</sub> | 8.1<br><sub>5,8,3,12,25</sub> |  | 2.1<br><sub>1,2,1,3,1</sub> |  | 2.1<br><sub>2,3,0,1,4</sub> |  | 0.3<br><sub>1,0,0,0,1</sub> |  | 0.6 | 0.1 | 0.9 | 12.3 |
| Joan Beringer | 64% | 17.0<br><sub>18,40,16,-,-</sub> | 5.5<br><sub>8,21,8,-,-</sub> | 5.5 · 5.5<br><sub>o 46% · u 54%</sub> | 5.8<br><sub>7,12,8,-,-</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 0.6<br><sub>0,4,1,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.6 | 1.6 | 0.6 | 11.9 |
| Johni Broome | 52% | 10.3<br><sub>-,-,-,12,13</sub> | 3.5<br><sub>-,-,-,2,5</sub> |  | 2.8<br><sub>-,-,-,5,3</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.3 | 0.5 | 6.9 |
| Cody Williams | 63% | 6.8<br><sub>4,9,10,-,2</sub> | 0.5<br><sub>0,0,2,-,0</sub> |  | 0.8<br><sub>0,2,0,-,0</sub> |  | 0.2<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 1.6 |
| Isaiah Evans | 38% | 5.6<br><sub>-,-,-,-,2</sub> | 5.0<br><sub>-,-,-,-,0</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 6.4 |

</details>

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 32.4<br><sub>40,40,36,36,32</sub> | 17.8<br><sub>18,19,22,26,12</sub> | 19.5 · 18.5<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>4,3,5,4,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 5.7<br><sub>5,3,7,13,8</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>2,1,1,4,0</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.2 | 3.1 | 27.2 |
| Darryn Peterson | 99% | 29.0<br><sub>40,37,30,34,34</sub> | 13.6<br><sub>19,22,21,6,11</sub> | 14.5 · 14.5<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>5,2,1,5,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>4,3,6,5,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.8 | 2.1 | 21.1 |
| Lauri Markkanen | 98% | 27.4<br><sub>-,-,-,29,23</sub> | 17.0<br><sub>-,-,-,24,9</sub> | 16.5 · 17.5<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>-,-,-,5,4</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>-,-,-,0,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>-,-,-,3,0</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.8 | 0.5 | 1.6 | 24.3 |
| Ace Bailey | 99% | 26.3<br><sub>34,38,32,36,18</sub> | 11.2<br><sub>26,13,23,14,8</sub> | 10.5 · 10.5<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>6,8,5,2,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>0,4,2,1,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>3,1,2,2,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.8 | 1.6 | 17.1 |
| Jaren Jackson Jr. | 98% | 22.2<br><sub>-,-,-,-,-</sub> | 14.2<br><sub>-,-,-,-,-</sub> | – · 10.5<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.9 | 1.1 | 2.1 | 20.3 |
| Brice Sensabaugh | 99% | 21.4<br><sub>34,28,34,24,30</sub> | 12.1<br><sub>18,12,19,13,35</sub> | 10.5 · 11.5<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>4,0,4,3,9</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.7<br><sub>6,3,0,3,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>4,2,3,3,6</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.2 | 1.6 | 17.1 |
| Jusuf Nurkic | 96% | 20.7<br><sub>20,22,19,22,25</sub> | 8.5<br><sub>9,5,6,8,15</sub> | 6.5 · 6.5<br><sub>o 53% · u 47%</sub> | 8.0<br><sub>7,4,8,11,11</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>9,2,7,6,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 0.5<br><sub>1,0,0,0,1</sub> |  | 1.0 | 0.5 | 1.9 | 21.1 |
| Jaxson Hayes | 96% | 18.3<br><sub>28,25,26,26,19</sub> | 7.2<br><sub>6,16,18,19,5</sub> |  | 5.0<br><sub>10,10,9,2,9</sub> |  | 1.2<br><sub>3,3,2,4,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.8 | 0.9 | 13.4 |
| Svi Mykhailiuk | 67% | 16.1<br><sub>-,-,-,-,18</sub> | 5.9<br><sub>-,-,-,-,9</sub> |  | 1.8<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.9<br><sub>-,-,-,-,3</sub> |  | 0.4 | 0.1 | 0.8 | 9.0 |
| Cam Thomas | 96% | 11.8<br><sub>16,19,14,18,9</sub> | 6.8<br><sub>5,17,4,8,7</sub> |  | 1.3<br><sub>1,0,2,4,1</sub> |  | 1.5<br><sub>2,2,3,3,1</sub> |  | 0.5<br><sub>1,2,1,0,1</sub> |  | 0.3 | 0.1 | 0.9 | 9.5 |
| Isaiah Collier | 52% | 11.5<br><sub>-,-,18,-,10</sub> | 5.0<br><sub>-,-,11,-,3</sub> |  | 1.7<br><sub>-,-,4,-,1</sub> |  | 3.0<br><sub>-,-,5,-,5</sub> |  | 0.2<br><sub>-,-,2,-,1</sub> |  | 0.5 | 0.2 | 1.1 | 9.6 |
| Josh Okogie | 99% | 11.5<br><sub>16,17,13,6,14</sub> | 2.8<br><sub>3,5,2,0,0</sub> |  | 1.8<br><sub>2,3,0,0,2</sub> |  | 0.7<br><sub>1,1,3,0,3</sub> |  | 0.2<br><sub>1,1,0,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 5.2 |
| Kyle Filipowski | 91% | 8.6<br><sub>9,13,16,8,5</sub> | 4.6<br><sub>8,0,10,2,7</sub> |  | 2.9<br><sub>5,4,7,2,1</sub> |  | 1.0<br><sub>0,0,0,0,1</sub> |  | 0.3<br><sub>1,0,1,0,1</sub> |  | 0.3 | 0.2 | 0.7 | 8.4 |
| Mo Bamba | 64% | 7.9<br><sub>-,-,3,-,5</sub> | 2.5<br><sub>-,-,0,-,2</sub> |  | 2.5<br><sub>-,-,0,-,1</sub> |  | 0.4<br><sub>-,-,0,-,1</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.1 | 0.6 | 0.4 | 5.4 |

</details>


### NOP @ LAL
Out: Luka Doncic (LAL), Bennedict Mathurin (NOP), Karlo Matkovic (NOP), Jaron Pierre Jr. (NOP)

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. | 97% | 34.4<br><sub>-,-,-,42,34</sub> | 20.0<br><sub>-,-,-,21,28</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>-,-,-,13,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>-,-,-,2,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.7<br><sub>-,-,-,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.3 | 2.4 | 28.8 |
| Zion Williamson | 93% | 32.8<br><sub>38,35,32,39,35</sub> | 20.9<br><sub>34,18,29,31,23</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 5.6<br><sub>12,5,9,5,3</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>5,5,3,6,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.5<br><sub>2,0,2,1,0</sub> |  | 1.4 | 0.7 | 2.7 | 29.8 |
| Jeremiah Fears | 99% | 28.9<br><sub>37,34,25,24,23</sub> | 14.2<br><sub>21,20,14,4,12</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>3,7,4,2,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.9<br><sub>6,10,3,2,4</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.2<br><sub>0,0,2,0,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.3 | 0.4 | 2.6 | 23.0 |
| Jalen Green | 99% | 27.4<br><sub>-,-,28,31,26</sub> | 13.2<br><sub>-,-,19,12,4</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>-,-,2,4,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.8<br><sub>-,-,1,4,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>-,-,3,2,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.2 | 2.1 | 19.3 |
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
| Walker Kessler | 99% | 33.3<br><sub>35,32,32,33,35</sub> | 14.7<br><sub>11,10,11,6,12</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 13.4<br><sub>16,12,10,11,12</sub> | 12.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>2,1,0,6,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.0 | 2.3 | 2.0 | 30.5 |
| Quentin Grimes | 99% | 33.0<br><sub>24,22,32,21,39</sub> | 17.2<br><sub>7,6,14,14,24</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>1,1,2,1,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>0,4,4,2,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>1,1,2,2,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.4 | 2.2 | 24.8 |
| Jake LaRavia | 99% | 25.7<br><sub>26,25,19,21,24</sub> | 7.2<br><sub>5,5,2,11,2</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>6,7,4,2,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>2,2,2,1,3</sub> |  | 0.7<br><sub>1,1,0,2,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.3 | 0.6 | 1.1 | 14.2 |
| Matisse Thybulle | 99% | 25.0<br><sub>23,22,11,25,26</sub> | 8.2<br><sub>3,14,2,3,10</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>2,4,1,3,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>0,0,0,2,3</sub> |  | 1.3<br><sub>1,2,0,1,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 2.2 | 0.8 | 1.2 | 12.8 |
| Ziaire Williams | 99% | 22.5<br><sub>20,17,25,26,21</sub> | 9.9<br><sub>5,7,20,17,5</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>4,5,4,3,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>0,0,1,2,0</sub> |  | 1.4<br><sub>1,1,5,5,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.3 | 1.1 | 14.3 |
| Collin Sexton | 99% | 20.2<br><sub>15,10,12,11,20</sub> | 13.8<br><sub>6,2,9,7,16</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>2,2,3,1,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.7<br><sub>1,0,2,0,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>0,0,0,1,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.2 | 1.9 | 18.7 |
| Sandro Mamukelashvili | 99% | 19.4<br><sub>16,28,17,14,17</sub> | 9.4<br><sub>1,17,7,6,10</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>2,6,2,6,1</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,2,1,0,0</sub> |  | 1.1<br><sub>0,5,1,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.5 | 0.8 | 15.4 |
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
