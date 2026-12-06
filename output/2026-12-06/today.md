# NBA model · Sun 06 Dec 2026 (US date)

Updated **Mon 07 Dec, 05:55 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-06/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| LAC @ MIN | player points | Joan Beringer projected 10.7 pts vs DraftKings line 5.5 | minutes 30 vs 18 this season; scoring 0.35/min vs 0.30 this season, 0.50 last season; teammates out: Ball, Clark, DiVincenzo, Edwards (~106 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| LAL to win | LAL @ OKC | draftkings | 1.99 | 1.84 | 2.25 | 44.4% | 54.3% | 54.3% | +8.0% | -11.6% | 2.0% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| James Harden PA over 39.5 (40+) | ORL @ CLE | draftkings | 19.60 | 16.47 | 9.32 | 10.7% | 4.8% | 6.1% | +18.9% | +110.3% | 0.2% |
| Kevin Durant AST over 7.5 (8+) | PHX @ HOU | draftkings | 15.00 | 12.72 | 7.29 | 13.7% | 6.2% | 7.9% | +18.0% | +105.9% | 0.3% |
| James Harden PTS over 34.5 (35+) | ORL @ CLE | draftkings | 28.00 | 24.45 | 14.73 | 6.8% | 3.3% | 4.1% | +14.5% | +90.1% | 0.1% |
| Anthony Davis AST over 5.5 (6+) | WAS @ NYK | draftkings | 18.00 | 15.97 | 9.91 | 10.1% | 5.2% | 6.3% | +12.7% | +81.7% | 0.2% |
| Donovan Mitchell PTS over 44.5 (45+) | ORL @ CLE | draftkings | 27.00 | 24.27 | 15.45 | 6.5% | 3.5% | 4.1% | +11.2% | +74.8% | 0.1% |
| Jamal Murray PA over 49.5 (50+) | SAC @ DEN | draftkings | 25.00 | 22.52 | 14.37 | 7.0% | 3.7% | 4.4% | +11.0% | +73.9% | 0.1% |
| Anthony Davis REB over 15.5 (16+) | WAS @ NYK | draftkings | 10.80 | 9.78 | 6.32 | 15.8% | 8.6% | 10.2% | +10.3% | +70.8% | 0.3% |
| Jamal Murray PTS over 39.5 (40+) | SAC @ DEN | draftkings | 16.40 | 14.93 | 9.71 | 10.3% | 5.7% | 6.7% | +9.9% | +68.9% | 0.2% |
| Jamal Murray PA over 44.5 (45+) | SAC @ DEN | draftkings | 13.00 | 11.85 | 7.72 | 13.0% | 7.2% | 8.4% | +9.8% | +68.3% | 0.2% |
| Nikola Jokic PA over 54.5 (55+) | SAC @ DEN | draftkings | 27.00 | 24.69 | 16.23 | 6.2% | 3.5% | 4.0% | +9.3% | +66.3% | 0.1% |
| Jamal Murray PTS over 44.5 (45+) | SAC @ DEN | draftkings | 31.00 | 28.33 | 18.66 | 5.4% | 3.0% | 3.5% | +9.3% | +66.1% | 0.1% |
| James Harden PR over 39.5 (40+) | ORL @ CLE | draftkings | 22.00 | 20.12 | 13.25 | 7.5% | 4.2% | 5.0% | +9.3% | +66.1% | 0.1% |
| Jusuf Nurkic REB over 15.5 (16+) | MIL @ UTA | draftkings | 17.20 | 15.82 | 10.52 | 9.5% | 5.4% | 6.3% | +8.7% | +63.5% | 0.1% |
| Brayden Burries REB over 9.5 (10+) | MIL @ UTA | draftkings | 14.80 | 13.62 | 9.08 | 11.0% | 6.3% | 7.3% | +8.6% | +63.0% | 0.2% |
| Donovan Mitchell PTS over 39.5 (40+) | ORL @ CLE | draftkings | 13.40 | 12.44 | 8.42 | 11.9% | 7.0% | 8.0% | +7.8% | +59.2% | 0.2% |
| Anthony Davis REB over 17.5 (18+) | WAS @ NYK | draftkings | 20.40 | 19.01 | 12.96 | 7.7% | 4.6% | 5.3% | +7.4% | +57.4% | 0.1% |
| Anthony Black PRA over 29.5 (30+) | ORL @ CLE | draftkings | 9.10 | 8.47 | 5.79 | 17.3% | 10.3% | 11.8% | +7.3% | +57.2% | 0.2% |
| Franz Wagner PTS over 39.5 (40+) | ORL @ CLE | draftkings | 16.20 | 15.11 | 10.32 | 9.7% | 5.8% | 6.6% | +7.3% | +57.0% | 0.1% |
| Anthony Davis REB over 13.5 (14+) | WAS @ NYK | draftkings | 5.43 | 5.07 | 3.47 | 28.8% | 17.2% | 19.7% | +7.2% | +56.4% | 0.4% |
| Kevin Durant PR over 44.5 (45+) | PHX @ HOU | draftkings | 21.00 | 19.61 | 13.48 | 7.4% | 4.5% | 5.1% | +7.0% | +55.8% | 0.1% |
| Jusuf Nurkic REB over 13.5 (14+) | MIL @ UTA | draftkings | 8.80 | 8.22 | 5.65 | 17.7% | 10.6% | 12.2% | +7.0% | +55.7% | 0.2% |
| Anthony Black PA over 24.5 (25+) | ORL @ CLE | draftkings | 8.80 | 8.22 | 5.65 | 17.7% | 10.6% | 12.2% | +7.0% | +55.6% | 0.2% |
| Jamal Murray PRA over 54.5 (55+) | SAC @ DEN | draftkings | 22.00 | 20.58 | 14.19 | 7.0% | 4.2% | 4.9% | +6.9% | +55.1% | 0.1% |
| Donovan Mitchell PRA over 54.5 (55+) | ORL @ CLE | draftkings | 20.20 | 18.90 | 13.04 | 7.7% | 4.6% | 5.3% | +6.9% | +54.9% | 0.1% |
| Ace Bailey AST over 3.5 (4+) | MIL @ UTA | draftkings | 6.02 | 5.65 | 3.91 | 25.6% | 15.5% | 17.7% | +6.6% | +53.9% | 0.3% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Joan Beringer REB over 7.5 (8+) | LAC @ MIN | draftkings | 3.79 | Jaden McDaniels | 73.4% | 52.6% | +24.1% |
| Joan Beringer REB over 5.5 (6+) | LAC @ MIN | draftkings | 2.04 | Jaden McDaniels | 89.4% | 74.5% | +9.2% |
| Joan Beringer PR over 10.5 (11+) | LAC @ MIN | draftkings | 1.81 | Jaden McDaniels | 94.9% | 82.7% | +8.0% |
| Joan Beringer PTS over 5.5 (6+) | LAC @ MIN | draftkings | 1.94 | Jaden McDaniels | 85.9% | 73.5% | +6.5% |
| LAC to win | LAC @ MIN | draftkings | 3.71 | Jaden McDaniels | 35.2% | 30.7% | +5.2% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| PHX @ HOU | Mon 07 Dec 07:30 | 108.6–116.1 | PHX 30% | 3.34 / 1.43 | HOU -7.5 | 224.5 | HOU -9.5 covers 44%; o221.5 56% |
| MIL @ UTA | Mon 07 Dec 09:00 | 116.8–117.1 | MIL 49% | 2.04 / 1.97 | UTA +0.5 | 233.5 | UTA -2.5 covers 45%; o231.5 55% |
| ORL @ CLE | Mon 07 Dec 10:00 | 115.3–113.2 | ORL 56% | 1.80 / 2.25 | CLE +2.5 | 228.5 | CLE -1.5 covers 41%; o222.5 62% |
| WAS @ NYK | Mon 07 Dec 10:00 | 105.7–115.4 | WAS 25% | 4.07 / 1.33 | NYK -9.5 | 220.5 | NYK -10.5 covers 47%; o217.5 57% |
| LAC @ MIN | Mon 07 Dec 11:00 | 109.5–114.8 | LAC 35% | 2.84 / 1.54 | MIN -5.5 | 224.5 | MIN -8.5 covers 42%; o217.5 64% |
| LAL @ OKC | Mon 07 Dec 11:00 | 111.1–113.1 | LAL 44% | 2.25 / 1.80 | OKC -2.5 | 224.5 | OKC -1.5 covers 53%; o224.5 49% |
| SAC @ DEN | Mon 07 Dec 13:00 | 107.0–121.7 | SAC 15% | 6.66 / 1.18 | DEN -14.5 | 228.5 | DEN -14.5 covers 51%; o230.5 46% |

### PHX @ HOU
Out: Mark Williams (PHX)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Oso Ighodaro RA over 7.5 (8+) | PHX @ HOU | draftkings | 2.09 | 2.09 | 1.70 | 58.8% | 44.8% | 47.9% | +0.1% | +22.9% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.6–116.1 | PHX 30% | 3.34 / 1.43 | HOU -7.5 | 224.5 | HOU -9.5 covers 44%; o221.5 56% |
| Expected (weighted by chance each plays) | 108.8–116.9 | PHX 28% | 3.54 / 1.39 | HOU -8.5 | 225.5 | HOU -9.5 covers 46%; o221.5 58% |
| if Tari Eason plays | 108.7–116.9 | PHX 28% | 3.57 / 1.39 | HOU -8.5 | 225.5 | HOU -9.5 covers 46%; o221.5 58% |
| if Dejounte Murray plays | 108.6–116.1 | PHX 30% | 3.34 / 1.43 | HOU -7.5 | 224.5 | HOU -9.5 covers 44%; o221.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Isaiah Crawford (HOU) | Questionable | 55% | 9.0 | 2.7 | 1.9 | 0.4 | 0.2 | 0.3 | 0.2 | 0.3 | 5.1 | small |
| Tari Eason (HOU) | Questionable | 55% | 22.6 | 9.3 | 5.5 | 1.6 | 1.0 | 1.1 | 0.6 | 1.1 | 16.4 | full tables below |
| Dejounte Murray (PHX) | Questionable | 55% | 27.4 | 12.4 | 4.3 | 4.8 | 1.1 | 1.5 | 0.3 | 2.3 | 21.5 | full tables below |

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 37.3<br><sub>36,38,35,36,35</sub> | 26.2<br><sub>25,31,23,13,31</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>0,5,4,2,5</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 5.9<br><sub>5,5,2,6,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.3<br><sub>2,5,2,2,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.3 | 3.1 | 35.5 |
| Dillon Brooks | 99% | 31.0<br><sub>31,28,28,31,27</sub> | 16.8<br><sub>12,12,13,25,20</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>6,3,2,4,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>4,3,1,0,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.9<br><sub>0,0,2,3,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.2 | 1.6 | 22.8 |
| Miles Bridges | 99% | 30.9<br><sub>25,30,31,32,28</sub> | 14.1<br><sub>2,13,14,18,13</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>8,5,7,6,4</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 2.9<br><sub>4,0,1,4,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.5<br><sub>0,1,2,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.5 | 1.1 | 23.3 |
| Collin Gillespie | 99% | 28.4<br><sub>22,30,28,18,29</sub> | 11.6<br><sub>5,14,10,5,17</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>4,9,6,1,8</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>2,3,5,0,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>0,2,2,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.2 | 0.2 | 1.4 | 19.0 |
| Oso Ighodaro | 99% | 26.4<br><sub>20,33,27,26,20</sub> | 7.0<br><sub>13,5,10,6,4</sub> | 5.5 · –<br><sub>o 56% · u 44%</sub> | 5.7<br><sub>2,5,6,7,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>2,7,5,1,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.7 | 1.3 | 15.6 |
| Jordan Goodwin | 99% | 24.4<br><sub>17,25,22,17,27</sub> | 9.1<br><sub>11,8,13,0,5</sub> |  | 4.6<br><sub>5,4,4,2,7</sub> |  | 2.7<br><sub>0,5,3,1,7</sub> |  | 1.4<br><sub>2,2,3,0,1</sub> |  | 1.5 | 0.2 | 0.9 | 16.3 |
| Luke Kennard | 99% | 21.6<br><sub>19,11,14,24,23</sub> | 8.0<br><sub>8,6,0,9,5</sub> |  | 2.1<br><sub>1,2,0,5,2</sub> |  | 1.7<br><sub>2,1,1,1,1</sub> |  | 1.1<br><sub>1,2,0,1,1</sub> |  | 0.6 | 0.1 | 0.8 | 11.9 |
| Khaman Maluach | 99% | 21.1<br><sub>25,15,21,13,26</sub> | 7.7<br><sub>12,6,7,5,11</sub> | 8.5 · –<br><sub>o 44% · u 56%</sub> | 6.5<br><sub>6,4,7,9,11</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.1 | 1.2 | 14.8 |
| Ryan Dunn | 99% | 14.1<br><sub>10,12,11,13,12</sub> | 4.1<br><sub>0,9,0,0,10</sub> |  | 3.2<br><sub>2,5,2,2,7</sub> |  | 0.9<br><sub>1,2,2,2,0</sub> |  | 0.4<br><sub>0,2,0,0,2</sub> |  | 0.6 | 0.3 | 0.5 | 8.3 |
| Rasheer Fleming | 43% | 9.1<br><sub>-,-,-,-,2</sub> | 3.4<br><sub>-,-,-,-,0</sub> |  | 1.6<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.2 |
| Jamaree Bouyea | 47% | 8.7<br><sub>-,-,-,-,3</sub> | 3.2<br><sub>-,-,-,-,0</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 1.2<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.5 | 5.5 |
| Drew Timme | 3% | 8.4 | 3.1 |  | 1.5 |  | 0.7 |  | 0.2 |  | 0.2 | 0.1 | 0.5 | 5.3 |
| Pat Spencer | 52% | 8.1<br><sub>-,-,-,-,2</sub> | 2.8<br><sub>-,-,-,-,0</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.0 |
| Koa Peat | 52% | 7.5<br><sub>-,-,-,-,2</sub> | 3.5<br><sub>-,-,-,-,0</sub> |  | 1.7<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.3 | 0.3 | 5.5 |
| Duop Reath | 52% | 7.0<br><sub>-,-,-,-,2</sub> | 2.7<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.2 | 4.4 |

</details>

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 99% | 37.4<br><sub>33,33,25,32,39</sub> | 24.1<br><sub>32,20,16,15,23</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 6.3<br><sub>9,10,2,4,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.8<br><sub>4,2,4,0,9</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>4,1,1,2,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.9 | 3.2 | 35.2 |
| Amen Thompson | 93% | 36.6<br><sub>28,36,26,39,36</sub> | 18.8<br><sub>20,18,20,22,18</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 7.7<br><sub>4,10,5,6,2</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 4.2<br><sub>5,4,5,2,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 0.4<br><sub>1,0,0,2,1</sub> |  | 1.4 | 0.8 | 2.3 | 30.7 |
| Alperen Sengun | 98% | 36.2<br><sub>31,32,31,36,39</sub> | 23.4<br><sub>20,23,21,27,19</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 10.3<br><sub>8,11,7,3,10</sub> | 8.5<br><sub>o 57% · u 43%</sub> | 7.3<br><sub>7,11,4,8,8</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 0.8<br><sub>1,3,0,1,0</sub> |  | 1.3 | 1.0 | 3.2 | 41.0 |
| Jabari Smith Jr. | 99% | 34.8<br><sub>28,32,27,36,24</sub> | 15.2<br><sub>13,13,17,18,14</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 6.8<br><sub>6,4,6,11,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>2,1,0,2,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>1,2,4,2,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.9 | 1.2 | 23.9 |
| Fred VanVleet | 72% | 33.7<br><sub>31,34,23,32,-</sub> | 14.5<br><sub>6,13,13,9,-</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>2,3,3,1,-</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 5.5<br><sub>4,6,3,10,-</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>2,3,3,2,-</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.4 | 0.5 | 1.3 | 23.3 |
| Marcus Smart | 88% | 25.1<br><sub>25,18,21,25,28</sub> | 7.7<br><sub>4,4,6,2,11</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>3,3,3,1,2</sub> |  | 2.9<br><sub>3,3,6,5,4</sub> |  | 1.1<br><sub>0,0,2,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.2 | 0.5 | 1.8 | 13.2 |
| Reed Sheppard | 97% | 21.1<br><sub>17,15,19,16,21</sub> | 9.4<br><sub>5,7,9,13,12</sub> |  | 2.1<br><sub>3,1,3,1,1</sub> |  | 2.5<br><sub>5,1,6,0,1</sub> |  | 1.6<br><sub>1,1,2,3,2</sub> |  | 1.1 | 0.5 | 1.1 | 14.0 |
| Steven Adams | 58% | 16.6<br><sub>16,16,-,-,16</sub> | 4.5<br><sub>4,6,-,-,1</sub> |  | 6.1<br><sub>6,7,-,-,3</sub> |  | 1.0<br><sub>0,1,-,-,1</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.5 | 0.5 | 0.8 | 11.6 |
| Bogdan Bogdanovic | 84% | 12.9<br><sub>9,10,13,-,12</sub> | 4.6<br><sub>2,5,2,-,8</sub> |  | 1.6<br><sub>1,0,3,-,1</sub> |  | 1.1<br><sub>2,1,2,-,0</sub> |  | 0.6<br><sub>0,1,0,-,2</sub> |  | 0.4 | 0.1 | 0.6 | 7.3 |
| Clint Capela | 48% | 12.4<br><sub>-,-,8,12,-</sub> | 3.5<br><sub>-,-,2,2,-</sub> |  | 4.4<br><sub>-,-,3,4,-</sub> |  | 0.9<br><sub>-,-,2,1,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.5 | 0.8 | 0.6 | 8.8 |
| Oscar Tshiebwe | 64% | 9.4<br><sub>-,-,7,-,-</sub> | 3.5<br><sub>-,-,0,-,-</sub> |  | 3.9<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 8.0 |
| Jae'Sean Tate | 47% | 7.7<br><sub>-,-,4,-,-</sub> | 2.2<br><sub>-,-,2,-,-</sub> |  | 1.7<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.3 |
| Bruce Thornton | 52% | 7.2<br><sub>-,-,6,-,-</sub> | 3.1<br><sub>-,-,6,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,2,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |

</details>

<details><summary>if Dejounte Murray plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant (HOU) | 99% | 37.4<br><sub>33,33,25,32,39</sub> | 24.1<br><sub>32,20,16,15,23</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 6.3<br><sub>9,10,2,4,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.8<br><sub>4,2,4,0,9</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>4,1,1,2,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.9 | 3.2 | 35.2 |
| Amen Thompson (HOU) | 93% | 36.6<br><sub>28,36,26,39,36</sub> | 18.8<br><sub>20,18,20,22,18</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 7.7<br><sub>4,10,5,6,2</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 4.2<br><sub>5,4,5,2,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 0.4<br><sub>1,0,0,2,1</sub> |  | 1.4 | 0.8 | 2.3 | 30.7 |
| Alperen Sengun (HOU) | 98% | 36.2<br><sub>31,32,31,36,39</sub> | 23.4<br><sub>20,23,21,27,19</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 10.3<br><sub>8,11,7,3,10</sub> | 8.5<br><sub>o 57% · u 43%</sub> | 7.3<br><sub>7,11,4,8,8</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 0.8<br><sub>1,3,0,1,0</sub> |  | 1.3 | 1.0 | 3.2 | 41.0 |
| Jabari Smith Jr. (HOU) | 99% | 34.8<br><sub>28,32,27,36,24</sub> | 15.2<br><sub>13,13,17,18,14</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 6.8<br><sub>6,4,6,11,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>2,1,0,2,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>1,2,4,2,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.9 | 1.2 | 23.9 |
| Fred VanVleet (HOU) | 72% | 33.7<br><sub>31,34,23,32,-</sub> | 14.5<br><sub>6,13,13,9,-</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>2,3,3,1,-</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 5.5<br><sub>4,6,3,10,-</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>2,3,3,2,-</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.4 | 0.5 | 1.3 | 23.3 |
| Marcus Smart (HOU) | 88% | 25.1<br><sub>25,18,21,25,28</sub> | 7.7<br><sub>4,4,6,2,11</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>3,3,3,1,2</sub> |  | 2.9<br><sub>3,3,6,5,4</sub> |  | 1.1<br><sub>0,0,2,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.2 | 0.5 | 1.8 | 13.2 |
| Reed Sheppard (HOU) | 97% | 21.1<br><sub>17,15,19,16,21</sub> | 9.4<br><sub>5,7,9,13,12</sub> |  | 2.1<br><sub>3,1,3,1,1</sub> |  | 2.5<br><sub>5,1,6,0,1</sub> |  | 1.6<br><sub>1,1,2,3,2</sub> |  | 1.1 | 0.5 | 1.1 | 14.0 |
| Steven Adams (HOU) | 58% | 16.6<br><sub>16,16,-,-,16</sub> | 4.5<br><sub>4,6,-,-,1</sub> |  | 6.1<br><sub>6,7,-,-,3</sub> |  | 1.0<br><sub>0,1,-,-,1</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.5 | 0.5 | 0.8 | 11.6 |
| Bogdan Bogdanovic (HOU) | 84% | 12.9<br><sub>9,10,13,-,12</sub> | 4.6<br><sub>2,5,2,-,8</sub> |  | 1.6<br><sub>1,0,3,-,1</sub> |  | 1.1<br><sub>2,1,2,-,0</sub> |  | 0.6<br><sub>0,1,0,-,2</sub> |  | 0.4 | 0.1 | 0.6 | 7.3 |
| Clint Capela (HOU) | 48% | 12.4<br><sub>-,-,8,12,-</sub> | 3.5<br><sub>-,-,2,2,-</sub> |  | 4.4<br><sub>-,-,3,4,-</sub> |  | 0.9<br><sub>-,-,2,1,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.5 | 0.8 | 0.6 | 8.8 |
| Oscar Tshiebwe (HOU) | 64% | 9.4<br><sub>-,-,7,-,-</sub> | 3.5<br><sub>-,-,0,-,-</sub> |  | 3.9<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 8.0 |
| Jae'Sean Tate (HOU) | 47% | 7.7<br><sub>-,-,4,-,-</sub> | 2.2<br><sub>-,-,2,-,-</sub> |  | 1.7<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.3 |
| Bruce Thornton (HOU) | 52% | 7.2<br><sub>-,-,6,-,-</sub> | 3.1<br><sub>-,-,6,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,2,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |
| Devin Booker (PHX) | 99% | 37.3<br><sub>36,38,35,36,35</sub> | 24.8<br><sub>25,31,23,13,31</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>0,5,4,2,5</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 5.8<br><sub>5,5,2,6,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.3<br><sub>2,5,2,2,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.3 | 3.2 | 34.0 |
| Dillon Brooks (PHX) | 99% | 31.1<br><sub>31,28,28,31,27</sub> | 15.9<br><sub>12,12,13,25,20</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>6,3,2,4,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>4,3,1,0,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.9<br><sub>0,0,2,3,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.2 | 1.5 | 21.9 |
| Miles Bridges (PHX) | 99% | 30.9<br><sub>25,30,31,32,28</sub> | 13.3<br><sub>2,13,14,18,13</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>8,5,7,6,4</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 2.9<br><sub>4,0,1,4,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.5<br><sub>0,1,2,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.5 | 1.1 | 22.5 |
| Collin Gillespie (PHX) | 99% | 28.4<br><sub>22,30,28,18,29</sub> | 11.0<br><sub>5,14,10,5,17</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>4,9,6,1,8</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>2,3,5,0,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>0,2,2,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.2 | 0.2 | 1.4 | 18.3 |
| Dejounte Murray (PHX) | 100% | 27.4<br><sub>-,-,-,-,-</sub> | 12.4<br><sub>-,-,-,-,-</sub> | 10.5 · – | 4.3<br><sub>-,-,-,-,-</sub> | 3.5 | 4.8<br><sub>-,-,-,-,-</sub> | 4.5 | 1.1<br><sub>-,-,-,-,-</sub> | 0.5 | 1.5 | 0.3 | 2.3 | 21.5 |
| Oso Ighodaro (PHX) | 99% | 26.4<br><sub>20,33,27,26,20</sub> | 6.6<br><sub>13,5,10,6,4</sub> | 5.5 · –<br><sub>o 56% · u 44%</sub> | 5.7<br><sub>2,5,6,7,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>2,7,5,1,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.7 | 1.3 | 15.2 |
| Jordan Goodwin (PHX) | 99% | 24.5<br><sub>17,25,22,17,27</sub> | 8.6<br><sub>11,8,13,0,5</sub> |  | 4.6<br><sub>5,4,4,2,7</sub> |  | 2.7<br><sub>0,5,3,1,7</sub> |  | 1.4<br><sub>2,2,3,0,1</sub> |  | 1.5 | 0.2 | 0.9 | 15.9 |
| Luke Kennard (PHX) | 99% | 21.6<br><sub>19,11,14,24,23</sub> | 7.6<br><sub>8,6,0,9,5</sub> |  | 2.1<br><sub>1,2,0,5,2</sub> |  | 1.8<br><sub>2,1,1,1,1</sub> |  | 1.1<br><sub>1,2,0,1,1</sub> |  | 0.6 | 0.1 | 0.7 | 11.5 |
| Khaman Maluach (PHX) | 99% | 21.2<br><sub>25,15,21,13,26</sub> | 7.3<br><sub>12,6,7,5,11</sub> | 8.5 · –<br><sub>o 44% · u 56%</sub> | 6.5<br><sub>6,4,7,9,11</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.1 | 1.2 | 14.4 |
| Ryan Dunn (PHX) | 99% | 14.2<br><sub>10,12,11,13,12</sub> | 3.9<br><sub>0,9,0,0,10</sub> |  | 3.3<br><sub>2,5,2,2,7</sub> |  | 1.0<br><sub>1,2,2,2,0</sub> |  | 0.4<br><sub>0,2,0,0,2</sub> |  | 0.6 | 0.3 | 0.5 | 8.1 |
| Rasheer Fleming (PHX) | 43% | 9.1<br><sub>-,-,-,-,2</sub> | 3.1<br><sub>-,-,-,-,0</sub> |  | 1.6<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.0 |
| Jamaree Bouyea (PHX) | 47% | 8.6<br><sub>-,-,-,-,3</sub> | 3.0<br><sub>-,-,-,-,0</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 1.2<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 5.3 |
| Drew Timme (PHX) | 3% | 8.5 | 3.0 |  | 1.5 |  | 0.8 |  | 0.2 |  | 0.3 | 0.1 | 0.5 | 5.3 |
| Pat Spencer (PHX) | 52% | 8.0<br><sub>-,-,-,-,2</sub> | 2.5<br><sub>-,-,-,-,0</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 1.2<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.8 |
| Koa Peat (PHX) | 52% | 7.5<br><sub>-,-,-,-,2</sub> | 3.3<br><sub>-,-,-,-,0</sub> |  | 1.7<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.3 | 0.3 | 5.3 |
| Duop Reath (PHX) | 52% | 7.2<br><sub>-,-,-,-,2</sub> | 2.5<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.2 | 4.3 |

</details>

<details><summary>if Tari Eason plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant (HOU) | 99% | 36.1<br><sub>33,33,25,32,39</sub> | 22.8<br><sub>32,20,16,15,23</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 6.0<br><sub>9,10,2,4,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.8<br><sub>4,2,4,0,9</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>4,1,1,2,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.9 | 3.1 | 33.6 |
| Amen Thompson (HOU) | 93% | 35.5<br><sub>28,36,26,39,36</sub> | 18.0<br><sub>20,18,20,22,18</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 7.4<br><sub>4,10,5,6,2</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 4.1<br><sub>5,4,5,2,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 0.4<br><sub>1,0,0,2,1</sub> |  | 1.4 | 0.8 | 2.3 | 29.5 |
| Alperen Sengun (HOU) | 98% | 35.4<br><sub>31,32,31,36,39</sub> | 22.4<br><sub>20,23,21,27,19</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 10.0<br><sub>8,11,7,3,10</sub> | 8.5<br><sub>o 57% · u 43%</sub> | 7.3<br><sub>7,11,4,8,8</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 0.9<br><sub>1,3,0,1,0</sub> |  | 1.2 | 1.0 | 3.1 | 39.7 |
| Jabari Smith Jr. (HOU) | 99% | 33.1<br><sub>28,32,27,36,24</sub> | 14.0<br><sub>13,13,17,18,14</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 6.4<br><sub>6,4,6,11,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>2,1,0,2,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>1,2,4,2,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.7 | 0.8 | 1.2 | 22.3 |
| Fred VanVleet (HOU) | 72% | 32.4<br><sub>31,34,23,32,-</sub> | 13.6<br><sub>6,13,13,9,-</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>2,3,3,1,-</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 5.5<br><sub>4,6,3,10,-</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>2,3,3,2,-</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.3 | 0.5 | 1.3 | 22.3 |
| Tari Eason (HOU) | 100% | 22.6<br><sub>22,15,23,14,26</sub> | 9.3<br><sub>10,7,15,2,13</sub> | 8.5 · – | 5.5<br><sub>4,2,4,4,11</sub> | 4.5 | 1.6<br><sub>4,0,4,2,3</sub> |  | 1.0<br><sub>2,1,3,0,0</sub> | 0.5 | 1.1 | 0.6 | 1.1 | 16.4 |
| Marcus Smart (HOU) | 88% | 22.3<br><sub>25,18,21,25,28</sub> | 6.8<br><sub>4,4,6,2,11</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>3,3,3,1,2</sub> |  | 2.7<br><sub>3,3,6,5,4</sub> |  | 0.9<br><sub>0,0,2,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.1 | 0.4 | 1.5 | 11.8 |
| Reed Sheppard (HOU) | 97% | 18.7<br><sub>17,15,19,16,21</sub> | 8.5<br><sub>5,7,9,13,12</sub> |  | 1.9<br><sub>3,1,3,1,1</sub> |  | 2.4<br><sub>5,1,6,0,1</sub> |  | 1.4<br><sub>1,1,2,3,2</sub> |  | 1.0 | 0.4 | 1.0 | 12.7 |
| Steven Adams (HOU) | 58% | 14.6<br><sub>16,16,-,-,16</sub> | 4.1<br><sub>4,6,-,-,1</sub> |  | 5.3<br><sub>6,7,-,-,3</sub> |  | 0.9<br><sub>0,1,-,-,1</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.5 | 0.5 | 0.7 | 10.3 |
| Bogdan Bogdanovic (HOU) | 84% | 11.6<br><sub>9,10,13,-,12</sub> | 4.3<br><sub>2,5,2,-,8</sub> |  | 1.4<br><sub>1,0,3,-,1</sub> |  | 1.1<br><sub>2,1,2,-,0</sub> |  | 0.6<br><sub>0,1,0,-,2</sub> |  | 0.3 | 0.1 | 0.5 | 6.8 |
| Clint Capela (HOU) | 48% | 9.7<br><sub>-,-,8,12,-</sub> | 2.8<br><sub>-,-,2,2,-</sub> |  | 3.5<br><sub>-,-,3,4,-</sub> |  | 0.8<br><sub>-,-,2,1,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.6 | 0.4 | 7.1 |
| Oscar Tshiebwe (HOU) | 64% | 7.6<br><sub>-,-,7,-,-</sub> | 3.0<br><sub>-,-,0,-,-</sub> |  | 3.1<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.6 |
| Bruce Thornton (HOU) | 52% | 6.1<br><sub>-,-,6,-,-</sub> | 2.8<br><sub>-,-,6,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,2,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.5 |
| Jae'Sean Tate (HOU) | 47% | 5.9<br><sub>-,-,4,-,-</sub> | 1.8<br><sub>-,-,2,-,-</sub> |  | 1.3<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.5 |
| Devin Booker (PHX) | 99% | 37.4<br><sub>36,38,35,36,35</sub> | 26.4<br><sub>25,31,23,13,31</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>0,5,4,2,5</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 5.9<br><sub>5,5,2,6,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.3<br><sub>2,5,2,2,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.3 | 3.2 | 35.6 |
| Dillon Brooks (PHX) | 99% | 31.0<br><sub>31,28,28,31,27</sub> | 16.8<br><sub>12,12,13,25,20</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>6,3,2,4,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>4,3,1,0,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.9<br><sub>0,0,2,3,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.2 | 1.5 | 22.8 |
| Miles Bridges (PHX) | 99% | 30.8<br><sub>25,30,31,32,28</sub> | 14.0<br><sub>2,13,14,18,13</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>8,5,7,6,4</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 2.9<br><sub>4,0,1,4,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.5<br><sub>0,1,2,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.5 | 1.1 | 23.2 |
| Collin Gillespie (PHX) | 99% | 28.3<br><sub>22,30,28,18,29</sub> | 11.6<br><sub>5,14,10,5,17</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>4,9,6,1,8</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>2,3,5,0,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>0,2,2,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.2 | 0.2 | 1.4 | 19.0 |
| Oso Ighodaro (PHX) | 99% | 26.3<br><sub>20,33,27,26,20</sub> | 7.0<br><sub>13,5,10,6,4</sub> | 5.5 · –<br><sub>o 56% · u 44%</sub> | 5.7<br><sub>2,5,6,7,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>2,7,5,1,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.7 | 1.3 | 15.5 |
| Jordan Goodwin (PHX) | 99% | 24.3<br><sub>17,25,22,17,27</sub> | 9.1<br><sub>11,8,13,0,5</sub> |  | 4.6<br><sub>5,4,4,2,7</sub> |  | 2.6<br><sub>0,5,3,1,7</sub> |  | 1.4<br><sub>2,2,3,0,1</sub> |  | 1.5 | 0.2 | 0.9 | 16.3 |
| Luke Kennard (PHX) | 99% | 21.5<br><sub>19,11,14,24,23</sub> | 8.0<br><sub>8,6,0,9,5</sub> |  | 2.1<br><sub>1,2,0,5,2</sub> |  | 1.7<br><sub>2,1,1,1,1</sub> |  | 1.1<br><sub>1,2,0,1,1</sub> |  | 0.6 | 0.1 | 0.8 | 11.8 |
| Khaman Maluach (PHX) | 99% | 21.2<br><sub>25,15,21,13,26</sub> | 7.7<br><sub>12,6,7,5,11</sub> | 8.5 · –<br><sub>o 44% · u 56%</sub> | 6.5<br><sub>6,4,7,9,11</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.1 | 1.2 | 14.8 |
| Ryan Dunn (PHX) | 99% | 14.2<br><sub>10,12,11,13,12</sub> | 4.2<br><sub>0,9,0,0,10</sub> |  | 3.2<br><sub>2,5,2,2,7</sub> |  | 1.0<br><sub>1,2,2,2,0</sub> |  | 0.4<br><sub>0,2,0,0,2</sub> |  | 0.6 | 0.3 | 0.5 | 8.3 |
| Rasheer Fleming (PHX) | 43% | 9.2<br><sub>-,-,-,-,2</sub> | 3.4<br><sub>-,-,-,-,0</sub> |  | 1.6<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.3 | 0.5 | 5.3 |
| Jamaree Bouyea (PHX) | 47% | 8.6<br><sub>-,-,-,-,3</sub> | 3.1<br><sub>-,-,-,-,0</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 1.2<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.5 | 5.4 |
| Drew Timme (PHX) | 3% | 8.5 | 3.1 |  | 1.4 |  | 0.7 |  | 0.2 |  | 0.2 | 0.1 | 0.5 | 5.2 |
| Pat Spencer (PHX) | 52% | 8.0<br><sub>-,-,-,-,2</sub> | 2.7<br><sub>-,-,-,-,0</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 1.2<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.9 |
| Koa Peat (PHX) | 52% | 7.5<br><sub>-,-,-,-,2</sub> | 3.5<br><sub>-,-,-,-,0</sub> |  | 1.7<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.3 | 0.3 | 5.5 |
| Duop Reath (PHX) | 52% | 7.1<br><sub>-,-,-,-,2</sub> | 2.7<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.2 | 4.4 |

</details>


### MIL @ UTA
Out: Josh Green (UTA), Jaren Jackson Jr. (UTA), Lauri Markkanen (UTA), Svi Mykhailiuk (UTA), Kam Jones (MIL), Cormac Ryan (MIL), Myles Turner (MIL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Josh Okogie 3PM under 0.5 | MIL @ UTA | draftkings | 2.22 | 2.21 | 1.75 | 57.0% | 42.1% | 45.4% | +0.7% | +26.6% | 0.1% |

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 99% | 32.1<br><sub>37,35,-,32,35</sub> | 21.7<br><sub>28,20,-,19,19</sub> | 23.5 · –<br><sub>o 45% · u 55%</sub> | 4.2<br><sub>2,3,-,3,5</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 4.7<br><sub>5,4,-,6,7</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 2.5<br><sub>3,2,-,2,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.2 | 2.5 | 30.6 |
| Ryan Rollins | 99% | 28.1<br><sub>19,30,38,34,33</sub> | 14.3<br><sub>2,12,28,21,13</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>3,4,4,7,0</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 4.7<br><sub>3,6,6,8,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>0,2,7,5,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4 | 0.4 | 2.3 | 23.3 |
| Kyle Kuzma | 99% | 27.8<br><sub>31,30,-,26,30</sub> | 14.2<br><sub>13,11,-,18,23</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>3,3,-,9,8</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>2,3,-,2,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>3,3,-,2,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.5 | 1.5 | 21.8 |
| Jaime Jaquez Jr. | 99% | 25.9<br><sub>35,35,-,-,21</sub> | 13.1<br><sub>21,16,-,-,4</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>5,11,-,-,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 3.2<br><sub>4,3,-,-,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.3<br><sub>1,1,-,-,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.8 | 0.2 | 1.6 | 20.8 |
| Kel'el Ware | 98% | 24.5<br><sub>22,20,31,29,30</sub> | 12.2<br><sub>13,7,30,20,18</sub> | 13.5 · –<br><sub>o 46% · u 53%</sub> | 8.8<br><sub>14,7,13,11,13</sub> | 10.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>2,2,1,5,2</sub> |  | 1.0<br><sub>1,1,2,2,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.8 | 1.4 | 1.2 | 22.7 |
| Brayden Burries | 99% | 23.2<br><sub>22,28,37,15,19</sub> | 11.3<br><sub>3,23,20,7,10</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>3,6,7,5,9</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>3,1,5,3,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1<br><sub>0,2,1,0,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.9 | 0.2 | 1.4 | 19.4 |
| Ousmane Dieng | 67% | 18.2<br><sub>-,-,28,31,23</sub> | 7.3<br><sub>-,-,13,17,7</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>-,-,9,7,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.5<br><sub>-,-,9,7,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.9<br><sub>-,-,3,3,1</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 0.6 | 0.2 | 0.9 | 12.9 |
| Pete Nance | 98% | 16.7<br><sub>-,9,28,19,18</sub> | 5.3<br><sub>-,0,9,7,8</sub> |  | 2.9<br><sub>-,0,4,5,5</sub> |  | 1.3<br><sub>-,0,3,3,2</sub> |  | 0.7<br><sub>-,0,1,1,2</sub> |  | 0.4 | 0.3 | 0.5 | 9.5 |
| AJ Green | 88% | 16.4<br><sub>5,5,24,23,20</sub> | 6.5<br><sub>0,0,5,17,12</sub> |  | 1.7<br><sub>0,1,2,3,4</sub> |  | 1.2<br><sub>0,0,3,2,2</sub> |  | 1.2<br><sub>0,0,1,5,4</sub> |  | 0.3 | 0.1 | 0.5 | 9.3 |
| Nate Ament | 98% | 13.5<br><sub>21,13,20,16,10</sub> | 4.6<br><sub>8,0,2,0,0</sub> |  | 2.5<br><sub>3,4,7,2,1</sub> |  | 0.5<br><sub>0,1,1,1,0</sub> |  | 0.4<br><sub>2,0,0,0,0</sub> |  | 0.4 | 0.2 | 0.6 | 7.7 |
| Kasparas Jakucionis | 84% | 11.9<br><sub>12,-,-,-,-</sub> | 5.3<br><sub>4,-,-,-,-</sub> |  | 1.7<br><sub>4,-,-,-,-</sub> |  | 2.1<br><sub>3,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.9 | 9.2 |
| Gary Trent Jr. | 48% | 9.7<br><sub>-,-,20,-,-</sub> | 4.3<br><sub>-,-,4,-,-</sub> |  | 0.7<br><sub>-,-,2,-,-</sub> |  | 0.5<br><sub>-,-,1,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.0 | 0.3 | 5.5 |
| Caris LeVert | 58% | 8.8<br><sub>12,6,-,16,-</sub> | 3.1<br><sub>2,2,-,6,-</sub> |  | 1.2<br><sub>1,1,-,1,-</sub> |  | 0.9<br><sub>2,0,-,1,-</sub> |  | 0.2<br><sub>0,0,-,0,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.3 |
| Jericho Sims | 35% | 8.8<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.1 |

</details>

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 37.1<br><sub>33,38,39,40,40</sub> | 23.6<br><sub>14,25,32,18,19</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>4,4,3,4,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 6.7<br><sub>2,4,5,5,3</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.8<br><sub>2,5,7,2,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.2 | 3.2 | 34.7 |
| Darryn Peterson | 99% | 34.6<br><sub>29,34,33,40,37</sub> | 18.2<br><sub>13,20,19,19,22</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>6,5,3,5,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>5,3,2,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>0,1,2,2,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.2 | 1.0 | 2.2 | 27.6 |
| Ace Bailey | 99% | 34.0<br><sub>33,24,34,34,38</sub> | 16.6<br><sub>18,8,18,26,13</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>5,3,6,6,8</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>1,1,3,0,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.3<br><sub>1,1,4,3,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.2 | 1.0 | 1.8 | 25.3 |
| Brice Sensabaugh | 99% | 27.1<br><sub>17,20,26,34,28</sub> | 16.0<br><sub>6,12,12,18,12</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>4,4,1,4,0</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.8<br><sub>1,3,3,6,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>0,2,2,4,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.3 | 1.7 | 23.0 |
| Jaxson Hayes | 91% | 24.4<br><sub>-,22,20,28,25</sub> | 9.3<br><sub>-,12,1,6,16</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 6.9<br><sub>-,5,6,10,10</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>-,1,2,3,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.8 | 1.1 | 1.0 | 17.7 |
| Jusuf Nurkic | 91% | 23.6<br><sub>-,18,21,20,22</sub> | 10.1<br><sub>-,5,10,9,5</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 9.7<br><sub>-,6,13,7,4</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>-,11,13,9,2</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 0.7<br><sub>-,1,2,1,0</sub> | 0.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.6 | 1.8 | 25.1 |
| Cam Thomas | 91% | 19.3<br><sub>-,-,-,16,19</sub> | 10.9<br><sub>-,-,-,5,17</sub> | 13.5 · –<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>-,-,-,1,0</sub> |  | 2.4<br><sub>-,-,-,2,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.1<br><sub>-,-,-,1,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.5 | 0.1 | 1.4 | 15.4 |
| Josh Okogie | 98% | 17.3<br><sub>9,12,20,16,17</sub> | 5.1<br><sub>0,1,8,3,5</sub> | 4.5 · –<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>0,0,2,2,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.9<br><sub>0,0,0,1,1</sub> |  | 0.6<br><sub>0,0,1,1,1</sub> | 0.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.2 | 0.6 | 8.8 |
| Mo Bamba | 63% | 17.1<br><sub>29,-,4,-,-</sub> | 5.5<br><sub>6,-,2,-,-</sub> |  | 6.1<br><sub>7,-,2,-,-</sub> |  | 0.9<br><sub>2,-,0,-,-</sub> |  | 0.3<br><sub>0,-,0,-,-</sub> |  | 0.4 | 1.1 | 0.6 | 12.5 |
| Isaiah Collier | 43% | 15.8<br><sub>18,-,-,-,-</sub> | 6.7<br><sub>4,-,-,-,-</sub> |  | 2.3<br><sub>2,-,-,-,-</sub> |  | 4.1<br><sub>1,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.7 | 0.2 | 1.2 | 13.2 |
| Kyle Filipowski | 86% | 14.8<br><sub>24,21,14,9,13</sub> | 7.5<br><sub>21,6,4,8,0</sub> |  | 5.1<br><sub>12,6,7,5,4</sub> |  | 1.8<br><sub>4,5,2,0,0</sub> |  | 0.5<br><sub>1,0,0,1,0</sub> |  | 0.6 | 0.3 | 0.9 | 14.4 |

</details>


### ORL @ CLE
Out: Evan Mobley (CLE), Norchad Omier (CLE), Nae'Qwan Tomlin (CLE), Paolo Banchero (ORL), Colin Castleton (ORL), Jonathan Isaac (ORL), Alex Morales (ORL), Noah Penda (ORL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 115.3–113.2 | ORL 56% | 1.80 / 2.25 | CLE +2.5 | 228.5 | CLE -1.5 covers 41%; o222.5 62% |
| Expected (weighted by chance each plays) | 115.0–113.8 | ORL 53% | 1.89 / 2.13 | CLE +1.5 | 228.5 | CLE -1.5 covers 44%; o222.5 63% |
| if Jarrett Allen plays | 115.0–113.5 | ORL 54% | 1.85 / 2.17 | CLE +1.5 | 228.5 | CLE -1.5 covers 43%; o222.5 62% |
| if Meleek Thomas plays | 115.5–113.5 | ORL 56% | 1.79 / 2.26 | CLE +2.5 | 228.5 | CLE -1.5 covers 41%; o222.5 63% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jarrett Allen (CLE) | Questionable | 55% | 31.6 | 13.4 | 9.4 | 1.9 | 0.1 | 1.1 | 1.4 | 1.5 | 24.7 | full tables below |
| Meleek Thomas (CLE) | Questionable | 55% | 22.1 | 10.3 | 2.5 | 1.7 | 1.6 | 1.0 | 0.2 | 1.0 | 14.4 | full tables below |

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Franz Wagner | 99% | 36.3<br><sub>32,38,30,37,37</sub> | 25.7<br><sub>16,20,23,31,26</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>8,9,4,6,12</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 6.6<br><sub>6,6,6,7,6</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>0,0,1,1,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.4 | 2.8 | 39.0 |
| Desmond Bane | 99% | 34.6<br><sub>33,34,29,34,36</sub> | 19.2<br><sub>17,21,7,27,22</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>1,1,3,6,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 3.4<br><sub>5,5,5,2,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.2<br><sub>3,4,1,4,7</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.4 | 1.8 | 26.6 |
| Wendell Carter Jr. | 99% | 32.4<br><sub>26,38,27,38,35</sub> | 11.7<br><sub>9,9,17,11,7</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 8.4<br><sub>6,13,7,10,9</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>3,2,4,2,2</sub> |  | 0.9<br><sub>1,1,2,0,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.7 | 1.4 | 22.2 |
| Anthony Black | 99% | 31.1<br><sub>35,28,-,19,32</sub> | 13.9<br><sub>14,5,-,7,11</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>5,4,-,2,8</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>2,2,-,5,8</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>2,0,-,0,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.5 | 0.7 | 2.1 | 22.5 |
| Jalen Suggs | 98% | 28.6<br><sub>22,33,28,33,23</sub> | 11.5<br><sub>9,4,11,11,4</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>4,3,8,8,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 4.7<br><sub>2,5,11,6,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>0,0,2,3,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.5 | 0.5 | 2.4 | 20.3 |
| Tristan da Silva | 96% | 28.0<br><sub>27,33,27,29,31</sub> | 12.2<br><sub>18,16,22,9,23</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>3,3,4,4,8</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>0,1,2,2,1</sub> |  | 2.1<br><sub>4,4,6,3,7</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.7 | 0.3 | 0.9 | 17.7 |
| Kevin Porter Jr. | 58% | 18.6<br><sub>-,-,-,-,13</sub> | 8.5<br><sub>-,-,-,-,0</sub> |  | 3.1<br><sub>-,-,-,-,5</sub> |  | 3.7<br><sub>-,-,-,-,3</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 1.1 | 0.3 | 1.3 | 15.3 |
| Goga Bitadze | 96% | 17.1<br><sub>15,13,33,25,18</sub> | 5.1<br><sub>1,2,4,4,5</sub> | 6.5 · –<br><sub>o 44% · u 56%</sub> | 5.3<br><sub>4,8,11,9,1</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>1,1,1,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.0 | 0.7 | 11.6 |
| Nikola Vucevic | 80% | 14.5<br><sub>17,-,26,19,15</sub> | 5.9<br><sub>5,-,15,3,6</sub> |  | 4.0<br><sub>3,-,9,5,1</sub> |  | 1.3<br><sub>3,-,2,1,0</sub> |  | 0.6<br><sub>1,-,1,1,0</sub> |  | 0.3 | 0.3 | 0.6 | 11.2 |
| Jevon Carter | 72% | 9.8<br><sub>14,19,26,6,-</sub> | 3.7<br><sub>3,9,17,5,-</sub> |  | 1.0<br><sub>2,0,5,1,-</sub> |  | 0.9<br><sub>2,0,3,2,-</sub> |  | 0.5<br><sub>1,3,5,1,-</sub> |  | 0.4 | 0.1 | 0.3 | 5.6 |
| Jase Richardson | 52% | 8.1<br><sub>6,1,4,-,-</sub> | 2.9<br><sub>2,0,0,-,-</sub> |  | 0.9<br><sub>1,0,0,-,-</sub> |  | 0.8<br><sub>1,0,0,-,-</sub> |  | 0.2<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.5 |
| Jamal Cain | 58% | 7.7<br><sub>9,1,6,-,-</sub> | 2.9<br><sub>2,0,0,-,-</sub> |  | 1.4<br><sub>1,0,1,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.2<br><sub>0,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.6 |

</details>

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell | 99% | 37.1<br><sub>37,34,35,36,36</sub> | 28.4<br><sub>28,30,27,27,22</sub> | 24.5 · –<br><sub>o 52% · u 48%</sub> | 5.0<br><sub>3,4,4,1,6</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 5.1<br><sub>5,4,9,3,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.9<br><sub>1,1,2,1,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.7 | 0.5 | 3.0 | 38.5 |
| James Harden | 99% | 37.0<br><sub>37,36,34,-,32</sub> | 22.1<br><sub>21,28,20,-,19</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>6,1,4,-,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 6.9<br><sub>5,5,9,-,9</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>3,1,2,-,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.3 | 0.5 | 3.5 | 34.1 |
| Peyton Watson | 91% | 31.0<br><sub>29,27,27,28,28</sub> | 13.7<br><sub>8,8,11,17,18</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>10,5,2,2,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>3,2,1,3,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.5<br><sub>1,2,2,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.9 | 1.6 | 1.6 | 20.9 |
| Jaylon Tyson | 98% | 29.3<br><sub>12,29,25,31,28</sub> | 11.4<br><sub>0,6,4,10,4</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>2,6,4,6,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>0,4,3,2,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>0,2,0,2,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.4 | 1.2 | 18.8 |
| Sam Merrill | 99% | 28.0<br><sub>25,24,20,29,23</sub> | 10.9<br><sub>12,5,3,20,14</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>3,1,1,5,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>2,0,2,3,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>2,1,1,6,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.2 | 0.8 | 15.8 |
| Tyrese Proctor | 98% | 24.0<br><sub>21,16,17,19,21</sub> | 9.5<br><sub>4,2,10,2,2</sub> |  | 3.0<br><sub>2,3,0,1,1</sub> |  | 2.6<br><sub>2,1,1,3,2</sub> |  | 1.4<br><sub>0,0,1,0,0</sub> |  | 0.8 | 0.1 | 1.1 | 15.0 |
| Thomas Bryant | 93% | 18.8<br><sub>8,16,12,16,16</sub> | 8.1<br><sub>0,5,2,4,7</sub> |  | 5.2<br><sub>2,8,4,7,6</sub> |  | 0.8<br><sub>0,1,0,0,0</sub> |  | 1.0<br><sub>0,1,0,0,1</sub> |  | 0.5 | 0.6 | 0.7 | 14.1 |
| Mario Hezonja | 76% | 17.1<br><sub>12,10,11,15,-</sub> | 6.9<br><sub>4,0,3,7,-</sub> |  | 4.5<br><sub>5,3,2,4,-</sub> |  | 1.3<br><sub>0,0,1,2,-</sub> |  | 0.8<br><sub>0,0,1,1,-</sub> |  | 0.5 | 0.2 | 0.7 | 12.7 |
| Riley Minix | 48% | 14.0<br><sub>-,-,-,-,-</sub> | 4.6<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 7.0 |
| Craig Porter Jr. | 58% | 13.9<br><sub>-,-,-,8,3</sub> | 3.2<br><sub>-,-,-,0,0</sub> |  | 2.6<br><sub>-,-,-,2,1</sub> |  | 2.1<br><sub>-,-,-,0,1</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.4 | 0.7 | 7.9 |
| Ernest Udeh Jr. | 35% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Zack Austin | 52% | 7.7<br><sub>-,-,-,-,3</sub> | 3.1<br><sub>-,-,-,-,3</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,1</sub> |  | 0.3 | 0.1 | 0.3 | 4.1 |
| Khalifa Diop | 43% | 7.2<br><sub>-,-,-,-,3</sub> | 0.4<br><sub>-,-,-,-,0</sub> |  | 1.6<br><sub>-,-,-,-,1</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.9 | 2.5 |

</details>

<details><summary>if Jarrett Allen plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell (CLE) | 99% | 36.1<br><sub>37,34,35,36,36</sub> | 27.0<br><sub>28,30,27,27,22</sub> | 24.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>3,4,4,1,6</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>5,4,9,3,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>1,1,2,1,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.7 | 0.4 | 3.0 | 36.9 |
| James Harden (CLE) | 99% | 35.8<br><sub>37,36,34,-,32</sub> | 20.7<br><sub>21,28,20,-,19</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>6,1,4,-,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 6.8<br><sub>5,5,9,-,9</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>3,1,2,-,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.5 | 3.5 | 32.3 |
| Jarrett Allen (CLE) | 100% | 31.6<br><sub>29,32,33,32,32</sub> | 13.4<br><sub>16,10,21,9,22</sub> | 12.5 · – | 9.4<br><sub>4,5,11,12,12</sub> | 9.5 | 1.9<br><sub>0,1,2,3,1</sub> | 1.5 | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.4 | 1.5 | 24.7 |
| Peyton Watson (CLE) | 91% | 28.9<br><sub>29,27,27,28,28</sub> | 12.3<br><sub>8,8,11,17,18</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>10,5,2,2,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>3,2,1,3,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.3<br><sub>1,2,2,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.9 | 1.6 | 1.6 | 18.9 |
| Jaylon Tyson (CLE) | 98% | 26.2<br><sub>12,29,25,31,28</sub> | 10.1<br><sub>0,6,4,10,4</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>2,6,4,6,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>0,4,3,2,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>0,2,0,2,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.3 | 1.1 | 16.5 |
| Sam Merrill (CLE) | 99% | 24.4<br><sub>25,24,20,29,23</sub> | 9.5<br><sub>12,5,3,20,14</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>3,1,1,5,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>2,0,2,3,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>2,1,1,6,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.2 | 0.7 | 13.7 |
| Tyrese Proctor (CLE) | 98% | 21.0<br><sub>21,16,17,19,21</sub> | 8.2<br><sub>4,2,10,2,2</sub> |  | 2.5<br><sub>2,3,0,1,1</sub> |  | 2.3<br><sub>2,1,1,3,2</sub> |  | 1.1<br><sub>0,0,1,0,0</sub> |  | 0.7 | 0.1 | 1.0 | 13.0 |
| Thomas Bryant (CLE) | 93% | 14.6<br><sub>8,16,12,16,16</sub> | 6.3<br><sub>0,5,2,4,7</sub> |  | 4.0<br><sub>2,8,4,7,6</sub> |  | 0.7<br><sub>0,1,0,0,0</sub> |  | 0.7<br><sub>0,1,0,0,1</sub> |  | 0.4 | 0.5 | 0.6 | 11.0 |
| Mario Hezonja (CLE) | 76% | 13.4<br><sub>12,10,11,15,-</sub> | 5.5<br><sub>4,0,3,7,-</sub> |  | 3.5<br><sub>5,3,2,4,-</sub> |  | 1.1<br><sub>0,0,1,2,-</sub> |  | 0.6<br><sub>0,0,1,1,-</sub> |  | 0.4 | 0.1 | 0.6 | 10.1 |
| Craig Porter Jr. (CLE) | 58% | 11.1<br><sub>-,-,-,8,3</sub> | 2.5<br><sub>-,-,-,0,0</sub> |  | 2.1<br><sub>-,-,-,2,1</sub> |  | 1.8<br><sub>-,-,-,0,1</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.3 | 0.6 | 6.3 |
| Riley Minix (CLE) | 48% | 9.7<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.0 |
| Ernest Udeh Jr. (CLE) | 35% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Zack Austin (CLE) | 52% | 6.0<br><sub>-,-,-,-,3</sub> | 3.2<br><sub>-,-,-,-,3</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,1</sub> |  | 0.2 | 0.1 | 0.2 | 4.0 |
| Khalifa Diop (CLE) | 43% | 5.7<br><sub>-,-,-,-,3</sub> | 0.3<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.1 | 0.2 | 0.7 | 2.0 |
| Franz Wagner (ORL) | 99% | 36.4<br><sub>32,38,30,37,37</sub> | 25.8<br><sub>16,20,23,31,26</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>8,9,4,6,12</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 6.7<br><sub>6,6,6,7,6</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>0,0,1,1,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.4 | 2.8 | 39.1 |
| Desmond Bane (ORL) | 99% | 34.6<br><sub>33,34,29,34,36</sub> | 19.2<br><sub>17,21,7,27,22</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>1,1,3,6,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 3.4<br><sub>5,5,5,2,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.2<br><sub>3,4,1,4,7</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.4 | 1.8 | 26.7 |
| Wendell Carter Jr. (ORL) | 99% | 32.5<br><sub>26,38,27,38,35</sub> | 11.7<br><sub>9,9,17,11,7</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 8.4<br><sub>6,13,7,10,9</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>3,2,4,2,2</sub> |  | 0.9<br><sub>1,1,2,0,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.7 | 1.4 | 22.2 |
| Anthony Black (ORL) | 99% | 31.2<br><sub>35,28,-,19,32</sub> | 13.9<br><sub>14,5,-,7,11</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>5,4,-,2,8</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>2,2,-,5,8</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>2,0,-,0,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.5 | 0.7 | 2.1 | 22.5 |
| Jalen Suggs (ORL) | 98% | 28.7<br><sub>22,33,28,33,23</sub> | 11.6<br><sub>9,4,11,11,4</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>4,3,8,8,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 4.8<br><sub>2,5,11,6,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>0,0,2,3,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.5 | 0.5 | 2.4 | 20.4 |
| Tristan da Silva (ORL) | 96% | 28.0<br><sub>27,33,27,29,31</sub> | 12.2<br><sub>18,16,22,9,23</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>3,3,4,4,8</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>0,1,2,2,1</sub> |  | 2.1<br><sub>4,4,6,3,7</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.7 | 0.3 | 0.9 | 17.7 |
| Kevin Porter Jr. (ORL) | 58% | 18.6<br><sub>-,-,-,-,13</sub> | 8.4<br><sub>-,-,-,-,0</sub> |  | 3.2<br><sub>-,-,-,-,5</sub> |  | 3.7<br><sub>-,-,-,-,3</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 1.1 | 0.3 | 1.3 | 15.2 |
| Goga Bitadze (ORL) | 96% | 17.1<br><sub>15,13,33,25,18</sub> | 5.1<br><sub>1,2,4,4,5</sub> | 6.5 · –<br><sub>o 44% · u 56%</sub> | 5.3<br><sub>4,8,11,9,1</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>1,1,1,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.0 | 0.7 | 11.6 |
| Nikola Vucevic (ORL) | 80% | 14.4<br><sub>17,-,26,19,15</sub> | 5.9<br><sub>5,-,15,3,6</sub> |  | 4.0<br><sub>3,-,9,5,1</sub> |  | 1.3<br><sub>3,-,2,1,0</sub> |  | 0.6<br><sub>1,-,1,1,0</sub> |  | 0.3 | 0.3 | 0.6 | 11.1 |
| Jevon Carter (ORL) | 72% | 9.8<br><sub>14,19,26,6,-</sub> | 3.7<br><sub>3,9,17,5,-</sub> |  | 1.0<br><sub>2,0,5,1,-</sub> |  | 0.9<br><sub>2,0,3,2,-</sub> |  | 0.5<br><sub>1,3,5,1,-</sub> |  | 0.4 | 0.1 | 0.3 | 5.6 |
| Jase Richardson (ORL) | 52% | 8.2<br><sub>6,1,4,-,-</sub> | 3.0<br><sub>2,0,0,-,-</sub> |  | 0.9<br><sub>1,0,0,-,-</sub> |  | 0.8<br><sub>1,0,0,-,-</sub> |  | 0.2<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.6 |
| Jamal Cain (ORL) | 58% | 7.7<br><sub>9,1,6,-,-</sub> | 3.0<br><sub>2,0,0,-,-</sub> |  | 1.4<br><sub>1,0,1,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.2<br><sub>0,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.6 |

</details>

<details><summary>if Meleek Thomas plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell (CLE) | 99% | 36.1<br><sub>37,34,35,36,36</sub> | 27.3<br><sub>28,30,27,27,22</sub> | 24.5 · –<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>3,4,4,1,6</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>5,4,9,3,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>1,1,2,1,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.7 | 0.5 | 2.9 | 37.2 |
| James Harden (CLE) | 99% | 35.8<br><sub>37,36,34,-,32</sub> | 21.0<br><sub>21,28,20,-,19</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>6,1,4,-,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 6.6<br><sub>5,5,9,-,9</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>3,1,2,-,4</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.5 | 3.4 | 32.5 |
| Peyton Watson (CLE) | 91% | 28.7<br><sub>29,27,27,28,28</sub> | 12.1<br><sub>8,8,11,17,18</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>10,5,2,2,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>3,2,1,3,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.3<br><sub>1,2,2,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.9 | 1.6 | 1.6 | 18.6 |
| Jaylon Tyson (CLE) | 98% | 26.2<br><sub>12,29,25,31,28</sub> | 9.8<br><sub>0,6,4,10,4</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>2,6,4,6,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>0,4,3,2,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>0,2,0,2,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.4 | 1.1 | 16.4 |
| Sam Merrill (CLE) | 99% | 24.6<br><sub>25,24,20,29,23</sub> | 9.5<br><sub>12,5,3,20,14</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>3,1,1,5,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>2,0,2,3,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>2,1,1,6,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.2 | 0.7 | 13.8 |
| Meleek Thomas (CLE) | 100% | 22.1<br><sub>21,16,24,26,16</sub> | 10.3<br><sub>13,8,18,11,5</sub> |  | 2.5<br><sub>3,3,1,2,2</sub> |  | 1.7<br><sub>2,1,2,4,0</sub> |  | 1.6<br><sub>1,2,3,3,1</sub> |  | 1.0 | 0.2 | 1.0 | 14.4 |
| Tyrese Proctor (CLE) | 98% | 20.7<br><sub>21,16,17,19,21</sub> | 8.0<br><sub>4,2,10,2,2</sub> |  | 2.5<br><sub>2,3,0,1,1</sub> |  | 2.2<br><sub>2,1,1,3,2</sub> |  | 1.1<br><sub>0,0,1,0,0</sub> |  | 0.7 | 0.1 | 0.9 | 12.7 |
| Thomas Bryant (CLE) | 93% | 16.7<br><sub>8,16,12,16,16</sub> | 7.3<br><sub>0,5,2,4,7</sub> |  | 4.6<br><sub>2,8,4,7,6</sub> |  | 0.7<br><sub>0,1,0,0,0</sub> |  | 0.8<br><sub>0,1,0,0,1</sub> |  | 0.4 | 0.6 | 0.6 | 12.6 |
| Mario Hezonja (CLE) | 76% | 15.1<br><sub>12,10,11,15,-</sub> | 6.1<br><sub>4,0,3,7,-</sub> |  | 4.0<br><sub>5,3,2,4,-</sub> |  | 1.2<br><sub>0,0,1,2,-</sub> |  | 0.6<br><sub>0,0,1,1,-</sub> |  | 0.4 | 0.2 | 0.7 | 11.3 |
| Riley Minix (CLE) | 48% | 11.2<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.7 |
| Craig Porter Jr. (CLE) | 58% | 11.2<br><sub>-,-,-,8,3</sub> | 2.5<br><sub>-,-,-,0,0</sub> |  | 2.1<br><sub>-,-,-,2,1</sub> |  | 1.8<br><sub>-,-,-,0,1</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.3 | 0.6 | 6.3 |
| Ernest Udeh Jr. (CLE) | 35% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Zack Austin (CLE) | 52% | 6.3<br><sub>-,-,-,-,3</sub> | 3.2<br><sub>-,-,-,-,3</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,1</sub> |  | 0.2 | 0.1 | 0.3 | 4.0 |
| Khalifa Diop (CLE) | 43% | 6.1<br><sub>-,-,-,-,3</sub> | 0.3<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.7 | 2.2 |
| Franz Wagner (ORL) | 99% | 36.4<br><sub>32,38,30,37,37</sub> | 25.9<br><sub>16,20,23,31,26</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>8,9,4,6,12</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 6.7<br><sub>6,6,6,7,6</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>0,0,1,1,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.4 | 2.8 | 39.2 |
| Desmond Bane (ORL) | 99% | 34.7<br><sub>33,34,29,34,36</sub> | 19.3<br><sub>17,21,7,27,22</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>1,1,3,6,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 3.4<br><sub>5,5,5,2,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.2<br><sub>3,4,1,4,7</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.4 | 1.8 | 26.8 |
| Wendell Carter Jr. (ORL) | 99% | 32.4<br><sub>26,38,27,38,35</sub> | 11.7<br><sub>9,9,17,11,7</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 8.4<br><sub>6,13,7,10,9</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>3,2,4,2,2</sub> |  | 0.9<br><sub>1,1,2,0,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.8 | 1.4 | 22.2 |
| Anthony Black (ORL) | 99% | 31.2<br><sub>35,28,-,19,32</sub> | 13.9<br><sub>14,5,-,7,11</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>5,4,-,2,8</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>2,2,-,5,8</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>2,0,-,0,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.5 | 0.7 | 2.1 | 22.5 |
| Jalen Suggs (ORL) | 98% | 28.7<br><sub>22,33,28,33,23</sub> | 11.6<br><sub>9,4,11,11,4</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>4,3,8,8,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 4.7<br><sub>2,5,11,6,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>0,0,2,3,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.5 | 0.5 | 2.4 | 20.4 |
| Tristan da Silva (ORL) | 96% | 28.0<br><sub>27,33,27,29,31</sub> | 12.3<br><sub>18,16,22,9,23</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>3,3,4,4,8</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>0,1,2,2,1</sub> |  | 2.1<br><sub>4,4,6,3,7</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.7 | 0.3 | 0.9 | 17.8 |
| Kevin Porter Jr. (ORL) | 58% | 18.7<br><sub>-,-,-,-,13</sub> | 8.4<br><sub>-,-,-,-,0</sub> |  | 3.2<br><sub>-,-,-,-,5</sub> |  | 3.7<br><sub>-,-,-,-,3</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 1.1 | 0.3 | 1.3 | 15.3 |
| Goga Bitadze (ORL) | 96% | 17.1<br><sub>15,13,33,25,18</sub> | 5.2<br><sub>1,2,4,4,5</sub> | 6.5 · –<br><sub>o 44% · u 56%</sub> | 5.3<br><sub>4,8,11,9,1</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>1,1,1,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.0 | 0.7 | 11.6 |
| Nikola Vucevic (ORL) | 80% | 14.5<br><sub>17,-,26,19,15</sub> | 5.9<br><sub>5,-,15,3,6</sub> |  | 4.0<br><sub>3,-,9,5,1</sub> |  | 1.3<br><sub>3,-,2,1,0</sub> |  | 0.6<br><sub>1,-,1,1,0</sub> |  | 0.3 | 0.3 | 0.6 | 11.2 |
| Jevon Carter (ORL) | 72% | 9.8<br><sub>14,19,26,6,-</sub> | 3.7<br><sub>3,9,17,5,-</sub> |  | 1.0<br><sub>2,0,5,1,-</sub> |  | 0.9<br><sub>2,0,3,2,-</sub> |  | 0.5<br><sub>1,3,5,1,-</sub> |  | 0.4 | 0.1 | 0.3 | 5.6 |
| Jase Richardson (ORL) | 52% | 8.2<br><sub>6,1,4,-,-</sub> | 2.9<br><sub>2,0,0,-,-</sub> |  | 0.9<br><sub>1,0,0,-,-</sub> |  | 0.8<br><sub>1,0,0,-,-</sub> |  | 0.2<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.5 |
| Jamal Cain (ORL) | 58% | 7.7<br><sub>9,1,6,-,-</sub> | 2.9<br><sub>2,0,0,-,-</sub> |  | 1.4<br><sub>1,0,1,-,-</sub> |  | 0.3<br><sub>0,0,0,-,-</sub> |  | 0.2<br><sub>0,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.7 |

</details>


### WAS @ NYK
Out: Jordan Clarkson (NYK), Deandre Ayton (WAS), Justin Champagnie (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 105.7–115.4 | WAS 25% | 4.07 / 1.33 | NYK -9.5 | 220.5 | NYK -10.5 covers 47%; o217.5 57% |
| Expected (weighted by chance each plays) | 105.9–115.9 | WAS 23% | 4.27 / 1.31 | NYK -9.5 | 221.5 | NYK -10.5 covers 48%; o217.5 58% |
| if OG Anunoby plays | 105.6–116.6 | WAS 22% | 4.64 / 1.27 | NYK -10.5 | 221.5 | NYK -10.5 covers 51%; o217.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| OG Anunoby (NYK) | Questionable | 55% | 30.8 | 17.1 | 5.2 | 2.1 | 1.9 | 1.5 | 0.9 | 1.4 | 24.4 | full tables below |
| Jaden Akins (NYK) | Day-To-Day | 70% | 7.0 | 0.4 | 0.2 | 0.2 | 0.0 | 0.2 | 0.2 | 0.3 | 0.9 | small |

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Anthony Davis | 99% | 36.7<br><sub>33,37,-,38,37</sub> | 22.4<br><sub>22,33,-,20,19</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 11.5<br><sub>7,13,-,10,14</sub> | 9.5<br><sub>o 54% · u 46%</sub> | 3.0<br><sub>1,1,-,7,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.7<br><sub>2,1,-,0,0</sub> |  | 1.1 | 1.7 | 2.1 | 37.0 |
| AJ Dybantsa | 99% | 36.4<br><sub>33,41,36,33,35</sub> | 16.2<br><sub>16,20,16,17,25</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 7.7<br><sub>8,11,6,6,14</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 3.5<br><sub>6,7,3,4,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>0,2,2,2,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.5 | 2.0 | 27.4 |
| Kyshawn George | 99% | 34.6<br><sub>36,38,30,33,30</sub> | 16.3<br><sub>24,24,13,13,28</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>3,9,5,4,6</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>4,3,4,5,7</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>6,4,0,1,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 1.0 | 2.2 | 25.4 |
| Trae Young | 99% | 34.5<br><sub>28,35,31,31,30</sub> | 17.2<br><sub>11,17,19,26,12</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>4,0,3,2,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 8.7<br><sub>11,12,7,7,10</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>3,1,4,5,3</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.1 | 0.2 | 2.8 | 28.7 |
| Alex Sarr | 99% | 27.2<br><sub>26,24,29,21,29</sub> | 9.8<br><sub>10,7,9,9,4</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 6.2<br><sub>9,2,4,5,6</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>2,0,1,0,2</sub> |  | 1.1<br><sub>2,1,1,1,1</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 0.7 | 1.2 | 1.1 | 17.8 |
| Bilal Coulibaly | 99% | 24.0<br><sub>25,22,27,26,19</sub> | 7.5<br><sub>12,10,15,0,0</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>3,3,4,3,1</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>1,1,1,1,2</sub> |  | 0.8<br><sub>4,2,4,0,0</sub> |  | 0.8 | 0.8 | 1.0 | 12.4 |
| Tre Johnson | 98% | 18.2<br><sub>15,8,15,15,24</sub> | 7.1<br><sub>11,0,7,6,22</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>2,1,2,1,1</sub> |  | 0.9<br><sub>0,0,3,0,1</sub> |  | 1.1<br><sub>3,0,1,1,6</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.5 | 0.1 | 0.6 | 9.7 |
| Will Riley | 96% | 14.0<br><sub>9,5,17,16,21</sub> | 5.2<br><sub>4,5,6,2,7</sub> |  | 1.8<br><sub>3,0,2,2,2</sub> |  | 0.9<br><sub>1,0,0,0,2</sub> |  | 0.5<br><sub>0,1,0,0,1</sub> |  | 0.4 | 0.1 | 0.7 | 7.9 |
| Khris Middleton | 88% | 12.7<br><sub>20,18,9,16,3</sub> | 3.5<br><sub>6,0,0,6,0</sub> |  | 1.8<br><sub>2,5,0,1,1</sub> |  | 1.1<br><sub>2,0,1,0,1</sub> |  | 0.3<br><sub>2,0,0,2,0</sub> |  | 0.3 | 0.1 | 0.7 | 6.4 |
| Bub Carrington | 58% | 11.0<br><sub>3,7,14,-,-</sub> | 3.4<br><sub>0,0,0,-,-</sub> |  | 1.2<br><sub>0,2,2,-,-</sub> |  | 1.3<br><sub>0,0,2,-,-</sub> |  | 0.4<br><sub>0,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.6 | 5.9 |
| Anthony Gill | 48% | 7.4<br><sub>3,-,4,-,-</sub> | 2.5<br><sub>0,-,0,-,-</sub> |  | 1.3<br><sub>2,-,0,-,-</sub> |  | 0.5<br><sub>1,-,0,-,-</sub> |  | 0.1<br><sub>0,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.2 |
| Tre Mann | 64% | 6.3<br><sub>3,1,9,-,2</sub> | 2.4<br><sub>0,0,2,-,0</sub> |  | 0.8<br><sub>0,0,2,-,0</sub> |  | 0.6<br><sub>0,1,0,-,0</sub> |  | 0.2<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.9 |

</details>

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 33.8<br><sub>36,40,31,35,38</sub> | 28.6<br><sub>19,27,20,27,13</sub> | 26.5 · –<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>3,3,2,4,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 6.6<br><sub>5,8,3,6,9</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>2,2,1,1,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.1 | 2.2 | 38.4 |
| Karl-Anthony Towns | 99% | 31.7<br><sub>33,34,33,32,-</sub> | 23.3<br><sub>12,19,27,23,-</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 13.5<br><sub>10,10,11,13,-</sub> | 12.5<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>7,4,4,7,-</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>1,1,2,2,-</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.9 | 2.7 | 41.5 |
| Josh Hart | 99% | 31.1<br><sub>36,32,-,-,35</sub> | 9.9<br><sub>15,6,-,-,17</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 7.4<br><sub>7,9,-,-,5</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>11,8,-,-,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>1,1,-,-,5</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.5 | 0.3 | 1.5 | 22.4 |
| Mikal Bridges | 99% | 30.2<br><sub>37,34,29,37,35</sub> | 12.8<br><sub>19,16,6,22,16</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>8,6,2,4,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>2,2,5,7,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>1,2,0,2,4</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.5 | 1.1 | 19.6 |
| Landry Shamet | 99% | 28.1<br><sub>30,38,28,28,28</sub> | 11.3<br><sub>11,13,9,7,11</sub> |  | 2.2<br><sub>2,7,0,5,3</sub> |  | 1.9<br><sub>0,3,0,5,3</sub> |  | 1.9<br><sub>3,1,2,2,2</sub> |  | 0.7 | 0.2 | 0.8 | 15.5 |
| Miles McBride | 88% | 18.1<br><sub>-,-,18,16,20</sub> | 7.4<br><sub>-,-,13,3,8</sub> |  | 1.6<br><sub>-,-,3,2,4</sub> |  | 1.6<br><sub>-,-,1,0,2</sub> |  | 1.3<br><sub>-,-,3,1,2</sub> |  | 0.7 | 0.2 | 0.4 | 10.6 |
| Mohamed Diawara | 80% | 14.3<br><sub>4,3,4,18,18</sub> | 5.5<br><sub>3,0,0,7,12</sub> |  | 2.4<br><sub>1,1,0,3,3</sub> |  | 1.5<br><sub>1,1,0,2,1</sub> |  | 0.7<br><sub>1,0,0,1,4</sub> |  | 0.3 | 0.2 | 0.6 | 9.3 |
| James Wiseman | 76% | 14.1<br><sub>6,14,15,13,19</sub> | 5.7<br><sub>6,11,5,2,6</sub> |  | 4.9<br><sub>7,1,9,3,3</sub> |  | 0.7<br><sub>0,0,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.8 | 0.9 | 11.3 |
| Jose Alvarado | 91% | 13.8<br><sub>19,15,15,12,10</sub> | 5.7<br><sub>21,7,3,7,0</sub> |  | 1.6<br><sub>1,2,2,2,1</sub> |  | 2.5<br><sub>3,2,3,1,2</sub> |  | 0.7<br><sub>5,1,1,1,0</sub> |  | 0.7 | 0.1 | 0.7 | 9.8 |
| Andre Drummond | 99% | 12.2<br><sub>9,-,-,-,-</sub> | 3.8<br><sub>3,-,-,-,-</sub> |  | 6.0<br><sub>2,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>1,-,-,-,-</sub> |  | 0.4 | 0.5 | 0.7 | 10.6 |
| Pacome Dadiet | 64% | 11.0<br><sub>14,21,19,5,-</sub> | 4.9<br><sub>7,4,8,0,-</sub> |  | 1.6<br><sub>1,3,1,1,-</sub> |  | 0.8<br><sub>2,1,3,0,-</sub> |  | 0.5<br><sub>1,0,2,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 7.3 |
| Tyler Kolek | 76% | 10.0<br><sub>7,8,9,10,-</sub> | 3.5<br><sub>0,2,2,2,-</sub> |  | 1.3<br><sub>1,0,1,0,-</sub> |  | 2.6<br><sub>2,0,3,3,-</sub> |  | 0.3<br><sub>0,0,0,0,-</sub> |  | 0.4 | 0.1 | 0.6 | 7.5 |
| Dalton Knecht | 38% | 7.0<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.2 | 4.7 |
| Tyler Nickel | 52% | 6.1<br><sub>9,1,-,-,-</sub> | 2.3<br><sub>5,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>1,0,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 2.9 |

</details>

<details><summary>if OG Anunoby plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson (NYK) | 99% | 31.2<br><sub>36,40,31,35,38</sub> | 24.5<br><sub>19,27,20,27,13</sub> | 26.5 · –<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>3,3,2,4,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 6.9<br><sub>5,8,3,6,9</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>2,2,1,1,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.1 | 2.2 | 34.3 |
| OG Anunoby (NYK) | 100% | 30.8<br><sub>-,-,32,35,37</sub> | 17.1<br><sub>-,-,10,17,20</sub> | 16.5 · – | 5.2<br><sub>-,-,5,1,12</sub> | 5.5 | 2.1<br><sub>-,-,1,1,7</sub> |  | 1.9<br><sub>-,-,0,1,3</sub> | 1.5 | 1.5 | 0.9 | 1.4 | 24.4 |
| Karl-Anthony Towns (NYK) | 99% | 28.8<br><sub>33,34,33,32,-</sub> | 20.8<br><sub>12,19,27,23,-</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 12.3<br><sub>10,10,11,13,-</sub> | 12.5<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>7,4,4,7,-</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>1,1,2,2,-</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.8 | 2.4 | 37.8 |
| Josh Hart (NYK) | 99% | 27.9<br><sub>36,32,-,-,35</sub> | 9.3<br><sub>15,6,-,-,17</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 6.7<br><sub>7,9,-,-,5</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>11,8,-,-,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>1,1,-,-,5</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.4 | 0.3 | 1.3 | 20.6 |
| Mikal Bridges (NYK) | 99% | 27.5<br><sub>37,34,29,37,35</sub> | 11.8<br><sub>19,16,6,22,16</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>8,6,2,4,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 3.0<br><sub>2,2,5,7,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.2<br><sub>1,2,0,2,4</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.5 | 0.9 | 18.1 |
| Landry Shamet (NYK) | 99% | 25.0<br><sub>30,38,28,28,28</sub> | 10.2<br><sub>11,13,9,7,11</sub> |  | 2.1<br><sub>2,7,0,5,3</sub> |  | 1.9<br><sub>0,3,0,5,3</sub> |  | 1.7<br><sub>3,1,2,2,2</sub> |  | 0.7 | 0.1 | 0.7 | 14.2 |
| Miles McBride (NYK) | 88% | 16.1<br><sub>-,-,18,16,20</sub> | 6.9<br><sub>-,-,13,3,8</sub> |  | 1.5<br><sub>-,-,3,2,4</sub> |  | 1.5<br><sub>-,-,1,0,2</sub> |  | 1.2<br><sub>-,-,3,1,2</sub> |  | 0.6 | 0.1 | 0.4 | 9.9 |
| Jose Alvarado (NYK) | 91% | 12.5<br><sub>19,15,15,12,10</sub> | 5.3<br><sub>21,7,3,7,0</sub> |  | 1.6<br><sub>1,2,2,2,1</sub> |  | 2.5<br><sub>3,2,3,1,2</sub> |  | 0.7<br><sub>5,1,1,1,0</sub> |  | 0.6 | 0.1 | 0.7 | 9.4 |
| James Wiseman (NYK) | 76% | 12.1<br><sub>6,14,15,13,19</sub> | 4.9<br><sub>6,11,5,2,6</sub> |  | 4.3<br><sub>7,1,9,3,3</sub> |  | 0.6<br><sub>0,0,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.7 | 0.8 | 9.8 |
| Mohamed Diawara (NYK) | 80% | 11.0<br><sub>4,3,4,18,18</sub> | 4.4<br><sub>3,0,0,7,12</sub> |  | 2.0<br><sub>1,1,0,3,3</sub> |  | 1.3<br><sub>1,1,0,2,1</sub> |  | 0.5<br><sub>1,0,0,1,4</sub> |  | 0.3 | 0.2 | 0.4 | 7.7 |
| Andre Drummond (NYK) | 99% | 9.1<br><sub>9,-,-,-,-</sub> | 2.9<br><sub>3,-,-,-,-</sub> |  | 4.5<br><sub>2,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>1,-,-,-,-</sub> |  | 0.3 | 0.4 | 0.6 | 8.0 |
| Tyler Kolek (NYK) | 76% | 8.2<br><sub>7,8,9,10,-</sub> | 3.1<br><sub>0,2,2,2,-</sub> |  | 1.1<br><sub>1,0,1,0,-</sub> |  | 2.5<br><sub>2,0,3,3,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.7 |
| Pacome Dadiet (NYK) | 64% | 7.6<br><sub>14,21,19,5,-</sub> | 3.5<br><sub>7,4,8,0,-</sub> |  | 1.2<br><sub>1,3,1,1,-</sub> |  | 0.7<br><sub>2,1,3,0,-</sub> |  | 0.3<br><sub>1,0,2,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.3 |
| Dalton Knecht (NYK) | 38% | 6.3<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.5 |
| Tyler Nickel (NYK) | 52% | 5.8<br><sub>9,1,-,-,-</sub> | 2.5<br><sub>5,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>1,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.1 |
| Anthony Davis (WAS) | 99% | 36.6<br><sub>33,37,-,38,37</sub> | 22.5<br><sub>22,33,-,20,19</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 11.5<br><sub>7,13,-,10,14</sub> | 9.5<br><sub>o 54% · u 46%</sub> | 3.0<br><sub>1,1,-,7,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.7<br><sub>2,1,-,0,0</sub> |  | 1.1 | 1.7 | 2.1 | 37.0 |
| AJ Dybantsa (WAS) | 99% | 36.3<br><sub>33,41,36,33,35</sub> | 16.1<br><sub>16,20,16,17,25</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 7.7<br><sub>8,11,6,6,14</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 3.4<br><sub>6,7,3,4,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>0,2,2,2,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.5 | 1.9 | 27.3 |
| Kyshawn George (WAS) | 99% | 34.7<br><sub>36,38,30,33,30</sub> | 16.2<br><sub>24,24,13,13,28</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>3,9,5,4,6</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>4,3,4,5,7</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>6,4,0,1,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 1.0 | 2.2 | 25.4 |
| Trae Young (WAS) | 99% | 34.4<br><sub>28,35,31,31,30</sub> | 17.1<br><sub>11,17,19,26,12</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>4,0,3,2,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 8.7<br><sub>11,12,7,7,10</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>3,1,4,5,3</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.1 | 0.2 | 2.8 | 28.6 |
| Alex Sarr (WAS) | 99% | 27.1<br><sub>26,24,29,21,29</sub> | 9.8<br><sub>10,7,9,9,4</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 6.2<br><sub>9,2,4,5,6</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>2,0,1,0,2</sub> |  | 1.1<br><sub>2,1,1,1,1</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 0.7 | 1.2 | 1.1 | 17.8 |
| Bilal Coulibaly (WAS) | 99% | 24.0<br><sub>25,22,27,26,19</sub> | 7.5<br><sub>12,10,15,0,0</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>3,3,4,3,1</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>1,1,1,1,2</sub> |  | 0.8<br><sub>4,2,4,0,0</sub> |  | 0.8 | 0.7 | 1.0 | 12.4 |
| Tre Johnson (WAS) | 98% | 18.3<br><sub>15,8,15,15,24</sub> | 7.1<br><sub>11,0,7,6,22</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>2,1,2,1,1</sub> |  | 0.9<br><sub>0,0,3,0,1</sub> |  | 1.1<br><sub>3,0,1,1,6</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.5 | 0.1 | 0.7 | 9.7 |
| Will Riley (WAS) | 96% | 14.0<br><sub>9,5,17,16,21</sub> | 5.2<br><sub>4,5,6,2,7</sub> |  | 1.8<br><sub>3,0,2,2,2</sub> |  | 0.9<br><sub>1,0,0,0,2</sub> |  | 0.5<br><sub>0,1,0,0,1</sub> |  | 0.4 | 0.1 | 0.7 | 7.9 |
| Khris Middleton (WAS) | 88% | 12.7<br><sub>20,18,9,16,3</sub> | 3.6<br><sub>6,0,0,6,0</sub> |  | 1.8<br><sub>2,5,0,1,1</sub> |  | 1.1<br><sub>2,0,1,0,1</sub> |  | 0.3<br><sub>2,0,0,2,0</sub> |  | 0.3 | 0.1 | 0.7 | 6.5 |
| Bub Carrington (WAS) | 58% | 11.1<br><sub>3,7,14,-,-</sub> | 3.5<br><sub>0,0,0,-,-</sub> |  | 1.2<br><sub>0,2,2,-,-</sub> |  | 1.3<br><sub>0,0,2,-,-</sub> |  | 0.4<br><sub>0,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.6 | 6.0 |
| Anthony Gill (WAS) | 48% | 7.4<br><sub>3,-,4,-,-</sub> | 2.4<br><sub>0,-,0,-,-</sub> |  | 1.3<br><sub>2,-,0,-,-</sub> |  | 0.5<br><sub>1,-,0,-,-</sub> |  | 0.1<br><sub>0,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.2 |
| Tre Mann (WAS) | 64% | 6.3<br><sub>3,1,9,-,2</sub> | 2.5<br><sub>0,0,2,-,0</sub> |  | 0.8<br><sub>0,0,2,-,0</sub> |  | 0.6<br><sub>0,1,0,-,0</sub> |  | 0.2<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.9 |

</details>


### LAC @ MIN
Out: LaMelo Ball (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Bradley Beal (LAC), Yanic Konan Niederhauser (LAC)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.5–114.8 | LAC 35% | 2.84 / 1.54 | MIN -5.5 | 224.5 | MIN -8.5 covers 42%; o217.5 64% |
| Expected (weighted by chance each plays) | 109.7–116.0 | LAC 33% | 3.03 / 1.49 | MIN -6.5 | 225.5 | MIN -8.5 covers 45%; o217.5 67% |
| if Jaden McDaniels plays | 109.8–116.9 | LAC 31% | 3.25 / 1.44 | MIN -7.5 | 226.5 | MIN -8.5 covers 47%; o217.5 69% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels (MIN) | Questionable | 55% | 35.1 | 18.4 | 6.4 | 3.9 | 1.6 | 1.3 | 0.8 | 2.3 | 28.7 | full tables below |

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 98% | 30.4<br><sub>26,32,30,34,-</sub> | 17.2<br><sub>18,15,8,18,-</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>5,5,7,6,-</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>4,3,4,9,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>2,0,0,4,-</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.7 | 2.6 | 25.9 |
| Darius Garland | 99% | 30.3<br><sub>29,32,34,33,20</sub> | 18.2<br><sub>12,19,10,28,8</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>3,3,1,2,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 5.9<br><sub>4,9,8,7,8</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>2,3,1,5,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.3 | 3.0 | 26.9 |
| Rui Hachimura | 99% | 30.1<br><sub>37,38,33,32,-</sub> | 13.5<br><sub>14,14,19,17,-</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>12,7,7,2,-</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>5,4,2,1,-</sub> |  | 1.7<br><sub>1,4,3,3,-</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.4 | 1.3 | 19.9 |
| Derrick Jones Jr. | 99% | 26.8<br><sub>23,29,26,28,33</sub> | 9.9<br><sub>4,12,16,11,27</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>2,3,7,3,7</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.1<br><sub>1,0,2,0,0</sub> |  | 1.1<br><sub>0,1,1,0,4</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.0 | 0.9 | 1.0 | 15.1 |
| Brook Lopez | 99% | 24.4<br><sub>18,28,28,15,29</sub> | 12.1<br><sub>6,17,14,6,26</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>3,6,6,4,11</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>1,1,3,2,2</sub> |  | 1.4<br><sub>1,2,1,2,4</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.6 | 1.1 | 1.1 | 18.6 |
| Max Strus | 99% | 24.2<br><sub>21,23,25,30,28</sub> | 7.3<br><sub>0,9,12,3,3</sub> | 8.5 · –<br><sub>o 43% · u 57%</sub> | 4.0<br><sub>6,6,3,5,5</sub> |  | 2.4<br><sub>0,3,4,4,3</sub> |  | 1.2<br><sub>0,3,4,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.7 | 0.2 | 1.1 | 13.7 |
| Kris Dunn | 99% | 23.1<br><sub>22,22,21,24,28</sub> | 5.9<br><sub>12,2,9,2,5</sub> | 5.5 · –<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>6,7,2,7,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.0<br><sub>4,4,3,1,4</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.5<br><sub>0,0,1,0,0</sub> | 0.5<br><sub>o 47% · u 53%</sub> | 1.6 | 0.3 | 1.1 | 12.4 |
| Keaton Wagler | 99% | 19.9<br><sub>21,14,19,15,29</sub> | 9.8<br><sub>12,5,4,9,29</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>2,4,2,2,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>0,0,4,1,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0<br><sub>0,0,0,1,4</sub> |  | 0.6 | 0.2 | 1.6 | 14.9 |
| Kobe Sanders | 84% | 15.4<br><sub>5,3,6,-,30</sub> | 5.1<br><sub>0,0,0,-,7</sub> |  | 1.9<br><sub>0,0,2,-,5</sub> |  | 1.3<br><sub>0,0,0,-,2</sub> |  | 0.6<br><sub>0,0,0,-,1</sub> |  | 0.6 | 0.2 | 0.8 | 8.2 |
| Isaiah Jackson | 99% | 14.4<br><sub>7,10,17,17,14</sub> | 6.4<br><sub>4,9,11,10,11</sub> |  | 4.2<br><sub>1,5,4,6,5</sub> |  | 1.1<br><sub>0,1,2,0,2</sub> |  | 0.1<br><sub>0,0,1,0,0</sub> |  | 0.7 | 0.9 | 0.9 | 11.8 |
| Gradey Dick | 58% | 12.0<br><sub>5,-,-,-,11</sub> | 4.5<br><sub>2,-,-,-,2</sub> |  | 1.9<br><sub>2,-,-,-,2</sub> |  | 0.6<br><sub>0,-,-,-,1</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.6 | 7.0 |
| Baba Miller | 71% | 11.3<br><sub>5,-,-,12,18</sub> | 5.0<br><sub>9,-,-,0,4</sub> |  | 1.9<br><sub>1,-,-,2,6</sub> |  | 1.2<br><sub>1,-,-,1,2</sub> |  | 0.2<br><sub>0,-,-,0,1</sub> |  | 0.5 | 0.3 | 0.7 | 8.1 |
| Jalen Pickett | 36% | 6.2<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |
| Blake Wesley | 52% | 5.9<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 3.8 |

</details>

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 36.4<br><sub>35,37,38,37,29</sub> | 22.3<br><sub>16,27,34,6,10</sub> | 19.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>3,4,6,4,2</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>4,8,6,0,2</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>4,4,4,0,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4 | 0.4 | 2.7 | 32.2 |
| Jonathan Kuminga | 96% | 35.7<br><sub>32,40,32,35,34</sub> | 18.4<br><sub>7,19,14,20,16</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>5,6,5,7,9</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>1,1,3,4,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>0,1,2,2,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.6 | 2.6 | 28.6 |
| Terrence Shannon Jr. | 99% | 32.9<br><sub>20,30,30,29,30</sub> | 19.5<br><sub>8,14,12,17,21</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>2,6,4,1,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>3,4,4,2,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>0,0,1,3,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.1 | 2.1 | 27.5 |
| Rudy Gobert | 76% | 32.5<br><sub>32,35,26,29,-</sub> | 11.9<br><sub>9,13,15,13,-</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 12.1<br><sub>7,5,11,12,-</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>0,6,2,3,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.9 | 1.3 | 1.5 | 26.5 |
| Joan Beringer | 99% | 30.4<br><sub>16,13,22,18,40</sub> | 10.7<br><sub>4,2,4,8,21</sub> | 5.5 · –<br><sub>o 55% · u 45%</sub> | 10.2<br><sub>5,4,6,7,12</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>1,0,2,0,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 2.4 | 1.2 | 22.1 |
| Bones Hyland | 99% | 28.3<br><sub>17,28,24,22,25</sub> | 19.2<br><sub>9,16,15,16,32</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>1,4,4,5,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 5.4<br><sub>2,4,4,8,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>1,4,3,3,8</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.4 | 2.2 | 27.6 |
| Trey Lyles | 99% | 27.3<br><sub>23,23,21,24,20</sub> | 9.2<br><sub>9,5,9,11,5</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>10,3,6,9,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>1,2,2,3,0</sub> |  | 1.3<br><sub>3,1,1,3,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.4 | 0.9 | 17.3 |
| Zyon Pullin | 71% | 18.3<br><sub>-,5,19,13,16</sub> | 6.9<br><sub>-,0,7,5,8</sub> |  | 2.4<br><sub>-,0,4,1,2</sub> |  | 2.6<br><sub>-,0,3,2,3</sub> |  | 0.3<br><sub>-,0,0,1,0</sub> |  | 0.6 | 0.1 | 1.0 | 12.0 |
| Cody Williams | 58% | 12.2<br><sub>-,-,-,4,9</sub> | 0.2<br><sub>-,-,-,0,0</sub> |  | 1.6<br><sub>-,-,-,0,2</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.3 | 0.5 | 2.3 |
| Isaiah Evans | 26% | 9.3<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.2 |
| Rocco Zikarsky | 35% | 8.3<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.8 | 0.5 | 6.0 |
| Johni Broome | 25% | 8.2<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.3 | 5.0 |

</details>

<details><summary>if Jaden McDaniels plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram (LAC) | 98% | 30.4<br><sub>26,32,30,34,-</sub> | 17.2<br><sub>18,15,8,18,-</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>5,5,7,6,-</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>4,3,4,9,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>2,0,0,4,-</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.7 | 2.6 | 25.9 |
| Darius Garland (LAC) | 99% | 30.3<br><sub>29,32,34,33,20</sub> | 18.3<br><sub>12,19,10,28,8</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>3,3,1,2,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 5.9<br><sub>4,9,8,7,8</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>2,3,1,5,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.3 | 3.0 | 26.9 |
| Rui Hachimura (LAC) | 99% | 30.1<br><sub>37,38,33,32,-</sub> | 13.5<br><sub>14,14,19,17,-</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>12,7,7,2,-</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>5,4,2,1,-</sub> |  | 1.7<br><sub>1,4,3,3,-</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.4 | 1.3 | 19.9 |
| Derrick Jones Jr. (LAC) | 99% | 26.8<br><sub>23,29,26,28,33</sub> | 9.9<br><sub>4,12,16,11,27</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>2,3,7,3,7</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.1<br><sub>1,0,2,0,0</sub> |  | 1.1<br><sub>0,1,1,0,4</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.0 | 0.9 | 1.0 | 15.1 |
| Brook Lopez (LAC) | 99% | 24.4<br><sub>18,28,28,15,29</sub> | 12.2<br><sub>6,17,14,6,26</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>3,6,6,4,11</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>1,1,3,2,2</sub> |  | 1.4<br><sub>1,2,1,2,4</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.6 | 1.1 | 1.1 | 18.7 |
| Max Strus (LAC) | 99% | 24.2<br><sub>21,23,25,30,28</sub> | 7.4<br><sub>0,9,12,3,3</sub> | 8.5 · –<br><sub>o 43% · u 57%</sub> | 4.0<br><sub>6,6,3,5,5</sub> |  | 2.4<br><sub>0,3,4,4,3</sub> |  | 1.2<br><sub>0,3,4,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.7 | 0.2 | 1.1 | 13.7 |
| Kris Dunn (LAC) | 99% | 23.0<br><sub>22,22,21,24,28</sub> | 5.8<br><sub>12,2,9,2,5</sub> | 5.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>6,7,2,7,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.0<br><sub>4,4,3,1,4</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.5<br><sub>0,0,1,0,0</sub> | 0.5<br><sub>o 47% · u 53%</sub> | 1.6 | 0.3 | 1.1 | 12.4 |
| Keaton Wagler (LAC) | 99% | 20.0<br><sub>21,14,19,15,29</sub> | 9.9<br><sub>12,5,4,9,29</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>2,4,2,2,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>0,0,4,1,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0<br><sub>0,0,0,1,4</sub> |  | 0.6 | 0.2 | 1.6 | 14.9 |
| Kobe Sanders (LAC) | 84% | 15.3<br><sub>5,3,6,-,30</sub> | 5.1<br><sub>0,0,0,-,7</sub> |  | 1.9<br><sub>0,0,2,-,5</sub> |  | 1.3<br><sub>0,0,0,-,2</sub> |  | 0.6<br><sub>0,0,0,-,1</sub> |  | 0.6 | 0.2 | 0.8 | 8.2 |
| Isaiah Jackson (LAC) | 99% | 14.4<br><sub>7,10,17,17,14</sub> | 6.4<br><sub>4,9,11,10,11</sub> |  | 4.2<br><sub>1,5,4,6,5</sub> |  | 1.1<br><sub>0,1,2,0,2</sub> |  | 0.1<br><sub>0,0,1,0,0</sub> |  | 0.7 | 0.9 | 0.9 | 11.8 |
| Gradey Dick (LAC) | 58% | 11.9<br><sub>5,-,-,-,11</sub> | 4.5<br><sub>2,-,-,-,2</sub> |  | 1.9<br><sub>2,-,-,-,2</sub> |  | 0.6<br><sub>0,-,-,-,1</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.6 | 7.0 |
| Baba Miller (LAC) | 71% | 11.2<br><sub>5,-,-,12,18</sub> | 4.9<br><sub>9,-,-,0,4</sub> |  | 1.9<br><sub>1,-,-,2,6</sub> |  | 1.2<br><sub>1,-,-,1,2</sub> |  | 0.2<br><sub>0,-,-,0,1</sub> |  | 0.4 | 0.3 | 0.7 | 8.0 |
| Jalen Pickett (LAC) | 36% | 6.3<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.0 |
| Blake Wesley (LAC) | 52% | 6.1<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 3.9 |
| Ayo Dosunmu (MIN) | 99% | 35.2<br><sub>35,37,38,37,29</sub> | 20.1<br><sub>16,27,34,6,10</sub> | 19.5 · –<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>3,4,6,4,2</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>4,8,6,0,2</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>4,4,4,0,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.4 | 2.3 | 29.2 |
| Jaden McDaniels (MIN) | 100% | 35.1<br><sub>37,29,29,30,37</sub> | 18.4<br><sub>32,13,6,17,11</sub> | 18.5 · – | 6.4<br><sub>10,8,3,7,12</sub> | 6.5 | 3.9<br><sub>5,2,2,2,7</sub> | 3.5 | 1.6<br><sub>4,1,0,3,1</sub> | 1.5 | 1.3 | 0.8 | 2.3 | 28.7 |
| Jonathan Kuminga (MIN) | 96% | 33.7<br><sub>32,40,32,35,34</sub> | 16.4<br><sub>7,19,14,20,16</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>5,6,5,7,9</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>1,1,3,4,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>0,1,2,2,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.6 | 2.2 | 25.7 |
| Rudy Gobert (MIN) | 76% | 30.9<br><sub>32,35,26,29,-</sub> | 10.6<br><sub>9,13,15,13,-</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 11.1<br><sub>7,5,11,12,-</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>0,6,2,3,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.8 | 1.2 | 1.4 | 23.9 |
| Terrence Shannon Jr. (MIN) | 99% | 30.0<br><sub>20,30,30,29,30</sub> | 16.8<br><sub>8,14,12,17,21</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>2,6,4,1,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.5<br><sub>3,4,4,2,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>0,0,1,3,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.1 | 1.7 | 23.8 |
| Joan Beringer (MIN) | 99% | 24.3<br><sub>16,13,22,18,40</sub> | 8.7<br><sub>4,2,4,8,21</sub> | 5.5 · –<br><sub>o 55% · u 45%</sub> | 8.1<br><sub>5,4,6,7,12</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 1.0<br><sub>1,0,2,0,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.9 | 0.9 | 17.8 |
| Bones Hyland (MIN) | 99% | 23.8<br><sub>17,28,24,22,25</sub> | 15.6<br><sub>9,16,15,16,32</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>1,4,4,5,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>2,4,4,8,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>1,4,3,3,8</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.3 | 1.8 | 22.6 |
| Trey Lyles (MIN) | 99% | 21.5<br><sub>23,23,21,24,20</sub> | 7.0<br><sub>9,5,9,11,5</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>10,3,6,9,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>1,2,2,3,0</sub> |  | 1.0<br><sub>3,1,1,3,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.6 | 0.3 | 0.7 | 13.3 |
| Zyon Pullin (MIN) | 71% | 14.9<br><sub>-,5,19,13,16</sub> | 5.7<br><sub>-,0,7,5,8</sub> |  | 1.9<br><sub>-,0,4,1,2</sub> |  | 2.2<br><sub>-,0,3,2,3</sub> |  | 0.2<br><sub>-,0,0,1,0</sub> |  | 0.5 | 0.1 | 0.9 | 9.8 |
| Cody Williams (MIN) | 58% | 7.8<br><sub>-,-,-,4,9</sub> | 0.1<br><sub>-,-,-,0,0</sub> |  | 1.1<br><sub>-,-,-,0,2</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.2 | 0.3 | 1.4 |
| Rocco Zikarsky (MIN) | 35% | 6.7<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.6 | 0.4 | 4.9 |
| Isaiah Evans (MIN) | 26% | 6.2<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.3 |
| Johni Broome (MIN) | 25% | 5.9<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.0 |

</details>


### LAL @ OKC
Out: Chet Holmgren (OKC), Nikola Topic (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Jaylin Williams (OKC)

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 99% | 36.7<br><sub>33,39,36,37,38</sub> | 30.3<br><sub>28,31,38,26,45</sub> | 31.5 · –<br><sub>o 48% · u 52%</sub> | 6.9<br><sub>4,6,7,1,12</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 7.7<br><sub>8,8,6,9,11</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>3,1,6,2,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.7 | 0.5 | 4.7 | 44.8 |
| Austin Reaves | 99% | 35.4<br><sub>-,36,37,40,38</sub> | 19.9<br><sub>-,21,27,18,19</sub> | 21.5 · –<br><sub>o 45% · u 55%</sub> | 4.0<br><sub>-,8,8,0,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.5<br><sub>-,1,6,4,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>-,5,3,3,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.4 | 3.1 | 28.4 |
| Walker Kessler | 99% | 30.5<br><sub>36,35,35,32,32</sub> | 11.1<br><sub>10,10,11,10,11</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 10.6<br><sub>12,13,16,12,10</sub> | 11.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>0,4,2,1,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.7 | 1.6 | 23.3 |
| Quentin Grimes | 99% | 26.2<br><sub>30,26,24,22,32</sub> | 10.2<br><sub>9,9,7,6,14</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 2.8<br><sub>3,0,1,1,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>8,1,0,4,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>1,2,1,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.3 | 1.5 | 15.4 |
| Jake LaRavia | 99% | 22.8<br><sub>37,34,26,25,19</sub> | 6.3<br><sub>15,10,5,5,2</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>10,3,6,7,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>1,0,2,2,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7<br><sub>1,2,1,1,0</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.5 | 1.0 | 11.9 |
| Ziaire Williams | 99% | 18.6<br><sub>19,16,20,17,25</sub> | 6.6<br><sub>9,0,5,7,20</sub> |  | 2.4<br><sub>4,2,4,5,4</sub> |  | 1.0<br><sub>0,3,0,0,1</sub> |  | 0.9<br><sub>2,0,1,1,5</sub> |  | 0.8 | 0.2 | 0.8 | 10.0 |
| Sandro Mamukelashvili | 99% | 18.0<br><sub>13,13,16,28,17</sub> | 7.3<br><sub>2,3,1,17,7</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>4,4,2,6,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>2,0,2,2,1</sub> |  | 0.9<br><sub>0,1,0,5,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.6 | 0.4 | 0.8 | 12.4 |
| Matisse Thybulle | 99% | 17.1<br><sub>27,21,23,22,11</sub> | 5.0<br><sub>14,0,3,14,2</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>4,2,2,4,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.7<br><sub>0,2,0,0,0</sub> |  | 0.8<br><sub>2,0,1,2,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.4 | 0.6 | 0.7 | 7.5 |
| Collin Sexton | 99% | 14.0<br><sub>23,15,15,10,12</sub> | 7.5<br><sub>12,12,6,2,9</sub> |  | 1.5<br><sub>2,4,2,2,3</sub> |  | 1.5<br><sub>4,0,1,0,2</sub> |  | 0.7<br><sub>2,1,0,0,0</sub> |  | 0.5 | 0.1 | 1.2 | 10.4 |
| Jarred Vanderbilt | 96% | 9.0<br><sub>12,6,9,8,9</sub> | 2.0<br><sub>1,0,0,0,0</sub> |  | 2.6<br><sub>2,1,1,3,3</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 5.2 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| AK Okereke | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Kevon Looney | 23% | 7.2<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.4 |
| Carson Cooper | 38% | 6.5<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 4.3 |
| Jaden Hardy | 26% | 6.1<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.4 | 4.7 |
| Adou Thiero | 52% | 6.0<br><sub>-,-,-,-,6</sub> | 2.1<br><sub>-,-,-,-,0</sub> |  | 1.5<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 4.0 |
| Bronny James | 47% | 5.4<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 2.7 |
| Chris Manon | 52% | 5.4<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 2.9 |

</details>

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 36.2<br><sub>38,37,35,36,36</sub> | 31.5<br><sub>38,32,31,31,33</sub> | 31.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>5,3,1,6,7</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 7.0<br><sub>7,5,8,6,8</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>4,1,4,2,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.3 | 0.8 | 3.0 | 42.7 |
| Ajay Mitchell | 99% | 31.4<br><sub>35,31,33,35,31</sub> | 17.4<br><sub>12,25,24,16,13</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>4,3,4,6,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.6<br><sub>3,3,6,7,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.3<br><sub>2,2,2,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.4 | 0.3 | 2.1 | 25.7 |
| Isaiah Hartenstein | 99% | 28.3<br><sub>30,31,32,33,26</sub> | 9.1<br><sub>18,8,2,6,2</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 11.0<br><sub>9,16,12,13,11</sub> | 10.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>3,6,4,1,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 0.7 | 1.7 | 24.0 |
| Jared McCain | 99% | 27.9<br><sub>36,28,31,25,27</sub> | 14.2<br><sub>13,9,9,20,12</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>5,1,4,3,0</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>0,1,1,1,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>1,1,1,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.2 | 1.4 | 18.8 |
| Aday Mara | 52% | 22.6<br><sub>-,-,-,-,21</sub> | 10.2<br><sub>-,-,-,-,12</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 7.4<br><sub>-,-,-,-,8</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>-,-,-,-,2</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.4 | 1.4 | 1.5 | 19.5 |
| Alex Caruso | 86% | 22.0<br><sub>-,26,24,25,27</sub> | 9.4<br><sub>-,11,13,16,19</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>-,2,3,3,4</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.6<br><sub>-,2,4,0,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>-,3,3,3,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.3 | 0.5 | 1.1 | 15.1 |
| Kenrich Williams | 99% | 21.9<br><sub>26,25,22,21,23</sub> | 9.1<br><sub>20,13,8,9,10</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>9,5,4,6,1</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>2,1,1,0,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>4,3,2,1,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.2 | 0.7 | 14.9 |
| Bennett Stirtz | 99% | 20.1<br><sub>19,24,17,27,20</sub> | 7.9<br><sub>5,6,6,9,6</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>9,1,1,2,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.6<br><sub>3,2,0,3,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.3<br><sub>1,1,2,3,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.2 | 0.7 | 11.4 |
| Micah Peavy | 97% | 17.0<br><sub>24,25,24,15,17</sub> | 4.1<br><sub>7,2,6,0,0</sub> |  | 3.4<br><sub>3,7,9,1,5</sub> |  | 0.8<br><sub>2,0,1,1,1</sub> |  | 0.4<br><sub>1,0,2,0,0</sub> |  | 0.6 | 0.2 | 0.6 | 8.3 |
| Nique Clifford | 88% | 13.5<br><sub>6,12,16,17,11</sub> | 4.5<br><sub>0,0,9,2,2</sub> |  | 2.1<br><sub>0,2,2,6,5</sub> |  | 0.9<br><sub>0,0,1,0,1</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 7.6 |
| Josh Dix | 54% | 12.1<br><sub>16,-,5,-,-</sub> | 3.3<br><sub>0,-,3,-,-</sub> |  | 1.3<br><sub>1,-,1,-,-</sub> |  | 0.8<br><sub>1,-,0,-,-</sub> |  | 0.3<br><sub>0,-,1,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.4 |
| Brooks Barnhizer | 58% | 6.9<br><sub>9,-,-,6,1</sub> | 2.1<br><sub>7,-,-,0,2</sub> |  | 1.6<br><sub>4,-,-,2,0</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.2 | 4.2 |

</details>


### SAC @ DEN
Out: Bryce Hopkins (DEN), Spencer Jones (DEN), Cam Whitmore (DEN), Alex Karaban (SAC), Zach LaVine (SAC), Jonathan Mogbo (SAC), Ben Simmons (SAC)

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 36.6<br><sub>33,37,38,40,34</sub> | 23.6<br><sub>12,22,31,32,23</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>1,4,6,2,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 7.4<br><sub>4,9,5,7,4</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>0,3,2,2,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.3 | 3.3 | 34.6 |
| De'Andre Hunter | 93% | 33.8<br><sub>38,39,30,36,35</sub> | 14.7<br><sub>15,15,4,7,9</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>7,7,3,1,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>8,3,1,3,2</sub> |  | 1.9<br><sub>1,3,0,0,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.2 | 1.6 | 21.6 |
| Keegan Murray | 98% | 32.3<br><sub>39,42,18,34,30</sub> | 12.5<br><sub>14,18,2,14,6</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>2,4,2,7,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>1,2,0,1,3</sub> |  | 1.4<br><sub>2,2,0,1,0</sub> |  | 0.8 | 0.9 | 1.1 | 19.2 |
| Domantas Sabonis | 99% | 30.9<br><sub>30,37,31,16,33</sub> | 16.2<br><sub>20,27,14,6,21</sub> | 13.5 · –<br><sub>o 54% · u 46%</sub> | 11.9<br><sub>12,10,19,7,11</sub> | 11.5<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>8,6,3,2,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 0.3<br><sub>0,1,0,0,0</sub> |  | 0.7 | 0.2 | 2.5 | 33.5 |
| Emanuel Sharp | 99% | 21.1<br><sub>13,25,28,12,29</sub> | 6.8<br><sub>0,9,9,6,17</sub> |  | 1.8<br><sub>1,2,2,0,4</sub> |  | 1.2<br><sub>2,3,2,0,1</sub> |  | 1.0<br><sub>0,3,2,2,3</sub> |  | 0.8 | 0.2 | 0.8 | 9.8 |
| Precious Achiuwa | 99% | 18.9<br><sub>10,17,20,35,7</sub> | 8.8<br><sub>9,11,18,14,2</sub> |  | 5.0<br><sub>3,4,4,8,2</sub> |  | 1.1<br><sub>0,2,1,4,0</sub> |  | 0.3<br><sub>0,1,1,0,0</sub> |  | 0.7 | 0.5 | 0.8 | 14.9 |
| Maxime Raynaud | 96% | 17.5<br><sub>-,-,-,-,11</sub> | 8.5<br><sub>-,-,-,-,6</sub> |  | 5.0<br><sub>-,-,-,-,2</sub> |  | 1.2<br><sub>-,-,-,-,2</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.4 | 1.0 | 14.7 |
| Leaky Black | 96% | 17.4<br><sub>13,20,19,9,22</sub> | 4.2<br><sub>3,3,0,2,9</sub> |  | 2.8<br><sub>3,4,5,2,4</sub> |  | 1.2<br><sub>3,2,1,1,2</sub> |  | 0.5<br><sub>1,1,0,0,1</sub> |  | 0.9 | 0.4 | 0.4 | 8.2 |
| Malik Monk | 64% | 16.3<br><sub>16,13,27,-,-</sub> | 8.3<br><sub>15,5,15,-,-</sub> |  | 1.6<br><sub>3,0,3,-,-</sub> |  | 3.0<br><sub>4,4,1,-,-</sub> |  | 1.0<br><sub>4,0,3,-,-</sub> |  | 0.5 | 0.3 | 1.3 | 12.8 |
| Daeqwon Plowden | 63% | 14.5<br><sub>1,-,-,14,19</sub> | 5.4<br><sub>1,-,-,2,2</sub> |  | 1.6<br><sub>0,-,-,1,3</sub> |  | 0.7<br><sub>0,-,-,1,1</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 7.7 |
| Dylan Cardwell | 98% | 14.2<br><sub>11,9,16,30,6</sub> | 3.8<br><sub>0,0,2,10,0</sub> |  | 5.0<br><sub>7,3,4,10,1</sub> |  | 1.0<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.8 | 0.7 | 9.8 |
| Gabe Vincent | 86% | 13.6<br><sub>3,-,13,14,14</sub> | 5.4<br><sub>0,-,3,12,6</sub> |  | 1.2<br><sub>0,-,1,1,0</sub> |  | 1.1<br><sub>0,-,0,0,1</sub> |  | 0.7<br><sub>0,-,1,3,2</sub> |  | 0.5 | 0.1 | 0.5 | 7.7 |
| Mason Plumlee | 23% | 6.7<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 4.7 |

</details>

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic | 99% | 35.6<br><sub>33,36,39,36,39</sub> | 25.9<br><sub>18,17,24,28,18</sub> | 23.5 · –<br><sub>o 52% · u 48%</sub> | 12.2<br><sub>11,9,8,18,13</sub> | 11.5<br><sub>o 52% · u 48%</sub> | 9.8<br><sub>5,15,4,5,11</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.6 | 0.8 | 3.3 | 47.8 |
| Jamal Murray | 99% | 35.5<br><sub>36,35,34,-,36</sub> | 26.1<br><sub>20,36,18,-,39</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>2,5,3,-,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.9<br><sub>3,1,4,-,3</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>2,3,0,-,7</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.7 | 2.3 | 36.4 |
| Christian Braun | 99% | 31.3<br><sub>29,32,31,-,34</sub> | 12.9<br><sub>15,20,11,-,7</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>2,8,5,-,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>4,3,4,-,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>3,2,1,-,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.4 | 0.9 | 20.2 |
| Cameron Johnson | 99% | 30.4<br><sub>34,28,27,36,31</sub> | 14.1<br><sub>17,14,10,18,11</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>5,2,3,3,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>3,3,3,1,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>4,2,2,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.3 | 1.1 | 20.5 |
| Aaron Gordon | 99% | 28.2<br><sub>24,28,31,-,21</sub> | 12.2<br><sub>1,8,13,-,3</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>3,6,5,-,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>3,4,0,-,2</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.0<br><sub>0,0,1,-,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.4 | 1.1 | 19.7 |
| DeMar DeRozan | 97% | 17.9<br><sub>17,22,21,-,10</sub> | 9.2<br><sub>9,10,6,-,6</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>5,2,2,-,0</sub> |  | 2.2<br><sub>1,0,2,-,0</sub> |  | 0.2<br><sub>0,0,0,-,0</sub> |  | 0.5 | 0.2 | 0.9 | 13.2 |
| Julian Strawther | 76% | 17.8<br><sub>-,15,17,28,17</sub> | 8.8<br><sub>-,5,12,16,4</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>-,3,1,1,4</sub> |  | 1.4<br><sub>-,2,2,4,1</sub> |  | 1.2<br><sub>-,1,1,4,0</sub> |  | 0.6 | 0.2 | 0.7 | 12.4 |
| Trevon Brazile | 99% | 16.4<br><sub>12,4,8,28,16</sub> | 4.6<br><sub>0,0,2,7,5</sub> |  | 4.3<br><sub>3,0,4,11,2</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>0,0,0,1,1</sub> |  | 0.5 | 0.5 | 0.5 | 9.5 |
| Marvin Bagley III | 99% | 13.8<br><sub>12,12,9,27,8</sub> | 6.8<br><sub>9,6,7,5,2</sub> |  | 4.2<br><sub>3,5,3,7,2</sub> |  | 0.7<br><sub>0,1,1,1,1</sub> |  | 0.2<br><sub>1,0,1,0,0</sub> |  | 0.4 | 0.4 | 0.6 | 11.7 |
| Ryan Nembhard | 67% | 13.0<br><sub>-,10,11,35,15</sub> | 4.6<br><sub>-,2,2,9,4</sub> |  | 1.4<br><sub>-,0,1,3,1</sub> |  | 2.5<br><sub>-,3,2,8,2</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.8 | 8.5 |
| Alpha Diallo | 52% | 8.5<br><sub>3,-,-,9,9</sub> | 3.1<br><sub>2,-,-,2,2</sub> |  | 1.2<br><sub>1,-,-,0,2</sub> |  | 0.7<br><sub>1,-,-,0,1</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.9 |
| Tyus Jones | 58% | 8.3<br><sub>12,-,-,11,-</sub> | 2.0<br><sub>2,-,-,2,-</sub> |  | 0.8<br><sub>2,-,-,0,-</sub> |  | 1.6<br><sub>1,-,-,3,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |
| Zeke Nnaji | 52% | 7.7<br><sub>3,-,-,3,4</sub> | 2.5<br><sub>1,-,-,0,2</sub> |  | 1.7<br><sub>1,-,-,0,1</sub> |  | 0.4<br><sub>0,-,-,1,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.3 | 0.3 | 4.7 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-06/`._
