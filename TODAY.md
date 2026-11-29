# NBA model · Sat 28 Nov 2026 (US date)

Updated **Sun 29 Nov, 12:07 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-11-28/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| PHI @ HOU | player minutes | Jabari Walker projected 32 min; most in his last 10 games is 25 | minutes 32 vs 15 this season; teammates out: Barlow, Brown, Embiid, James (~139 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| CHI to win | IND @ CHI | draftkings | 2.20 | 2.08 | 1.70 | 58.7% | 48.0% | 48.0% | +5.7% | +29.1% | 1.2% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant PA over 39.5 (40+) | PHI @ HOU | draftkings | 17.80 | 15.17 | 7.92 | 12.6% | 5.2% | 6.6% | +17.2% | +124.7% | 0.3% |
| Kevin Durant PRA over 44.5 (45+) | PHI @ HOU | draftkings | 13.80 | 11.83 | 6.24 | 16.0% | 6.8% | 8.5% | +16.6% | +121.2% | 0.3% |
| Kevin Durant PTS over 34.5 (35+) | PHI @ HOU | draftkings | 17.40 | 14.93 | 7.87 | 12.7% | 5.4% | 6.7% | +16.6% | +121.1% | 0.2% |
| Kevin Durant PRA over 49.5 (50+) | PHI @ HOU | draftkings | 25.00 | 21.69 | 11.66 | 8.6% | 3.7% | 4.6% | +15.4% | +114.5% | 0.2% |
| Kevin Durant PA over 34.5 (35+) | PHI @ HOU | draftkings | 8.00 | 7.22 | 4.23 | 23.6% | 11.7% | 13.9% | +10.8% | +89.2% | 0.4% |
| Jabari Walker PRA over 34.5 (35+) | PHI @ HOU | draftkings | 18.20 | 16.67 | 10.06 | 9.9% | 5.1% | 6.0% | +9.3% | +80.9% | 0.1% |
| Kevin Durant PRA over 39.5 (40+) | PHI @ HOU | draftkings | 6.48 | 5.93 | 3.58 | 27.9% | 14.4% | 16.9% | +9.3% | +80.8% | 0.4% |
| Jabari Walker PRA over 29.5 (30+) | PHI @ HOU | draftkings | 8.00 | 7.35 | 4.47 | 22.4% | 11.7% | 13.6% | +8.9% | +78.9% | 0.3% |
| Kevin Durant PTS over 29.5 (30+) | PHI @ HOU | draftkings | 7.20 | 6.68 | 4.18 | 23.9% | 13.0% | 15.0% | +7.7% | +72.4% | 0.3% |
| Jabari Walker PA over 24.5 (25+) | PHI @ HOU | draftkings | 16.80 | 15.70 | 9.99 | 10.0% | 5.6% | 6.4% | +7.0% | +68.2% | 0.1% |
| Jabari Walker PA over 19.5 (20+) | PHI @ HOU | draftkings | 6.41 | 6.01 | 3.85 | 26.0% | 14.6% | 16.7% | +6.7% | +66.6% | 0.3% |
| Tyrese Maxey AST over 11.5 (12+) | PHI @ HOU | draftkings | 23.00 | 21.65 | 13.99 | 7.1% | 4.1% | 4.6% | +6.3% | +64.5% | 0.1% |
| Tyrese Maxey AST over 9.5 (10+) | PHI @ HOU | draftkings | 9.20 | 8.70 | 5.70 | 17.5% | 10.2% | 11.5% | +5.8% | +61.4% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jabari Walker PRA over 24.5 (25+) | PHI @ HOU | draftkings | 3.71 | 3.52 | 2.33 | 42.9% | 25.2% | 28.4% | +5.3% | +59.2% | 0.5% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| IND @ CHI | Sun 29 Nov 12:00 | 115.8–118.9 | IND 41% | 2.42 / 1.70 | CHI -3.5 | 234.5 | CHI +2.5 covers 65%; o230.5 58% |
| OKC @ MIL | Sun 29 Nov 12:00 | 118.1–107.2 | OKC 78% | 1.28 / 4.60 | MIL +11.5 | 225.5 | MIL +13.5 covers 57%; o222.5 56% |
| PHI @ HOU | Sun 29 Nov 12:30 | 107.9–119.3 | PHI 21% | 4.70 / 1.27 | HOU -11.5 | 227.5 | HOU -13.5 covers 44%; o220.5 64% |

### IND @ CHI
Out: Tobe Awaka (CHI), Josh Giddey (CHI), Norman Powell (CHI), Jaylin Sellers (CHI), Caleb Wilson (CHI), Kobe Brown (IND), Johnny Furphy (IND), Tyrese Haliburton (IND), Quenton Jackson (IND), Ben Sheppard (IND)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tre Jones PTS under 15.5 | IND @ CHI | pointsbetau | 1.95 | 1.93 | 1.64 | 60.9% | 49.8% | 51.8% | +1.2% | +19.0% | 0.3% |
| Buddy Hield PTS under 15.5 | IND @ CHI | betright | 1.96 | 1.94 | 1.73 | 57.9% | 50.2% | 51.6% | +1.2% | +13.7% | 0.3% |
| Jalen Smith PTS over 14.5 (15+) | IND @ CHI | sportsbet | 2.05 | 2.03 | 1.81 | 55.4% | 47.8% | 49.2% | +0.8% | +13.5% | 0.2% |
| Kelly Oubre Jr. PTS under 13.5 | IND @ CHI | tab | 1.90 | 1.89 | 1.62 | 61.6% | 51.1% | 53.0% | +0.7% | +17.2% | 0.2% |
| Nic Claxton PTS over 8.5 (9+) | IND @ CHI | unibet | 1.88 | 1.86 | 1.53 | 65.5% | 51.0% | 53.6% | +0.7% | +23.0% | 0.2% |
| Nic Claxton PTS over 9.5 (10+) | IND @ CHI | pointsbetau | 2.00 | 2.00 | 1.74 | 57.5% | 48.4% | 50.0% | +0.0% | +15.0% | 0.0% |

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Pascal Siakam | 96% | 34.0<br><sub>33,30,33,35,25</sub> | 24.9<br><sub>24,21,25,20,11</sub> | 23.5 · 23.5<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>4,7,6,8,2</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>3,2,1,5,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>2,2,3,2,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.3 | 0.4 | 2.0 | 35.1 |
| Andrew Nembhard | 93% | 33.9<br><sub>-,26,32,38,26</sub> | 17.1<br><sub>-,12,16,15,14</sub> | 15.5 · 15.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>-,3,2,2,4</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 8.2<br><sub>-,8,8,6,3</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>-,3,2,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.3 | 0.2 | 2.5 | 28.4 |
| Aaron Nesmith | 80% | 30.8<br><sub>29,29,32,-,24</sub> | 13.4<br><sub>2,2,9,-,6</sub> | 11.5 · 11.5<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>3,10,2,-,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>3,7,2,-,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>0,0,0,-,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.5 | 1.3 | 19.8 |
| Ivica Zubac | 91% | 28.2<br><sub>24,27,31,26,24</sub> | 12.9<br><sub>4,21,10,14,5</sub> | 13.5 · 13.5<br><sub>o 48% · u 52%</sub> | 10.9<br><sub>3,10,14,15,16</sub> | 10.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>4,2,1,1,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.5 | 25.6 |
| Kelly Oubre Jr. | 93% | 26.2<br><sub>23,23,27,28,17</sub> | 12.6<br><sub>17,17,15,20,8</sub> | 12.5 · 13.5<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>4,6,5,4,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>0,0,0,2,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.2<br><sub>2,3,0,4,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.6 | 1.1 | 18.1 |
| Obi Toppin | 91% | 21.7<br><sub>17,26,22,24,15</sub> | 12.5<br><sub>6,17,9,17,2</sub> | 10.5 · 11.5<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>1,3,5,6,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,2,1,4,1</sub> |  | 1.4<br><sub>0,2,0,2,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.7 | 0.2 | 1.1 | 18.9 |
| Braden Smith | 88% | 20.8<br><sub>18,11,18,24,21</sub> | 6.5<br><sub>8,5,6,6,2</sub> |  | 2.2<br><sub>5,3,1,2,1</sub> |  | 3.8<br><sub>3,5,4,6,1</sub> |  | 0.6<br><sub>2,1,0,1,0</sub> |  | 1.1 | 0.3 | 1.1 | 12.5 |
| Jalen Slawson | 93% | 18.2<br><sub>12,14,14,20,21</sub> | 5.8<br><sub>5,4,7,16,4</sub> |  | 4.2<br><sub>4,2,3,10,6</sub> |  | 1.9<br><sub>2,2,0,2,4</sub> |  | 0.5<br><sub>1,0,0,3,0</sub> |  | 1.0 | 1.0 | 0.9 | 11.8 |
| Jarace Walker | 91% | 16.6<br><sub>17,11,1,14,15</sub> | 6.7<br><sub>1,8,0,4,6</sub> |  | 3.8<br><sub>3,1,0,8,5</sub> |  | 1.8<br><sub>1,3,0,3,3</sub> |  | 0.8<br><sub>0,1,0,0,0</sub> |  | 0.6 | 0.3 | 0.9 | 12.3 |
| T.J. McConnell | 72% | 16.4<br><sub>18,11,-,-,-</sub> | 8.6<br><sub>14,2,-,-,-</sub> | 7.5 · 7.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>2,1,-,-,-</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 5.1<br><sub>5,2,-,-,-</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 0.2<br><sub>0,0,-,-,-</sub> |  | 1.0 | 0.2 | 1.2 | 16.0 |
| Jay Huff | 80% | 16.0<br><sub>15,1,1,-,22</sub> | 7.4<br><sub>5,0,2,-,18</sub> |  | 3.0<br><sub>3,0,0,-,1</sub> |  | 1.0<br><sub>0,0,0,-,0</sub> |  | 0.9<br><sub>0,0,0,-,2</sub> |  | 0.4 | 1.1 | 0.7 | 11.4 |
| Larry Nance Jr. | 98% | 12.6<br><sub>9,11,11,4,8</sub> | 4.0<br><sub>3,7,5,0,2</sub> |  | 2.5<br><sub>1,2,3,0,2</sub> |  | 0.8<br><sub>0,0,0,0,2</sub> |  | 0.5<br><sub>1,1,1,0,0</sub> |  | 0.6 | 0.2 | 0.5 | 7.3 |

</details>

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matas Buzelis | 99% | 32.1<br><sub>30,25,38,27,34</sub> | 19.9<br><sub>25,9,21,15,24</sub> | 18.5 · 18.5<br><sub>o 51% · u 49%</sub> | 6.3<br><sub>5,5,5,6,5</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>4,1,3,0,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.6<br><sub>5,1,4,4,0</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.9 | 1.1 | 2.6 | 28.8 |
| Isaac Okoro | 99% | 31.5<br><sub>25,29,42,27,31</sub> | 11.9<br><sub>12,9,11,12,10</sub> | 10.5 · 10.5<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>3,7,1,4,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>4,1,2,3,0</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>4,1,2,3,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.4 | 1.1 | 18.3 |
| Jalen Smith | 99% | 28.8<br><sub>21,-,34,25,-</sub> | 16.5<br><sub>14,-,26,11,-</sub> | 14.5 · 14.5<br><sub>o 52% · u 48%</sub> | 9.0<br><sub>6,-,4,6,-</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>3,-,1,4,-</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.2<br><sub>2,-,6,1,-</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.9 | 1.4 | 28.0 |
| Buddy Hield | 91% | 27.7<br><sub>19,23,40,27,27</sub> | 15.1<br><sub>11,15,33,17,9</sub> | 15.5 · 15.5<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>1,4,7,5,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 3.0<br><sub>2,0,6,0,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.8<br><sub>3,4,7,4,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.3 | 1.5 | 22.3 |
| Nic Claxton | 98% | 26.1<br><sub>22,29,-,23,29</sub> | 11.2<br><sub>14,11,-,6,10</sub> | 9.5 · 8.5<br><sub>o 54% · u 46%</sub> | 6.9<br><sub>4,7,-,6,2</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>1,1,-,0,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.8 | 1.0 | 1.4 | 20.7 |
| Tre Jones | 99% | 23.9<br><sub>16,25,12,27,20</sub> | 14.5<br><sub>10,12,9,16,10</sub> | 15.5 · 15.5<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>2,1,2,4,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 5.9<br><sub>6,7,4,9,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 0.5<br><sub>0,0,0,1,0</sub> |  | 1.1 | 0.2 | 1.5 | 23.6 |
| Patrick Williams | 91% | 22.4<br><sub>13,23,16,19,15</sub> | 8.8<br><sub>2,6,2,7,11</sub> | 6.5 · 6.5<br><sub>o 53% · u 47%</sub> | 3.5<br><sub>1,3,2,5,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>2,1,0,2,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>0,0,0,1,3</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.8 | 0.5 | 1.1 | 14.2 |
| Jordan Hawkins | 71% | 19.9<br><sub>-,-,14,18,21</sub> | 9.6<br><sub>-,-,6,19,10</sub> |  | 2.6<br><sub>-,-,1,1,3</sub> |  | 1.5<br><sub>-,-,1,2,2</sub> |  | 1.4<br><sub>-,-,2,4,3</sub> |  | 0.6 | 0.3 | 0.8 | 13.7 |
| Zach Collins | 67% | 18.8<br><sub>11,15,17,-,19</sub> | 7.8<br><sub>3,6,5,-,6</sub> |  | 5.3<br><sub>2,2,1,-,3</sub> |  | 2.0<br><sub>0,4,0,-,2</sub> |  | 0.6<br><sub>1,0,1,-,2</sub> |  | 0.6 | 0.5 | 1.1 | 15.1 |
| Leonard Miller | 48% | 14.9<br><sub>7,-,-,-,-</sub> | 7.0<br><sub>4,-,-,-,-</sub> |  | 3.8<br><sub>2,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.5 | 0.4 | 0.8 | 11.8 |
| Noa Essengue | 98% | 14.4<br><sub>15,15,11,4,11</sub> | 6.3<br><sub>5,8,9,6,5</sub> |  | 3.3<br><sub>3,4,4,2,0</sub> |  | 0.8<br><sub>0,0,0,0,2</sub> |  | 0.6<br><sub>0,2,1,1,1</sub> |  | 0.6 | 0.2 | 0.8 | 10.4 |
| Orlando Robinson | 25% | 11.3<br><sub>-,-,-,-,-</sub> | 4.7<br><sub>-,-,-,-,-</sub> |  | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.7 | 9.3 |
| Dailyn Swain | 48% | 8.8<br><sub>6,-,-,-,-</sub> | 3.4<br><sub>2,-,-,-,-</sub> |  | 1.3<br><sub>1,-,-,-,-</sub> |  | 1.0<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 5.7 |

</details>


### OKC @ MIL
Out: Tyler Herro (MIL), Kasparas Jakucionis (MIL), Jaime Jaquez Jr. (MIL), Kyle Kuzma (MIL), Chet Holmgren (OKC), Aday Mara (OKC), Nikola Topic (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Jaylin Williams (OKC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jared McCain PTS over 14.5 (15+) | OKC @ MIL | draftkings | 2.02 | 1.94 | 1.78 | 56.2% | 50.4% | 51.5% | +3.9% | +13.6% | 1.0% |
| Isaiah Hartenstein PTS over 9.5 (10+) | OKC @ MIL | pointsbetau | 2.05 | 2.01 | 1.83 | 54.7% | 48.7% | 49.8% | +2.0% | +12.2% | 0.5% |
| Bennett Stirtz PTS under 9.5 | OKC @ MIL | sportsbet | 2.00 | 1.96 | 1.69 | 59.3% | 49.1% | 50.9% | +1.9% | +18.5% | 0.5% |
| Bennett Stirtz PTS under 10.5 | OKC @ MIL | pointsbetau | 1.80 | 1.80 | 1.50 | 66.8% | 53.2% | 55.7% | +0.2% | +20.2% | 0.1% |

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 35.3<br><sub>36,37,-,38,37</sub> | 34.8<br><sub>34,40,-,38,32</sub> | 31.5 · 31.5<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>5,3,-,5,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 6.1<br><sub>3,8,-,7,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>1,4,-,4,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.4 | 0.9 | 2.5 | 45.2 |
| Ajay Mitchell | 99% | 30.7<br><sub>34,31,22,35,31</sub> | 17.8<br><sub>13,8,17,12,25</sub> | 18.5 · 17.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>6,2,3,4,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.4<br><sub>6,4,3,3,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.3<br><sub>0,1,2,2,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.4 | 0.3 | 1.6 | 26.2 |
| Jared McCain | 99% | 30.5<br><sub>33,30,29,36,28</sub> | 16.5<br><sub>18,18,20,13,9</sub> | 13.5 · 14.5<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>3,3,2,5,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.1<br><sub>1,0,3,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>4,3,2,1,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.2 | 1.4 | 22.0 |
| Isaiah Hartenstein | 99% | 29.1<br><sub>27,28,23,30,31</sub> | 10.7<br><sub>6,5,2,18,8</sub> | 9.5 · 9.5<br><sub>o 50% · u 50%</sub> | 12.6<br><sub>17,8,8,9,16</sub> | 11.5<br><sub>o 55% · u 45%</sub> | 4.7<br><sub>6,4,4,3,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.2 | 0.8 | 1.7 | 28.0 |
| Kenrich Williams | 98% | 25.5<br><sub>23,28,26,26,25</sub> | 10.3<br><sub>10,6,12,20,13</sub> | 8.5 · 8.5<br><sub>o 52% · u 48%</sub> | 5.2<br><sub>5,2,4,9,5</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>1,4,2,2,1</sub> |  | 1.6<br><sub>0,1,2,4,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.2 | 0.9 | 17.8 |
| Bennett Stirtz | 99% | 23.0<br><sub>17,25,32,19,24</sub> | 9.1<br><sub>6,18,21,5,6</sub> | 10.5 · 9.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>0,2,3,9,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>2,2,5,3,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.7<br><sub>2,4,5,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.2 | 0.7 | 13.4 |
| Micah Peavy | 96% | 23.0<br><sub>-,9,31,24,25</sub> | 6.2<br><sub>-,2,9,7,2</sub> |  | 4.7<br><sub>-,2,6,3,7</sub> |  | 0.9<br><sub>-,0,1,2,0</sub> |  | 0.6<br><sub>-,0,1,1,0</sub> |  | 0.9 | 0.3 | 0.7 | 11.8 |
| Alex Caruso | 67% | 21.4<br><sub>9,-,-,-,26</sub> | 8.9<br><sub>5,-,-,-,11</sub> | 6.5 · 6.5<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>0,-,-,-,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.8<br><sub>1,-,-,-,2</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.3<br><sub>0,-,-,-,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.4 | 0.6 | 0.9 | 15.0 |
| Josh Dix | 58% | 17.4<br><sub>-,-,32,16,-</sub> | 4.7<br><sub>-,-,13,0,-</sub> |  | 2.1<br><sub>-,-,5,1,-</sub> |  | 1.1<br><sub>-,-,4,1,-</sub> |  | 0.5<br><sub>-,-,3,0,-</sub> |  | 0.5 | 0.2 | 0.4 | 8.0 |
| Nique Clifford | 76% | 15.2<br><sub>13,15,26,6,12</sub> | 5.3<br><sub>7,4,11,0,0</sub> |  | 2.4<br><sub>0,5,3,0,2</sub> |  | 1.1<br><sub>0,1,0,0,0</sub> |  | 0.4<br><sub>1,0,1,0,0</sub> |  | 0.7 | 0.2 | 0.7 | 8.9 |
| Brooks Barnhizer | 52% | 11.0<br><sub>-,-,19,9,-</sub> | 3.1<br><sub>-,-,8,7,-</sub> |  | 2.6<br><sub>-,-,4,4,-</sub> |  | 0.8<br><sub>-,-,2,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.4 | 0.2 | 0.4 | 6.5 |

</details>

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brayden Burries | 99% | 30.4<br><sub>28,26,29,22,28</sub> | 16.0<br><sub>14,26,14,3,23</sub> | 15.5 · 15.5<br><sub>o 50% · u 50%</sub> | 6.7<br><sub>3,8,10,3,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>3,4,4,3,1</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>2,2,1,0,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.3 | 2.6 | 26.5 |
| Ryan Rollins | 99% | 30.0<br><sub>21,28,22,19,30</sub> | 16.1<br><sub>15,8,6,2,12</sub> | 15.5 · 15.5<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>3,6,1,3,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.5<br><sub>6,1,3,3,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>1,0,0,0,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.4 | 3.3 | 26.5 |
| Myles Turner | 99% | 29.2<br><sub>-,26,28,26,29</sub> | 12.6<br><sub>-,5,27,3,7</sub> | 10.5 · 10.5<br><sub>o 52% · u 48%</sub> | 6.9<br><sub>-,6,11,6,12</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>-,5,1,2,1</sub> |  | 2.0<br><sub>-,1,5,1,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.6 | 1.9 | 1.9 | 22.0 |
| Nate Ament | 98% | 26.8<br><sub>35,14,25,21,13</sub> | 11.4<br><sub>18,2,7,8,0</sub> | 11.5 · 11.5<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>9,1,4,3,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>0,0,1,0,1</sub> |  | 1.5<br><sub>2,0,0,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.4 | 1.5 | 17.6 |
| Kel'el Ware | 98% | 25.6<br><sub>26,22,23,22,20</sub> | 12.4<br><sub>11,6,9,13,7</sub> | 12.5 · 12.5<br><sub>o 49% · u 51%</sub> | 8.3<br><sub>5,8,3,14,7</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>0,3,0,2,2</sub> |  | 1.1<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.6 | 1.3 | 1.7 | 22.4 |
| Cormac Ryan | 52% | 21.5<br><sub>-,-,-,-,-</sub> | 12.2<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.3 | 1.6 | 16.1 |
| Pete Nance | 96% | 21.2<br><sub>28,-,-,-,9</sub> | 8.1<br><sub>7,-,-,-,0</sub> |  | 3.4<br><sub>3,-,-,-,0</sub> |  | 1.6<br><sub>3,-,-,-,0</sub> |  | 1.3<br><sub>1,-,-,-,0</sub> |  | 0.4 | 0.4 | 0.9 | 13.1 |
| AJ Green | 76% | 20.3<br><sub>-,12,-,5,5</sub> | 7.9<br><sub>-,9,-,0,0</sub> |  | 2.0<br><sub>-,0,-,0,1</sub> |  | 1.3<br><sub>-,0,-,0,0</sub> |  | 1.7<br><sub>-,3,-,0,0</sub> |  | 0.4 | 0.1 | 0.8 | 11.2 |
| Ousmane Dieng | 52% | 18.8<br><sub>-,-,-,-,-</sub> | 7.8<br><sub>-,-,-,-,-</sub> |  | 3.2<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 1.3 | 13.2 |
| Kam Jones | 52% | 18.1<br><sub>-,-,-,-,-</sub> | 5.6<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 3.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 1.4 | 11.2 |
| Gary Trent Jr. | 52% | 17.9<br><sub>7,-,5,-,-</sub> | 7.9<br><sub>0,-,0,-,-</sub> |  | 1.3<br><sub>1,-,0,-,-</sub> |  | 1.0<br><sub>0,-,0,-,-</sub> |  | 1.5<br><sub>0,-,0,-,-</sub> |  | 0.6 | 0.1 | 0.7 | 10.1 |
| Caris LeVert | 71% | 16.7<br><sub>11,5,8,12,6</sub> | 6.9<br><sub>3,0,0,2,2</sub> |  | 2.4<br><sub>3,1,0,1,1</sub> |  | 1.9<br><sub>1,0,0,2,0</sub> |  | 0.8<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.4 | 0.9 | 11.2 |
| Jericho Sims | 48% | 14.6<br><sub>10,-,-,-,-</sub> | 3.6<br><sub>0,-,-,-,-</sub> |  | 3.9<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>1,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.8 | 8.6 |

</details>


### PHI @ HOU
Out: Steven Adams (HOU), Dominick Barlow (PHI), Jaylen Brown (PHI), Joel Embiid (PHI), Ariel Hukporti (PHI), LeBron James (PHI), Dean Wade (PHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Adem Bona PTS over 5.5 (6+) | PHI @ HOU | tab | 1.90 | 1.84 | 1.55 | 64.4% | 52.1% | 54.4% | +3.4% | +22.4% | 0.9% |

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 100% | 37.2<br><sub>-,36,35,37,29</sub> | 28.8<br><sub>-,17,22,30,14</sub> | 27.5 · 26.5<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>-,4,2,4,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 6.8<br><sub>-,4,5,6,6</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>-,0,2,3,0</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.4 | 0.5 | 3.0 | 39.2 |
| VJ Edgecombe | 100% | 36.0<br><sub>43,38,35,36,32</sub> | 17.9<br><sub>24,16,12,18,9</sub> | 17.5 · 16.5<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>8,3,7,6,5</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 5.6<br><sub>6,6,7,5,7</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>4,1,1,2,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.6 | 0.5 | 2.6 | 29.8 |
| Jabari Walker | 100% | 31.5<br><sub>13,20,20,17,23</sub> | 13.7<br><sub>6,9,10,7,4</sub> | 10.5 · 10.5<br><sub>o 52% · u 48%</sub> | 8.1<br><sub>5,7,5,2,4</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>2,4,2,1,1</sub> |  | 1.2<br><sub>1,0,0,1,1</sub> |  | 1.0 | 0.3 | 1.4 | 23.9 |
| Kentavious Caldwell-Pope | 100% | 29.9<br><sub>32,35,17,28,21</sub> | 9.1<br><sub>8,11,2,5,8</sub> | 7.5 · 7.5<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>8,1,3,1,0</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.6<br><sub>1,2,1,3,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>2,3,0,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.3 | 1.2 | 14.6 |
| Anfernee Simons | 99% | 29.3<br><sub>38,26,18,15,25</sub> | 15.6<br><sub>18,18,3,6,19</sub> | 15.5 · 15.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>2,0,0,1,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>2,1,0,1,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.6<br><sub>3,4,0,2,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.7 | 0.2 | 1.7 | 20.7 |
| Adem Bona | 100% | 27.4<br><sub>-,-,5,13,14</sub> | 7.3<br><sub>-,-,4,0,0</sub> | – · 5.5<br><sub>o 54% · u 46%</sub> | 7.1<br><sub>-,-,2,6,3</sub> |  | 1.1<br><sub>-,-,0,0,0</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.7 | 1.6 | 1.6 | 15.6 |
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
| Amen Thompson | 100% | 34.8<br><sub>-,31,26,28,36</sub> | 16.8<br><sub>-,15,22,20,18</sub> | 15.5 · 15.5<br><sub>o 51% · u 49%</sub> | 7.7<br><sub>-,9,6,4,10</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 4.1<br><sub>-,3,0,5,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 0.3<br><sub>-,0,0,1,0</sub> | 0.5<br><sub>o 27% · u 73%</sub> | 1.2 | 0.8 | 2.0 | 28.5 |
| Alperen Sengun | 100% | 34.2<br><sub>30,14,36,31,32</sub> | 21.5<br><sub>23,7,28,20,23</sub> | 20.5 · 19.5<br><sub>o 49% · u 51%</sub> | 10.2<br><sub>7,7,11,8,11</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>2,1,10,7,11</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 0.8<br><sub>1,1,1,1,3</sub> | 0.5<br><sub>o 54% · u 46%</sub> | 1.0 | 1.1 | 2.9 | 38.8 |
| Jabari Smith Jr. | 100% | 33.7<br><sub>32,26,32,28,32</sub> | 14.3<br><sub>12,17,21,13,13</sub> | 13.5 · 14.5<br><sub>o 51% · u 49%</sub> | 6.5<br><sub>10,4,4,6,4</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,2,3,2,1</sub> |  | 2.1<br><sub>1,3,3,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.6 | 1.0 | 1.2 | 22.8 |
| Fred VanVleet | 100% | 33.0<br><sub>26,27,33,31,34</sub> | 14.0<br><sub>8,15,25,6,13</sub> | 12.5 · 12.5<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>5,2,1,2,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 5.3<br><sub>6,6,9,4,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>2,3,3,2,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.5 | 1.4 | 22.6 |
| Tari Eason | 99% | 22.1<br><sub>27,25,23,22,15</sub> | 9.1<br><sub>7,11,7,10,7</sub> | 9.5 · 9.5<br><sub>o 52% · u 48%</sub> | 5.2<br><sub>7,4,6,4,2</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.3<br><sub>3,3,1,4,0</sub> |  | 1.0<br><sub>0,1,1,2,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.0 | 0.6 | 1.0 | 15.6 |
| Marcus Smart | 76% | 19.8<br><sub>-,18,23,25,18</sub> | 6.1<br><sub>-,4,3,4,4</sub> | 5.5 · 5.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>-,2,2,3,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.1<br><sub>-,4,2,3,3</sub> |  | 0.8<br><sub>-,1,1,0,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.9 | 0.3 | 1.1 | 10.5 |
| Reed Sheppard | 96% | 18.0<br><sub>19,25,14,17,15</sub> | 7.9<br><sub>5,20,0,5,7</sub> | 6.5 · 7.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>2,4,2,3,1</sub> |  | 2.1<br><sub>2,2,0,5,1</sub> |  | 1.3<br><sub>1,6,0,1,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.4 | 0.8 | 11.7 |
| Clint Capela | 30% | 11.1<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 4.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.7 | 0.5 | 8.2 |
| Bogdan Bogdanovic | 98% | 11.0<br><sub>26,11,5,9,10</sub> | 4.0<br><sub>6,1,0,2,5</sub> |  | 1.3<br><sub>0,3,1,1,0</sub> |  | 1.0<br><sub>1,0,0,2,1</sub> |  | 0.5<br><sub>2,0,0,0,1</sub> |  | 0.3 | 0.1 | 0.5 | 6.3 |
| Oscar Tshiebwe | 72% | 8.3<br><sub>6,11,-,-,-</sub> | 3.3<br><sub>6,4,-,-,-</sub> |  | 3.7<br><sub>6,4,-,-,-</sub> |  | 0.6<br><sub>0,3,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 7.6 |
| Isaiah Crawford | 52% | 6.6<br><sub>21,2,-,-,-</sub> | 2.3<br><sub>11,0,-,-,-</sub> |  | 1.4<br><sub>10,0,-,-,-</sub> |  | 0.3<br><sub>3,0,-,-,-</sub> |  | 0.1<br><sub>1,0,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 4.0 |
| Jae'Sean Tate | 48% | 5.9<br><sub>12,1,-,-,-</sub> | 1.9<br><sub>3,0,-,-,-</sub> |  | 1.4<br><sub>3,0,-,-,-</sub> |  | 0.4<br><sub>2,1,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.7 |
| Bruce Thornton | 52% | 5.8<br><sub>12,1,-,-,-</sub> | 2.5<br><sub>7,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.2 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-11-28/`._
