# NBA model · Tue 08 Dec 2026 (US date)

Updated **Tue 08 Dec, 04:05 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-08/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| SAS @ MEM | player points | Isaiah Stewart projected 13.7 pts vs DraftKings line 8.5 | minutes 24 vs 19 this season; new team (was DET last season); scoring 0.57/min vs 0.57 this season, 0.44 last season; teammates out: Boozer, Jackson (~46 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nickeil Alexander-Walker AST over 5.5 (6+) | BOS @ ATL | draftkings | 15.20 | 13.53 | 8.57 | 11.7% | 6.2% | 7.4% | +12.3% | +77.4% | 0.2% |
| Jalen Johnson AST over 9.5 (10+) | BOS @ ATL | draftkings | 9.20 | 8.73 | 6.27 | 16.0% | 10.2% | 11.5% | +5.4% | +46.7% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer AST over 7.5 (8+) | SAS @ MEM | draftkings | 3.75 | Ty Jerome | 49.9% | 40.2% | +5.1% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nickeil Alexander-Walker AST over 3.5 (4+) | BOS @ ATL | draftkings | 3.87 | 3.63 | 2.55 | 39.2% | 24.1% | 27.5% | +6.5% | +51.7% | 0.6% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| BOS @ ATL | Wed 09 Dec 11:00 | 112.3–107.4 | BOS 64% | 1.57 / 2.76 | ATL +5.5 | 219.5 | ATL +5.5 covers 51%; o216.5 57% |
| SAS @ MEM | Wed 09 Dec 13:30 | 116.9–103.2 | SAS 83% | 1.20 / 6.00 | MEM +13.5 | 220.5 | MEM +8.5 covers 36%; o219.5 51% |

### BOS @ ATL
Out: Luguentz Dort (ATL), Mouhamed Gueye (ATL), CJ McCollum (ATL), Asa Newell (ATL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Baylor Scheierman 3PM under 0.5 | BOS @ ATL | draftkings | 2.67 | 2.61 | 2.02 | 49.6% | 35.0% | 38.3% | +2.2% | +32.4% | 0.3% |
| Dyson Daniels 3PM over 0.5 (1+) | BOS @ ATL | draftkings | 2.26 | 2.24 | 1.81 | 55.4% | 41.4% | 44.6% | +0.7% | +25.1% | 0.1% |
| Aaron Wiggins 3PM under 2.5 | BOS @ ATL | draftkings | 2.05 | 2.05 | 1.66 | 60.3% | 45.6% | 48.9% | +0.2% | +23.7% | 0.1% |

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 35.4<br><sub>38,31,33,38,37</sub> | 26.1<br><sub>20,23,22,17,27</sub> | 26.5 · –<br><sub>o 47% · u 53%</sub> | 7.9<br><sub>9,7,7,11,6</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 6.4<br><sub>5,7,10,7,6</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>1,1,2,0,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.6 | 3.3 | 40.4 |
| Paul George | 88% | 30.5<br><sub>29,26,-,33,34</sub> | 17.8<br><sub>8,12,-,21,16</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>3,3,-,1,10</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 3.1<br><sub>1,4,-,5,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>2,1,-,3,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.6 | 0.4 | 2.4 | 25.9 |
| Derrick White | 93% | 29.9<br><sub>31,27,28,28,34</sub> | 12.6<br><sub>13,14,12,18,12</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>3,5,2,2,6</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>0,5,8,4,8</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>2,2,2,4,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.8 | 1.5 | 20.5 |
| Payton Pritchard | 99% | 28.1<br><sub>35,27,27,26,33</sub> | 13.3<br><sub>10,9,17,16,23</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>3,2,1,3,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 4.1<br><sub>4,9,2,5,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>2,3,4,2,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.7 | 0.2 | 1.4 | 20.4 |
| Neemias Queta | 99% | 22.3<br><sub>33,21,21,24,19</sub> | 10.0<br><sub>11,12,12,12,10</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 7.7<br><sub>22,6,5,5,6</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>3,0,2,0,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.1<br><sub>0,0,0,0,1</sub> | 0.5<br><sub>o 13% · u 87%</sub> | 0.6 | 1.1 | 1.6 | 19.5 |
| Sam Hauser | 99% | 18.0<br><sub>25,27,14,19,15</sub> | 6.5<br><sub>8,8,6,9,2</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>2,5,3,1,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9<br><sub>0,1,2,1,0</sub> |  | 1.1<br><sub>2,2,2,3,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.5 | 0.2 | 0.2 | 10.0 |
| Mitchell Robinson | 99% | 17.3<br><sub>-,-,20,18,22</sub> | 4.9<br><sub>-,-,5,2,4</sub> | 5.5 · –<br><sub>o 46% · u 54%</sub> | 6.4<br><sub>-,-,8,5,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>-,-,0,1,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.7 | 0.9 | 0.8 | 12.1 |
| Baylor Scheierman | 99% | 16.5<br><sub>12,18,21,16,16</sub> | 5.3<br><sub>3,10,19,2,4</sub> | 4.5 · –<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>3,2,6,3,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2<br><sub>0,1,3,0,3</sub> |  | 0.7<br><sub>1,2,3,0,0</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 0.6 | 0.1 | 0.7 | 9.7 |
| Jordan Walsh | 80% | 13.5<br><sub>-,-,17,18,19</sub> | 4.4<br><sub>-,-,17,2,17</sub> |  | 2.6<br><sub>-,-,3,5,5</sub> |  | 0.6<br><sub>-,-,0,0,0</sub> |  | 0.4<br><sub>-,-,2,0,3</sub> |  | 0.5 | 0.3 | 0.5 | 7.6 |
| Hugo Gonzalez | 99% | 10.9<br><sub>16,17,30,10,7</sub> | 3.0<br><sub>9,0,6,3,0</sub> |  | 2.1<br><sub>3,0,7,1,0</sub> |  | 0.5<br><sub>1,1,4,2,0</sub> |  | 0.2<br><sub>1,0,1,1,0</sub> |  | 0.4 | 0.2 | 0.5 | 5.7 |
| Luka Garza | 99% | 8.5<br><sub>15,15,7,6,4</sub> | 3.9<br><sub>4,6,2,0,2</sub> |  | 1.9<br><sub>2,0,1,0,0</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 0.3<br><sub>0,2,0,0,0</sub> |  | 0.2 | 0.2 | 0.4 | 6.5 |
| Devin Carter | 66% | 8.0<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 6.0 |
| Mike Conley | 52% | 7.3<br><sub>-,7,11,5,-</sub> | 2.5<br><sub>-,6,5,3,-</sub> |  | 0.8<br><sub>-,1,0,1,-</sub> |  | 1.1<br><sub>-,0,5,1,-</sub> |  | 0.2<br><sub>-,2,1,1,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.5 |
| Dillon Mitchell | 35% | 6.8<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.4 | 0.8 |
| Ron Harper Jr. | 71% | 6.6<br><sub>6,12,11,-,1</sub> | 2.7<br><sub>0,5,2,-,0</sub> |  | 0.8<br><sub>1,1,0,-,0</sub> |  | 0.4<br><sub>0,0,0,-,0</sub> |  | 0.2<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.1 | 0.2 | 3.9 |
| Chris Cenac Jr. | 48% | 6.4<br><sub>-,12,-,-,-</sub> | 2.5<br><sub>-,0,-,-,-</sub> |  | 1.9<br><sub>-,5,-,-,-</sub> |  | 0.3<br><sub>-,2,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 4.8 |
| Amari Williams | 23% | 5.1<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 3.4 |

</details>

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Johnson | 99% | 36.6<br><sub>36,29,37,34,34</sub> | 21.3<br><sub>24,26,29,26,23</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 9.7<br><sub>12,12,9,8,9</sub> | 9.5<br><sub>o 52% · u 48%</sub> | 6.6<br><sub>3,7,7,4,6</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>2,1,2,1,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.5 | 3.2 | 37.6 |
| Dyson Daniels | 99% | 36.2<br><sub>37,29,35,36,38</sub> | 11.5<br><sub>5,17,0,16,17</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 8.3<br><sub>6,9,10,7,10</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 6.0<br><sub>5,6,5,6,3</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 0.8<br><sub>1,4,0,0,1</sub> | 0.5<br><sub>o 45% · u 55%</sub> | 2.2 | 0.5 | 1.8 | 25.8 |
| Nickeil Alexander-Walker | 99% | 34.1<br><sub>32,27,31,32,31</sub> | 20.1<br><sub>20,19,17,9,21</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>4,2,2,2,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.2<br><sub>3,2,3,3,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>2,3,2,0,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.5 | 2.0 | 26.7 |
| Onyeka Okongwu | 99% | 33.0<br><sub>33,27,34,31,28</sub> | 13.9<br><sub>4,11,15,11,10</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 7.8<br><sub>9,8,10,3,4</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>2,5,2,1,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>0,2,1,1,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9 | 1.0 | 1.6 | 24.2 |
| Aaron Wiggins | 99% | 28.8<br><sub>21,22,21,26,31</sub> | 14.4<br><sub>11,15,11,16,18</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>0,1,3,4,7</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>2,4,1,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.3<br><sub>3,3,2,3,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.3 | 1.5 | 20.4 |
| Kingston Flemings | 86% | 28.4<br><sub>25,30,21,25,31</sub> | 8.4<br><sub>2,4,2,11,4</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>3,2,4,5,6</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 4.8<br><sub>2,7,3,4,9</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 0.6<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.3 | 2.2 | 16.9 |
| Zuby Ejiofor | 91% | 16.9<br><sub>15,21,14,17,20</sub> | 5.3<br><sub>3,10,6,7,2</sub> | 4.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>1,5,5,5,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>2,1,1,4,3</sub> |  | 0.5<br><sub>1,1,0,0,0</sub> | 0.5<br><sub>o 41% · u 59%</sub> | 0.4 | 0.3 | 0.7 | 10.4 |
| Corey Kispert | 91% | 16.6<br><sub>12,19,14,15,19</sub> | 8.1<br><sub>4,12,3,16,7</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>0,10,0,2,6</sub> |  | 1.2<br><sub>1,3,1,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.2<br><sub>0,2,1,4,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.3 | 0.1 | 0.7 | 11.7 |
| Jock Landale | 52% | 14.0<br><sub>-,-,-,-,4</sub> | 5.9<br><sub>-,-,-,-,2</sub> |  | 3.5<br><sub>-,-,-,-,0</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.4 | 0.7 | 10.5 |
| Jalen Wilson | 30% | 11.1<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 6.6 |
| RayJ Dennis | 43% | 8.6<br><sub>-,4,-,-,-</sub> | 3.1<br><sub>-,0,-,-,-</sub> |  | 1.2<br><sub>-,0,-,-,-</sub> |  | 1.4<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.8 |
| Rafael Castro | 2% | 8.1 | 3.4 |  | 1.5 |  | 0.7 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 5.6 |
| Dorian Finney-Smith | 38% | 7.0<br><sub>-,4,-,-,-</sub> | 1.8<br><sub>-,2,-,-,-</sub> |  | 1.1<br><sub>-,1,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.2 |

</details>


### SAS @ MEM
Out: Cameron Boozer (MEM), GG Jackson (MEM), Tobias Harris (SAS)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 116.9–103.2 | SAS 83% | 1.20 / 6.00 | MEM +13.5 | 220.5 | MEM +8.5 covers 36%; o219.5 51% |
| Expected (weighted by chance each plays) | 115.9–105.2 | SAS 78% | 1.28 / 4.57 | MEM +10.5 | 220.5 | MEM +8.5 covers 44%; o219.5 52% |
| if Jerami Grant plays | 116.6–104.1 | SAS 81% | 1.23 / 5.34 | MEM +12.5 | 220.5 | MEM +8.5 covers 38%; o219.5 52% |
| if Cedric Coward plays | 115.7–104.1 | SAS 80% | 1.26 / 4.89 | MEM +11.5 | 219.5 | MEM +8.5 covers 41%; o219.5 51% |
| if Ty Jerome plays | 116.1–104.5 | SAS 79% | 1.26 / 4.87 | MEM +11.5 | 220.5 | MEM +8.5 covers 41%; o219.5 52% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jerami Grant (MEM) | Questionable | 55% | 23.7 | 12.5 | 2.6 | 1.8 | 1.5 | 0.6 | 0.4 | 1.4 | 16.9 | full tables below |
| Cedric Coward (MEM) | Questionable | 55% | 31.7 | 18.5 | 7.9 | 4.1 | 2.0 | 1.0 | 0.4 | 2.6 | 30.6 | full tables below |
| Ty Jerome (MEM) | Questionable | 55% | 29.5 | 20.6 | 3.6 | 5.2 | 2.4 | 1.1 | 0.2 | 2.6 | 29.4 | full tables below |
| Scotty Pippen Jr. (MEM) | Questionable | 55% | 17.2 | 9.2 | 2.4 | 3.1 | 0.8 | 0.9 | 0.2 | 1.7 | 14.6 | small |

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama | 99% | 31.1<br><sub>35,31,-,35,36</sub> | 28.8<br><sub>25,40,-,34,40</sub> | 30.5 · –<br><sub>o 46% · u 54%</sub> | 11.6<br><sub>16,10,-,11,6</sub> | 12.5<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>2,3,-,5,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>2,1,-,3,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.3 | 4.2 | 2.6 | 43.5 |
| Stephon Castle | 99% | 30.3<br><sub>36,31,36,-,34</sub> | 17.4<br><sub>26,17,27,-,14</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>4,4,11,-,9</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 6.2<br><sub>9,9,8,-,4</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>4,3,5,-,3</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.4 | 2.7 | 29.0 |
| Dylan Harper | 99% | 29.3<br><sub>24,27,-,30,36</sub> | 17.2<br><sub>14,21,-,31,31</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>4,5,-,4,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 4.0<br><sub>3,6,-,4,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>0,3,-,0,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.3 | 1.9 | 26.1 |
| Devin Vassell | 99% | 29.2<br><sub>35,23,36,32,32</sub> | 11.5<br><sub>5,8,17,17,7</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>5,2,4,3,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>3,3,9,3,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>1,2,5,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.5 | 0.8 | 17.9 |
| De'Aaron Fox | 99% | 28.9<br><sub>30,26,34,33,34</sub> | 13.7<br><sub>12,2,17,19,19</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>5,0,4,3,10</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 5.5<br><sub>2,3,5,5,13</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.1<br><sub>0,0,1,2,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.1 | 0.4 | 2.2 | 23.0 |
| Julian Champagnie | 99% | 24.9<br><sub>31,30,35,28,21</sub> | 9.2<br><sub>7,14,27,0,6</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 4.4<br><sub>4,10,5,5,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>3,0,4,2,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>1,2,7,0,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.6 | 0.7 | 15.1 |
| Keldon Johnson | 99% | 19.8<br><sub>19,21,21,18,21</sub> | 7.8<br><sub>3,9,16,2,8</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>4,2,4,3,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>0,1,2,2,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.5<br><sub>1,1,2,0,0</sub> | 0.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.2 | 1.0 | 13.6 |
| Carter Bryant | 98% | 13.7<br><sub>14,25,23,26,14</sub> | 4.5<br><sub>3,9,12,5,0</sub> |  | 2.7<br><sub>3,8,5,7,0</sub> |  | 0.8<br><sub>0,3,1,2,0</sub> |  | 0.6<br><sub>1,3,3,1,0</sub> |  | 0.3 | 0.3 | 0.6 | 8.0 |
| Luke Kornet | 99% | 12.6<br><sub>13,11,23,13,12</sub> | 3.4<br><sub>4,0,5,4,4</sub> |  | 3.6<br><sub>2,1,3,3,2</sub> |  | 1.1<br><sub>1,3,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 0.4 | 8.1 |
| Harrison Barnes | 76% | 9.0<br><sub>3,5,12,13,-</sub> | 3.0<br><sub>0,6,4,4,-</sub> |  | 1.1<br><sub>0,0,3,0,-</sub> |  | 0.6<br><sub>0,1,1,1,-</sub> |  | 0.3<br><sub>0,2,1,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.7 |
| Jordan McLaughlin | 66% | 7.3<br><sub>-,5,8,12,-</sub> | 2.4<br><sub>-,0,0,4,-</sub> |  | 1.0<br><sub>-,1,1,0,-</sub> |  | 1.0<br><sub>-,2,0,1,-</sub> |  | 0.1<br><sub>-,0,0,0,-</sub> |  | 0.5 | 0.1 | 0.3 | 4.4 |
| Maliq Brown | 58% | 6.3<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 1.8 |
| Tarris Reed Jr. | 52% | 6.2<br><sub>-,6,9,-,-</sub> | 1.9<br><sub>-,0,0,-,-</sub> |  | 2.5<br><sub>-,1,3,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.7 |
| Ja'Kobi Gillespie | 58% | 5.6<br><sub>-,-,3,-,-</sub> | 2.2<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.7 |
| David Jones Garcia | 52% | 5.6<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.3 |

</details>

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer | 99% | 30.7<br><sub>28,26,27,28,32</sub> | 17.1<br><sub>16,6,21,10,24</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>6,4,0,7,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 7.8<br><sub>4,6,7,5,7</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>2,1,1,2,5</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.9 | 0.2 | 2.1 | 28.7 |
| Kris Murray | 96% | 29.7<br><sub>29,33,30,30,27</sub> | 8.0<br><sub>6,15,7,3,9</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>6,1,7,7,7</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>2,3,3,0,4</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>0,1,1,0,1</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.4 | 1.1 | 15.1 |
| Jaylen Wells | 99% | 27.7<br><sub>25,27,27,23,26</sub> | 13.0<br><sub>10,13,5,10,9</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>3,4,4,3,6</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>2,1,0,2,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.7<br><sub>1,3,1,2,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.1 | 1.1 | 18.5 |
| Taylor Hendricks | 97% | 26.2<br><sub>20,23,23,22,18</sub> | 12.2<br><sub>7,14,13,12,8</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 5.3<br><sub>3,3,6,4,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>0,0,2,0,0</sub> |  | 1.4<br><sub>1,3,3,2,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.0 | 0.4 | 1.4 | 19.1 |
| Isaiah Stewart | 99% | 24.1<br><sub>-,19,23,18,21</sub> | 13.7<br><sub>-,14,9,6,13</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 5.4<br><sub>-,7,7,5,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>-,0,0,0,2</sub> |  | 1.0<br><sub>-,2,1,0,0</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 0.5 | 1.0 | 1.5 | 20.5 |
| Zach Edey | 93% | 22.5<br><sub>12,-,-,22,22</sub> | 10.9<br><sub>5,-,-,8,9</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 7.8<br><sub>6,-,-,5,7</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 1.3<br><sub>0,-,-,0,1</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.5 | 0.9 | 1.4 | 20.1 |
| Javon Small | 98% | 22.4<br><sub>17,15,15,16,8</sub> | 11.4<br><sub>19,2,4,4,6</sub> |  | 3.5<br><sub>1,1,5,3,3</sub> |  | 4.4<br><sub>2,2,4,1,1</sub> |  | 1.3<br><sub>3,0,0,1,0</sub> |  | 0.8 | 0.2 | 1.5 | 19.3 |
| Jahmai Mashack | 80% | 22.3<br><sub>-,19,12,16,23</sub> | 5.9<br><sub>-,3,0,5,0</sub> |  | 3.0<br><sub>-,2,3,4,4</sub> |  | 2.7<br><sub>-,2,0,3,0</sub> |  | 0.5<br><sub>-,0,0,1,0</sub> |  | 1.0 | 0.3 | 1.3 | 11.6 |
| Olivier-Maxence Prosper | 80% | 21.6<br><sub>18,7,12,-,6</sub> | 10.8<br><sub>5,0,0,-,0</sub> |  | 4.4<br><sub>3,2,1,-,2</sub> |  | 1.3<br><sub>0,0,2,-,0</sub> |  | 1.0<br><sub>1,0,0,-,0</sub> |  | 0.7 | 0.2 | 1.0 | 16.4 |
| Quinten Post | 58% | 14.1<br><sub>14,-,-,-,2</sub> | 5.6<br><sub>4,-,-,-,0</sub> |  | 3.0<br><sub>5,-,-,-,1</sub> |  | 0.7<br><sub>2,-,-,-,0</sub> |  | 0.7<br><sub>1,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.7 | 9.3 |
| Lawson Lovering | 80% | 13.7<br><sub>20,13,14,3,2</sub> | 4.0<br><sub>2,1,2,2,0</sub> |  | 3.3<br><sub>3,2,3,0,1</sub> |  | 0.7<br><sub>1,0,1,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.3 | 0.8 | 8.0 |

</details>

<details><summary>if Ty Jerome plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer (MEM) | 99% | 30.1<br><sub>28,26,27,28,32</sub> | 15.4<br><sub>16,6,21,10,24</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>6,4,0,7,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 7.0<br><sub>4,6,7,5,7</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>2,1,1,2,5</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.9 | 0.2 | 1.9 | 26.1 |
| Ty Jerome (MEM) | 100% | 29.5<br><sub>27,27,27,28,27</sub> | 20.6<br><sub>18,11,12,17,15</sub> | 18.5 · – | 3.6<br><sub>1,3,4,4,3</sub> | 3.5 | 5.2<br><sub>3,4,4,4,3</sub> | 4.5 | 2.4<br><sub>2,1,0,1,1</sub> | 2.5 | 1.1 | 0.2 | 2.6 | 29.4 |
| Kris Murray (MEM) | 96% | 28.8<br><sub>29,33,30,30,27</sub> | 7.1<br><sub>6,15,7,3,9</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>6,1,7,7,7</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>2,3,3,0,4</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7<br><sub>0,1,1,0,1</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.4 | 0.8 | 13.7 |
| Jaylen Wells (MEM) | 99% | 28.3<br><sub>25,27,27,23,26</sub> | 11.7<br><sub>10,13,5,10,9</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 3.8<br><sub>3,4,4,3,6</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>2,1,0,2,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.7<br><sub>1,3,1,2,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.2 | 0.9 | 17.0 |
| Taylor Hendricks (MEM) | 97% | 23.9<br><sub>20,23,23,22,18</sub> | 10.3<br><sub>7,14,13,12,8</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 4.9<br><sub>3,3,6,4,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.2<br><sub>0,0,2,0,0</sub> |  | 1.2<br><sub>1,3,3,2,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.9 | 0.4 | 1.1 | 16.5 |
| Zach Edey (MEM) | 93% | 21.5<br><sub>12,-,-,22,22</sub> | 9.6<br><sub>5,-,-,8,9</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 7.8<br><sub>6,-,-,5,7</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>0,-,-,0,1</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.5 | 1.0 | 1.2 | 18.5 |
| Isaiah Stewart (MEM) | 99% | 21.1<br><sub>-,19,23,18,21</sub> | 10.9<br><sub>-,14,9,6,13</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 4.9<br><sub>-,7,7,5,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>-,0,0,0,2</sub> |  | 0.8<br><sub>-,2,1,0,0</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 0.4 | 0.9 | 1.1 | 16.9 |
| Olivier-Maxence Prosper (MEM) | 80% | 18.1<br><sub>18,7,12,-,6</sub> | 8.6<br><sub>5,0,0,-,0</sub> |  | 3.7<br><sub>3,2,1,-,2</sub> |  | 1.0<br><sub>0,0,2,-,0</sub> |  | 0.8<br><sub>1,0,0,-,0</sub> |  | 0.6 | 0.2 | 0.8 | 13.3 |
| Javon Small (MEM) | 98% | 17.9<br><sub>17,15,15,16,8</sub> | 8.3<br><sub>19,2,4,4,6</sub> |  | 2.8<br><sub>1,1,5,3,3</sub> |  | 3.4<br><sub>2,2,4,1,1</sub> |  | 1.0<br><sub>3,0,0,1,0</sub> |  | 0.6 | 0.2 | 1.1 | 14.5 |
| Jahmai Mashack (MEM) | 80% | 17.7<br><sub>-,19,12,16,23</sub> | 3.8<br><sub>-,3,0,5,0</sub> |  | 2.5<br><sub>-,2,3,4,4</sub> |  | 1.9<br><sub>-,2,0,3,0</sub> |  | 0.3<br><sub>-,0,0,1,0</sub> |  | 0.8 | 0.3 | 0.9 | 8.2 |
| Quinten Post (MEM) | 58% | 11.1<br><sub>14,-,-,-,2</sub> | 4.2<br><sub>4,-,-,-,0</sub> |  | 2.4<br><sub>5,-,-,-,1</sub> |  | 0.5<br><sub>2,-,-,-,0</sub> |  | 0.5<br><sub>1,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.5 | 7.2 |
| Lawson Lovering (MEM) | 80% | 8.9<br><sub>20,13,14,3,2</sub> | 2.3<br><sub>2,1,2,2,0</sub> |  | 2.3<br><sub>3,2,3,0,1</sub> |  | 0.5<br><sub>1,0,1,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 5.1 |
| Victor Wembanyama (SAS) | 99% | 31.2<br><sub>35,31,-,35,36</sub> | 28.6<br><sub>25,40,-,34,40</sub> | 30.5 · –<br><sub>o 46% · u 54%</sub> | 11.6<br><sub>16,10,-,11,6</sub> | 12.5<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>2,3,-,5,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>2,1,-,3,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.3 | 4.2 | 2.6 | 43.4 |
| Stephon Castle (SAS) | 99% | 30.3<br><sub>36,31,36,-,34</sub> | 17.3<br><sub>26,17,27,-,14</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>4,4,11,-,9</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 6.2<br><sub>9,9,8,-,4</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>4,3,5,-,3</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.4 | 2.7 | 28.8 |
| Dylan Harper (SAS) | 99% | 29.3<br><sub>24,27,-,30,36</sub> | 17.1<br><sub>14,21,-,31,31</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>4,5,-,4,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 4.0<br><sub>3,6,-,4,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>0,3,-,0,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.3 | 1.9 | 26.1 |
| Devin Vassell (SAS) | 99% | 29.2<br><sub>35,23,36,32,32</sub> | 11.5<br><sub>5,8,17,17,7</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>5,2,4,3,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>3,3,9,3,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>1,2,5,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.5 | 0.8 | 17.9 |
| De'Aaron Fox (SAS) | 99% | 28.9<br><sub>30,26,34,33,34</sub> | 13.7<br><sub>12,2,17,19,19</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>5,0,4,3,10</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 5.4<br><sub>2,3,5,5,13</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.1<br><sub>0,0,1,2,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.2 | 0.4 | 2.2 | 22.9 |
| Julian Champagnie (SAS) | 99% | 24.9<br><sub>31,30,35,28,21</sub> | 9.2<br><sub>7,14,27,0,6</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 4.4<br><sub>4,10,5,5,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>3,0,4,2,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>1,2,7,0,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.6 | 0.7 | 15.0 |
| Keldon Johnson (SAS) | 99% | 19.8<br><sub>19,21,21,18,21</sub> | 7.8<br><sub>3,9,16,2,8</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>4,2,4,3,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>0,1,2,2,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.6<br><sub>1,1,2,0,0</sub> | 0.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.2 | 1.0 | 13.6 |
| Carter Bryant (SAS) | 98% | 13.8<br><sub>14,25,23,26,14</sub> | 4.5<br><sub>3,9,12,5,0</sub> |  | 2.7<br><sub>3,8,5,7,0</sub> |  | 0.8<br><sub>0,3,1,2,0</sub> |  | 0.6<br><sub>1,3,3,1,0</sub> |  | 0.3 | 0.3 | 0.6 | 8.0 |
| Luke Kornet (SAS) | 99% | 12.6<br><sub>13,11,23,13,12</sub> | 3.3<br><sub>4,0,5,4,4</sub> |  | 3.6<br><sub>2,1,3,3,2</sub> |  | 1.1<br><sub>1,3,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 0.4 | 8.1 |
| Harrison Barnes (SAS) | 76% | 9.0<br><sub>3,5,12,13,-</sub> | 3.0<br><sub>0,6,4,4,-</sub> |  | 1.1<br><sub>0,0,3,0,-</sub> |  | 0.6<br><sub>0,1,1,1,-</sub> |  | 0.3<br><sub>0,2,1,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.7 |
| Jordan McLaughlin (SAS) | 66% | 7.4<br><sub>-,5,8,12,-</sub> | 2.3<br><sub>-,0,0,4,-</sub> |  | 1.1<br><sub>-,1,1,0,-</sub> |  | 1.0<br><sub>-,2,0,1,-</sub> |  | 0.1<br><sub>-,0,0,0,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.4 |
| Maliq Brown (SAS) | 58% | 6.3<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 1.8 |
| Tarris Reed Jr. (SAS) | 52% | 6.2<br><sub>-,6,9,-,-</sub> | 1.9<br><sub>-,0,0,-,-</sub> |  | 2.5<br><sub>-,1,3,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.7 |
| Ja'Kobi Gillespie (SAS) | 58% | 5.6<br><sub>-,-,3,-,-</sub> | 2.2<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.7 |
| David Jones Garcia (SAS) | 52% | 5.6<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.3 |

</details>

<details><summary>if Cedric Coward plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward (MEM) | 100% | 31.7<br><sub>28,31,29,32,28</sub> | 18.5<br><sub>22,16,24,12,9</sub> | 15.5 · – | 7.9<br><sub>3,13,3,10,8</sub> | 7.5 | 4.1<br><sub>3,4,4,3,2</sub> | 2.5 | 2.0<br><sub>2,1,4,2,1</sub> | 1.5 | 1.0 | 0.4 | 2.6 | 30.6 |
| Cam Spencer (MEM) | 99% | 30.7<br><sub>28,26,27,28,32</sub> | 16.0<br><sub>16,6,21,10,24</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>6,4,0,7,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 7.6<br><sub>4,6,7,5,7</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>2,1,1,2,5</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.9 | 0.2 | 2.0 | 27.2 |
| Kris Murray (MEM) | 96% | 28.0<br><sub>29,33,30,30,27</sub> | 7.0<br><sub>6,15,7,3,9</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>6,1,7,7,7</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>2,3,3,0,4</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7<br><sub>0,1,1,0,1</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.5 | 0.9 | 13.6 |
| Jaylen Wells (MEM) | 99% | 27.7<br><sub>25,27,27,23,26</sub> | 11.8<br><sub>10,13,5,10,9</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>3,4,4,3,6</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>2,1,0,2,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.7<br><sub>1,3,1,2,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.2 | 0.9 | 17.1 |
| Taylor Hendricks (MEM) | 97% | 23.5<br><sub>20,23,23,22,18</sub> | 10.3<br><sub>7,14,13,12,8</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 4.8<br><sub>3,3,6,4,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.3<br><sub>0,0,2,0,0</sub> |  | 1.2<br><sub>1,3,3,2,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.9 | 0.4 | 1.2 | 16.3 |
| Zach Edey (MEM) | 93% | 21.2<br><sub>12,-,-,22,22</sub> | 9.7<br><sub>5,-,-,8,9</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 7.5<br><sub>6,-,-,5,7</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>0,-,-,0,1</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.9 | 1.2 | 18.3 |
| Isaiah Stewart (MEM) | 99% | 20.7<br><sub>-,19,23,18,21</sub> | 11.0<br><sub>-,14,9,6,13</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 4.7<br><sub>-,7,7,5,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>-,0,0,0,2</sub> |  | 0.8<br><sub>-,2,1,0,0</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 0.4 | 0.9 | 1.1 | 16.8 |
| Javon Small (MEM) | 98% | 19.1<br><sub>17,15,15,16,8</sub> | 9.2<br><sub>19,2,4,4,6</sub> |  | 2.9<br><sub>1,1,5,3,3</sub> |  | 3.8<br><sub>2,2,4,1,1</sub> |  | 1.1<br><sub>3,0,0,1,0</sub> |  | 0.7 | 0.2 | 1.1 | 15.9 |
| Jahmai Mashack (MEM) | 80% | 18.9<br><sub>-,19,12,16,23</sub> | 4.2<br><sub>-,3,0,5,0</sub> |  | 2.5<br><sub>-,2,3,4,4</sub> |  | 2.2<br><sub>-,2,0,3,0</sub> |  | 0.3<br><sub>-,0,0,1,0</sub> |  | 0.9 | 0.3 | 1.0 | 9.0 |
| Olivier-Maxence Prosper (MEM) | 80% | 16.9<br><sub>18,7,12,-,6</sub> | 7.9<br><sub>5,0,0,-,0</sub> |  | 3.4<br><sub>3,2,1,-,2</sub> |  | 1.0<br><sub>0,0,2,-,0</sub> |  | 0.7<br><sub>1,0,0,-,0</sub> |  | 0.6 | 0.2 | 0.7 | 12.3 |
| Quinten Post (MEM) | 58% | 11.2<br><sub>14,-,-,-,2</sub> | 4.3<br><sub>4,-,-,-,0</sub> |  | 2.4<br><sub>5,-,-,-,1</sub> |  | 0.5<br><sub>2,-,-,-,0</sub> |  | 0.5<br><sub>1,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.5 | 7.3 |
| Lawson Lovering (MEM) | 80% | 9.5<br><sub>20,13,14,3,2</sub> | 2.6<br><sub>2,1,2,2,0</sub> |  | 2.3<br><sub>3,2,3,0,1</sub> |  | 0.5<br><sub>1,0,1,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.5 | 5.4 |
| Victor Wembanyama (SAS) | 99% | 31.1<br><sub>35,31,-,35,36</sub> | 28.6<br><sub>25,40,-,34,40</sub> | 30.5 · –<br><sub>o 46% · u 54%</sub> | 11.6<br><sub>16,10,-,11,6</sub> | 12.5<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>2,3,-,5,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>2,1,-,3,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.3 | 4.2 | 2.6 | 43.4 |
| Stephon Castle (SAS) | 99% | 30.2<br><sub>36,31,36,-,34</sub> | 17.3<br><sub>26,17,27,-,14</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>4,4,11,-,9</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 6.2<br><sub>9,9,8,-,4</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>4,3,5,-,3</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.4 | 2.7 | 28.8 |
| Devin Vassell (SAS) | 99% | 29.3<br><sub>35,23,36,32,32</sub> | 11.5<br><sub>5,8,17,17,7</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>5,2,4,3,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>3,3,9,3,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>1,2,5,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.5 | 0.8 | 17.8 |
| Dylan Harper (SAS) | 99% | 29.2<br><sub>24,27,-,30,36</sub> | 17.0<br><sub>14,21,-,31,31</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>4,5,-,4,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 4.0<br><sub>3,6,-,4,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>0,3,-,0,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.3 | 1.9 | 26.0 |
| De'Aaron Fox (SAS) | 99% | 29.1<br><sub>30,26,34,33,34</sub> | 13.7<br><sub>12,2,17,19,19</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>5,0,4,3,10</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 5.4<br><sub>2,3,5,5,13</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.1<br><sub>0,0,1,2,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.2 | 0.4 | 2.2 | 23.0 |
| Julian Champagnie (SAS) | 99% | 24.9<br><sub>31,30,35,28,21</sub> | 9.2<br><sub>7,14,27,0,6</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 4.4<br><sub>4,10,5,5,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>3,0,4,2,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>1,2,7,0,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.6 | 0.7 | 15.0 |
| Keldon Johnson (SAS) | 99% | 19.9<br><sub>19,21,21,18,21</sub> | 7.8<br><sub>3,9,16,2,8</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>4,2,4,3,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>0,1,2,2,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.6<br><sub>1,1,2,0,0</sub> | 0.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.2 | 1.0 | 13.6 |
| Carter Bryant (SAS) | 98% | 13.7<br><sub>14,25,23,26,14</sub> | 4.5<br><sub>3,9,12,5,0</sub> |  | 2.7<br><sub>3,8,5,7,0</sub> |  | 0.8<br><sub>0,3,1,2,0</sub> |  | 0.6<br><sub>1,3,3,1,0</sub> |  | 0.3 | 0.3 | 0.6 | 8.0 |
| Luke Kornet (SAS) | 99% | 12.6<br><sub>13,11,23,13,12</sub> | 3.4<br><sub>4,0,5,4,4</sub> |  | 3.6<br><sub>2,1,3,3,2</sub> |  | 1.1<br><sub>1,3,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 0.4 | 8.1 |
| Harrison Barnes (SAS) | 76% | 8.9<br><sub>3,5,12,13,-</sub> | 3.0<br><sub>0,6,4,4,-</sub> |  | 1.1<br><sub>0,0,3,0,-</sub> |  | 0.6<br><sub>0,1,1,1,-</sub> |  | 0.3<br><sub>0,2,1,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.6 |
| Jordan McLaughlin (SAS) | 66% | 7.3<br><sub>-,5,8,12,-</sub> | 2.3<br><sub>-,0,0,4,-</sub> |  | 1.0<br><sub>-,1,1,0,-</sub> |  | 1.0<br><sub>-,2,0,1,-</sub> |  | 0.1<br><sub>-,0,0,0,-</sub> |  | 0.5 | 0.1 | 0.3 | 4.3 |
| Maliq Brown (SAS) | 58% | 6.4<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 1.9 |
| Tarris Reed Jr. (SAS) | 52% | 6.3<br><sub>-,6,9,-,-</sub> | 1.9<br><sub>-,0,0,-,-</sub> |  | 2.5<br><sub>-,1,3,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.8 |
| Ja'Kobi Gillespie (SAS) | 58% | 5.6<br><sub>-,-,3,-,-</sub> | 2.2<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.7 |
| David Jones Garcia (SAS) | 52% | 5.5<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.2 |

</details>

<details><summary>if Jerami Grant plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer (MEM) | 99% | 30.5<br><sub>28,26,27,28,32</sub> | 16.6<br><sub>16,6,21,10,24</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>6,4,0,7,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 7.6<br><sub>4,6,7,5,7</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>2,1,1,2,5</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.9 | 0.2 | 2.0 | 27.9 |
| Kris Murray (MEM) | 96% | 28.3<br><sub>29,33,30,30,27</sub> | 7.3<br><sub>6,15,7,3,9</sub> | 6.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>6,1,7,7,7</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>2,3,3,0,4</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7<br><sub>0,1,1,0,1</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.4 | 0.9 | 13.9 |
| Jaylen Wells (MEM) | 99% | 27.7<br><sub>25,27,27,23,26</sub> | 12.6<br><sub>10,13,5,10,9</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 3.8<br><sub>3,4,4,3,6</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>2,1,0,2,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.7<br><sub>1,3,1,2,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.2 | 0.9 | 17.9 |
| Taylor Hendricks (MEM) | 97% | 24.6<br><sub>20,23,23,22,18</sub> | 11.2<br><sub>7,14,13,12,8</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 5.2<br><sub>3,3,6,4,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.3<br><sub>0,0,2,0,0</sub> |  | 1.3<br><sub>1,3,3,2,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.9 | 0.4 | 1.2 | 17.7 |
| Jerami Grant (MEM) | 100% | 23.7<br><sub>-,-,-,-,-</sub> | 12.5<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.4 | 1.4 | 16.9 |
| Isaiah Stewart (MEM) | 99% | 21.7<br><sub>-,19,23,18,21</sub> | 11.9<br><sub>-,14,9,6,13</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>-,7,7,5,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.2<br><sub>-,0,0,0,2</sub> |  | 0.9<br><sub>-,2,1,0,0</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 0.4 | 0.9 | 1.2 | 18.1 |
| Zach Edey (MEM) | 93% | 21.6<br><sub>12,-,-,22,22</sub> | 10.2<br><sub>5,-,-,8,9</sub> | 7.5 · –<br><sub>o 54% · u 46%</sub> | 7.8<br><sub>6,-,-,5,7</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>0,-,-,0,1</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.5 | 0.9 | 1.3 | 19.2 |
| Javon Small (MEM) | 98% | 20.1<br><sub>17,15,15,16,8</sub> | 9.7<br><sub>19,2,4,4,6</sub> |  | 3.1<br><sub>1,1,5,3,3</sub> |  | 4.0<br><sub>2,2,4,1,1</sub> |  | 1.1<br><sub>3,0,0,1,0</sub> |  | 0.7 | 0.2 | 1.2 | 16.8 |
| Jahmai Mashack (MEM) | 80% | 19.4<br><sub>-,19,12,16,23</sub> | 4.4<br><sub>-,3,0,5,0</sub> |  | 2.7<br><sub>-,2,3,4,4</sub> |  | 2.3<br><sub>-,2,0,3,0</sub> |  | 0.3<br><sub>-,0,0,1,0</sub> |  | 0.9 | 0.3 | 1.0 | 9.4 |
| Olivier-Maxence Prosper (MEM) | 80% | 18.1<br><sub>18,7,12,-,6</sub> | 8.8<br><sub>5,0,0,-,0</sub> |  | 3.8<br><sub>3,2,1,-,2</sub> |  | 1.1<br><sub>0,0,2,-,0</sub> |  | 0.8<br><sub>1,0,0,-,0</sub> |  | 0.6 | 0.2 | 0.8 | 13.6 |
| Quinten Post (MEM) | 58% | 11.9<br><sub>14,-,-,-,2</sub> | 4.8<br><sub>4,-,-,-,0</sub> |  | 2.6<br><sub>5,-,-,-,1</sub> |  | 0.6<br><sub>2,-,-,-,0</sub> |  | 0.5<br><sub>1,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.5 | 8.0 |
| Lawson Lovering (MEM) | 80% | 10.2<br><sub>20,13,14,3,2</sub> | 2.8<br><sub>2,1,2,2,0</sub> |  | 2.6<br><sub>3,2,3,0,1</sub> |  | 0.6<br><sub>1,0,1,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.6 | 5.9 |
| Victor Wembanyama (SAS) | 99% | 31.1<br><sub>35,31,-,35,36</sub> | 28.6<br><sub>25,40,-,34,40</sub> | 30.5 · –<br><sub>o 46% · u 54%</sub> | 11.6<br><sub>16,10,-,11,6</sub> | 12.5<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>2,3,-,5,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>2,1,-,3,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.2 | 4.2 | 2.6 | 43.4 |
| Stephon Castle (SAS) | 99% | 30.3<br><sub>36,31,36,-,34</sub> | 17.4<br><sub>26,17,27,-,14</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>4,4,11,-,9</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 6.2<br><sub>9,9,8,-,4</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>4,3,5,-,3</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.4 | 2.7 | 28.9 |
| Dylan Harper (SAS) | 99% | 29.3<br><sub>24,27,-,30,36</sub> | 17.1<br><sub>14,21,-,31,31</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>4,5,-,4,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 4.0<br><sub>3,6,-,4,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>0,3,-,0,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.3 | 1.9 | 26.1 |
| Devin Vassell (SAS) | 99% | 29.1<br><sub>35,23,36,32,32</sub> | 11.5<br><sub>5,8,17,17,7</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>5,2,4,3,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>3,3,9,3,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>1,2,5,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.5 | 0.8 | 17.9 |
| De'Aaron Fox (SAS) | 99% | 29.0<br><sub>30,26,34,33,34</sub> | 13.8<br><sub>12,2,17,19,19</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>5,0,4,3,10</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 5.4<br><sub>2,3,5,5,13</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.1<br><sub>0,0,1,2,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.1 | 0.4 | 2.2 | 23.1 |
| Julian Champagnie (SAS) | 99% | 24.9<br><sub>31,30,35,28,21</sub> | 9.2<br><sub>7,14,27,0,6</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 4.4<br><sub>4,10,5,5,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>3,0,4,2,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>1,2,7,0,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.6 | 0.7 | 15.1 |
| Keldon Johnson (SAS) | 99% | 19.9<br><sub>19,21,21,18,21</sub> | 7.8<br><sub>3,9,16,2,8</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>4,2,4,3,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>0,1,2,2,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.6<br><sub>1,1,2,0,0</sub> | 0.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.2 | 1.0 | 13.7 |
| Carter Bryant (SAS) | 98% | 13.8<br><sub>14,25,23,26,14</sub> | 4.5<br><sub>3,9,12,5,0</sub> |  | 2.7<br><sub>3,8,5,7,0</sub> |  | 0.8<br><sub>0,3,1,2,0</sub> |  | 0.6<br><sub>1,3,3,1,0</sub> |  | 0.3 | 0.3 | 0.6 | 8.0 |
| Luke Kornet (SAS) | 99% | 12.5<br><sub>13,11,23,13,12</sub> | 3.4<br><sub>4,0,5,4,4</sub> |  | 3.6<br><sub>2,1,3,3,2</sub> |  | 1.1<br><sub>1,3,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 0.4 | 8.0 |
| Harrison Barnes (SAS) | 76% | 9.0<br><sub>3,5,12,13,-</sub> | 3.0<br><sub>0,6,4,4,-</sub> |  | 1.1<br><sub>0,0,3,0,-</sub> |  | 0.6<br><sub>0,1,1,1,-</sub> |  | 0.3<br><sub>0,2,1,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.7 |
| Jordan McLaughlin (SAS) | 66% | 7.3<br><sub>-,5,8,12,-</sub> | 2.3<br><sub>-,0,0,4,-</sub> |  | 1.1<br><sub>-,1,1,0,-</sub> |  | 1.0<br><sub>-,2,0,1,-</sub> |  | 0.1<br><sub>-,0,0,0,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.4 |
| Tarris Reed Jr. (SAS) | 52% | 6.3<br><sub>-,6,9,-,-</sub> | 1.9<br><sub>-,0,0,-,-</sub> |  | 2.5<br><sub>-,1,3,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.8 |
| Maliq Brown (SAS) | 58% | 6.2<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 1.8 |
| Ja'Kobi Gillespie (SAS) | 58% | 5.7<br><sub>-,-,3,-,-</sub> | 2.2<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.7 |
| David Jones Garcia (SAS) | 52% | 5.6<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.3 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-08/`._
