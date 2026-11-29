# NBA model · Sat 28 Nov 2026 (US date)

Updated **Sun 29 Nov, 12:37 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-11-28/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| PHI @ HOU | player minutes | Jabari Walker projected 30 min; most in his last 10 games is 25 | minutes 30 vs 15 this season; teammates out: Barlow, Brown, Embiid, James (~139 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant PRA over 44.5 (45+) | PHI @ HOU | draftkings | 14.40 | 11.74 | 5.65 | 17.7% | 6.5% | 8.5% | +22.6% | +154.7% | 0.4% |
| Kevin Durant PA over 39.5 (40+) | PHI @ HOU | draftkings | 17.60 | 14.45 | 7.05 | 14.2% | 5.3% | 6.9% | +21.7% | +149.6% | 0.3% |
| Kevin Durant PRA over 49.5 (50+) | PHI @ HOU | draftkings | 26.00 | 21.37 | 10.45 | 9.6% | 3.6% | 4.7% | +21.6% | +148.7% | 0.2% |
| Kevin Durant PTS over 34.5 (35+) | PHI @ HOU | draftkings | 17.20 | 14.41 | 7.27 | 13.8% | 5.4% | 6.9% | +19.4% | +136.7% | 0.3% |
| Kevin Durant PA over 34.5 (35+) | PHI @ HOU | draftkings | 7.70 | 6.87 | 3.92 | 25.5% | 12.1% | 14.6% | +12.1% | +96.6% | 0.4% |
| Kevin Durant PTS over 29.5 (30+) | PHI @ HOU | draftkings | 7.00 | 6.43 | 3.91 | 25.6% | 13.4% | 15.6% | +8.9% | +79.0% | 0.4% |
| Jabari Walker PRA over 29.5 (30+) | PHI @ HOU | draftkings | 7.90 | 7.42 | 4.79 | 20.9% | 11.8% | 13.5% | +6.4% | +64.8% | 0.2% |
| Jabari Walker PRA over 34.5 (35+) | PHI @ HOU | draftkings | 17.60 | 16.69 | 11.01 | 9.1% | 5.3% | 6.0% | +5.5% | +59.8% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| PHI @ HOU | Sun 29 Nov 12:30 | 107.9–119.3 | PHI 21% | 4.70 / 1.27 | HOU -11.5 | 227.5 | HOU -13.5 covers 44%; o222.5 60% |

### PHI @ HOU
Out: Steven Adams (HOU), Dominick Barlow (PHI), Jaylen Brown (PHI), Joel Embiid (PHI), Ariel Hukporti (PHI), LeBron James (PHI), Dean Wade (PHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Adem Bona PTS over 5.5 (6+) | PHI @ HOU | tab | 1.90 | 1.90 | 1.82 | 55.0% | 52.2% | 52.7% | +0.2% | +4.6% | 0.1% |

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 91% | 37.1<br><sub>-,36,35,37,29</sub> | 29.4<br><sub>-,17,22,30,14</sub> | 27.5 · 26.5<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>-,4,2,4,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 6.8<br><sub>-,4,5,6,6</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>-,0,2,3,0</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.3 | 0.5 | 2.9 | 39.8 |
| VJ Edgecombe | 98% | 36.1<br><sub>43,38,35,36,32</sub> | 18.4<br><sub>24,16,12,18,9</sub> | 17.5 · 16.5<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>8,3,7,6,5</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 5.6<br><sub>6,6,7,5,7</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.9<br><sub>4,1,1,2,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.6 | 0.4 | 2.6 | 30.3 |
| Jabari Walker | 96% | 30.5<br><sub>13,20,20,17,23</sub> | 13.6<br><sub>6,9,10,7,4</sub> | 10.5 · 10.5<br><sub>o 52% · u 48%</sub> | 7.8<br><sub>5,7,5,2,4</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>2,4,2,1,1</sub> |  | 1.2<br><sub>1,0,0,1,1</sub> |  | 1.0 | 0.3 | 1.4 | 23.4 |
| Anfernee Simons | 99% | 29.7<br><sub>38,26,18,15,25</sub> | 16.3<br><sub>18,18,3,6,19</sub> | 15.5 · 15.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>2,0,0,1,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>2,1,0,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>3,4,0,2,5</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.2 | 1.8 | 21.4 |
| Kentavious Caldwell-Pope | 99% | 27.2<br><sub>32,35,17,28,21</sub> | 8.4<br><sub>8,11,2,5,8</sub> | 7.5 · 7.5<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>8,1,3,1,0</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 2.5<br><sub>1,2,1,3,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>2,3,0,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.3 | 1.1 | 13.6 |
| Adem Bona | 98% | 23.5<br><sub>-,-,5,13,14</sub> | 6.5<br><sub>-,-,4,0,0</sub> | 5.5 · 5.5<br><sub>o 53% · u 47%</sub> | 6.1<br><sub>-,-,2,6,3</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.0<br><sub>-,-,0,0,0</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.6 | 1.4 | 1.4 | 13.6 |
| Justin Edwards | 58% | 22.6<br><sub>13,-,3,-,7</sub> | 9.5<br><sub>2,-,5,-,3</sub> |  | 3.1<br><sub>1,-,1,-,1</sub> |  | 1.4<br><sub>0,-,0,-,0</sub> |  | 1.2<br><sub>0,-,1,-,1</sub> |  | 1.0 | 0.3 | 1.1 | 13.9 |
| Labaron Philon Jr. | 67% | 21.6<br><sub>17,6,3,-,11</sub> | 8.6<br><sub>10,2,2,-,3</sub> |  | 2.4<br><sub>1,0,1,-,0</sub> |  | 2.2<br><sub>2,0,1,-,2</sub> |  | 1.0<br><sub>2,0,0,-,1</sub> |  | 0.6 | 0.1 | 1.3 | 13.2 |
| Rayan Rupert | 36% | 16.8<br><sub>-,-,-,-,-</sub> | 6.7<br><sub>-,-,-,-,-</sub> |  | 3.1<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 1.0 | 0.2 | 1.2 | 11.1 |
| Tacko Fall | 52% | 16.2<br><sub>10,-,-,-,4</sub> | 4.5<br><sub>2,-,-,-,4</sub> |  | 3.9<br><sub>3,-,-,-,1</sub> |  | 0.8<br><sub>0,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.5 | 0.9 | 0.7 | 9.1 |
| Caleb Love | 48% | 14.9<br><sub>6,-,-,-,-</sub> | 5.0<br><sub>3,-,-,-,-</sub> |  | 1.7<br><sub>1,-,-,-,-</sub> |  | 1.3<br><sub>1,-,-,-,-</sub> |  | 0.6<br><sub>1,-,-,-,-</sub> |  | 0.7 | 0.1 | 0.6 | 8.0 |

</details>

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 99% | 35.9<br><sub>29,32,35,33,33</sub> | 24.2<br><sub>22,21,16,32,20</sub> | 20.5 · 20.5<br><sub>o 52% · u 48%</sub> | 6.1<br><sub>2,2,4,9,10</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>3,3,4,4,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>2,4,0,4,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 1.0 | 2.7 | 34.8 |
| Amen Thompson | 88% | 35.1<br><sub>-,31,26,28,36</sub> | 17.1<br><sub>-,15,22,20,18</sub> | 15.5 · 15.5<br><sub>o 52% · u 48%</sub> | 7.7<br><sub>-,9,6,4,10</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 4.0<br><sub>-,3,0,5,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 0.3<br><sub>-,0,0,1,0</sub> | 0.5<br><sub>o 27% · u 73%</sub> | 1.2 | 0.8 | 2.0 | 28.8 |
| Alperen Sengun | 96% | 34.5<br><sub>30,14,36,31,32</sub> | 21.7<br><sub>23,7,28,20,23</sub> | 20.5 · 19.5<br><sub>o 49% · u 51%</sub> | 10.3<br><sub>7,7,11,8,11</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>2,1,10,7,11</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 0.8<br><sub>1,1,1,1,3</sub> | 0.5<br><sub>o 54% · u 46%</sub> | 1.0 | 1.1 | 2.8 | 39.1 |
| Jabari Smith Jr. | 99% | 34.3<br><sub>32,26,32,28,32</sub> | 14.7<br><sub>12,17,21,13,13</sub> | 13.5 · 14.5<br><sub>o 51% · u 49%</sub> | 6.7<br><sub>10,4,4,6,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,2,3,2,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>1,3,3,1,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.6 | 1.0 | 1.2 | 23.2 |
| Fred VanVleet | 91% | 33.3<br><sub>26,27,33,31,34</sub> | 14.2<br><sub>8,15,25,6,13</sub> | 12.5 · 12.5<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>5,2,1,2,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 5.3<br><sub>6,6,9,4,6</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>2,3,3,2,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.5 | 1.4 | 22.8 |
| Tari Eason | 99% | 23.5<br><sub>27,25,23,22,15</sub> | 9.6<br><sub>7,11,7,10,7</sub> | 9.5 · 9.5<br><sub>o 52% · u 48%</sub> | 5.4<br><sub>7,4,6,4,2</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>3,3,1,4,0</sub> |  | 1.1<br><sub>0,1,1,2,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.0 | 0.7 | 1.0 | 16.4 |
| Marcus Smart | 76% | 20.7<br><sub>-,18,23,25,18</sub> | 6.5<br><sub>-,4,3,4,4</sub> | 5.5 · 5.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>-,2,2,3,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.2<br><sub>-,4,2,3,3</sub> |  | 0.9<br><sub>-,1,1,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 0.4 | 1.2 | 11.0 |
| Reed Sheppard | 96% | 18.6<br><sub>19,25,14,17,15</sub> | 8.2<br><sub>5,20,0,5,7</sub> | 7.5 · 7.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>2,4,2,3,1</sub> |  | 2.2<br><sub>2,2,0,5,1</sub> |  | 1.4<br><sub>1,6,0,1,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.5 | 0.8 | 12.2 |
| Clint Capela | 30% | 11.9<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 4.5<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.7 | 0.6 | 8.7 |
| Bogdan Bogdanovic | 98% | 11.6<br><sub>26,11,5,9,10</sub> | 4.2<br><sub>6,1,0,2,5</sub> |  | 1.4<br><sub>0,3,1,1,0</sub> |  | 1.0<br><sub>1,0,0,2,1</sub> |  | 0.5<br><sub>2,0,0,0,1</sub> |  | 0.3 | 0.1 | 0.5 | 6.5 |
| Oscar Tshiebwe | 72% | 8.7<br><sub>6,11,-,-,-</sub> | 3.5<br><sub>6,4,-,-,-</sub> |  | 3.8<br><sub>6,4,-,-,-</sub> |  | 0.6<br><sub>0,3,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 7.8 |
| Isaiah Crawford | 52% | 7.1<br><sub>21,2,-,-,-</sub> | 2.4<br><sub>11,0,-,-,-</sub> |  | 1.4<br><sub>10,0,-,-,-</sub> |  | 0.3<br><sub>3,0,-,-,-</sub> |  | 0.2<br><sub>1,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.2 |
| Jae'Sean Tate | 48% | 6.2<br><sub>12,1,-,-,-</sub> | 1.9<br><sub>3,0,-,-,-</sub> |  | 1.4<br><sub>3,0,-,-,-</sub> |  | 0.4<br><sub>2,1,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.8 |
| Bruce Thornton | 52% | 5.9<br><sub>12,1,-,-,-</sub> | 2.6<br><sub>7,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.4 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-11-28/`._
