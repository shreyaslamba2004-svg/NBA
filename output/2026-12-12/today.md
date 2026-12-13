# NBA model · Sat 12 Dec 2026 (US date)

Updated **Sun 13 Dec, 12:41 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-12/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| MIN @ PHX | player minutes | Bones Hyland projected 32 min; most in his last 10 games is 28 | minutes 32 vs 17 this season; teammates out: Ball, Beringer, Clark, DiVincenzo (~149 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Robert Williams III REB over 13.5 (14+) | ATL @ POR | draftkings | 23.00 | 19.88 | 11.94 | 8.4% | 4.1% | 5.0% | +15.7% | +92.6% | 0.2% |
| Robert Williams III REB over 11.5 (12+) | ATL @ POR | draftkings | 11.40 | 9.93 | 6.03 | 16.6% | 8.2% | 10.1% | +14.8% | +89.0% | 0.4% |
| Ja Morant PRA over 44.5 (45+) | ATL @ POR | draftkings | 16.00 | 14.03 | 8.64 | 11.6% | 5.8% | 7.1% | +14.0% | +85.2% | 0.2% |
| Ja Morant PTS over 34.5 (35+) | ATL @ POR | draftkings | 21.00 | 18.45 | 11.41 | 8.8% | 4.5% | 5.4% | +13.8% | +84.1% | 0.2% |
| Bam Adebayo REB over 13.5 (14+) | NYK @ MIA | draftkings | 13.20 | 11.68 | 7.30 | 13.7% | 7.1% | 8.6% | +13.0% | +80.8% | 0.3% |
| Ja Morant PA over 39.5 (40+) | ATL @ POR | draftkings | 13.80 | 12.29 | 7.77 | 12.9% | 6.8% | 8.1% | +12.3% | +77.7% | 0.2% |
| Jalen Johnson STL over 2.5 (3+) | ATL @ POR | draftkings | 8.90 | 7.92 | 5.01 | 20.0% | 10.5% | 12.6% | +12.3% | +77.6% | 0.4% |
| Bam Adebayo PRA over 44.5 (45+) | NYK @ MIA | draftkings | 14.00 | 12.47 | 7.89 | 12.7% | 6.7% | 8.0% | +12.3% | +77.4% | 0.2% |
| Ja Morant PA over 44.5 (45+) | ATL @ POR | draftkings | 26.00 | 23.26 | 14.83 | 6.7% | 3.6% | 4.3% | +11.8% | +75.3% | 0.1% |
| Ja Morant PRA over 49.5 (50+) | ATL @ POR | draftkings | 27.00 | 24.69 | 16.43 | 6.1% | 3.5% | 4.0% | +9.3% | +64.4% | 0.1% |
| Onyeka Okongwu STL over 2.5 (3+) | ATL @ POR | draftkings | 9.20 | 8.45 | 5.65 | 17.7% | 10.2% | 11.8% | +9.0% | +62.7% | 0.3% |
| Devin Booker AST over 9.5 (10+) | MIN @ PHX | draftkings | 17.40 | 16.03 | 10.79 | 9.3% | 5.4% | 6.2% | +8.6% | +61.2% | 0.1% |
| Bam Adebayo REB over 11.5 (12+) | NYK @ MIA | draftkings | 5.93 | 5.46 | 3.68 | 27.2% | 15.8% | 18.3% | +8.6% | +61.0% | 0.4% |
| OG Anunoby PTS over 24.5 (25+) | NYK @ MIA | draftkings | 9.40 | 8.66 | 5.85 | 17.1% | 9.9% | 11.6% | +8.5% | +60.8% | 0.2% |
| Robert Williams III REB over 9.5 (10+) | ATL @ POR | draftkings | 5.39 | 4.98 | 3.39 | 29.5% | 17.3% | 20.1% | +8.2% | +59.2% | 0.5% |
| Bam Adebayo REB over 15.5 (16+) | NYK @ MIA | draftkings | 26.00 | 24.10 | 16.41 | 6.1% | 3.6% | 4.2% | +8.0% | +58.5% | 0.1% |
| Brice Sensabaugh PTS over 19.5 (20+) | DEN @ UTA | draftkings | 11.80 | 10.95 | 7.51 | 13.3% | 7.9% | 9.1% | +7.7% | +57.1% | 0.2% |
| Jalen Johnson STL over 3.5 (4+) | ATL @ POR | draftkings | 21.00 | 19.53 | 13.44 | 7.4% | 4.5% | 5.1% | +7.5% | +56.3% | 0.1% |
| Bones Hyland PTS over 34.5 (35+) | MIN @ PHX | draftkings | 20.60 | 19.16 | 13.20 | 7.6% | 4.5% | 5.2% | +7.5% | +56.0% | 0.1% |
| Bam Adebayo PRA over 49.5 (50+) | NYK @ MIA | draftkings | 25.00 | 23.26 | 16.03 | 6.2% | 3.7% | 4.3% | +7.4% | +55.9% | 0.1% |
| Bones Hyland PTS over 29.5 (30+) | MIN @ PHX | draftkings | 9.70 | 9.04 | 6.25 | 16.0% | 9.6% | 11.1% | +7.3% | +55.2% | 0.2% |
| Ja Morant PTS over 29.5 (30+) | ATL @ POR | draftkings | 8.80 | 8.21 | 5.68 | 17.6% | 10.6% | 12.2% | +7.2% | +54.9% | 0.2% |
| Jaden McDaniels PRA over 44.5 (45+) | MIN @ PHX | draftkings | 16.80 | 15.67 | 10.87 | 9.2% | 5.6% | 6.4% | +7.1% | +54.6% | 0.1% |
| Jaden McDaniels PRA over 39.5 (40+) | MIN @ PHX | draftkings | 8.40 | 7.85 | 5.45 | 18.3% | 11.1% | 12.7% | +7.0% | +54.1% | 0.2% |
| OG Anunoby PTS over 29.5 (30+) | NYK @ MIA | draftkings | 22.00 | 20.58 | 14.29 | 7.0% | 4.2% | 4.9% | +7.0% | +53.9% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Robert Williams III REB over 8.5 (9+) | ATL @ POR | draftkings | 3.82 | 3.63 | 2.63 | 38.1% | 24.5% | 27.5% | +5.1% | +45.5% | 0.4% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray STL over 1.5 (2+) | DEN @ UTA | draftkings | 2.70 | 2.16 | 2.96 | 33.8% | 50.0% | 46.3% | +25.1% | -8.8% | 2.0% |
| Jalen Johnson STL over 1.5 (2+) | ATL @ POR | draftkings | 3.37 | 3.20 | 2.30 | 43.5% | 27.7% | 31.3% | +5.3% | +46.6% | 0.6% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| NYK @ MIA | Sun 13 Dec 12:30 | 115.7–113.8 | NYK 55% | 1.81 / 2.23 | MIA +2.5 | 229.5 | MIA -1.5 covers 42%; o220.5 68% |
| MIN @ PHX | Sun 13 Dec 13:00 | 111.8–113.3 | MIN 46% | 2.18 / 1.85 | PHX -1.5 | 224.5 | PHX +1.5 covers 57%; o214.5 71% |
| DEN @ UTA | Sun 13 Dec 13:30 | 118.5–116.7 | DEN 55% | 1.82 / 2.22 | UTA +2.5 | 235.5 | UTA +5.5 covers 60%; o235.5 49% |
| ATL @ POR | Sun 13 Dec 14:00 | 112.6–112.3 | ATL 51% | 1.96 / 2.05 | POR +0.5 | 224.5 | POR -1.5 covers 46%; o227.5 44% |

### NYK @ MIA
Out: Pelle Larsson (MIA), Jordan Clarkson (NYK), Miles McBride (NYK)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| OG Anunoby PTS over 15.5 (16+) | NYK @ MIA | pointsbetau | 2.00 | 1.96 | 1.74 | 57.3% | 49.3% | 51.1% | +2.2% | +14.7% | 0.5% |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 34.9<br><sub>31,35,38,38,37</sub> | 27.0<br><sub>20,27,13,37,22</sub> | 26.5 · 26.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>2,4,3,3,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 6.5<br><sub>3,6,9,7,5</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>1,1,1,3,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.8 | 0.2 | 2.5 | 36.5 |
| OG Anunoby | 99% | 33.1<br><sub>32,35,37,-,-</sub> | 17.7<br><sub>10,17,20,-,-</sub> | 14.5 · 14.5<br><sub>o 51% · u 49%</sub> | 5.5<br><sub>5,1,12,-,-</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>1,1,7,-,-</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>0,1,3,-,-</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.4 | 0.8 | 1.6 | 25.2 |
| Karl-Anthony Towns | 99% | 33.1<br><sub>33,32,-,33,38</sub> | 20.2<br><sub>27,23,-,20,33</sub> | 20.5 · 19.5<br><sub>o 47% · u 53%</sub> | 12.8<br><sub>11,13,-,13,10</sub> | 11.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>4,7,-,2,6</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>2,2,-,1,3</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.8 | 2.9 | 37.4 |
| Josh Hart | 99% | 30.6<br><sub>-,-,35,34,27</sub> | 9.8<br><sub>-,-,17,15,11</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 6.8<br><sub>-,-,5,8,2</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.6<br><sub>-,-,3,4,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>-,-,5,3,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.2 | 1.5 | 21.2 |
| Mikal Bridges | 99% | 30.3<br><sub>29,37,35,31,33</sub> | 12.5<br><sub>6,22,16,11,20</sub> | 11.5 · 12.5<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>2,4,3,2,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>5,7,2,8,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>0,2,4,1,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.5 | 1.1 | 19.0 |
| Landry Shamet | 99% | 29.6<br><sub>28,28,28,34,35</sub> | 11.6<br><sub>9,7,11,15,15</sub> | 9.5 · 9.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>0,5,3,2,7</sub> |  | 1.9<br><sub>0,5,3,2,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>2,2,2,3,4</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.7 | 0.1 | 0.9 | 15.9 |
| Jose Alvarado | 96% | 12.3<br><sub>15,12,10,9,11</sub> | 4.8<br><sub>3,7,0,0,5</sub> |  | 1.4<br><sub>2,2,1,0,0</sub> |  | 2.0<br><sub>3,1,2,0,2</sub> |  | 0.6<br><sub>1,1,0,0,1</sub> |  | 0.6 | 0.1 | 0.7 | 8.2 |
| Andre Drummond | 99% | 11.9<br><sub>-,-,-,13,10</sub> | 3.5<br><sub>-,-,-,6,0</sub> |  | 5.2<br><sub>-,-,-,5,1</sub> |  | 0.7<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.4 | 0.7 | 9.5 |
| Mohamed Diawara | 88% | 11.5<br><sub>4,18,18,21,12</sub> | 4.2<br><sub>0,7,12,5,3</sub> |  | 2.0<br><sub>0,3,3,2,4</sub> |  | 1.2<br><sub>0,2,1,0,1</sub> |  | 0.6<br><sub>0,1,4,1,1</sub> |  | 0.3 | 0.2 | 0.5 | 7.4 |
| Tyler Kolek | 52% | 8.3<br><sub>9,10,-,-,-</sub> | 3.0<br><sub>2,2,-,-,-</sub> |  | 1.1<br><sub>1,0,-,-,-</sub> |  | 2.2<br><sub>3,3,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.4 |
| Pacome Dadiet | 63% | 7.3<br><sub>19,5,-,-,4</sub> | 3.0<br><sub>8,0,-,-,0</sub> |  | 1.1<br><sub>1,1,-,-,0</sub> |  | 0.6<br><sub>3,0,-,-,0</sub> |  | 0.2<br><sub>2,0,-,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.7 |
| James Wiseman | 64% | 7.2<br><sub>15,13,19,2,-</sub> | 2.6<br><sub>5,2,6,0,-</sub> |  | 2.4<br><sub>9,3,3,1,-</sub> |  | 0.3<br><sub>0,0,1,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.1 | 0.3 | 0.5 | 5.3 |
| Jaden Akins | 30% | 6.7<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.4 | 0.8 |
| Dalton Knecht | 52% | 5.9<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>-,-,-,-,0</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.1 | 0.2 | 3.9 |
| Tyler Nickel | 63% | 5.7<br><sub>-,-,-,6,-</sub> | 2.4<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.1 | 0.2 | 0.3 | 3.0 |

</details>

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell | 99% | 37.1<br><sub>37,37,37,34,24</sub> | 14.6<br><sub>14,16,16,11,7</sub> | 13.5 · 13.5<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>1,2,2,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 8.2<br><sub>9,9,12,8,5</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,3,2,1,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.3 | 2.5 | 25.8 |
| Bam Adebayo | 99% | 36.1<br><sub>38,36,35,34,23</sub> | 19.7<br><sub>19,8,23,20,20</sub> | 18.5 · 18.5<br><sub>o 52% · u 48%</sub> | 9.5<br><sub>9,10,13,1,11</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>3,5,9,1,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>2,0,2,1,3</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.3 | 0.7 | 1.7 | 33.1 |
| Giannis Antetokounmpo | 84% | 34.6<br><sub>32,32,34,-,27</sub> | 27.0<br><sub>36,27,29,-,21</sub> | 27.5 · 27.5<br><sub>o 48% · u 52%</sub> | 12.5<br><sub>9,9,13,-,4</sub> | 11.5<br><sub>o 55% · u 45%</sub> | 5.3<br><sub>4,5,3,-,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 0.5<br><sub>0,2,1,-,0</sub> | 0.5<br><sub>o 38% · u 62%</sub> | 1.0 | 1.1 | 3.0 | 44.8 |
| Klay Thompson | 96% | 27.5<br><sub>30,28,29,19,23</sub> | 14.0<br><sub>17,27,18,6,12</sub> | 13.5 · 13.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>3,3,4,1,4</sub> |  | 2.0<br><sub>1,1,1,4,5</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 2.7<br><sub>3,7,3,0,4</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 0.5 | 0.5 | 1.1 | 18.2 |
| Andrew Wiggins | 99% | 25.4<br><sub>22,23,18,21,22</sub> | 10.0<br><sub>9,5,8,10,12</sub> | 8.5 · 8.5<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>2,4,1,5,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.7<br><sub>2,1,0,2,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>1,1,1,2,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.6 | 0.8 | 0.9 | 15.0 |
| Ryan Conwell | 98% | 23.5<br><sub>18,23,27,20,19</sub> | 8.9<br><sub>6,4,13,8,19</sub> | 8.5 · 8.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>2,5,2,3,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.5<br><sub>3,2,3,1,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>2,0,3,2,5</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.7 | 0.2 | 1.0 | 12.6 |
| Bobby Portis | 99% | 18.8<br><sub>18,17,14,17,21</sub> | 8.1<br><sub>8,2,8,11,10</sub> | 6.5 · 6.5<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>9,5,8,6,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 0.9<br><sub>0,1,1,0,0</sub> |  | 1.1<br><sub>2,0,2,1,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.5 | 0.2 | 0.6 | 14.1 |
| Dru Smith | 52% | 13.8<br><sub>-,-,-,3,23</sub> | 3.8<br><sub>-,-,-,0,6</sub> |  | 1.9<br><sub>-,-,-,0,4</sub> |  | 2.0<br><sub>-,-,-,0,6</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 1.0 | 0.2 | 0.7 | 7.7 |
| Nikola Jovic | 67% | 13.6<br><sub>-,5,13,27,13</sub> | 4.7<br><sub>-,1,0,12,8</sub> |  | 2.5<br><sub>-,2,1,5,2</sub> |  | 1.7<br><sub>-,0,3,9,3</sub> |  | 0.6<br><sub>-,0,0,2,2</sub> |  | 0.3 | 0.3 | 0.6 | 8.9 |
| Tim Hardaway Jr. | 38% | 12.8<br><sub>4,-,-,-,-</sub> | 4.8<br><sub>0,-,-,-,-</sub> |  | 1.3<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.6 |
| Simone Fontecchio | 58% | 11.6<br><sub>-,-,-,17,8</sub> | 5.1<br><sub>-,-,-,10,6</sub> |  | 2.0<br><sub>-,-,-,3,0</sub> |  | 0.8<br><sub>-,-,-,1,1</sub> |  | 0.7<br><sub>-,-,-,2,2</sub> |  | 0.3 | 0.1 | 0.4 | 7.8 |
| Myron Gardner | 91% | 11.3<br><sub>10,10,15,15,3</sub> | 3.7<br><sub>3,2,10,6,0</sub> | 5.5 · 5.5 | 2.5<br><sub>1,2,0,4,0</sub> | 3.5 | 0.7<br><sub>0,0,0,0,0</sub> | 1.5 | 0.4<br><sub>1,0,2,0,0</sub> | 0.5 | 0.3 | 0.3 | 0.4 | 6.9 |
| Keshad Johnson | 58% | 7.0<br><sub>-,-,-,-,6</sub> | 2.7<br><sub>-,-,-,-,0</sub> |  | 1.6<br><sub>-,-,-,-,2</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 4.6 |
| Vladislav Goldin | 38% | 6.6<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.6 | 0.3 | 4.2 |
| Nick Richards | 52% | 6.5<br><sub>-,-,-,4,7</sub> | 2.5<br><sub>-,-,-,2,8</sub> |  | 2.1<br><sub>-,-,-,2,3</sub> |  | 0.2<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.1 | 0.3 | 0.4 | 4.8 |
| Tre Donaldson | 52% | 5.8<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.8 | 3.0 |

</details>


### MIN @ PHX
Out: Luke Kennard (PHX), Drew Timme (PHX), Mark Williams (PHX), LaMelo Ball (MIN), Joan Beringer (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Terrence Shannon Jr. (MIN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bones Hyland PTS over 17.5 (18+) | MIN @ PHX | draftkings | 1.93 | 1.87 | 1.61 | 62.2% | 51.0% | 53.5% | +3.5% | +20.4% | 0.9% |
| Collin Gillespie PTS over 9.5 (10+) | MIN @ PHX | betright | 2.00 | 1.94 | 1.70 | 58.8% | 49.3% | 51.4% | +2.9% | +17.6% | 0.7% |
| Dillon Brooks PTS over 16.5 (17+) | MIN @ PHX | sportsbet | 2.02 | 2.00 | 1.85 | 54.1% | 48.8% | 50.0% | +1.0% | +9.3% | 0.2% |
| Ayo Dosunmu PTS over 19.5 (20+) | MIN @ PHX | pointsbetau | 2.00 | 1.99 | 1.92 | 52.1% | 49.8% | 50.3% | +0.6% | +4.2% | 0.2% |
| Jaden McDaniels PTS over 18.5 (19+) | MIN @ PHX | pointsbetau | 2.00 | 1.99 | 1.86 | 53.9% | 49.2% | 50.3% | +0.5% | +7.8% | 0.1% |
| Collin Gillespie AST over 3.5 (4+) | MIN @ PHX | draftkings | 2.30 | 2.29 | 1.86 | 53.8% | 40.7% | 43.6% | +0.4% | +23.6% | 0.1% |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels | 100% | 36.8<br><sub>29,30,37,-,39</sub> | 20.3<br><sub>6,17,11,-,7</sub> | 18.5 · 18.5<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>3,7,12,-,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>2,2,7,-,7</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>0,3,1,-,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.7 | 0.9 | 2.7 | 31.1 |
| Ayo Dosunmu | 100% | 36.4<br><sub>38,37,29,34,35</sub> | 21.1<br><sub>34,6,10,10,21</sub> | 19.5 · 19.5<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>6,4,2,2,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.6<br><sub>6,0,2,3,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>4,0,0,2,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.3 | 0.3 | 2.8 | 30.3 |
| Jonathan Kuminga | 100% | 34.8<br><sub>32,35,34,38,28</sub> | 17.5<br><sub>14,20,16,21,9</sub> | 16.5 · 16.5<br><sub>o 50% · u 50%</sub> | 6.2<br><sub>5,7,9,5,4</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>3,4,4,3,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>2,2,2,1,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.6 | 2.3 | 26.7 |
| Rudy Gobert | 100% | 33.6<br><sub>26,29,-,32,36</sub> | 11.7<br><sub>15,13,-,9,11</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 11.6<br><sub>11,12,-,7,13</sub> | 10.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>2,3,-,2,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.8 | 1.1 | 1.6 | 25.6 |
| Bones Hyland | 100% | 32.3<br><sub>24,22,25,28,25</sub> | 21.1<br><sub>15,16,32,17,21</sub> | 17.5 · 17.5<br><sub>o 54% · u 46%</sub> | 3.7<br><sub>4,5,2,5,3</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 5.5<br><sub>4,8,3,4,1</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 3.6<br><sub>3,3,8,3,6</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 1.3 | 0.5 | 2.6 | 30.2 |
| Trey Lyles | 99% | 27.6<br><sub>21,24,20,36,23</sub> | 9.1<br><sub>9,11,5,17,10</sub> | 8.5 · 9.5<br><sub>o 47% · u 53%</sub> | 6.3<br><sub>6,9,3,10,7</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>2,3,0,0,1</sub> |  | 1.3<br><sub>1,3,1,3,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.7 | 0.5 | 1.0 | 17.1 |
| Zyon Pullin | 84% | 18.5<br><sub>19,13,16,9,17</sub> | 7.3<br><sub>7,5,8,3,12</sub> |  | 2.5<br><sub>4,1,2,1,3</sub> |  | 2.1<br><sub>3,2,3,0,1</sub> |  | 0.3<br><sub>0,1,0,0,0</sub> |  | 0.5 | 0.1 | 1.0 | 11.9 |
| Cody Williams | 52% | 11.4<br><sub>-,4,9,10,-</sub> | 0.9<br><sub>-,0,0,2,-</sub> |  | 1.3<br><sub>-,0,2,0,-</sub> |  | 0.5<br><sub>-,0,0,1,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.4 | 0.3 | 0.5 | 2.7 |
| Johni Broome | 43% | 11.2<br><sub>-,-,-,-,12</sub> | 3.8<br><sub>-,-,-,-,2</sub> |  | 3.0<br><sub>-,-,-,-,5</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.3 | 0.5 | 7.4 |
| Isaiah Evans | 23% | 8.0<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.4 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 100% | 37.3<br><sub>35,36,35,35,39</sub> | 26.4<br><sub>23,13,31,31,19</sub> | 25.5 · 25.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>4,2,5,0,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>2,6,4,5,7</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.1<br><sub>2,2,3,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.3 | 3.3 | 36.0 |
| Dillon Brooks | 100% | 32.7<br><sub>28,31,27,36,36</sub> | 18.1<br><sub>13,25,20,32,33</sub> | 16.5 · 16.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>2,4,3,2,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>1,0,2,0,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.0<br><sub>2,3,2,3,5</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.2 | 1.8 | 24.4 |
| Miles Bridges | 100% | 29.8<br><sub>31,32,28,27,25</sub> | 13.4<br><sub>14,18,13,13,11</sub> | 13.5 · 13.5<br><sub>o 47% · u 53%</sub> | 6.4<br><sub>7,6,4,8,3</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>1,4,4,2,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>2,2,1,3,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.8 | 0.5 | 1.2 | 22.6 |
| Collin Gillespie | 100% | 29.6<br><sub>28,18,29,32,27</sub> | 11.3<br><sub>10,5,17,12,3</sub> | 9.5 · 9.5<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>6,1,8,6,0</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>5,0,4,8,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>2,1,3,3,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.3 | 0.2 | 1.7 | 19.5 |
| Dejounte Murray | 98% | 25.6<br><sub>-,-,-,-,18</sub> | 12.2<br><sub>-,-,-,-,12</sub> | 11.5 · 10.5<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>-,-,-,-,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>-,-,-,-,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.1<br><sub>-,-,-,-,1</sub> |  | 1.3 | 0.3 | 2.3 | 20.7 |
| Khaman Maluach | 100% | 25.2<br><sub>21,13,26,25,28</sub> | 9.1<br><sub>7,5,11,10,4</sub> | 8.5 · 8.5<br><sub>o 50% · u 50%</sub> | 7.9<br><sub>7,9,11,7,9</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 0.9<br><sub>0,0,0,3,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.4 | 1.4 | 17.9 |
| Oso Ighodaro | 99% | 22.7<br><sub>27,26,20,19,19</sub> | 6.2<br><sub>10,6,4,4,3</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 5.1<br><sub>6,7,2,3,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>5,1,3,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.7 | 1.2 | 13.8 |
| Jordan Goodwin | 99% | 21.8<br><sub>22,17,27,16,24</sub> | 7.9<br><sub>13,0,5,0,14</sub> | 7.5 · 7.5<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>4,2,7,4,8</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>3,1,7,1,0</sub> |  | 1.1<br><sub>3,0,1,0,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.2 | 0.9 | 14.8 |
| Ryan Dunn | 99% | 15.6<br><sub>11,13,12,19,20</sub> | 4.2<br><sub>0,0,10,2,5</sub> |  | 3.8<br><sub>2,2,7,2,6</sub> |  | 1.0<br><sub>2,2,0,1,1</sub> |  | 0.4<br><sub>0,0,2,0,1</sub> |  | 0.6 | 0.4 | 0.6 | 8.9 |
| Pat Spencer | 58% | 7.0<br><sub>-,-,2,-,1</sub> | 2.5<br><sub>-,-,0,-,0</sub> |  | 1.0<br><sub>-,-,0,-,0</sub> |  | 1.1<br><sub>-,-,0,-,0</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.6 |
| Jamaree Bouyea | 58% | 6.9<br><sub>-,-,3,12,1</sub> | 2.7<br><sub>-,-,0,0,0</sub> |  | 0.9<br><sub>-,-,0,1,0</sub> |  | 1.0<br><sub>-,-,0,1,0</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.5 |
| Rasheer Fleming | 58% | 6.7<br><sub>-,-,2,2,1</sub> | 2.4<br><sub>-,-,0,2,0</sub> |  | 1.1<br><sub>-,-,1,0,0</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.2 | 0.2 | 0.3 | 3.8 |
| Koa Peat | 63% | 6.1<br><sub>-,-,2,2,1</sub> | 3.2<br><sub>-,-,0,2,0</sub> |  | 1.3<br><sub>-,-,1,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.2 | 0.3 | 0.3 | 4.7 |

</details>


### DEN @ UTA
Out: Josh Green (UTA), Jaren Jackson Jr. (UTA), Bryce Hopkins (DEN), Spencer Jones (DEN), Cam Whitmore (DEN)

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic | 99% | 36.6<br><sub>39,36,39,35,32</sub> | 25.7<br><sub>24,28,18,30,18</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 11.4<br><sub>8,18,13,13,4</sub> | 11.5<br><sub>o 52% · u 48%</sub> | 10.0<br><sub>4,5,11,10,7</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>1,2,1,2,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.6 | 0.8 | 3.2 | 47.1 |
| Jamal Murray | 99% | 35.6<br><sub>34,-,36,31,37</sub> | 25.8<br><sub>18,-,39,15,17</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>3,-,3,3,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.4<br><sub>4,-,3,6,7</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>0,-,7,1,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.7 | 2.1 | 35.4 |
| Christian Braun | 99% | 32.5<br><sub>31,-,34,34,30</sub> | 12.8<br><sub>11,-,7,7,10</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>5,-,5,2,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>4,-,2,2,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>1,-,0,1,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.3 | 0.4 | 0.9 | 20.1 |
| Cameron Johnson | 99% | 28.6<br><sub>27,36,31,18,21</sub> | 12.4<br><sub>10,18,11,3,13</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>3,3,3,3,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.3<br><sub>3,1,3,2,0</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.9<br><sub>2,1,3,1,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.3 | 1.0 | 18.1 |
| Aaron Gordon | 99% | 28.0<br><sub>31,-,21,31,18</sub> | 11.4<br><sub>13,-,3,9,2</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>5,-,2,7,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>0,-,2,4,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0<br><sub>1,-,1,1,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.7 | 0.5 | 1.0 | 19.1 |
| DeMar DeRozan | 98% | 21.1<br><sub>21,-,10,30,23</sub> | 10.9<br><sub>6,-,6,19,15</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,-,0,5,2</sub> |  | 2.2<br><sub>2,-,0,2,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.3<br><sub>0,-,0,0,0</sub> |  | 0.8 | 0.2 | 1.0 | 15.4 |
| Trevon Brazile | 99% | 16.9<br><sub>8,28,16,17,20</sub> | 5.0<br><sub>2,7,5,5,15</sub> |  | 4.0<br><sub>4,11,2,2,1</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>0,1,1,1,1</sub> |  | 0.5 | 0.5 | 0.6 | 9.6 |
| Julian Strawther | 88% | 16.3<br><sub>17,28,17,14,23</sub> | 7.7<br><sub>12,16,4,7,17</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>1,1,4,6,5</sub> |  | 1.2<br><sub>2,4,1,2,2</sub> |  | 1.0<br><sub>1,4,0,2,3</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.5 | 0.1 | 0.7 | 11.2 |
| Marvin Bagley III | 99% | 14.2<br><sub>9,27,8,13,12</sub> | 6.7<br><sub>7,5,2,9,5</sub> |  | 4.1<br><sub>3,7,2,4,3</sub> |  | 0.7<br><sub>1,1,1,0,0</sub> |  | 0.3<br><sub>1,0,0,1,1</sub> |  | 0.3 | 0.5 | 0.5 | 11.5 |
| Ryan Nembhard | 80% | 12.1<br><sub>11,35,15,17,11</sub> | 4.4<br><sub>2,9,4,11,0</sub> |  | 1.4<br><sub>1,3,1,1,2</sub> |  | 2.1<br><sub>2,8,2,3,2</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.4 | 0.2 | 0.8 | 7.8 |
| Tyus Jones | 58% | 8.0<br><sub>-,11,-,-,4</sub> | 1.9<br><sub>-,2,-,-,0</sub> |  | 0.7<br><sub>-,0,-,-,0</sub> |  | 1.4<br><sub>-,3,-,-,0</sub> |  | 0.1<br><sub>-,0,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.0 |
| Zeke Nnaji | 52% | 7.1<br><sub>-,3,4,-,4</sub> | 2.4<br><sub>-,0,2,-,3</sub> |  | 1.6<br><sub>-,0,1,-,0</sub> |  | 0.4<br><sub>-,1,0,-,0</sub> |  | 0.1<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.3 | 0.4 | 4.3 |
| Alpha Diallo | 58% | 7.0<br><sub>-,9,9,-,4</sub> | 2.2<br><sub>-,2,2,-,2</sub> |  | 1.1<br><sub>-,0,2,-,1</sub> |  | 0.5<br><sub>-,0,1,-,0</sub> |  | 0.1<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 3.8 |

</details>

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 33.6<br><sub>39,40,40,36,36</sub> | 18.9<br><sub>32,18,19,22,26</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>3,4,3,5,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>5,5,3,7,13</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>7,2,1,1,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.2 | 2.7 | 29.2 |
| Darryn Peterson | 99% | 31.0<br><sub>33,40,37,30,34</sub> | 15.1<br><sub>19,19,22,21,6</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>3,5,2,1,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>2,4,3,6,5</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>2,2,1,2,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.8 | 1.8 | 23.6 |
| Ace Bailey | 99% | 30.1<br><sub>34,34,38,32,36</sub> | 13.7<br><sub>18,26,13,23,14</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>6,6,8,5,2</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>3,0,4,2,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>4,3,1,2,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.8 | 1.4 | 20.7 |
| Lauri Markkanen | 98% | 29.9<br><sub>-,-,-,-,29</sub> | 19.0<br><sub>-,-,-,-,24</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>-,-,-,-,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.4 | 1.4 | 27.0 |
| Brice Sensabaugh | 99% | 21.8<br><sub>26,34,28,34,24</sub> | 12.5<br><sub>12,18,12,19,13</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>1,4,0,4,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>3,6,3,0,3</sub> |  | 1.8<br><sub>2,4,2,3,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.6 | 0.2 | 1.3 | 17.7 |
| Jusuf Nurkic | 93% | 21.3<br><sub>21,20,22,19,22</sub> | 9.0<br><sub>10,9,5,6,8</sub> | 6.5 · –<br><sub>o 55% · u 45%</sub> | 8.6<br><sub>13,7,4,8,11</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 5.1<br><sub>13,9,2,7,6</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.5<br><sub>2,1,0,0,0</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.5 | 1.8 | 22.7 |
| Jaxson Hayes | 96% | 21.1<br><sub>20,28,25,26,26</sub> | 8.7<br><sub>1,6,16,18,19</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>6,10,10,9,2</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>2,3,3,2,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 0.9 | 15.8 |
| Svi Mykhailiuk | 63% | 16.1<br><sub>-,-,-,-,-</sub> | 6.8<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 10.1 |
| Cam Thomas | 93% | 15.3<br><sub>-,16,19,14,18</sub> | 8.2<br><sub>-,5,17,4,8</sub> |  | 1.7<br><sub>-,1,0,2,4</sub> |  | 2.0<br><sub>-,2,2,3,3</sub> |  | 0.8<br><sub>-,1,2,1,0</sub> |  | 0.3 | 0.1 | 0.9 | 11.9 |
| Isaiah Collier | 48% | 11.3<br><sub>-,-,-,18,-</sub> | 5.2<br><sub>-,-,-,11,-</sub> |  | 1.6<br><sub>-,-,-,4,-</sub> |  | 3.0<br><sub>-,-,-,5,-</sub> |  | 0.2<br><sub>-,-,-,2,-</sub> |  | 0.5 | 0.1 | 0.9 | 9.8 |
| Kyle Filipowski | 88% | 11.2<br><sub>14,9,13,16,8</sub> | 5.8<br><sub>4,8,0,10,2</sub> |  | 3.7<br><sub>7,5,4,7,2</sub> |  | 1.3<br><sub>2,0,0,0,0</sub> |  | 0.4<br><sub>0,1,0,1,0</sub> |  | 0.5 | 0.2 | 0.7 | 10.7 |
| Josh Okogie | 99% | 10.9<br><sub>20,16,17,13,6</sub> | 2.8<br><sub>8,3,5,2,0</sub> |  | 1.6<br><sub>2,2,3,0,0</sub> |  | 0.7<br><sub>0,1,1,3,0</sub> |  | 0.2<br><sub>1,1,1,0,0</sub> |  | 0.6 | 0.2 | 0.4 | 5.0 |
| Mo Bamba | 58% | 8.4<br><sub>4,-,-,3,-</sub> | 2.8<br><sub>2,-,-,0,-</sub> |  | 2.9<br><sub>2,-,-,0,-</sub> |  | 0.4<br><sub>0,-,-,0,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.2 | 0.5 | 0.3 | 6.2 |

</details>


### ATL @ POR
Out: Jrue Holiday (POR), Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR), Luguentz Dort (ATL), Mouhamed Gueye (ATL), CJ McCollum (ATL), Asa Newell (ATL)

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Johnson | 99% | 36.8<br><sub>29,37,34,34,37</sub> | 22.7<br><sub>26,29,26,23,14</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 9.6<br><sub>12,9,8,9,7</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 6.2<br><sub>7,7,4,6,4</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>1,2,1,0,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.5 | 0.5 | 3.5 | 38.5 |
| Dyson Daniels | 99% | 36.3<br><sub>29,35,36,38,36</sub> | 11.8<br><sub>17,0,16,17,11</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 8.2<br><sub>9,10,7,10,10</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 5.4<br><sub>6,5,6,3,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 0.7<br><sub>4,0,0,1,0</sub> | 0.5<br><sub>o 42% · u 58%</sub> | 3.0 | 0.5 | 2.0 | 25.4 |
| Nickeil Alexander-Walker | 99% | 35.0<br><sub>27,31,32,31,36</sub> | 20.8<br><sub>19,17,9,21,20</sub> | 19.5 · –<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>2,2,2,3,6</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>2,3,3,2,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>3,2,0,3,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.5 | 2.3 | 27.5 |
| Onyeka Okongwu | 99% | 34.5<br><sub>27,34,31,28,37</sub> | 15.6<br><sub>11,15,11,10,19</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 8.6<br><sub>8,10,3,4,14</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>5,2,1,2,8</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>2,1,1,0,5</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 1.1 | 1.7 | 26.9 |
| Aaron Wiggins | 99% | 30.8<br><sub>22,21,26,31,34</sub> | 15.9<br><sub>15,11,16,18,16</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>1,3,4,7,0</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>4,1,1,3,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>3,2,3,2,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.4 | 1.7 | 21.8 |
| Kingston Flemings | 88% | 27.0<br><sub>30,21,25,31,25</sub> | 8.3<br><sub>4,2,11,4,5</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>2,4,5,6,0</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 4.0<br><sub>7,3,4,9,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 0.6<br><sub>0,0,0,0,1</sub> | 0.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.3 | 2.1 | 15.5 |
| Corey Kispert | 91% | 18.4<br><sub>19,14,15,19,24</sub> | 9.1<br><sub>12,3,16,7,11</sub> | 10.5 · –<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>10,0,2,6,8</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2<br><sub>3,1,0,1,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>2,1,4,1,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.3 | 0.2 | 0.8 | 13.2 |
| Zuby Ejiofor | 93% | 14.9<br><sub>21,14,17,20,11</sub> | 4.7<br><sub>10,6,7,2,1</sub> |  | 3.2<br><sub>5,5,5,4,1</sub> |  | 1.2<br><sub>1,1,4,3,0</sub> |  | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.5 | 0.3 | 0.6 | 9.1 |
| Jock Landale | 48% | 13.6<br><sub>-,-,-,4,-</sub> | 6.3<br><sub>-,-,-,2,-</sub> |  | 3.4<br><sub>-,-,-,0,-</sub> |  | 1.1<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.4 | 0.7 | 10.8 |
| Jalen Wilson | 26% | 10.1<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.4 |
| RayJ Dennis | 38% | 8.4<br><sub>4,-,-,-,-</sub> | 3.4<br><sub>0,-,-,-,-</sub> |  | 1.2<br><sub>0,-,-,-,-</sub> |  | 1.3<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 5.9 |
| Dorian Finney-Smith | 35% | 6.6<br><sub>4,-,-,-,-</sub> | 1.6<br><sub>2,-,-,-,-</sub> |  | 1.0<br><sub>1,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.0 |

</details>

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija | 91% | 34.5<br><sub>15,35,33,39,33</sub> | 24.9<br><sub>7,20,27,23,27</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 7.5<br><sub>7,15,8,9,9</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>0,7,10,5,4</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>0,0,3,4,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.6 | 4.2 | 38.8 |
| Toumani Camara | 99% | 34.0<br><sub>33,38,34,37,32</sub> | 13.4<br><sub>6,26,18,5,17</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>5,4,8,6,4</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>1,0,1,3,3</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>0,6,4,1,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3 | 0.6 | 1.7 | 20.4 |
| Ja Morant | 76% | 31.8<br><sub>28,29,26,33,32</sub> | 21.4<br><sub>24,12,14,26,12</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>3,4,1,3,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 6.4<br><sub>10,3,4,1,0</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,1,2,4,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.3 | 3.8 | 31.4 |
| Scoot Henderson | 99% | 30.6<br><sub>34,28,33,34,21</sub> | 15.7<br><sub>20,11,26,15,9</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>5,3,3,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 3.5<br><sub>4,2,2,3,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.9<br><sub>2,0,4,3,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.3 | 2.7 | 22.4 |
| Donovan Clingan | 99% | 30.4<br><sub>36,35,31,28,27</sub> | 12.7<br><sub>11,17,13,12,6</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 12.8<br><sub>13,13,14,6,10</sub> | 11.5<br><sub>o 53% · u 47%</sub> | 2.8<br><sub>2,3,1,2,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1<br><sub>2,0,0,2,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.7 | 2.2 | 1.6 | 28.3 |
| Sidy Cissoko | 99% | 28.0<br><sub>36,25,28,21,27</sub> | 8.5<br><sub>18,4,2,2,14</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>6,3,4,4,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>0,1,2,3,3</sub> |  | 1.2<br><sub>2,0,0,0,4</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.5 | 1.4 | 14.2 |
| Robert Williams III | 88% | 18.2<br><sub>-,-,-,17,19</sub> | 6.3<br><sub>-,-,-,0,3</sub> | 6.5 · –<br><sub>o 44% · u 56%</sub> | 7.7<br><sub>-,-,-,10,10</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.6 | 1.3 | 0.9 | 15.3 |
| Chris Youngblood | 96% | 13.4<br><sub>-,-,8,8,14</sub> | 5.6<br><sub>-,-,0,5,0</sub> |  | 1.6<br><sub>-,-,2,0,2</sub> |  | 0.8<br><sub>-,-,0,0,0</sub> |  | 0.8<br><sub>-,-,0,1,0</sub> |  | 0.4 | 0.2 | 0.7 | 8.0 |
| Micah Potter | 86% | 12.6<br><sub>17,12,16,10,16</sub> | 4.8<br><sub>6,0,3,0,2</sub> |  | 3.5<br><sub>5,4,5,2,5</sub> |  | 0.9<br><sub>2,0,3,1,2</sub> |  | 0.5<br><sub>2,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.7 | 9.2 |
| Jayson Kent | 76% | 12.2<br><sub>-,-,6,7,8</sub> | 4.2<br><sub>-,-,3,0,3</sub> |  | 1.7<br><sub>-,-,2,0,1</sub> |  | 0.5<br><sub>-,-,0,0,0</sub> |  | 0.5<br><sub>-,-,1,0,1</sub> |  | 0.4 | 0.1 | 0.5 | 6.4 |
| Branden Carlson | 80% | 8.1<br><sub>8,9,-,2,5</sub> | 2.4<br><sub>0,4,-,0,0</sub> |  | 2.1<br><sub>2,2,-,1,2</sub> |  | 0.4<br><sub>1,0,-,0,1</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.4 | 0.5 | 4.8 |
| Yang Hansen | 64% | 7.5<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.7 | 5.3 |
| John Tonje | 63% | 6.6<br><sub>-,-,-,2,5</sub> | 2.6<br><sub>-,-,-,0,2</sub> |  | 1.3<br><sub>-,-,-,0,1</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.4 | 4.5 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-12/`._
