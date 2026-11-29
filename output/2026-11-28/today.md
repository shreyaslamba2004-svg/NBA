# NBA model · Sat 28 Nov 2026 (US date)

Updated **Sun 29 Nov, 12:12 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-11-28/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| PHI @ HOU | player minutes | Jabari Walker projected 32 min; most in his last 10 games is 25 | minutes 32 vs 15 this season; teammates out: Barlow, Brown, Embiid, James (~139 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant PA over 39.5 (40+) | PHI @ HOU | draftkings | 17.80 | 15.17 | 7.92 | 12.6% | 5.2% | 6.6% | +17.2% | +124.7% | 0.3% |
| Kevin Durant PTS over 34.5 (35+) | PHI @ HOU | draftkings | 17.40 | 14.93 | 7.87 | 12.7% | 5.4% | 6.7% | +16.6% | +121.1% | 0.2% |
| Kevin Durant PRA over 44.5 (45+) | PHI @ HOU | draftkings | 13.60 | 11.72 | 6.24 | 16.0% | 6.9% | 8.5% | +16.0% | +117.9% | 0.3% |
| Kevin Durant PRA over 49.5 (50+) | PHI @ HOU | draftkings | 25.00 | 21.69 | 11.66 | 8.6% | 3.7% | 4.6% | +15.4% | +114.5% | 0.2% |
| Kevin Durant PR over 44.5 (45+) | PHI @ HOU | draftkings | 24.00 | 21.19 | 11.79 | 8.5% | 3.9% | 4.7% | +13.4% | +103.5% | 0.1% |
| Kevin Durant PR over 39.5 (40+) | PHI @ HOU | draftkings | 12.20 | 10.93 | 6.30 | 15.9% | 7.7% | 9.2% | +11.6% | +93.5% | 0.3% |
| Kevin Durant PA over 34.5 (35+) | PHI @ HOU | draftkings | 8.00 | 7.22 | 4.23 | 23.6% | 11.7% | 13.9% | +10.8% | +89.2% | 0.4% |
| Adem Bona REB over 11.5 (12+) | PHI @ HOU | draftkings | 19.00 | 17.36 | 10.45 | 9.6% | 4.9% | 5.8% | +9.4% | +81.7% | 0.1% |
| Jabari Walker PRA over 29.5 (30+) | PHI @ HOU | draftkings | 8.10 | 7.41 | 4.47 | 22.4% | 11.5% | 13.5% | +9.3% | +81.1% | 0.3% |
| Kevin Durant PRA over 39.5 (40+) | PHI @ HOU | draftkings | 6.38 | 5.87 | 3.58 | 27.9% | 14.6% | 17.1% | +8.8% | +78.0% | 0.4% |
| Jabari Walker PRA over 34.5 (35+) | PHI @ HOU | draftkings | 17.80 | 16.39 | 10.06 | 9.9% | 5.2% | 6.1% | +8.6% | +76.9% | 0.1% |
| Kevin Durant PTS over 29.5 (30+) | PHI @ HOU | draftkings | 7.30 | 6.75 | 4.18 | 23.9% | 12.8% | 14.8% | +8.2% | +74.8% | 0.3% |
| Jabari Walker PA over 24.5 (25+) | PHI @ HOU | draftkings | 17.00 | 15.85 | 9.99 | 10.0% | 5.5% | 6.3% | +7.3% | +70.2% | 0.1% |
| Jabari Walker PA over 19.5 (20+) | PHI @ HOU | draftkings | 6.36 | 5.97 | 3.85 | 26.0% | 14.7% | 16.7% | +6.5% | +65.3% | 0.3% |
| Tyrese Maxey AST over 9.5 (10+) | PHI @ HOU | draftkings | 9.30 | 8.76 | 5.70 | 17.5% | 10.1% | 11.4% | +6.1% | +63.1% | 0.2% |
| Kevin Durant PR over 34.5 (35+) | PHI @ HOU | draftkings | 5.69 | 5.38 | 3.52 | 28.4% | 16.4% | 18.6% | +5.8% | +61.8% | 0.3% |
| Tyrese Maxey AST over 11.5 (12+) | PHI @ HOU | draftkings | 22.00 | 20.96 | 13.99 | 7.1% | 4.2% | 4.8% | +5.0% | +57.3% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| PHI @ HOU | Sun 29 Nov 12:30 | 107.9–119.3 | PHI 21% | 4.70 / 1.27 | HOU -11.5 | 227.5 | HOU -13.5 covers 44%; o220.5 64% |

### PHI @ HOU
Out: Steven Adams (HOU), Dominick Barlow (PHI), Jaylen Brown (PHI), Joel Embiid (PHI), Ariel Hukporti (PHI), LeBron James (PHI), Dean Wade (PHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Adem Bona PTS over 5.5 (6+) | PHI @ HOU | tab | 1.90 | 1.84 | 1.55 | 64.4% | 52.2% | 54.4% | +3.4% | +22.4% | 0.9% |

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 100% | 37.2<br><sub>-,36,35,37,29</sub> | 28.8<br><sub>-,17,22,30,14</sub> | 27.5 · 26.5<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>-,4,2,4,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 6.8<br><sub>-,4,5,6,6</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>-,0,2,3,0</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.4 | 0.5 | 3.0 | 39.2 |
| VJ Edgecombe | 100% | 36.0<br><sub>43,38,35,36,32</sub> | 17.9<br><sub>24,16,12,18,9</sub> | 17.5 · 16.5<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>8,3,7,6,5</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 5.6<br><sub>6,6,7,5,7</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>4,1,1,2,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.6 | 0.5 | 2.6 | 29.8 |
| Jabari Walker | 100% | 31.5<br><sub>13,20,20,17,23</sub> | 13.7<br><sub>6,9,10,7,4</sub> | 10.5 · 10.5<br><sub>o 52% · u 48%</sub> | 8.1<br><sub>5,7,5,2,4</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>2,4,2,1,1</sub> |  | 1.2<br><sub>1,0,0,1,1</sub> |  | 1.0 | 0.3 | 1.4 | 23.9 |
| Kentavious Caldwell-Pope | 100% | 29.9<br><sub>32,35,17,28,21</sub> | 9.1<br><sub>8,11,2,5,8</sub> | 7.5 · 7.5<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>8,1,3,1,0</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.6<br><sub>1,2,1,3,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>2,3,0,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.3 | 1.2 | 14.6 |
| Anfernee Simons | 99% | 29.3<br><sub>38,26,18,15,25</sub> | 15.6<br><sub>18,18,3,6,19</sub> | 15.5 · 15.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>2,0,0,1,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>2,1,0,1,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.6<br><sub>3,4,0,2,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.7 | 0.2 | 1.7 | 20.7 |
| Adem Bona | 100% | 27.4<br><sub>-,-,5,13,14</sub> | 7.3<br><sub>-,-,4,0,0</sub> | 5.5 · 5.5<br><sub>o 54% · u 46%</sub> | 7.1<br><sub>-,-,2,6,3</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>-,-,0,0,0</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.7 | 1.6 | 1.6 | 15.6 |
| Justin Edwards | 58% | 22.2<br><sub>13,-,3,-,7</sub> | 9.0<br><sub>2,-,5,-,3</sub> |  | 3.0<br><sub>1,-,1,-,1</sub> |  | 1.3<br><sub>0,-,0,-,0</sub> |  | 1.1<br><sub>0,-,1,-,1</sub> |  | 1.0 | 0.3 | 1.0 | 13.3 |
| Labaron Philon Jr. | 67% | 21.1<br><sub>17,6,3,-,11</sub> | 8.1<br><sub>10,2,2,-,3</sub> |  | 2.4<br><sub>1,0,1,-,0</sub> |  | 2.2<br><sub>2,0,1,-,2</sub> |  | 1.0<br><sub>2,0,0,-,1</sub> |  | 0.6 | 0.1 | 1.3 | 12.6 |
| Rayan Rupert | 36% | 16.3<br><sub>-,-,-,-,-</sub> | 6.2<br><sub>-,-,-,-,-</sub> |  | 3.0<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.9 | 0.2 | 1.1 | 10.4 |
| Tacko Fall | 52% | 15.9<br><sub>10,-,-,-,4</sub> | 4.2<br><sub>2,-,-,-,4</sub> |  | 3.8<br><sub>3,-,-,-,1</sub> |  | 0.8<br><sub>0,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.5 | 0.9 | 0.7 | 8.7 |
| Caleb Love | 48% | 14.3<br><sub>6,-,-,-,-</sub> | 4.6<br><sub>3,-,-,-,-</sub> |  | 1.6<br><sub>1,-,-,-,-</sub> |  | 1.3<br><sub>1,-,-,-,-</sub> |  | 0.5<br><sub>1,-,-,-,-</sub> |  | 0.6 | 0.1 | 0.6 | 7.5 |

</details>

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 100% | 35.5<br><sub>29,32,35,33,33</sub> | 23.7<br><sub>22,21,16,32,20</sub> | 20.5 · 20.5<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>2,2,4,9,10</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>3,3,4,4,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>2,4,0,4,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.9 | 2.8 | 34.2 |
| Amen Thompson | 100% | 34.8<br><sub>-,31,26,28,36</sub> | 16.8<br><sub>-,15,22,20,18</sub> | 15.5 · 15.5<br><sub>o 51% · u 49%</sub> | 7.7<br><sub>-,9,6,4,10</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 4.1<br><sub>-,3,0,5,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 0.3<br><sub>-,0,0,1,0</sub> | 0.5<br><sub>o 27% · u 73%</sub> | 1.2 | 0.8 | 2.0 | 28.5 |
| Alperen Sengun | 100% | 34.2<br><sub>30,14,36,31,32</sub> | 21.5<br><sub>23,7,28,20,23</sub> | 19.5 · 19.5<br><sub>o 49% · u 51%</sub> | 10.2<br><sub>7,7,11,8,11</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>2,1,10,7,11</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 0.8<br><sub>1,1,1,1,3</sub> | 0.5<br><sub>o 54% · u 46%</sub> | 1.0 | 1.1 | 2.9 | 38.8 |
| Jabari Smith Jr. | 100% | 33.7<br><sub>32,26,32,28,32</sub> | 14.3<br><sub>12,17,21,13,13</sub> | 13.5 · 14.5<br><sub>o 51% · u 49%</sub> | 6.5<br><sub>10,4,4,6,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,2,3,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>1,3,3,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.6 | 1.0 | 1.2 | 22.8 |
| Fred VanVleet | 100% | 33.0<br><sub>26,27,33,31,34</sub> | 14.0<br><sub>8,15,25,6,13</sub> | 12.5 · 12.5<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>5,2,1,2,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 5.3<br><sub>6,6,9,4,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>2,3,3,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.5 | 1.4 | 22.6 |
| Tari Eason | 99% | 22.1<br><sub>27,25,23,22,15</sub> | 9.1<br><sub>7,11,7,10,7</sub> | 9.5 · 9.5<br><sub>o 52% · u 48%</sub> | 5.2<br><sub>7,4,6,4,2</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.3<br><sub>3,3,1,4,0</sub> |  | 1.0<br><sub>0,1,1,2,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.0 | 0.6 | 1.0 | 15.6 |
| Marcus Smart | 76% | 19.8<br><sub>-,18,23,25,18</sub> | 6.1<br><sub>-,4,3,4,4</sub> | 5.5 · 5.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>-,2,2,3,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.1<br><sub>-,4,2,3,3</sub> |  | 0.8<br><sub>-,1,1,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.9 | 0.3 | 1.1 | 10.5 |
| Reed Sheppard | 96% | 18.0<br><sub>19,25,14,17,15</sub> | 7.9<br><sub>5,20,0,5,7</sub> | 7.5 · 7.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>2,4,2,3,1</sub> |  | 2.1<br><sub>2,2,0,5,1</sub> |  | 1.3<br><sub>1,6,0,1,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.4 | 0.8 | 11.7 |
| Clint Capela | 30% | 11.1<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 4.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.7 | 0.5 | 8.2 |
| Bogdan Bogdanovic | 98% | 11.0<br><sub>26,11,5,9,10</sub> | 4.0<br><sub>6,1,0,2,5</sub> |  | 1.3<br><sub>0,3,1,1,0</sub> |  | 1.0<br><sub>1,0,0,2,1</sub> |  | 0.5<br><sub>2,0,0,0,1</sub> |  | 0.3 | 0.1 | 0.5 | 6.3 |
| Oscar Tshiebwe | 72% | 8.3<br><sub>6,11,-,-,-</sub> | 3.3<br><sub>6,4,-,-,-</sub> |  | 3.7<br><sub>6,4,-,-,-</sub> |  | 0.6<br><sub>0,3,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 7.6 |
| Isaiah Crawford | 52% | 6.6<br><sub>21,2,-,-,-</sub> | 2.3<br><sub>11,0,-,-,-</sub> |  | 1.4<br><sub>10,0,-,-,-</sub> |  | 0.3<br><sub>3,0,-,-,-</sub> |  | 0.1<br><sub>1,0,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 4.0 |
| Jae'Sean Tate | 48% | 5.9<br><sub>12,1,-,-,-</sub> | 1.9<br><sub>3,0,-,-,-</sub> |  | 1.4<br><sub>3,0,-,-,-</sub> |  | 0.4<br><sub>2,1,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.7 |
| Bruce Thornton | 52% | 5.8<br><sub>12,1,-,-,-</sub> | 2.5<br><sub>7,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.2 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-11-28/`._
