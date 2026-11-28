# NBA model · Sat 28 Nov 2026 (US date)

Updated **Sun 29 Nov, 07:18 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-11-28/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

2 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| PHI @ HOU | player minutes | Justin Edwards projected 28 min; most in his last 10 games is 13 | minutes 28 vs 4 this season; teammates out: Barlow, Brown, Embiid, James (~139 min a game) |
| PHI @ HOU | player minutes | Jabari Walker projected 31 min; most in his last 10 games is 25 | minutes 31 vs 15 this season; teammates out: Barlow, Brown, Embiid, James (~139 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant PA over 39.5 (40+) | PHI @ HOU | draftkings | 18.80 | 14.99 | 6.95 | 14.4% | 5.0% | 6.7% | +25.5% | +170.3% | 0.4% |
| Kevin Durant PTS over 34.5 (35+) | PHI @ HOU | draftkings | 19.00 | 15.27 | 7.19 | 13.9% | 4.9% | 6.6% | +24.4% | +164.4% | 0.3% |
| Shai Gilgeous-Alexander PRA over 59.5 (60+) | OKC @ MIL | draftkings | 16.20 | 13.23 | 6.38 | 15.7% | 5.8% | 7.6% | +22.5% | +154.1% | 0.4% |
| Kevin Durant PRA over 49.5 (50+) | PHI @ HOU | draftkings | 26.00 | 21.23 | 10.25 | 9.8% | 3.6% | 4.7% | +22.4% | +153.6% | 0.2% |
| Shai Gilgeous-Alexander PRA over 64.5 (65+) | OKC @ MIL | draftkings | 26.00 | 21.28 | 10.30 | 9.7% | 3.6% | 4.7% | +22.2% | +152.3% | 0.2% |
| Kevin Durant PRA over 44.5 (45+) | PHI @ HOU | draftkings | 13.80 | 11.38 | 5.58 | 17.9% | 6.8% | 8.8% | +21.3% | +147.5% | 0.4% |
| Franz Wagner PTS over 44.5 (45+) | ORL @ WAS | draftkings | 30.00 | 25.06 | 12.58 | 8.0% | 3.1% | 4.0% | +19.7% | +138.5% | 0.2% |
| Kevin Durant PR over 44.5 (45+) | PHI @ HOU | draftkings | 24.00 | 20.58 | 10.81 | 9.2% | 3.9% | 4.9% | +16.7% | +121.9% | 0.2% |
| Kevin Durant PA over 34.5 (35+) | PHI @ HOU | draftkings | 8.50 | 7.30 | 3.85 | 26.0% | 11.0% | 13.7% | +16.5% | +120.6% | 0.5% |
| Kevin Durant PR over 39.5 (40+) | PHI @ HOU | draftkings | 12.20 | 10.56 | 5.67 | 17.6% | 7.7% | 9.5% | +15.5% | +115.2% | 0.4% |
| Kevin Durant PTS over 29.5 (30+) | PHI @ HOU | draftkings | 7.70 | 6.81 | 3.81 | 26.2% | 12.1% | 14.7% | +13.1% | +101.9% | 0.5% |
| Shai Gilgeous-Alexander PRA over 54.5 (55+) | OKC @ MIL | draftkings | 8.40 | 7.46 | 4.22 | 23.7% | 11.1% | 13.4% | +12.5% | +98.8% | 0.4% |
| Alex Sarr AST over 3.5 (4+) | ORL @ WAS | draftkings | 11.20 | 9.97 | 5.66 | 17.7% | 8.3% | 10.0% | +12.4% | +98.0% | 0.3% |
| Trae Young AST over 13.5 (14+) | ORL @ WAS | draftkings | 14.80 | 13.33 | 7.77 | 12.9% | 6.3% | 7.5% | +11.0% | +90.4% | 0.2% |
| MIL to win | OKC @ MIL | draftkings | 5.83 | 5.32 | 4.60 | 21.7% | 18.8% | 18.8% | +9.7% | +26.7% | 0.5% |
| Jabari Walker PRA over 34.5 (35+) | PHI @ HOU | draftkings | 17.60 | 16.18 | 9.86 | 10.1% | 5.3% | 6.2% | +8.8% | +78.4% | 0.1% |
| Kevin Durant PR over 34.5 (35+) | PHI @ HOU | draftkings | 5.63 | 5.21 | 3.24 | 30.9% | 16.6% | 19.2% | +8.0% | +73.8% | 0.4% |
| Trae Young AST over 15.5 (16+) | ORL @ WAS | draftkings | 30.00 | 27.86 | 17.48 | 5.7% | 3.1% | 3.6% | +7.6% | +71.6% | 0.1% |
| Jabari Walker PA over 24.5 (25+) | PHI @ HOU | draftkings | 16.20 | 15.08 | 9.51 | 10.5% | 5.8% | 6.6% | +7.4% | +70.3% | 0.1% |
| Jabari Walker PA over 19.5 (20+) | PHI @ HOU | draftkings | 6.33 | 5.95 | 3.83 | 26.1% | 14.8% | 16.8% | +6.4% | +65.1% | 0.3% |
| Trae Young AST over 11.5 (12+) | ORL @ WAS | draftkings | 6.34 | 5.98 | 3.90 | 25.6% | 14.7% | 16.7% | +5.9% | +62.4% | 0.3% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| CHI to win | IND @ CHI | draftkings | 2.02 | T.J. McConnell | 58.6% | 52.3% | +14.1% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant PA over 29.5 (30+) | PHI @ HOU | draftkings | 3.72 | 3.53 | 2.33 | 42.9% | 25.1% | 28.3% | +5.4% | +59.5% | 0.5% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| ORL @ WAS | Sun 29 Nov 09:00 | 115.9–111.8 | ORL 62% | 1.62 / 2.60 | WAS +4.5 | 227.5 | WAS +3.5 covers 48%; o218.5 69% |
| BKN @ CHA | Sun 29 Nov 10:00 | 101.9–113.4 | BKN 21% | 4.83 / 1.26 | CHA -11.5 | 215.5 | CHA -6.5 covers 64%; o212.5 56% |
| IND @ CHI | Sun 29 Nov 12:00 | 115.2–118.3 | IND 41% | 2.41 / 1.71 | CHI -3.5 | 233.5 | CHI +1.5 covers 62%; o231.5 54% |
| OKC @ MIL | Sun 29 Nov 12:00 | 118.1–107.2 | OKC 78% | 1.28 / 4.60 | MIL +11.5 | 225.5 | MIL +13.5 covers 57%; o224.5 52% |
| PHI @ HOU | Sun 29 Nov 12:30 | 107.8–119.9 | PHI 20% | 5.02 / 1.25 | HOU -12.5 | 227.5 | HOU -13.5 covers 46%; o219.5 67% |

### ORL @ WAS
Out: Justin Champagnie (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS), Paolo Banchero (ORL), Colin Castleton (ORL), Jonathan Isaac (ORL), Noah Penda (ORL), Kevin Porter Jr. (ORL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 115.9–111.8 | ORL 62% | 1.62 / 2.60 | WAS +4.5 | 227.5 | WAS +3.5 covers 48%; o218.5 69% |
| Expected (weighted by chance each plays) | 116.2–112.4 | ORL 61% | 1.64 / 2.57 | WAS +4.5 | 228.5 | WAS +3.5 covers 48%; o218.5 70% |
| if Anthony Davis plays | 115.5–113.2 | ORL 56% | 1.77 / 2.30 | WAS +2.5 | 228.5 | WAS +3.5 covers 53%; o218.5 71% |
| if Anthony Black plays | 116.6–111.4 | ORL 64% | 1.55 / 2.81 | WAS +5.5 | 228.5 | WAS +3.5 covers 44%; o218.5 70% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Anthony Davis (WAS) | Questionable | 55% | 35.3 | 24.1 | 11.1 | 2.8 | 0.9 | 1.3 | 1.8 | 2.3 | 37.9 | full tables below |
| Anthony Black (ORL) | Questionable | 55% | 32.4 | 15.1 | 4.4 | 4.5 | 1.5 | 1.8 | 0.7 | 2.3 | 24.0 | full tables below |

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Franz Wagner | 99% | 36.9<br><sub>38,36,36,32,38</sub> | 29.1<br><sub>21,27,35,16,20</sub> | 24.5 · –<br><sub>o 52% · u 48%</sub> | 7.1<br><sub>8,8,5,8,9</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 7.7<br><sub>9,11,7,6,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>0,1,2,0,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.4 | 0.4 | 2.8 | 43.9 |
| Desmond Bane | 99% | 36.5<br><sub>39,38,31,33,34</sub> | 22.6<br><sub>24,15,21,17,21</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>8,3,2,1,1</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.1<br><sub>5,3,3,5,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>3,5,7,3,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.5 | 0.4 | 2.0 | 31.3 |
| Wendell Carter Jr. | 99% | 34.4<br><sub>28,32,35,26,38</sub> | 14.4<br><sub>10,15,8,9,9</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 9.4<br><sub>3,8,8,6,13</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>1,3,2,3,2</sub> |  | 1.0<br><sub>1,2,0,1,1</sub> |  | 1.0 | 0.9 | 1.6 | 26.1 |
| Jalen Suggs | 98% | 32.4<br><sub>25,31,30,22,33</sub> | 13.7<br><sub>12,18,8,9,4</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>6,8,6,4,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>4,4,2,2,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>2,5,2,0,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.9 | 0.6 | 2.6 | 23.6 |
| Tristan da Silva | 91% | 30.8<br><sub>31,27,24,27,33</sub> | 14.2<br><sub>13,12,6,18,16</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 4.3<br><sub>6,2,1,3,3</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>3,0,2,0,1</sub> |  | 2.4<br><sub>3,2,2,4,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.2 | 1.1 | 20.6 |
| Jevon Carter | 91% | 19.0<br><sub>12,16,10,14,19</sub> | 6.8<br><sub>3,6,3,3,9</sub> |  | 1.8<br><sub>2,2,0,2,0</sub> |  | 2.0<br><sub>1,3,0,2,0</sub> |  | 1.2<br><sub>1,2,1,1,3</sub> |  | 0.9 | 0.2 | 0.6 | 10.7 |
| Goga Bitadze | 96% | 17.0<br><sub>20,20,15,15,13</sub> | 6.2<br><sub>10,8,4,1,2</sub> |  | 5.9<br><sub>6,3,4,4,8</sub> |  | 1.3<br><sub>1,1,1,1,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 0.8 | 13.4 |
| Jase Richardson | 63% | 16.9<br><sub>-,-,-,6,1</sub> | 5.9<br><sub>-,-,-,2,0</sub> |  | 1.9<br><sub>-,-,-,1,0</sub> |  | 1.9<br><sub>-,-,-,1,0</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.7 | 0.2 | 0.7 | 9.7 |
| Nikola Vucevic | 63% | 14.9<br><sub>-,-,23,17,-</sub> | 6.2<br><sub>-,-,15,5,-</sub> |  | 4.3<br><sub>-,-,8,3,-</sub> |  | 1.6<br><sub>-,-,1,3,-</sub> |  | 0.6<br><sub>-,-,3,1,-</sub> |  | 0.3 | 0.4 | 0.7 | 12.1 |
| Jamal Cain | 80% | 13.5<br><sub>15,4,-,9,1</sub> | 5.1<br><sub>2,0,-,2,0</sub> |  | 2.6<br><sub>5,1,-,1,0</sub> |  | 0.6<br><sub>0,0,-,0,0</sub> |  | 0.5<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.2 | 0.6 | 8.4 |
| Alex Morales | 58% | 12.9<br><sub>-,-,-,5,1</sub> | 3.1<br><sub>-,-,-,0,0</sub> |  | 2.3<br><sub>-,-,-,1,0</sub> |  | 1.1<br><sub>-,-,-,2,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 6.4 |

</details>

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa | 98% | 38.0<br><sub>32,38,37,33,41</sub> | 20.2<br><sub>21,23,20,16,20</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 8.0<br><sub>5,12,10,8,11</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>3,2,6,6,7</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>1,0,2,0,2</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.3 | 0.5 | 2.6 | 31.9 |
| Kyshawn George | 99% | 37.1<br><sub>38,40,35,36,38</sub> | 20.2<br><sub>18,20,11,24,24</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>6,2,7,3,9</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>1,4,5,4,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 3.0<br><sub>2,4,1,6,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.2 | 1.1 | 2.6 | 30.2 |
| Trae Young | 99% | 35.7<br><sub>33,32,35,28,35</sub> | 20.0<br><sub>13,11,16,11,17</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>2,1,2,4,0</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 9.5<br><sub>12,8,5,11,12</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>2,1,4,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.2 | 3.4 | 32.4 |
| Alex Sarr | 98% | 27.9<br><sub>31,22,20,26,24</sub> | 12.1<br><sub>6,13,3,10,7</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 6.9<br><sub>4,2,3,9,2</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>1,3,0,2,0</sub> |  | 1.3<br><sub>1,3,1,2,1</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.9 | 1.7 | 1.5 | 21.2 |
| Bilal Coulibaly | 99% | 27.0<br><sub>16,26,24,25,22</sub> | 9.9<br><sub>11,3,2,12,10</sub> | 6.5 · –<br><sub>o 56% · u 44%</sub> | 4.5<br><sub>5,8,5,3,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>0,2,0,1,1</sub> |  | 1.1<br><sub>1,0,0,4,2</sub> |  | 1.2 | 1.0 | 1.2 | 16.0 |
| Khris Middleton | 76% | 21.8<br><sub>18,20,28,20,18</sub> | 7.6<br><sub>9,8,5,6,0</sub> |  | 3.2<br><sub>3,4,2,2,5</sub> |  | 1.9<br><sub>3,1,3,2,0</sub> |  | 0.9<br><sub>2,1,0,2,0</sub> |  | 0.7 | 0.1 | 1.4 | 12.7 |
| Tre Johnson | 97% | 17.8<br><sub>21,8,4,15,8</sub> | 7.6<br><sub>9,0,2,11,0</sub> |  | 1.9<br><sub>1,2,1,2,1</sub> |  | 0.8<br><sub>3,0,0,0,0</sub> |  | 1.0<br><sub>2,0,0,3,0</sub> |  | 0.5 | 0.1 | 0.7 | 10.3 |
| Bub Carrington | 88% | 15.2<br><sub>2,-,6,3,7</sub> | 5.2<br><sub>0,-,3,0,0</sub> |  | 1.7<br><sub>0,-,0,0,2</sub> |  | 1.8<br><sub>0,-,0,0,0</sub> |  | 0.7<br><sub>0,-,1,0,0</sub> |  | 0.4 | 0.2 | 0.9 | 8.7 |
| Deandre Ayton | 99% | 13.3<br><sub>8,9,11,5,5</sub> | 4.1<br><sub>4,0,0,0,0</sub> |  | 4.2<br><sub>0,3,4,2,2</sub> |  | 0.6<br><sub>1,0,1,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.5 | 0.6 | 8.9 |
| Will Riley | 91% | 12.1<br><sub>2,10,6,9,5</sub> | 5.3<br><sub>2,0,0,4,5</sub> |  | 1.5<br><sub>1,3,1,3,0</sub> |  | 0.9<br><sub>0,0,1,1,0</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.4 | 0.1 | 0.6 | 7.8 |
| Anthony Gill | 52% | 11.4<br><sub>2,-,-,3,-</sub> | 4.1<br><sub>2,-,-,0,-</sub> |  | 1.9<br><sub>0,-,-,2,-</sub> |  | 0.8<br><sub>0,-,-,1,-</sub> |  | 0.2<br><sub>0,-,-,0,-</sub> |  | 0.4 | 0.2 | 0.5 | 6.7 |
| Tre Mann | 63% | 7.9<br><sub>2,-,-,3,1</sub> | 3.2<br><sub>2,-,-,0,0</sub> |  | 1.1<br><sub>0,-,-,0,0</sub> |  | 0.9<br><sub>1,-,-,0,1</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 5.2 |

</details>

<details><summary>if Anthony Black plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Franz Wagner (ORL) | 99% | 35.0<br><sub>38,36,36,32,38</sub> | 26.9<br><sub>21,27,35,16,20</sub> | 24.5 · –<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>8,8,5,8,9</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 7.0<br><sub>9,11,7,6,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>0,1,2,0,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.3 | 0.4 | 2.6 | 40.3 |
| Desmond Bane (ORL) | 99% | 33.6<br><sub>39,38,31,33,34</sub> | 20.1<br><sub>24,15,21,17,21</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>8,3,2,1,1</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 3.5<br><sub>5,3,3,5,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>3,5,7,3,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.4 | 0.4 | 1.8 | 27.9 |
| Anthony Black (ORL) | 100% | 32.4<br><sub>33,37,37,35,28</sub> | 15.1<br><sub>20,15,13,14,5</sub> | 13.5 · – | 4.4<br><sub>2,2,7,5,4</sub> | 4.5 | 4.5<br><sub>7,6,6,2,2</sub> | 4.5 | 1.5<br><sub>3,2,2,2,0</sub> | 1.5 | 1.8 | 0.7 | 2.3 | 24.0 |
| Wendell Carter Jr. (ORL) | 99% | 31.5<br><sub>28,32,35,26,38</sub> | 13.1<br><sub>10,15,8,9,9</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 8.7<br><sub>3,8,8,6,13</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>1,3,2,3,2</sub> |  | 0.9<br><sub>1,2,0,1,1</sub> |  | 0.9 | 0.9 | 1.5 | 23.8 |
| Jalen Suggs (ORL) | 98% | 28.7<br><sub>25,31,30,22,33</sub> | 11.6<br><sub>12,18,8,9,4</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>6,8,6,4,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>4,4,2,2,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>2,5,2,0,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.7 | 0.6 | 2.2 | 20.3 |
| Tristan da Silva (ORL) | 91% | 27.3<br><sub>31,27,24,27,33</sub> | 12.4<br><sub>13,12,6,18,16</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>6,2,1,3,3</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>3,0,2,0,1</sub> |  | 2.0<br><sub>3,2,2,4,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.7 | 0.2 | 1.0 | 17.9 |
| Jevon Carter (ORL) | 91% | 14.6<br><sub>12,16,10,14,19</sub> | 5.4<br><sub>3,6,3,3,9</sub> |  | 1.4<br><sub>2,2,0,2,0</sub> |  | 1.5<br><sub>1,3,0,2,0</sub> |  | 0.8<br><sub>1,2,1,1,3</sub> |  | 0.7 | 0.1 | 0.4 | 8.4 |
| Goga Bitadze (ORL) | 96% | 14.5<br><sub>20,20,15,15,13</sub> | 5.6<br><sub>10,8,4,1,2</sub> |  | 5.1<br><sub>6,3,4,4,8</sub> |  | 1.1<br><sub>1,1,1,1,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 0.7 | 11.8 |
| Nikola Vucevic (ORL) | 63% | 11.2<br><sub>-,-,23,17,-</sub> | 4.9<br><sub>-,-,15,5,-</sub> |  | 3.4<br><sub>-,-,8,3,-</sub> |  | 1.3<br><sub>-,-,1,3,-</sub> |  | 0.5<br><sub>-,-,3,1,-</sub> |  | 0.2 | 0.3 | 0.5 | 9.6 |
| Jase Richardson (ORL) | 63% | 11.1<br><sub>-,-,-,6,1</sub> | 3.8<br><sub>-,-,-,2,0</sub> |  | 1.3<br><sub>-,-,-,1,0</sub> |  | 1.2<br><sub>-,-,-,1,0</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.2 | 0.4 | 6.2 |
| Jamal Cain (ORL) | 80% | 8.9<br><sub>15,4,-,9,1</sub> | 3.5<br><sub>2,0,-,2,0</sub> |  | 1.8<br><sub>5,1,-,1,0</sub> |  | 0.4<br><sub>0,0,-,0,0</sub> |  | 0.3<br><sub>0,0,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 5.6 |
| Alex Morales (ORL) | 58% | 8.0<br><sub>-,-,-,5,1</sub> | 2.0<br><sub>-,-,-,0,0</sub> |  | 1.5<br><sub>-,-,-,1,0</sub> |  | 0.7<br><sub>-,-,-,2,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.1 |
| AJ Dybantsa (WAS) | 98% | 38.1<br><sub>32,38,37,33,41</sub> | 20.3<br><sub>21,23,20,16,20</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 8.0<br><sub>5,12,10,8,11</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>3,2,6,6,7</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>1,0,2,0,2</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.3 | 0.5 | 2.5 | 32.0 |
| Kyshawn George (WAS) | 99% | 37.1<br><sub>38,40,35,36,38</sub> | 20.2<br><sub>18,20,11,24,24</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>6,2,7,3,9</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>1,4,5,4,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 3.0<br><sub>2,4,1,6,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.2 | 1.1 | 2.6 | 30.2 |
| Trae Young (WAS) | 99% | 35.7<br><sub>33,32,35,28,35</sub> | 19.9<br><sub>13,11,16,11,17</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>2,1,2,4,0</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 9.5<br><sub>12,8,5,11,12</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>2,1,4,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.2 | 3.4 | 32.3 |
| Alex Sarr (WAS) | 98% | 27.9<br><sub>31,22,20,26,24</sub> | 12.1<br><sub>6,13,3,10,7</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 6.9<br><sub>4,2,3,9,2</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>1,3,0,2,0</sub> |  | 1.3<br><sub>1,3,1,2,1</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.9 | 1.7 | 1.5 | 21.2 |
| Bilal Coulibaly (WAS) | 99% | 26.9<br><sub>16,26,24,25,22</sub> | 9.8<br><sub>11,3,2,12,10</sub> | 6.5 · –<br><sub>o 56% · u 44%</sub> | 4.5<br><sub>5,8,5,3,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>0,2,0,1,1</sub> |  | 1.1<br><sub>1,0,0,4,2</sub> |  | 1.2 | 1.0 | 1.2 | 15.9 |
| Khris Middleton (WAS) | 76% | 21.8<br><sub>18,20,28,20,18</sub> | 7.6<br><sub>9,8,5,6,0</sub> |  | 3.2<br><sub>3,4,2,2,5</sub> |  | 1.9<br><sub>3,1,3,2,0</sub> |  | 0.9<br><sub>2,1,0,2,0</sub> |  | 0.7 | 0.1 | 1.4 | 12.7 |
| Tre Johnson (WAS) | 97% | 17.7<br><sub>21,8,4,15,8</sub> | 7.5<br><sub>9,0,2,11,0</sub> |  | 1.9<br><sub>1,2,1,2,1</sub> |  | 0.8<br><sub>3,0,0,0,0</sub> |  | 1.0<br><sub>2,0,0,3,0</sub> |  | 0.5 | 0.1 | 0.7 | 10.3 |
| Bub Carrington (WAS) | 88% | 15.2<br><sub>2,-,6,3,7</sub> | 5.1<br><sub>0,-,3,0,0</sub> |  | 1.7<br><sub>0,-,0,0,2</sub> |  | 1.8<br><sub>0,-,0,0,0</sub> |  | 0.8<br><sub>0,-,1,0,0</sub> |  | 0.4 | 0.2 | 0.9 | 8.7 |
| Deandre Ayton (WAS) | 99% | 13.2<br><sub>8,9,11,5,5</sub> | 4.1<br><sub>4,0,0,0,0</sub> |  | 4.2<br><sub>0,3,4,2,2</sub> |  | 0.6<br><sub>1,0,1,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.5 | 0.6 | 8.9 |
| Will Riley (WAS) | 91% | 12.0<br><sub>2,10,6,9,5</sub> | 5.2<br><sub>2,0,0,4,5</sub> |  | 1.6<br><sub>1,3,1,3,0</sub> |  | 0.8<br><sub>0,0,1,1,0</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.4 | 0.1 | 0.6 | 7.7 |
| Anthony Gill (WAS) | 52% | 11.5<br><sub>2,-,-,3,-</sub> | 4.2<br><sub>2,-,-,0,-</sub> |  | 1.9<br><sub>0,-,-,2,-</sub> |  | 0.8<br><sub>0,-,-,1,-</sub> |  | 0.2<br><sub>0,-,-,0,-</sub> |  | 0.4 | 0.2 | 0.5 | 6.8 |
| Tre Mann (WAS) | 63% | 7.9<br><sub>2,-,-,3,1</sub> | 3.2<br><sub>2,-,-,0,0</sub> |  | 1.1<br><sub>0,-,-,0,0</sub> |  | 0.9<br><sub>1,-,-,0,1</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.1 | 0.5 | 5.2 |

</details>

<details><summary>if Anthony Davis plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Franz Wagner (ORL) | 99% | 36.8<br><sub>38,36,36,32,38</sub> | 29.2<br><sub>21,27,35,16,20</sub> | 24.5 · –<br><sub>o 52% · u 48%</sub> | 7.1<br><sub>8,8,5,8,9</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 7.6<br><sub>9,11,7,6,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>0,1,2,0,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.4 | 0.4 | 2.8 | 43.9 |
| Desmond Bane (ORL) | 99% | 36.6<br><sub>39,38,31,33,34</sub> | 22.6<br><sub>24,15,21,17,21</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>8,3,2,1,1</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.1<br><sub>5,3,3,5,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>3,5,7,3,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.5 | 0.4 | 2.0 | 31.3 |
| Wendell Carter Jr. (ORL) | 99% | 34.3<br><sub>28,32,35,26,38</sub> | 14.4<br><sub>10,15,8,9,9</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 9.4<br><sub>3,8,8,6,13</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>1,3,2,3,2</sub> |  | 1.0<br><sub>1,2,0,1,1</sub> |  | 1.0 | 0.9 | 1.6 | 26.1 |
| Jalen Suggs (ORL) | 98% | 32.4<br><sub>25,31,30,22,33</sub> | 13.7<br><sub>12,18,8,9,4</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>6,8,6,4,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>4,4,2,2,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>2,5,2,0,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.9 | 0.6 | 2.6 | 23.6 |
| Tristan da Silva (ORL) | 91% | 30.9<br><sub>31,27,24,27,33</sub> | 14.4<br><sub>13,12,6,18,16</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 4.3<br><sub>6,2,1,3,3</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>3,0,2,0,1</sub> |  | 2.4<br><sub>3,2,2,4,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.2 | 1.1 | 20.7 |
| Jevon Carter (ORL) | 91% | 18.9<br><sub>12,16,10,14,19</sub> | 6.8<br><sub>3,6,3,3,9</sub> |  | 1.8<br><sub>2,2,0,2,0</sub> |  | 2.0<br><sub>1,3,0,2,0</sub> |  | 1.1<br><sub>1,2,1,1,3</sub> |  | 0.9 | 0.2 | 0.6 | 10.6 |
| Goga Bitadze (ORL) | 96% | 17.1<br><sub>20,20,15,15,13</sub> | 6.2<br><sub>10,8,4,1,2</sub> |  | 5.9<br><sub>6,3,4,4,8</sub> |  | 1.3<br><sub>1,1,1,1,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 0.8 | 13.5 |
| Jase Richardson (ORL) | 63% | 16.8<br><sub>-,-,-,6,1</sub> | 5.8<br><sub>-,-,-,2,0</sub> |  | 1.9<br><sub>-,-,-,1,0</sub> |  | 1.9<br><sub>-,-,-,1,0</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.7 | 0.2 | 0.7 | 9.6 |
| Nikola Vucevic (ORL) | 63% | 14.8<br><sub>-,-,23,17,-</sub> | 6.2<br><sub>-,-,15,5,-</sub> |  | 4.3<br><sub>-,-,8,3,-</sub> |  | 1.6<br><sub>-,-,1,3,-</sub> |  | 0.6<br><sub>-,-,3,1,-</sub> |  | 0.3 | 0.4 | 0.6 | 12.1 |
| Jamal Cain (ORL) | 80% | 13.5<br><sub>15,4,-,9,1</sub> | 5.1<br><sub>2,0,-,2,0</sub> |  | 2.6<br><sub>5,1,-,1,0</sub> |  | 0.6<br><sub>0,0,-,0,0</sub> |  | 0.5<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.2 | 0.6 | 8.3 |
| Alex Morales (ORL) | 58% | 13.0<br><sub>-,-,-,5,1</sub> | 3.0<br><sub>-,-,-,0,0</sub> |  | 2.3<br><sub>-,-,-,1,0</sub> |  | 1.1<br><sub>-,-,-,2,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 6.4 |
| AJ Dybantsa (WAS) | 98% | 36.3<br><sub>32,38,37,33,41</sub> | 17.5<br><sub>21,23,20,16,20</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 7.6<br><sub>5,12,10,8,11</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>3,2,6,6,7</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>1,0,2,0,2</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.3 | 0.4 | 2.3 | 28.7 |
| Anthony Davis (WAS) | 100% | 35.3<br><sub>35,34,34,33,37</sub> | 24.1<br><sub>23,25,36,22,33</sub> | 23.5 · – | 11.1<br><sub>4,14,11,7,13</sub> | 10.5 | 2.8<br><sub>0,2,3,1,1</sub> | 1.5 | 0.9<br><sub>0,2,0,2,1</sub> | 0.5 | 1.3 | 1.8 | 2.3 | 37.9 |
| Kyshawn George (WAS) | 99% | 35.2<br><sub>38,40,35,36,38</sub> | 17.6<br><sub>18,20,11,24,24</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>6,2,7,3,9</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>1,4,5,4,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.7<br><sub>2,4,1,6,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1 | 1.1 | 2.3 | 26.7 |
| Trae Young (WAS) | 99% | 34.4<br><sub>33,32,35,28,35</sub> | 17.4<br><sub>13,11,16,11,17</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>2,1,2,4,0</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 9.3<br><sub>12,8,5,11,12</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>2,1,4,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.2 | 3.1 | 29.3 |
| Alex Sarr (WAS) | 98% | 26.0<br><sub>31,22,20,26,24</sub> | 10.8<br><sub>6,13,3,10,7</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 6.4<br><sub>4,2,3,9,2</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>1,3,0,2,0</sub> |  | 1.2<br><sub>1,3,1,2,1</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.8 | 1.7 | 1.3 | 19.3 |
| Bilal Coulibaly (WAS) | 99% | 23.6<br><sub>16,26,24,25,22</sub> | 7.9<br><sub>11,3,2,12,10</sub> | 6.5 · –<br><sub>o 56% · u 44%</sub> | 3.9<br><sub>5,8,5,3,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>0,2,0,1,1</sub> |  | 0.8<br><sub>1,0,0,4,2</sub> |  | 1.1 | 0.9 | 1.1 | 13.3 |
| Khris Middleton (WAS) | 76% | 16.9<br><sub>18,20,28,20,18</sub> | 5.5<br><sub>9,8,5,6,0</sub> |  | 2.5<br><sub>3,4,2,2,5</sub> |  | 1.5<br><sub>3,1,3,2,0</sub> |  | 0.6<br><sub>2,1,0,2,0</sub> |  | 0.5 | 0.1 | 1.1 | 9.5 |
| Tre Johnson (WAS) | 97% | 13.4<br><sub>21,8,4,15,8</sub> | 5.2<br><sub>9,0,2,11,0</sub> |  | 1.4<br><sub>1,2,1,2,1</sub> |  | 0.7<br><sub>3,0,0,0,0</sub> |  | 0.6<br><sub>2,0,0,3,0</sub> |  | 0.4 | 0.1 | 0.6 | 7.2 |
| Bub Carrington (WAS) | 88% | 11.6<br><sub>2,-,6,3,7</sub> | 3.6<br><sub>0,-,3,0,0</sub> |  | 1.3<br><sub>0,-,0,0,2</sub> |  | 1.5<br><sub>0,-,0,0,0</sub> |  | 0.4<br><sub>0,-,1,0,0</sub> |  | 0.3 | 0.1 | 0.7 | 6.4 |
| Deandre Ayton (WAS) | 99% | 9.9<br><sub>8,9,11,5,5</sub> | 3.0<br><sub>4,0,0,0,0</sub> |  | 3.2<br><sub>0,3,4,2,2</sub> |  | 0.5<br><sub>1,0,1,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.4 | 0.4 | 6.7 |
| Will Riley (WAS) | 91% | 8.4<br><sub>2,10,6,9,5</sub> | 3.7<br><sub>2,0,0,4,5</sub> |  | 1.1<br><sub>1,3,1,3,0</sub> |  | 0.7<br><sub>0,0,1,1,0</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 0.3 | 0.1 | 0.5 | 5.5 |
| Anthony Gill (WAS) | 52% | 7.1<br><sub>2,-,-,3,-</sub> | 2.6<br><sub>2,-,-,0,-</sub> |  | 1.2<br><sub>0,-,-,2,-</sub> |  | 0.5<br><sub>0,-,-,1,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.3 |
| Tre Mann (WAS) | 63% | 6.0<br><sub>2,-,-,3,1</sub> | 2.7<br><sub>2,-,-,0,0</sub> |  | 0.8<br><sub>0,-,-,0,0</sub> |  | 0.8<br><sub>1,-,-,0,1</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.3 |

</details>


### BKN @ CHA
Out: PJ Hall (CHA), Kon Knueppel (CHA), Dennis Schroder (CHA), Drake Powell (BKN), Nolan Traore (BKN), Moritz Wagner (BKN)

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 33.4<br><sub>27,39,35,39,31</sub> | 20.6<br><sub>17,27,29,28,21</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>0,9,4,9,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>4,6,4,3,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>3,1,2,2,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.2 | 3.1 | 30.5 |
| Michael Porter Jr. | 91% | 32.2<br><sub>27,34,31,34,31</sub> | 18.4<br><sub>5,16,11,12,17</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 5.9<br><sub>3,4,6,11,2</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>1,5,2,4,0</sub> |  | 2.5<br><sub>1,3,0,2,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.3 | 1.9 | 26.2 |
| Mikel Brown Jr. | 98% | 24.9<br><sub>27,24,29,23,25</sub> | 12.3<br><sub>15,18,17,6,21</sub> |  | 2.4<br><sub>1,1,5,2,2</sub> |  | 3.5<br><sub>4,0,7,2,2</sub> |  | 1.8<br><sub>2,3,4,0,4</sub> |  | 0.8 | 0.2 | 2.1 | 18.1 |
| Day'Ron Sharpe | 99% | 24.8<br><sub>22,26,26,31,20</sub> | 9.4<br><sub>6,17,6,11,7</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 7.0<br><sub>5,11,5,14,4</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>1,2,7,5,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 0.3<br><sub>0,0,0,1,0</sub> |  | 1.1 | 0.8 | 1.6 | 19.9 |
| Egor Demin | 98% | 23.9<br><sub>31,21,25,25,17</sub> | 10.5<br><sub>22,6,10,15,7</sub> |  | 2.6<br><sub>4,3,3,3,1</sub> |  | 2.9<br><sub>4,2,4,4,1</sub> |  | 1.7<br><sub>3,0,2,0,1</sub> |  | 0.8 | 0.3 | 1.6 | 16.0 |
| Noah Clowney | 99% | 22.7<br><sub>19,22,26,27,21</sub> | 8.3<br><sub>7,0,13,17,6</sub> |  | 3.5<br><sub>3,2,2,5,3</sub> |  | 1.1<br><sub>1,2,1,1,3</sub> |  | 1.1<br><sub>1,0,3,3,1</sub> |  | 0.6 | 0.5 | 0.9 | 13.0 |
| Danny Wolf | 91% | 21.7<br><sub>23,26,25,19,22</sub> | 8.4<br><sub>6,20,11,5,5</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>6,5,5,0,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>2,2,4,1,3</sub> |  | 1.1<br><sub>1,4,3,1,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.5 | 0.4 | 1.1 | 14.7 |
| Keon Ellis | 96% | 18.7<br><sub>6,8,16,23,17</sub> | 4.2<br><sub>3,0,6,7,0</sub> |  | 1.8<br><sub>1,1,0,2,1</sub> |  | 1.3<br><sub>0,1,0,3,1</sub> |  | 0.5<br><sub>1,0,2,1,0</sub> |  | 0.9 | 0.4 | 0.5 | 7.3 |
| Grant Nelson | 91% | 14.7<br><sub>-,-,8,13,21</sub> | 3.9<br><sub>-,-,2,1,0</sub> |  | 3.4<br><sub>-,-,1,6,5</sub> |  | 1.4<br><sub>-,-,2,0,4</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.6 | 0.9 | 8.6 |
| Chaney Johnson | 83% | 12.8<br><sub>6,-,-,-,12</sub> | 3.7<br><sub>2,-,-,-,7</sub> |  | 1.9<br><sub>2,-,-,-,2</sub> |  | 0.7<br><sub>1,-,-,-,0</sub> |  | 0.3<br><sub>0,-,-,-,1</sub> |  | 0.4 | 0.3 | 0.6 | 6.3 |
| Ben Saraf | 58% | 12.3<br><sub>-,-,-,-,9</sub> | 4.9<br><sub>-,-,-,-,4</sub> |  | 1.4<br><sub>-,-,-,-,2</sub> |  | 1.7<br><sub>-,-,-,-,2</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.1 | 1.2 | 8.0 |
| Terance Mann | 76% | 12.1<br><sub>5,-,3,2,7</sub> | 2.9<br><sub>0,-,0,0,2</sub> |  | 1.4<br><sub>1,-,0,0,0</sub> |  | 1.1<br><sub>0,-,0,0,0</sub> |  | 0.2<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 5.5 |
| Josh Minott | 58% | 9.9<br><sub>4,-,2,-,9</sub> | 4.8<br><sub>0,-,0,-,3</sub> |  | 1.6<br><sub>0,-,0,-,1</sub> |  | 0.5<br><sub>0,-,0,-,0</sub> |  | 0.5<br><sub>0,-,0,-,1</sub> |  | 0.5 | 0.2 | 0.5 | 6.8 |

</details>

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 29.5<br><sub>27,42,39,38,35</sub> | 17.1<br><sub>17,23,12,24,18</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>4,11,10,6,8</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>3,4,3,3,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>3,4,2,3,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.8 | 2.2 | 27.3 |
| Brandon Miller | 99% | 28.2<br><sub>24,32,33,35,34</sub> | 20.8<br><sub>5,28,19,20,35</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>2,2,8,3,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>4,4,3,5,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>1,5,5,4,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.5 | 2.3 | 28.1 |
| Moussa Diabate | 99% | 28.2<br><sub>26,38,30,35,38</sub> | 10.2<br><sub>12,5,21,10,14</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 9.9<br><sub>12,16,15,10,14</sub> | 9.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>2,2,2,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.0 | 1.5 | 22.5 |
| Sion James | 99% | 24.5<br><sub>35,30,32,28,26</sub> | 6.1<br><sub>3,3,9,5,5</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>8,6,1,4,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>4,4,2,4,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.9<br><sub>1,0,1,1,1</sub> |  | 0.9 | 0.1 | 1.1 | 12.7 |
| Grayson Allen | 91% | 23.4<br><sub>25,-,-,-,-</sub> | 12.7<br><sub>12,-,-,-,-</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>5,-,-,-,-</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>4,-,-,-,-</sub> |  | 2.2<br><sub>2,-,-,-,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.3 | 1.7 | 18.8 |
| Coby White | 98% | 22.2<br><sub>20,26,26,28,25</sub> | 15.7<br><sub>21,19,11,21,11</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>0,3,4,3,5</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 4.4<br><sub>1,4,9,2,6</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>2,2,0,5,0</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.6 | 0.2 | 2.3 | 22.9 |
| Christian Anderson | 93% | 19.7<br><sub>18,14,21,25,28</sub> | 9.7<br><sub>16,5,4,25,15</sub> |  | 1.9<br><sub>3,1,1,2,1</sub> |  | 3.1<br><sub>2,4,2,3,4</sub> |  | 1.5<br><sub>4,1,0,6,3</sub> |  | 0.6 | 0.2 | 1.5 | 14.7 |
| Royce O'Neale | 99% | 19.2<br><sub>19,34,21,13,23</sub> | 6.2<br><sub>3,13,9,0,0</sub> |  | 3.1<br><sub>3,4,1,1,6</sub> |  | 1.3<br><sub>1,1,0,1,2</sub> |  | 1.1<br><sub>1,4,3,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 10.6 |
| Grant Williams | 88% | 18.6<br><sub>20,30,-,-,15</sub> | 7.7<br><sub>11,12,-,-,0</sub> |  | 3.1<br><sub>2,4,-,-,1</sub> |  | 1.4<br><sub>1,0,-,-,0</sub> |  | 1.1<br><sub>3,2,-,-,0</sub> |  | 0.6 | 0.4 | 0.9 | 12.3 |
| Ryan Kalkbrenner | 99% | 12.2<br><sub>18,14,17,9,-</sub> | 4.0<br><sub>5,6,6,0,-</sub> |  | 3.4<br><sub>5,3,6,2,-</sub> |  | 0.7<br><sub>1,1,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.9 | 0.6 | 8.1 |
| Tidjane Salaun | 98% | 11.4<br><sub>5,5,13,17,8</sub> | 4.6<br><sub>0,0,4,0,4</sub> |  | 2.6<br><sub>2,1,2,5,1</sub> |  | 0.6<br><sub>0,0,1,1,0</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.3 | 0.1 | 0.5 | 7.8 |
| Hannes Steinbach | 64% | 7.9<br><sub>-,-,-,4,8</sub> | 2.7<br><sub>-,-,-,3,3</sub> |  | 2.2<br><sub>-,-,-,1,3</sub> |  | 0.4<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.2 | 0.3 | 0.4 | 5.4 |
| Liam McNeeley | 58% | 7.8<br><sub>2,-,7,9,-</sub> | 3.4<br><sub>0,-,2,3,-</sub> |  | 1.4<br><sub>0,-,1,2,-</sub> |  | 0.6<br><sub>0,-,0,0,-</sub> |  | 0.3<br><sub>0,-,0,1,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.4 |

</details>


### IND @ CHI
Out: Tobe Awaka (CHI), Norman Powell (CHI), Jaylin Sellers (CHI), Caleb Wilson (CHI), Johnny Furphy (IND), Tyrese Haliburton (IND), Quenton Jackson (IND), Ben Sheppard (IND)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 115.2–118.3 | IND 41% | 2.41 / 1.71 | CHI -3.5 | 233.5 | CHI +1.5 covers 62%; o231.5 54% |
| Expected (weighted by chance each plays) | 115.3–119.3 | IND 39% | 2.56 / 1.64 | CHI -4.5 | 234.5 | CHI +1.5 covers 64%; o231.5 56% |
| if Josh Giddey plays | 114.5–119.9 | IND 36% | 2.82 / 1.55 | CHI -5.5 | 234.5 | CHI +1.5 covers 67%; o231.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dailyn Swain (CHI) | Questionable | 55% | 8.9 | 3.5 | 1.3 | 1.0 | 0.3 | 0.4 | 0.1 | 0.5 | 5.8 | small |
| Josh Giddey (CHI) | Questionable | 55% | 30.9 | 15.4 | 7.8 | 10.1 | 1.6 | 0.9 | 0.6 | 3.0 | 33.3 | full tables below |
| T.J. McConnell (IND) | Questionable | 55% | 14.8 | 7.8 | 2.1 | 4.6 | 0.1 | 0.9 | 0.2 | 1.1 | 14.5 | small |

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 93% | 34.0<br><sub>-,26,32,38,26</sub> | 17.7<br><sub>-,12,16,15,14</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>-,3,2,2,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 8.7<br><sub>-,8,8,6,3</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>-,3,2,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.2 | 2.7 | 29.6 |
| Pascal Siakam | 96% | 33.9<br><sub>33,30,33,35,25</sub> | 25.1<br><sub>24,21,25,20,11</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>4,7,6,8,2</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>3,2,1,5,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>2,2,3,2,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.3 | 0.4 | 2.1 | 35.7 |
| Aaron Nesmith | 80% | 30.8<br><sub>29,29,32,-,24</sub> | 13.6<br><sub>2,2,9,-,6</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>3,10,2,-,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>3,7,2,-,0</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.8<br><sub>0,0,0,-,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.5 | 1.3 | 20.2 |
| Ivica Zubac | 91% | 28.2<br><sub>24,27,31,26,24</sub> | 12.7<br><sub>4,21,10,14,5</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 10.9<br><sub>3,10,14,15,16</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>4,2,1,1,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.5 | 25.5 |
| Kelly Oubre Jr. | 93% | 26.6<br><sub>23,23,27,28,17</sub> | 12.7<br><sub>17,17,15,20,8</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>4,6,5,4,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>0,0,0,2,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>2,3,0,4,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.7 | 1.1 | 18.3 |
| Obi Toppin | 91% | 21.8<br><sub>17,26,22,24,15</sub> | 12.6<br><sub>6,17,9,17,2</sub> |  | 4.5<br><sub>1,3,5,6,3</sub> |  | 2.1<br><sub>1,2,1,4,1</sub> |  | 1.4<br><sub>0,2,0,2,0</sub> |  | 0.7 | 0.2 | 1.0 | 19.2 |
| Braden Smith | 88% | 21.2<br><sub>18,11,18,24,21</sub> | 6.7<br><sub>8,5,6,6,2</sub> |  | 2.2<br><sub>5,3,1,2,1</sub> |  | 4.0<br><sub>3,5,4,6,1</sub> |  | 0.6<br><sub>2,1,0,1,0</sub> |  | 1.1 | 0.3 | 1.2 | 12.9 |
| Jalen Slawson | 93% | 18.1<br><sub>12,14,14,20,21</sub> | 5.9<br><sub>5,4,7,16,4</sub> |  | 4.1<br><sub>4,2,3,10,6</sub> |  | 2.0<br><sub>2,2,0,2,4</sub> |  | 0.5<br><sub>1,0,0,3,0</sub> |  | 1.0 | 1.0 | 0.9 | 12.0 |
| Jarace Walker | 91% | 16.6<br><sub>17,11,1,14,15</sub> | 6.9<br><sub>1,8,0,4,6</sub> |  | 3.8<br><sub>3,1,0,8,5</sub> |  | 2.0<br><sub>1,3,0,3,3</sub> |  | 0.8<br><sub>0,1,0,0,0</sub> |  | 0.6 | 0.3 | 0.9 | 12.7 |
| Jay Huff | 80% | 16.2<br><sub>15,1,1,-,22</sub> | 7.4<br><sub>5,0,2,-,18</sub> |  | 3.0<br><sub>3,0,0,-,1</sub> |  | 1.1<br><sub>0,0,0,-,0</sub> |  | 0.9<br><sub>0,0,0,-,2</sub> |  | 0.4 | 1.1 | 0.8 | 11.5 |
| Kobe Brown | 88% | 13.9<br><sub>2,-,-,7,-</sub> | 4.8<br><sub>0,-,-,4,-</sub> |  | 2.6<br><sub>0,-,-,0,-</sub> |  | 1.3<br><sub>0,-,-,1,-</sub> |  | 0.5<br><sub>0,-,-,0,-</sub> |  | 0.5 | 0.2 | 0.6 | 8.7 |
| Larry Nance Jr. | 98% | 12.6<br><sub>9,11,11,4,8</sub> | 4.1<br><sub>3,7,5,0,2</sub> |  | 2.5<br><sub>1,2,3,0,2</sub> |  | 0.9<br><sub>0,0,0,0,2</sub> |  | 0.5<br><sub>1,1,1,0,0</sub> |  | 0.6 | 0.2 | 0.5 | 7.5 |

</details>

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matas Buzelis | 99% | 32.3<br><sub>30,25,38,27,34</sub> | 20.4<br><sub>25,9,21,15,24</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 6.4<br><sub>5,5,5,6,5</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>4,1,3,0,0</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 2.6<br><sub>5,1,4,4,0</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9 | 1.1 | 2.7 | 29.3 |
| Isaac Okoro | 99% | 31.6<br><sub>25,29,42,27,31</sub> | 12.1<br><sub>12,9,11,12,10</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>3,7,1,4,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>4,1,2,3,0</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.5<br><sub>4,1,2,3,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.4 | 1.2 | 18.4 |
| Jalen Smith | 92% | 28.8<br><sub>21,-,34,25,-</sub> | 16.7<br><sub>14,-,26,11,-</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 9.1<br><sub>6,-,4,6,-</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>3,-,1,4,-</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.2<br><sub>2,-,6,1,-</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.9 | 1.4 | 28.2 |
| Buddy Hield | 91% | 27.8<br><sub>19,23,40,27,27</sub> | 15.2<br><sub>11,15,33,17,9</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>1,4,7,5,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>2,0,6,0,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.8<br><sub>3,4,7,4,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.3 | 1.6 | 22.4 |
| Nic Claxton | 98% | 26.4<br><sub>22,29,-,23,29</sub> | 11.4<br><sub>14,11,-,6,10</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 7.0<br><sub>4,7,-,6,2</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>1,1,-,0,0</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.8 | 1.0 | 1.4 | 21.1 |
| Tre Jones | 99% | 24.2<br><sub>16,25,12,27,20</sub> | 14.9<br><sub>10,12,9,16,10</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>2,1,2,4,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 5.9<br><sub>6,7,4,9,8</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 0.5<br><sub>0,0,0,1,0</sub> |  | 1.1 | 0.2 | 1.5 | 24.1 |
| Patrick Williams | 91% | 22.4<br><sub>13,23,16,19,15</sub> | 8.9<br><sub>2,6,2,7,11</sub> |  | 3.6<br><sub>1,3,2,5,1</sub> |  | 1.9<br><sub>2,1,0,2,0</sub> |  | 1.2<br><sub>0,0,0,1,3</sub> |  | 0.8 | 0.4 | 1.1 | 14.3 |
| Jordan Hawkins | 71% | 19.8<br><sub>-,-,14,18,21</sub> | 9.7<br><sub>-,-,6,19,10</sub> |  | 2.6<br><sub>-,-,1,1,3</sub> |  | 1.5<br><sub>-,-,1,2,2</sub> |  | 1.4<br><sub>-,-,2,4,3</sub> |  | 0.6 | 0.3 | 0.8 | 13.8 |
| Zach Collins | 67% | 18.8<br><sub>11,15,17,-,19</sub> | 7.9<br><sub>3,6,5,-,6</sub> |  | 5.2<br><sub>2,2,1,-,3</sub> |  | 2.0<br><sub>0,4,0,-,2</sub> |  | 0.6<br><sub>1,0,1,-,2</sub> |  | 0.6 | 0.5 | 1.1 | 15.2 |
| Leonard Miller | 48% | 15.1<br><sub>7,-,-,-,-</sub> | 7.1<br><sub>4,-,-,-,-</sub> |  | 3.9<br><sub>2,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.5 | 0.4 | 0.8 | 11.9 |
| Noa Essengue | 91% | 14.4<br><sub>15,15,11,4,11</sub> | 6.3<br><sub>5,8,9,6,5</sub> |  | 3.2<br><sub>3,4,4,2,0</sub> |  | 0.8<br><sub>0,0,0,0,2</sub> |  | 0.6<br><sub>0,2,1,1,1</sub> |  | 0.6 | 0.2 | 0.8 | 10.3 |
| Orlando Robinson | 25% | 11.2<br><sub>-,-,-,-,-</sub> | 4.6<br><sub>-,-,-,-,-</sub> |  | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.7 | 9.2 |

</details>

<details><summary>if Josh Giddey plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matas Buzelis (CHI) | 99% | 31.1<br><sub>30,25,38,27,34</sub> | 19.0<br><sub>25,9,21,15,24</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>5,5,5,6,5</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>4,1,3,0,0</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 2.5<br><sub>5,1,4,4,0</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.8 | 1.1 | 2.2 | 27.3 |
| Josh Giddey (CHI) | 100% | 30.9<br><sub>28,23,41,22,34</sub> | 15.4<br><sub>18,2,23,4,12</sub> | 12.5 · – | 7.8<br><sub>14,6,14,2,11</sub> | 6.5 | 10.1<br><sub>9,7,22,11,7</sub> | 8.5 | 1.6<br><sub>1,0,2,0,0</sub> | 1.5 | 0.9 | 0.6 | 3.0 | 33.3 |
| Isaac Okoro (CHI) | 99% | 29.2<br><sub>25,29,42,27,31</sub> | 10.9<br><sub>12,9,11,12,10</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>3,7,1,4,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>4,1,2,3,0</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.4<br><sub>4,1,2,3,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.4 | 0.9 | 16.3 |
| Jalen Smith (CHI) | 92% | 27.0<br><sub>21,-,34,25,-</sub> | 15.0<br><sub>14,-,26,11,-</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 8.6<br><sub>6,-,4,6,-</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>3,-,1,4,-</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>2,-,6,1,-</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.9 | 1.1 | 25.5 |
| Buddy Hield (CHI) | 91% | 25.4<br><sub>19,23,40,27,27</sub> | 14.1<br><sub>11,15,33,17,9</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>1,4,7,5,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>2,0,6,0,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>3,4,7,4,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.3 | 1.2 | 20.3 |
| Nic Claxton (CHI) | 98% | 24.0<br><sub>22,29,-,23,29</sub> | 10.3<br><sub>14,11,-,6,10</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 6.4<br><sub>4,7,-,6,2</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>1,1,-,0,0</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.8 | 0.9 | 1.1 | 18.9 |
| Tre Jones (CHI) | 99% | 22.1<br><sub>16,25,12,27,20</sub> | 13.4<br><sub>10,12,9,16,10</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>2,1,2,4,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 4.9<br><sub>6,7,4,9,8</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 0.5<br><sub>0,0,0,1,0</sub> |  | 1.1 | 0.2 | 1.4 | 21.3 |
| Patrick Williams (CHI) | 91% | 19.2<br><sub>13,23,16,19,15</sub> | 7.2<br><sub>2,6,2,7,11</sub> |  | 3.0<br><sub>1,3,2,5,1</sub> |  | 1.5<br><sub>2,1,0,2,0</sub> |  | 0.9<br><sub>0,0,0,1,3</sub> |  | 0.7 | 0.4 | 0.9 | 11.7 |
| Jordan Hawkins (CHI) | 71% | 16.5<br><sub>-,-,14,18,21</sub> | 7.6<br><sub>-,-,6,19,10</sub> |  | 2.1<br><sub>-,-,1,1,3</sub> |  | 1.2<br><sub>-,-,1,2,2</sub> |  | 1.1<br><sub>-,-,2,4,3</sub> |  | 0.5 | 0.3 | 0.6 | 11.0 |
| Zach Collins (CHI) | 67% | 16.4<br><sub>11,15,17,-,19</sub> | 6.8<br><sub>3,6,5,-,6</sub> |  | 4.6<br><sub>2,2,1,-,3</sub> |  | 1.6<br><sub>0,4,0,-,2</sub> |  | 0.5<br><sub>1,0,1,-,2</sub> |  | 0.5 | 0.5 | 0.9 | 13.0 |
| Noa Essengue (CHI) | 91% | 11.9<br><sub>15,15,11,4,11</sub> | 5.4<br><sub>5,8,9,6,5</sub> |  | 2.7<br><sub>3,4,4,2,0</sub> |  | 0.6<br><sub>0,0,0,0,2</sub> |  | 0.5<br><sub>0,2,1,1,1</sub> |  | 0.5 | 0.2 | 0.7 | 8.7 |
| Leonard Miller (CHI) | 48% | 11.3<br><sub>7,-,-,-,-</sub> | 5.5<br><sub>4,-,-,-,-</sub> |  | 2.9<br><sub>2,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.6 | 9.1 |
| Orlando Robinson (CHI) | 25% | 8.4<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 6.9 |
| Andrew Nembhard (IND) | 93% | 34.0<br><sub>-,26,32,38,26</sub> | 17.6<br><sub>-,12,16,15,14</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>-,3,2,2,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 8.7<br><sub>-,8,8,6,3</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>-,3,2,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.2 | 2.6 | 29.5 |
| Pascal Siakam (IND) | 96% | 33.9<br><sub>33,30,33,35,25</sub> | 24.9<br><sub>24,21,25,20,11</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>4,7,6,8,2</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>3,2,1,5,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>2,2,3,2,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.3 | 0.4 | 2.1 | 35.6 |
| Aaron Nesmith (IND) | 80% | 30.8<br><sub>29,29,32,-,24</sub> | 13.6<br><sub>2,2,9,-,6</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>3,10,2,-,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>3,7,2,-,0</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.8<br><sub>0,0,0,-,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.5 | 1.3 | 20.2 |
| Ivica Zubac (IND) | 91% | 28.1<br><sub>24,27,31,26,24</sub> | 12.7<br><sub>4,21,10,14,5</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 10.9<br><sub>3,10,14,15,16</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>4,2,1,1,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.5 | 25.4 |
| Kelly Oubre Jr. (IND) | 93% | 26.6<br><sub>23,23,27,28,17</sub> | 12.7<br><sub>17,17,15,20,8</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>4,6,5,4,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>0,0,0,2,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>2,3,0,4,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.6 | 1.1 | 18.2 |
| Obi Toppin (IND) | 91% | 21.8<br><sub>17,26,22,24,15</sub> | 12.6<br><sub>6,17,9,17,2</sub> |  | 4.5<br><sub>1,3,5,6,3</sub> |  | 2.1<br><sub>1,2,1,4,1</sub> |  | 1.4<br><sub>0,2,0,2,0</sub> |  | 0.7 | 0.2 | 1.1 | 19.2 |
| Braden Smith (IND) | 88% | 21.2<br><sub>18,11,18,24,21</sub> | 6.7<br><sub>8,5,6,6,2</sub> |  | 2.2<br><sub>5,3,1,2,1</sub> |  | 4.0<br><sub>3,5,4,6,1</sub> |  | 0.6<br><sub>2,1,0,1,0</sub> |  | 1.1 | 0.3 | 1.2 | 12.9 |
| Jalen Slawson (IND) | 93% | 18.1<br><sub>12,14,14,20,21</sub> | 5.8<br><sub>5,4,7,16,4</sub> |  | 4.2<br><sub>4,2,3,10,6</sub> |  | 2.0<br><sub>2,2,0,2,4</sub> |  | 0.5<br><sub>1,0,0,3,0</sub> |  | 1.0 | 1.0 | 0.9 | 12.0 |
| Jarace Walker (IND) | 91% | 16.5<br><sub>17,11,1,14,15</sub> | 6.8<br><sub>1,8,0,4,6</sub> |  | 3.8<br><sub>3,1,0,8,5</sub> |  | 1.9<br><sub>1,3,0,3,3</sub> |  | 0.8<br><sub>0,1,0,0,0</sub> |  | 0.6 | 0.3 | 0.9 | 12.5 |
| Jay Huff (IND) | 80% | 16.1<br><sub>15,1,1,-,22</sub> | 7.3<br><sub>5,0,2,-,18</sub> |  | 3.0<br><sub>3,0,0,-,1</sub> |  | 1.1<br><sub>0,0,0,-,0</sub> |  | 0.9<br><sub>0,0,0,-,2</sub> |  | 0.4 | 1.1 | 0.8 | 11.4 |
| Kobe Brown (IND) | 88% | 13.9<br><sub>2,-,-,7,-</sub> | 4.9<br><sub>0,-,-,4,-</sub> |  | 2.5<br><sub>0,-,-,0,-</sub> |  | 1.3<br><sub>0,-,-,1,-</sub> |  | 0.5<br><sub>0,-,-,0,-</sub> |  | 0.5 | 0.2 | 0.7 | 8.7 |
| Larry Nance Jr. (IND) | 98% | 12.6<br><sub>9,11,11,4,8</sub> | 4.1<br><sub>3,7,5,0,2</sub> |  | 2.5<br><sub>1,2,3,0,2</sub> |  | 0.9<br><sub>0,0,0,0,2</sub> |  | 0.5<br><sub>1,1,1,0,0</sub> |  | 0.6 | 0.2 | 0.5 | 7.5 |

</details>


### OKC @ MIL
Out: Tyler Herro (MIL), Kasparas Jakucionis (MIL), Jaime Jaquez Jr. (MIL), Kyle Kuzma (MIL), Chet Holmgren (OKC), Aday Mara (OKC), Nikola Topic (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Jaylin Williams (OKC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Myles Turner PTS over 10.5 (11+) | OKC @ MIL | draftkings | 1.98 | 1.94 | 1.67 | 59.9% | 49.8% | 51.6% | +2.2% | +18.5% | 0.5% |

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 35.3<br><sub>36,37,-,38,37</sub> | 34.8<br><sub>34,40,-,38,32</sub> | 31.5 · –<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>5,3,-,5,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 6.1<br><sub>3,8,-,7,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>1,4,-,4,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.4 | 0.9 | 2.5 | 45.2 |
| Ajay Mitchell | 99% | 30.7<br><sub>34,31,22,35,31</sub> | 17.8<br><sub>13,8,17,12,25</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>6,2,3,4,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 4.4<br><sub>6,4,3,3,3</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.3<br><sub>0,1,2,2,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.4 | 0.3 | 1.6 | 26.2 |
| Jared McCain | 99% | 30.5<br><sub>33,30,29,36,28</sub> | 16.5<br><sub>18,18,20,13,9</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>3,3,2,5,1</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 2.1<br><sub>1,0,3,0,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>4,3,2,1,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.2 | 1.4 | 22.0 |
| Isaiah Hartenstein | 99% | 29.1<br><sub>27,28,23,30,31</sub> | 10.7<br><sub>6,5,2,18,8</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 12.6<br><sub>17,8,8,9,16</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 4.7<br><sub>6,4,4,3,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.2 | 0.8 | 1.7 | 28.0 |
| Kenrich Williams | 98% | 25.5<br><sub>23,28,26,26,25</sub> | 10.3<br><sub>10,6,12,20,13</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 5.2<br><sub>5,2,4,9,5</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>1,4,2,2,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>0,1,2,4,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.2 | 0.9 | 17.8 |
| Bennett Stirtz | 99% | 23.0<br><sub>17,25,32,19,24</sub> | 9.1<br><sub>6,18,21,5,6</sub> | 10.5 · –<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>0,2,3,9,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>2,2,5,3,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.7<br><sub>2,4,5,1,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.2 | 0.7 | 13.4 |
| Micah Peavy | 96% | 23.0<br><sub>-,9,31,24,25</sub> | 6.2<br><sub>-,2,9,7,2</sub> |  | 4.7<br><sub>-,2,6,3,7</sub> |  | 0.9<br><sub>-,0,1,2,0</sub> |  | 0.6<br><sub>-,0,1,1,0</sub> |  | 0.9 | 0.3 | 0.7 | 11.8 |
| Alex Caruso | 67% | 21.4<br><sub>9,-,-,-,26</sub> | 8.9<br><sub>5,-,-,-,11</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>0,-,-,-,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.8<br><sub>1,-,-,-,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>0,-,-,-,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.4 | 0.6 | 0.9 | 15.0 |
| Josh Dix | 58% | 17.4<br><sub>-,-,32,16,-</sub> | 4.7<br><sub>-,-,13,0,-</sub> |  | 2.1<br><sub>-,-,5,1,-</sub> |  | 1.1<br><sub>-,-,4,1,-</sub> |  | 0.5<br><sub>-,-,3,0,-</sub> |  | 0.5 | 0.2 | 0.4 | 8.0 |
| Nique Clifford | 76% | 15.2<br><sub>13,15,26,6,12</sub> | 5.3<br><sub>7,4,11,0,0</sub> |  | 2.4<br><sub>0,5,3,0,2</sub> |  | 1.1<br><sub>0,1,0,0,0</sub> |  | 0.4<br><sub>1,0,1,0,0</sub> |  | 0.7 | 0.2 | 0.7 | 8.9 |
| Brooks Barnhizer | 52% | 11.0<br><sub>-,-,19,9,-</sub> | 3.1<br><sub>-,-,8,7,-</sub> |  | 2.6<br><sub>-,-,4,4,-</sub> |  | 0.8<br><sub>-,-,2,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.4 | 0.2 | 0.4 | 6.5 |

</details>

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brayden Burries | 99% | 30.4<br><sub>28,26,29,22,28</sub> | 16.0<br><sub>14,26,14,3,23</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>3,8,10,3,6</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 3.8<br><sub>3,4,4,3,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>2,2,1,0,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.3 | 2.6 | 26.5 |
| Ryan Rollins | 99% | 30.0<br><sub>21,28,22,19,30</sub> | 16.1<br><sub>15,8,6,2,12</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>3,6,1,3,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 5.5<br><sub>6,1,3,3,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>1,0,0,0,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.2 | 0.4 | 3.3 | 26.5 |
| Myles Turner | 99% | 29.2<br><sub>-,26,28,26,29</sub> | 12.6<br><sub>-,5,27,3,7</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 6.9<br><sub>-,6,11,6,12</sub> |  | 2.5<br><sub>-,5,1,2,1</sub> |  | 2.0<br><sub>-,1,5,1,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.6 | 1.9 | 1.9 | 22.0 |
| Nate Ament | 98% | 26.8<br><sub>35,14,25,21,13</sub> | 11.4<br><sub>18,2,7,8,0</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>9,1,4,3,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>0,0,1,0,1</sub> |  | 1.5<br><sub>2,0,0,2,0</sub> |  | 0.7 | 0.4 | 1.5 | 17.6 |
| Kel'el Ware | 98% | 25.6<br><sub>26,22,23,22,20</sub> | 12.4<br><sub>11,6,9,13,7</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 8.3<br><sub>5,8,3,14,7</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>0,3,0,2,2</sub> |  | 1.1<br><sub>2,0,1,1,1</sub> |  | 0.6 | 1.3 | 1.7 | 22.4 |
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

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 107.8–119.9 | PHI 20% | 5.02 / 1.25 | HOU -12.5 | 227.5 | HOU -13.5 covers 46%; o219.5 67% |
| Expected (weighted by chance each plays) | 107.9–119.5 | PHI 21% | 4.76 / 1.27 | HOU -11.5 | 227.5 | HOU -13.5 covers 45%; o219.5 66% |
| if Kentavious Caldwell-Pope plays | 107.9–119.3 | PHI 21% | 4.70 / 1.27 | HOU -11.5 | 227.5 | HOU -13.5 covers 44%; o219.5 66% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kentavious Caldwell-Pope (PHI) | Questionable | 55% | 27.2 | 8.4 | 2.7 | 2.5 | 1.1 | 1.0 | 0.3 | 1.1 | 13.6 | full tables below |

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 91% | 36.8<br><sub>-,36,35,37,29</sub> | 28.8<br><sub>-,17,22,30,14</sub> | 26.5 · –<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>-,4,2,4,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 6.7<br><sub>-,4,5,6,6</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>-,0,2,3,0</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3 | 0.5 | 2.9 | 39.0 |
| VJ Edgecombe | 98% | 35.5<br><sub>43,38,35,36,32</sub> | 19.2<br><sub>24,16,12,18,9</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>8,3,7,6,5</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 5.8<br><sub>6,6,7,5,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>4,1,1,2,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.6 | 0.5 | 2.7 | 31.2 |
| Jabari Walker | 96% | 31.2<br><sub>13,20,20,17,23</sub> | 14.1<br><sub>6,9,10,7,4</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 8.3<br><sub>5,7,5,2,4</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>2,4,2,1,1</sub> |  | 1.2<br><sub>1,0,0,1,1</sub> |  | 1.0 | 0.3 | 1.6 | 24.5 |
| Anfernee Simons | 99% | 30.2<br><sub>38,26,18,15,25</sub> | 17.6<br><sub>18,18,3,6,19</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>2,0,0,1,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>2,1,0,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>3,4,0,2,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.8 | 0.2 | 1.9 | 23.1 |
| Justin Edwards | 58% | 28.0<br><sub>13,-,3,-,7</sub> | 11.9<br><sub>2,-,5,-,3</sub> |  | 3.9<br><sub>1,-,1,-,1</sub> |  | 1.6<br><sub>0,-,0,-,0</sub> |  | 1.6<br><sub>0,-,1,-,1</sub> |  | 1.2 | 0.4 | 1.6 | 17.4 |
| Labaron Philon Jr. | 67% | 27.4<br><sub>17,6,3,-,11</sub> | 11.5<br><sub>10,2,2,-,3</sub> |  | 3.1<br><sub>1,0,1,-,0</sub> |  | 2.9<br><sub>2,0,1,-,2</sub> |  | 1.4<br><sub>2,0,0,-,1</sub> |  | 0.8 | 0.1 | 1.8 | 17.5 |
| Adem Bona | 98% | 26.0<br><sub>-,-,5,13,14</sub> | 7.3<br><sub>-,-,4,0,0</sub> |  | 7.0<br><sub>-,-,2,6,3</sub> |  | 1.1<br><sub>-,-,0,0,0</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.7 | 1.6 | 1.7 | 15.3 |
| Rayan Rupert | 36% | 20.9<br><sub>-,-,-,-,-</sub> | 8.5<br><sub>-,-,-,-,-</sub> |  | 4.0<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 1.2 | 0.2 | 1.4 | 14.2 |
| Tacko Fall | 52% | 20.4<br><sub>10,-,-,-,4</sub> | 5.7<br><sub>2,-,-,-,4</sub> |  | 5.2<br><sub>3,-,-,-,1</sub> |  | 0.9<br><sub>0,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.6 | 1.1 | 0.9 | 11.8 |
| Caleb Love | 48% | 20.0<br><sub>6,-,-,-,-</sub> | 6.7<br><sub>3,-,-,-,-</sub> |  | 2.3<br><sub>1,-,-,-,-</sub> |  | 1.8<br><sub>1,-,-,-,-</sub> |  | 0.9<br><sub>1,-,-,-,-</sub> |  | 0.9 | 0.2 | 0.8 | 10.8 |

</details>

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 99% | 36.0<br><sub>29,32,35,33,33</sub> | 24.4<br><sub>22,21,16,32,20</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 6.1<br><sub>2,2,4,9,10</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.6<br><sub>3,3,4,4,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>2,4,0,4,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.9 | 2.8 | 35.0 |
| Amen Thompson | 88% | 35.1<br><sub>-,31,26,28,36</sub> | 17.2<br><sub>-,15,22,20,18</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 7.7<br><sub>-,9,6,4,10</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 4.0<br><sub>-,3,0,5,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 0.3<br><sub>-,0,0,1,0</sub> | 0.5<br><sub>o 27% · u 73%</sub> | 1.2 | 0.8 | 2.0 | 28.8 |
| Jabari Smith Jr. | 99% | 34.4<br><sub>32,26,32,28,32</sub> | 14.9<br><sub>12,17,21,13,13</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 6.7<br><sub>10,4,4,6,4</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>1,2,3,2,1</sub> |  | 2.1<br><sub>1,3,3,1,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.6 | 1.0 | 1.2 | 23.4 |
| Alperen Sengun | 96% | 34.4<br><sub>30,14,36,31,32</sub> | 21.6<br><sub>23,7,28,20,23</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 10.2<br><sub>7,7,11,8,11</sub> | 9.5<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>2,1,10,7,11</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 0.8<br><sub>1,1,1,1,3</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 1.0 | 1.1 | 2.8 | 39.0 |
| Fred VanVleet | 91% | 33.4<br><sub>26,27,33,31,34</sub> | 14.2<br><sub>8,15,25,6,13</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>5,2,1,2,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 5.3<br><sub>6,6,9,4,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>2,3,3,2,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.5 | 1.4 | 22.8 |
| Tari Eason | 99% | 23.7<br><sub>27,25,23,22,15</sub> | 9.7<br><sub>7,11,7,10,7</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 5.5<br><sub>7,4,6,4,2</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>3,3,1,4,0</sub> |  | 1.1<br><sub>0,1,1,2,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.0 | 0.7 | 1.0 | 16.6 |
| Marcus Smart | 76% | 20.7<br><sub>-,18,23,25,18</sub> | 6.5<br><sub>-,4,3,4,4</sub> | 5.5 · –<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>-,2,2,3,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.2<br><sub>-,4,2,3,3</sub> |  | 0.9<br><sub>-,1,1,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.9 | 0.4 | 1.2 | 11.1 |
| Reed Sheppard | 96% | 18.6<br><sub>19,25,14,17,15</sub> | 8.3<br><sub>5,20,0,5,7</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>2,4,2,3,1</sub> |  | 2.2<br><sub>2,2,0,5,1</sub> |  | 1.4<br><sub>1,6,0,1,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.4 | 0.8 | 12.2 |
| Clint Capela | 30% | 11.9<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 4.4<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.7 | 0.5 | 8.7 |
| Bogdan Bogdanovic | 98% | 11.5<br><sub>26,11,5,9,10</sub> | 4.2<br><sub>6,1,0,2,5</sub> |  | 1.4<br><sub>0,3,1,1,0</sub> |  | 1.0<br><sub>1,0,0,2,1</sub> |  | 0.5<br><sub>2,0,0,0,1</sub> |  | 0.3 | 0.1 | 0.5 | 6.5 |
| Oscar Tshiebwe | 72% | 8.6<br><sub>6,11,-,-,-</sub> | 3.4<br><sub>6,4,-,-,-</sub> |  | 3.8<br><sub>6,4,-,-,-</sub> |  | 0.6<br><sub>0,3,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 7.8 |
| Isaiah Crawford | 52% | 7.1<br><sub>21,2,-,-,-</sub> | 2.4<br><sub>11,0,-,-,-</sub> |  | 1.5<br><sub>10,0,-,-,-</sub> |  | 0.3<br><sub>3,0,-,-,-</sub> |  | 0.2<br><sub>1,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.2 |
| Jae'Sean Tate | 48% | 6.3<br><sub>12,1,-,-,-</sub> | 2.0<br><sub>3,0,-,-,-</sub> |  | 1.4<br><sub>3,0,-,-,-</sub> |  | 0.4<br><sub>2,1,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.8 |
| Bruce Thornton | 52% | 6.0<br><sub>12,1,-,-,-</sub> | 2.6<br><sub>7,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.4 |

</details>

<details><summary>if Kentavious Caldwell-Pope plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant (HOU) | 99% | 35.9<br><sub>29,32,35,33,33</sub> | 24.2<br><sub>22,21,16,32,20</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 6.1<br><sub>2,2,4,9,10</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.6<br><sub>3,3,4,4,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>2,4,0,4,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 1.0 | 2.7 | 34.8 |
| Amen Thompson (HOU) | 88% | 35.1<br><sub>-,31,26,28,36</sub> | 17.1<br><sub>-,15,22,20,18</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 7.7<br><sub>-,9,6,4,10</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 4.0<br><sub>-,3,0,5,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 0.3<br><sub>-,0,0,1,0</sub> | 0.5<br><sub>o 27% · u 73%</sub> | 1.2 | 0.8 | 2.0 | 28.8 |
| Alperen Sengun (HOU) | 96% | 34.5<br><sub>30,14,36,31,32</sub> | 21.7<br><sub>23,7,28,20,23</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 10.3<br><sub>7,7,11,8,11</sub> | 9.5<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>2,1,10,7,11</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 0.8<br><sub>1,1,1,1,3</sub> | 0.5<br><sub>o 56% · u 44%</sub> | 1.0 | 1.1 | 2.8 | 39.1 |
| Jabari Smith Jr. (HOU) | 99% | 34.3<br><sub>32,26,32,28,32</sub> | 14.7<br><sub>12,17,21,13,13</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 6.7<br><sub>10,4,4,6,4</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>1,2,3,2,1</sub> |  | 2.1<br><sub>1,3,3,1,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.6 | 1.0 | 1.2 | 23.2 |
| Fred VanVleet (HOU) | 91% | 33.3<br><sub>26,27,33,31,34</sub> | 14.2<br><sub>8,15,25,6,13</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>5,2,1,2,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 5.3<br><sub>6,6,9,4,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>2,3,3,2,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.5 | 1.4 | 22.8 |
| Tari Eason (HOU) | 99% | 23.5<br><sub>27,25,23,22,15</sub> | 9.6<br><sub>7,11,7,10,7</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 5.4<br><sub>7,4,6,4,2</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>3,3,1,4,0</sub> |  | 1.1<br><sub>0,1,1,2,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.0 | 0.7 | 1.0 | 16.4 |
| Marcus Smart (HOU) | 76% | 20.7<br><sub>-,18,23,25,18</sub> | 6.5<br><sub>-,4,3,4,4</sub> | 5.5 · –<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>-,2,2,3,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.2<br><sub>-,4,2,3,3</sub> |  | 0.9<br><sub>-,1,1,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 0.4 | 1.2 | 11.0 |
| Reed Sheppard (HOU) | 96% | 18.6<br><sub>19,25,14,17,15</sub> | 8.2<br><sub>5,20,0,5,7</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>2,4,2,3,1</sub> |  | 2.2<br><sub>2,2,0,5,1</sub> |  | 1.4<br><sub>1,6,0,1,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.5 | 0.8 | 12.2 |
| Clint Capela (HOU) | 30% | 11.9<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 4.5<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.7 | 0.6 | 8.7 |
| Bogdan Bogdanovic (HOU) | 98% | 11.6<br><sub>26,11,5,9,10</sub> | 4.2<br><sub>6,1,0,2,5</sub> |  | 1.4<br><sub>0,3,1,1,0</sub> |  | 1.0<br><sub>1,0,0,2,1</sub> |  | 0.5<br><sub>2,0,0,0,1</sub> |  | 0.3 | 0.1 | 0.5 | 6.5 |
| Oscar Tshiebwe (HOU) | 72% | 8.7<br><sub>6,11,-,-,-</sub> | 3.5<br><sub>6,4,-,-,-</sub> |  | 3.8<br><sub>6,4,-,-,-</sub> |  | 0.6<br><sub>0,3,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 7.8 |
| Isaiah Crawford (HOU) | 52% | 7.1<br><sub>21,2,-,-,-</sub> | 2.4<br><sub>11,0,-,-,-</sub> |  | 1.4<br><sub>10,0,-,-,-</sub> |  | 0.3<br><sub>3,0,-,-,-</sub> |  | 0.2<br><sub>1,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.2 |
| Jae'Sean Tate (HOU) | 48% | 6.2<br><sub>12,1,-,-,-</sub> | 1.9<br><sub>3,0,-,-,-</sub> |  | 1.4<br><sub>3,0,-,-,-</sub> |  | 0.4<br><sub>2,1,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.8 |
| Bruce Thornton (HOU) | 52% | 5.9<br><sub>12,1,-,-,-</sub> | 2.6<br><sub>7,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.4 |
| Tyrese Maxey (PHI) | 91% | 37.1<br><sub>-,36,35,37,29</sub> | 29.4<br><sub>-,17,22,30,14</sub> | 26.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>-,4,2,4,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 6.8<br><sub>-,4,5,6,6</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>-,0,2,3,0</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3 | 0.5 | 2.9 | 39.9 |
| VJ Edgecombe (PHI) | 98% | 36.1<br><sub>43,38,35,36,32</sub> | 18.4<br><sub>24,16,12,18,9</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>8,3,7,6,5</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 5.7<br><sub>6,6,7,5,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>4,1,1,2,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.6 | 0.5 | 2.6 | 30.3 |
| Jabari Walker (PHI) | 96% | 30.5<br><sub>13,20,20,17,23</sub> | 13.6<br><sub>6,9,10,7,4</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 7.8<br><sub>5,7,5,2,4</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>2,4,2,1,1</sub> |  | 1.2<br><sub>1,0,0,1,1</sub> |  | 1.0 | 0.3 | 1.4 | 23.4 |
| Anfernee Simons (PHI) | 99% | 29.3<br><sub>38,26,18,15,25</sub> | 16.0<br><sub>18,18,3,6,19</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>2,0,0,1,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>2,1,0,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.6<br><sub>3,4,0,2,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.2 | 1.7 | 21.1 |
| Kentavious Caldwell-Pope (PHI) | 100% | 27.2<br><sub>32,35,17,28,21</sub> | 8.4<br><sub>8,11,2,5,8</sub> | 8.5 · – | 2.7<br><sub>8,1,3,1,0</sub> | 3.5 | 2.5<br><sub>1,2,1,3,1</sub> | 2.5 | 1.1<br><sub>2,3,0,1,2</sub> | 1.5 | 1.0 | 0.3 | 1.1 | 13.6 |
| Adem Bona (PHI) | 98% | 23.5<br><sub>-,-,5,13,14</sub> | 6.5<br><sub>-,-,4,0,0</sub> |  | 6.1<br><sub>-,-,2,6,3</sub> |  | 1.0<br><sub>-,-,0,0,0</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.6 | 1.4 | 1.4 | 13.6 |
| Justin Edwards (PHI) | 58% | 22.6<br><sub>13,-,3,-,7</sub> | 9.5<br><sub>2,-,5,-,3</sub> |  | 3.1<br><sub>1,-,1,-,1</sub> |  | 1.4<br><sub>0,-,0,-,0</sub> |  | 1.2<br><sub>0,-,1,-,1</sub> |  | 1.0 | 0.3 | 1.1 | 13.9 |
| Labaron Philon Jr. (PHI) | 67% | 21.6<br><sub>17,6,3,-,11</sub> | 8.6<br><sub>10,2,2,-,3</sub> |  | 2.4<br><sub>1,0,1,-,0</sub> |  | 2.2<br><sub>2,0,1,-,2</sub> |  | 1.1<br><sub>2,0,0,-,1</sub> |  | 0.6 | 0.1 | 1.3 | 13.3 |
| Rayan Rupert (PHI) | 36% | 16.8<br><sub>-,-,-,-,-</sub> | 6.7<br><sub>-,-,-,-,-</sub> |  | 3.1<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 1.0 | 0.1 | 1.2 | 11.1 |
| Tacko Fall (PHI) | 52% | 16.2<br><sub>10,-,-,-,4</sub> | 4.4<br><sub>2,-,-,-,4</sub> |  | 3.9<br><sub>3,-,-,-,1</sub> |  | 0.8<br><sub>0,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.5 | 0.9 | 0.7 | 9.1 |
| Caleb Love (PHI) | 48% | 14.9<br><sub>6,-,-,-,-</sub> | 5.0<br><sub>3,-,-,-,-</sub> |  | 1.7<br><sub>1,-,-,-,-</sub> |  | 1.3<br><sub>1,-,-,-,-</sub> |  | 0.6<br><sub>1,-,-,-,-</sub> |  | 0.6 | 0.1 | 0.6 | 8.0 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-11-28/`._
