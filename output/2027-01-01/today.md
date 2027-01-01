# NBA model · Fri 01 Jan 2027 (US date)

Updated **Fri 01 Jan, 10:33 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2027-01-01/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| DAL @ HOU | player minutes | Walter Clayton Jr. projected 29 min; most in his last 10 games is 21 | minutes 29 vs 16 this season; teammates out: Irving, II, Washington (~78 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trae Young AST over 13.5 (14+) | SAS @ WAS | draftkings | 18.00 | 11.96 | 5.70 | 17.6% | 5.2% | 8.4% | +50.4% | +216.0% | 0.7% |
| Joel Embiid AST over 7.5 (8+) | PHI @ MIL | draftkings | 18.80 | 14.71 | 8.25 | 12.1% | 5.0% | 6.8% | +27.9% | +127.9% | 0.4% |
| Victor Wembanyama PTS over 49.5 (50+) | SAS @ WAS | draftkings | 25.00 | 20.16 | 11.77 | 8.5% | 3.7% | 5.0% | +23.9% | +112.5% | 0.2% |
| Trae Young PRA over 49.5 (50+) | SAS @ WAS | draftkings | 25.00 | 20.41 | 12.09 | 8.3% | 3.7% | 4.9% | +22.5% | +106.8% | 0.2% |
| AJ Dybantsa PRA over 44.5 (45+) | SAS @ WAS | draftkings | 17.00 | 14.10 | 8.52 | 11.7% | 5.5% | 7.1% | +20.6% | +99.5% | 0.3% |
| AJ Dybantsa PTS over 34.5 (35+) | SAS @ WAS | draftkings | 27.00 | 22.68 | 13.94 | 7.2% | 3.5% | 4.4% | +19.1% | +93.7% | 0.2% |
| Victor Wembanyama PRA over 69.5 (70+) | SAS @ WAS | draftkings | 25.00 | 21.23 | 13.24 | 7.5% | 3.7% | 4.7% | +17.9% | +88.8% | 0.2% |
| AJ Dybantsa PR over 39.5 (40+) | SAS @ WAS | draftkings | 14.80 | 12.59 | 7.90 | 12.7% | 6.3% | 7.9% | +17.5% | +87.3% | 0.3% |
| Keyonte George PTS over 34.5 (35+) | BOS @ UTA | draftkings | 24.00 | 20.45 | 12.86 | 7.8% | 3.9% | 4.9% | +17.3% | +86.6% | 0.2% |
| Kevin Durant AST over 7.5 (8+) | DAL @ HOU | draftkings | 19.20 | 16.42 | 10.36 | 9.7% | 4.9% | 6.1% | +17.0% | +85.4% | 0.2% |
| Victor Wembanyama PTS over 44.5 (45+) | SAS @ WAS | draftkings | 12.80 | 10.95 | 6.92 | 14.4% | 7.3% | 9.1% | +16.9% | +85.0% | 0.4% |
| Keyonte George PTS over 29.5 (30+) | BOS @ UTA | draftkings | 11.20 | 9.62 | 6.11 | 16.4% | 8.3% | 10.4% | +16.5% | +83.3% | 0.4% |
| Keyonte George PRA over 44.5 (45+) | BOS @ UTA | draftkings | 13.00 | 11.19 | 7.13 | 14.0% | 7.2% | 8.9% | +16.2% | +82.4% | 0.3% |
| Victor Wembanyama PRA over 64.5 (65+) | SAS @ WAS | draftkings | 15.20 | 13.09 | 8.35 | 12.0% | 6.2% | 7.6% | +16.1% | +82.0% | 0.3% |
| Keyonte George PRA over 49.5 (50+) | BOS @ UTA | draftkings | 24.00 | 21.10 | 13.92 | 7.2% | 3.9% | 4.7% | +13.7% | +72.4% | 0.1% |
| Jaren Jackson Jr. PA over 24.5 (25+) | BOS @ UTA | draftkings | 11.20 | 9.86 | 6.51 | 15.4% | 8.3% | 10.1% | +13.6% | +72.2% | 0.3% |
| Trae Young PTS over 34.5 (35+) | SAS @ WAS | draftkings | 22.00 | 19.61 | 13.17 | 7.6% | 4.2% | 5.1% | +12.3% | +67.1% | 0.1% |
| Jaren Jackson Jr. PTS over 24.5 (25+) | BOS @ UTA | draftkings | 16.60 | 14.81 | 10.01 | 10.0% | 5.6% | 6.8% | +12.0% | +65.8% | 0.2% |
| Jaren Jackson Jr. PRA over 29.5 (30+) | BOS @ UTA | draftkings | 9.00 | 8.04 | 5.43 | 18.4% | 10.4% | 12.4% | +12.0% | +65.7% | 0.4% |
| Kevin Durant AST over 5.5 (6+) | DAL @ HOU | draftkings | 5.59 | 5.03 | 3.43 | 29.1% | 16.7% | 19.9% | +11.2% | +62.9% | 0.6% |
| Trae Young PTS over 29.5 (30+) | SAS @ WAS | draftkings | 10.30 | 9.30 | 6.41 | 15.6% | 9.1% | 10.8% | +10.7% | +60.7% | 0.3% |
| Jaren Jackson Jr. PRA over 34.5 (35+) | BOS @ UTA | draftkings | 19.00 | 17.15 | 11.82 | 8.5% | 4.9% | 5.8% | +10.7% | +60.7% | 0.1% |
| Keyonte George PRA over 39.5 (40+) | BOS @ UTA | draftkings | 6.40 | 5.79 | 4.00 | 25.0% | 14.6% | 17.3% | +10.5% | +60.1% | 0.5% |
| Victor Wembanyama PRA over 59.5 (60+) | SAS @ WAS | draftkings | 8.60 | 7.80 | 5.41 | 18.5% | 10.9% | 12.8% | +10.2% | +58.9% | 0.3% |
| AJ Dybantsa PR over 44.5 (45+) | SAS @ WAS | draftkings | 26.00 | 23.70 | 16.61 | 6.0% | 3.6% | 4.2% | +9.6% | +56.5% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa PRA over 34.5 (35+) | SAS @ WAS | draftkings | 3.92 | Alex Sarr | 43.9% | 37.8% | +7.7% |
| Alex Sarr PA over 19.5 (20+) | SAS @ WAS | draftkings | 3.87 | Alex Sarr | void | 41.0% | +5.2% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trae Young AST over 9.5 (10+) | SAS @ WAS | draftkings | 3.45 | 2.99 | 1.92 | 52.0% | 27.1% | 33.5% | +15.5% | +79.4% | 1.6% |
| Trae Young RA over 10.5 (11+) | SAS @ WAS | draftkings | 1.93 | 1.84 | 1.40 | 71.6% | 48.4% | 54.3% | +5.1% | +38.5% | 1.4% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| SAS @ WAS | Sat 02 Jan 09:00 | 118.8–103.3 | SAS 87% | 1.15 / 7.54 | WAS +15.5 | 222.5 | WAS +12.5 covers 41%; o217.5 60% |
| ORL @ DET | Sat 02 Jan 11:30 | 105.6–111.1 | ORL 35% | 2.87 / 1.53 | DET -5.5 | 216.5 | DET -7.5 covers 44%; o211.5 61% |
| LAC @ TOR | Sat 02 Jan 11:30 | 107.2–108.3 | LAC 47% | 2.13 / 1.89 | TOR -1.5 | 215.5 | TOR -8.5 covers 30%; o217.5 45% |
| PHI @ MIL | Sat 02 Jan 12:00 | 114.9–104.6 | PHI 77% | 1.30 / 4.33 | MIL +10.5 | 219.5 | MIL +11.5 covers 53%; o226.5 35% |
| DAL @ HOU | Sat 02 Jan 12:30 | 109.0–116.2 | DAL 30% | 3.28 / 1.44 | HOU -7.5 | 225.5 | HOU -14.5 covers 30%; o220.5 60% |
| BOS @ UTA | Sat 02 Jan 13:30 | 117.9–107.0 | BOS 78% | 1.28 / 4.57 | UTA +10.5 | 224.5 | UTA +8.5 covers 43%; o225.5 49% |

### SAS @ WAS
Out: Justin Champagnie (WAS), Kyshawn George (WAS), Draymond Green (WAS), Moses Moody (WAS), Kristaps Porzingis (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS), De'Aaron Fox (SAS), Keldon Johnson (SAS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dylan Harper PRA under 30.5 | SAS @ WAS | draftkings | 1.93 | 1.92 | 1.58 | 63.3% | 48.3% | 52.1% | +0.9% | +22.5% | 0.2% |
| AJ Dybantsa AST over 3.5 (4+) | SAS @ WAS | draftkings | 2.24 | 2.23 | 1.86 | 53.7% | 41.8% | 44.9% | +0.5% | +20.2% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 118.8–103.3 | SAS 87% | 1.15 / 7.54 | WAS +15.5 | 222.5 | WAS +12.5 covers 41%; o217.5 60% |
| Expected (weighted by chance each plays) | 118.5–103.8 | SAS 85% | 1.17 / 6.83 | WAS +14.5 | 222.5 | WAS +12.5 covers 44%; o217.5 60% |
| if Alex Sarr plays | 118.4–103.6 | SAS 85% | 1.17 / 6.89 | WAS +14.5 | 222.5 | WAS +12.5 covers 44%; o217.5 60% |
| if Will Riley plays | 119.0–103.3 | SAS 87% | 1.15 / 7.61 | WAS +15.5 | 222.5 | WAS +12.5 covers 41%; o217.5 60% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Alex Sarr (WAS) | Questionable | 55% | 32.9 | 16.4 | 7.5 | 2.3 | 2.0 | 0.9 | 1.8 | 1.5 | 26.2 | full tables below |
| Maliq Brown (SAS) | Day-To-Day | 70% | 6.5 | 0.3 | 1.6 | 0.6 | 0.0 | 0.2 | 0.2 | 0.4 | 2.5 | small |
| Will Riley (WAS) | Questionable | 55% | 28.0 | 12.6 | 3.4 | 2.0 | 1.3 | 0.9 | 0.3 | 1.4 | 18.0 | full tables below |

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama | 99% | 32.3<br><sub>-,34,35,-,28</sub> | 32.0<br><sub>-,25,41,-,25</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 12.7<br><sub>-,16,13,-,9</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 3.0<br><sub>-,0,0,-,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>-,1,2,-,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.3 | 3.4 | 2.5 | 47.8 |
| Stephon Castle | 99% | 31.6<br><sub>31,33,35,28,29</sub> | 18.5<br><sub>25,14,4,24,19</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>3,1,3,4,6</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 7.2<br><sub>6,7,7,4,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>4,3,1,3,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.3 | 2.6 | 30.6 |
| Devin Vassell | 99% | 30.9<br><sub>-,32,37,27,29</sub> | 11.5<br><sub>-,5,15,11,8</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>-,2,7,7,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 3.1<br><sub>-,3,1,5,7</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>-,1,3,2,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.5 | 0.8 | 18.9 |
| Dylan Harper | 99% | 30.3<br><sub>32,35,35,28,33</sub> | 17.9<br><sub>30,21,4,26,20</sub> | 19.5 · –<br><sub>o 46% · u 54%</sub> | 5.1<br><sub>5,8,3,4,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 5.1<br><sub>7,2,9,8,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>2,1,0,4,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.2 | 1.8 | 28.1 |
| Julian Champagnie | 99% | 29.2<br><sub>35,32,35,23,28</sub> | 9.6<br><sub>8,11,7,11,10</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 5.3<br><sub>7,7,5,8,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>4,2,2,2,1</sub> |  | 1.8<br><sub>2,2,2,3,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.4 | 0.8 | 16.8 |
| Tobias Harris | 98% | 24.0<br><sub>26,23,22,28,25</sub> | 10.4<br><sub>16,5,8,11,12</sub> |  | 5.7<br><sub>3,8,8,7,7</sub> |  | 1.8<br><sub>2,4,1,3,1</sub> |  | 1.0<br><sub>3,0,1,2,2</sub> |  | 1.0 | 0.5 | 1.0 | 17.9 |
| Carter Bryant | 99% | 18.9<br><sub>27,17,16,25,21</sub> | 6.6<br><sub>19,8,5,21,18</sub> |  | 3.2<br><sub>8,1,4,3,3</sub> |  | 1.2<br><sub>1,0,0,2,1</sub> |  | 1.0<br><sub>4,1,1,4,3</sub> |  | 0.7 | 0.4 | 0.7 | 11.0 |
| Luke Kornet | 99% | 14.9<br><sub>22,4,13,22,20</sub> | 4.0<br><sub>6,0,4,2,8</sub> |  | 4.4<br><sub>5,1,3,6,6</sub> |  | 1.1<br><sub>3,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.4 | 9.5 |
| Ja'Kobi Gillespie | 91% | 12.4<br><sub>15,13,11,18,18</sub> | 3.5<br><sub>2,2,5,7,3</sub> |  | 1.1<br><sub>1,0,0,5,0</sub> |  | 1.4<br><sub>1,2,0,4,3</sub> |  | 0.4<br><sub>0,0,1,1,1</sub> |  | 0.6 | 0.1 | 0.3 | 6.1 |
| Harrison Barnes | 63% | 9.4<br><sub>6,3,-,18,-</sub> | 3.1<br><sub>0,0,-,6,-</sub> |  | 1.1<br><sub>0,1,-,1,-</sub> |  | 0.7<br><sub>0,0,-,2,-</sub> |  | 0.3<br><sub>0,0,-,2,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.9 |
| Jordan McLaughlin | 80% | 8.9<br><sub>14,4,-,-,8</sub> | 2.5<br><sub>4,0,-,-,0</sub> |  | 1.4<br><sub>1,0,-,-,2</sub> |  | 1.3<br><sub>1,2,-,-,2</sub> |  | 0.1<br><sub>1,0,-,-,0</sub> |  | 0.6 | 0.1 | 0.4 | 5.2 |
| Tarris Reed Jr. | 63% | 8.0<br><sub>21,10,-,17,-</sub> | 2.6<br><sub>6,3,-,7,-</sub> |  | 3.3<br><sub>9,1,-,9,-</sub> |  | 0.4<br><sub>2,0,-,2,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.2 | 0.4 | 0.5 | 6.3 |
| David Jones Garcia | 63% | 6.1<br><sub>10,-,-,7,-</sub> | 2.9<br><sub>2,-,-,6,-</sub> |  | 1.4<br><sub>4,-,-,1,-</sub> |  | 1.1<br><sub>3,-,-,1,-</sub> |  | 0.1<br><sub>0,-,-,1,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.3 |

</details>

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa | 99% | 36.9<br><sub>35,33,34,32,32</sub> | 22.3<br><sub>23,18,25,12,19</sub> | 17.5 · –<br><sub>o 54% · u 46%</sub> | 7.6<br><sub>6,5,3,4,7</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.0<br><sub>5,4,5,3,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>1,1,0,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 0.5 | 3.2 | 33.9 |
| Trae Young | 99% | 35.6<br><sub>34,33,34,34,32</sub> | 21.8<br><sub>12,19,13,24,17</sub> | 17.5 · –<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>4,3,5,5,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 10.0<br><sub>11,6,10,13,9</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>1,2,1,5,2</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.2 | 0.2 | 3.8 | 35.0 |
| Tre Johnson | 99% | 30.9<br><sub>13,24,23,18,28</sub> | 15.1<br><sub>3,15,13,7,12</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>2,3,2,2,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>0,3,2,1,5</sub> |  | 2.2<br><sub>1,3,3,1,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.8 | 0.2 | 1.6 | 20.4 |
| Bilal Coulibaly | 99% | 29.0<br><sub>26,25,19,20,30</sub> | 10.3<br><sub>8,15,0,2,9</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>2,6,1,1,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>0,2,4,2,1</sub> |  | 1.0<br><sub>1,3,0,0,1</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.1 | 0.8 | 1.4 | 16.8 |
| Bub Carrington | 88% | 28.4<br><sub>4,6,23,26,24</sub> | 11.3<br><sub>0,0,9,14,4</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>1,1,2,4,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>0,0,5,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>0,0,3,4,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.7 | 0.2 | 1.7 | 18.1 |
| John Ukomadu | 63% | 27.0<br><sub>-,-,17,14,26</sub> | 10.7<br><sub>-,-,7,8,6</sub> |  | 6.3<br><sub>-,-,6,9,2</sub> |  | 1.9<br><sub>-,-,1,1,2</sub> |  | 1.1<br><sub>-,-,0,2,1</sub> |  | 1.2 | 0.7 | 1.4 | 18.9 |
| Khris Middleton | 52% | 21.8<br><sub>6,9,-,-,-</sub> | 7.9<br><sub>0,0,-,-,-</sub> |  | 3.5<br><sub>1,1,-,-,-</sub> |  | 2.1<br><sub>0,0,-,-,-</sub> |  | 0.8<br><sub>0,0,-,-,-</sub> |  | 0.7 | 0.1 | 1.3 | 13.4 |
| Deandre Ayton | 58% | 20.8<br><sub>-,17,15,-,12</sub> | 7.1<br><sub>-,4,8,-,0</sub> |  | 6.7<br><sub>-,5,5,-,4</sub> |  | 1.0<br><sub>-,1,2,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.4 | 0.6 | 0.8 | 14.8 |
| Tre Mann | 52% | 20.4<br><sub>-,-,-,9,22</sub> | 8.0<br><sub>-,-,-,3,6</sub> |  | 2.7<br><sub>-,-,-,1,5</sub> |  | 2.2<br><sub>-,-,-,1,2</sub> |  | 1.0<br><sub>-,-,-,1,1</sub> |  | 0.8 | 0.2 | 1.0 | 13.0 |
| Anthony Gill | 38% | 16.3<br><sub>-,-,-,-,1</sub> | 5.3<br><sub>-,-,-,-,3</sub> |  | 2.9<br><sub>-,-,-,-,0</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,1</sub> |  | 0.5 | 0.3 | 0.7 | 9.3 |
| Felix Okpara | 52% | 14.4<br><sub>-,-,2,-,-</sub> | 3.9<br><sub>-,-,0,-,-</sub> |  | 3.6<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.5 | 0.6 | 8.3 |

</details>

<details><summary>if Alex Sarr plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama (SAS) | 99% | 32.3<br><sub>-,34,35,-,28</sub> | 32.0<br><sub>-,25,41,-,25</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 12.7<br><sub>-,16,13,-,9</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>-,0,0,-,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>-,1,2,-,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.3 | 3.5 | 2.5 | 47.8 |
| Stephon Castle (SAS) | 99% | 31.6<br><sub>31,33,35,28,29</sub> | 18.4<br><sub>25,14,4,24,19</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>3,1,3,4,6</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 7.2<br><sub>6,7,7,4,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>4,3,1,3,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.3 | 2.6 | 30.5 |
| Devin Vassell (SAS) | 99% | 30.9<br><sub>-,32,37,27,29</sub> | 11.4<br><sub>-,5,15,11,8</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>-,2,7,7,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 3.1<br><sub>-,3,1,5,7</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>-,1,3,2,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.5 | 0.8 | 18.8 |
| Dylan Harper (SAS) | 99% | 30.3<br><sub>32,35,35,28,33</sub> | 18.0<br><sub>30,21,4,26,20</sub> | 19.5 · –<br><sub>o 46% · u 54%</sub> | 5.1<br><sub>5,8,3,4,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 5.1<br><sub>7,2,9,8,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>2,1,0,4,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.2 | 1.8 | 28.2 |
| Julian Champagnie (SAS) | 99% | 29.1<br><sub>35,32,35,23,28</sub> | 9.5<br><sub>8,11,7,11,10</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 5.3<br><sub>7,7,5,8,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>4,2,2,2,1</sub> |  | 1.8<br><sub>2,2,2,3,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.4 | 0.8 | 16.6 |
| Tobias Harris (SAS) | 98% | 23.9<br><sub>26,23,22,28,25</sub> | 10.3<br><sub>16,5,8,11,12</sub> |  | 5.6<br><sub>3,8,8,7,7</sub> |  | 1.8<br><sub>2,4,1,3,1</sub> |  | 0.9<br><sub>3,0,1,2,2</sub> |  | 1.0 | 0.5 | 1.0 | 17.8 |
| Carter Bryant (SAS) | 99% | 18.9<br><sub>27,17,16,25,21</sub> | 6.7<br><sub>19,8,5,21,18</sub> |  | 3.2<br><sub>8,1,4,3,3</sub> |  | 1.2<br><sub>1,0,0,2,1</sub> |  | 1.0<br><sub>4,1,1,4,3</sub> |  | 0.7 | 0.4 | 0.7 | 11.1 |
| Luke Kornet (SAS) | 99% | 14.9<br><sub>22,4,13,22,20</sub> | 4.0<br><sub>6,0,4,2,8</sub> |  | 4.4<br><sub>5,1,3,6,6</sub> |  | 1.1<br><sub>3,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.4 | 9.5 |
| Ja'Kobi Gillespie (SAS) | 91% | 12.4<br><sub>15,13,11,18,18</sub> | 3.6<br><sub>2,2,5,7,3</sub> |  | 1.1<br><sub>1,0,0,5,0</sub> |  | 1.5<br><sub>1,2,0,4,3</sub> |  | 0.4<br><sub>0,0,1,1,1</sub> |  | 0.6 | 0.1 | 0.3 | 6.2 |
| Harrison Barnes (SAS) | 63% | 9.4<br><sub>6,3,-,18,-</sub> | 3.1<br><sub>0,0,-,6,-</sub> |  | 1.1<br><sub>0,1,-,1,-</sub> |  | 0.6<br><sub>0,0,-,2,-</sub> |  | 0.3<br><sub>0,0,-,2,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.9 |
| Jordan McLaughlin (SAS) | 80% | 8.9<br><sub>14,4,-,-,8</sub> | 2.4<br><sub>4,0,-,-,0</sub> |  | 1.4<br><sub>1,0,-,-,2</sub> |  | 1.3<br><sub>1,2,-,-,2</sub> |  | 0.1<br><sub>1,0,-,-,0</sub> |  | 0.6 | 0.1 | 0.4 | 5.2 |
| Tarris Reed Jr. (SAS) | 63% | 8.0<br><sub>21,10,-,17,-</sub> | 2.6<br><sub>6,3,-,7,-</sub> |  | 3.4<br><sub>9,1,-,9,-</sub> |  | 0.4<br><sub>2,0,-,2,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.2 | 0.4 | 0.5 | 6.3 |
| David Jones Garcia (SAS) | 63% | 6.1<br><sub>10,-,-,7,-</sub> | 2.9<br><sub>2,-,-,6,-</sub> |  | 1.4<br><sub>4,-,-,1,-</sub> |  | 1.1<br><sub>3,-,-,1,-</sub> |  | 0.1<br><sub>0,-,-,1,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.3 |
| AJ Dybantsa (WAS) | 99% | 37.8<br><sub>35,33,34,32,32</sub> | 20.8<br><sub>23,18,25,12,19</sub> | 17.5 · –<br><sub>o 54% · u 46%</sub> | 7.6<br><sub>6,5,3,4,7</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.0<br><sub>5,4,5,3,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,1,0,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 0.5 | 3.0 | 32.4 |
| Trae Young (WAS) | 99% | 36.3<br><sub>34,33,34,34,32</sub> | 21.0<br><sub>12,19,13,24,17</sub> | 17.5 · –<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>4,3,5,5,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 10.2<br><sub>11,6,10,13,9</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>1,2,1,5,2</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.2 | 0.2 | 3.6 | 34.4 |
| Alex Sarr (WAS) | 100% | 32.9<br><sub>27,31,32,31,32</sub> | 16.4<br><sub>12,9,24,6,24</sub> | 12.5 · – | 7.5<br><sub>5,4,10,4,4</sub> | 6.5 | 2.3<br><sub>1,2,0,1,1</sub> |  | 2.0<br><sub>2,3,4,2,2</sub> | 1.5 | 0.9 | 1.8 | 1.5 | 26.2 |
| Tre Johnson (WAS) | 99% | 29.4<br><sub>13,24,23,18,28</sub> | 13.3<br><sub>3,15,13,7,12</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>2,3,2,2,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>0,3,2,1,5</sub> |  | 2.0<br><sub>1,3,3,1,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.7 | 0.2 | 1.3 | 18.3 |
| Bilal Coulibaly (WAS) | 99% | 29.1<br><sub>26,25,19,20,30</sub> | 9.6<br><sub>8,15,0,2,9</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>2,6,1,1,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>0,2,4,2,1</sub> |  | 1.0<br><sub>1,3,0,0,1</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.1 | 0.8 | 1.2 | 15.7 |
| Bub Carrington (WAS) | 88% | 26.8<br><sub>4,6,23,26,24</sub> | 9.4<br><sub>0,0,9,14,4</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>1,1,2,4,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>0,0,5,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>0,0,3,4,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.2 | 1.4 | 15.7 |
| John Ukomadu (WAS) | 63% | 24.5<br><sub>-,-,17,14,26</sub> | 8.5<br><sub>-,-,7,8,6</sub> |  | 5.7<br><sub>-,-,6,9,2</sub> |  | 1.7<br><sub>-,-,1,1,2</sub> |  | 0.9<br><sub>-,-,0,2,1</sub> |  | 1.1 | 0.7 | 1.2 | 15.9 |
| Khris Middleton (WAS) | 52% | 18.6<br><sub>6,9,-,-,-</sub> | 6.0<br><sub>0,0,-,-,-</sub> |  | 2.9<br><sub>1,1,-,-,-</sub> |  | 1.6<br><sub>0,0,-,-,-</sub> |  | 0.6<br><sub>0,0,-,-,-</sub> |  | 0.6 | 0.1 | 1.0 | 10.6 |
| Tre Mann (WAS) | 52% | 17.4<br><sub>-,-,-,9,22</sub> | 6.2<br><sub>-,-,-,3,6</sub> |  | 2.3<br><sub>-,-,-,1,5</sub> |  | 1.9<br><sub>-,-,-,1,2</sub> |  | 0.8<br><sub>-,-,-,1,1</sub> |  | 0.7 | 0.1 | 0.8 | 10.4 |
| Deandre Ayton (WAS) | 58% | 17.1<br><sub>-,17,15,-,12</sub> | 5.5<br><sub>-,4,8,-,0</sub> |  | 5.5<br><sub>-,5,5,-,4</sub> |  | 0.8<br><sub>-,1,2,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.4 | 0.4 | 0.7 | 11.8 |
| Anthony Gill (WAS) | 38% | 13.0<br><sub>-,-,-,-,1</sub> | 3.9<br><sub>-,-,-,-,3</sub> |  | 2.3<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,1</sub> |  | 0.4 | 0.2 | 0.5 | 7.1 |
| Felix Okpara (WAS) | 52% | 11.3<br><sub>-,-,2,-,-</sub> | 2.9<br><sub>-,-,0,-,-</sub> |  | 2.7<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.4 | 0.5 | 6.3 |

</details>

<details><summary>if Will Riley plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama (SAS) | 99% | 32.3<br><sub>-,34,35,-,28</sub> | 32.2<br><sub>-,25,41,-,25</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 12.7<br><sub>-,16,13,-,9</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>-,0,0,-,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>-,1,2,-,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.3 | 3.4 | 2.5 | 48.0 |
| Stephon Castle (SAS) | 99% | 31.6<br><sub>31,33,35,28,29</sub> | 18.4<br><sub>25,14,4,24,19</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>3,1,3,4,6</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 7.2<br><sub>6,7,7,4,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>4,3,1,3,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.3 | 2.6 | 30.5 |
| Devin Vassell (SAS) | 99% | 30.9<br><sub>-,32,37,27,29</sub> | 11.5<br><sub>-,5,15,11,8</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>-,2,7,7,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 3.1<br><sub>-,3,1,5,7</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>-,1,3,2,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.5 | 0.8 | 18.9 |
| Dylan Harper (SAS) | 99% | 30.3<br><sub>32,35,35,28,33</sub> | 18.0<br><sub>30,21,4,26,20</sub> | 19.5 · –<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>5,8,3,4,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 5.0<br><sub>7,2,9,8,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>2,1,0,4,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.2 | 1.8 | 28.1 |
| Julian Champagnie (SAS) | 99% | 29.1<br><sub>35,32,35,23,28</sub> | 9.6<br><sub>8,11,7,11,10</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 5.3<br><sub>7,7,5,8,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>4,2,2,2,1</sub> |  | 1.8<br><sub>2,2,2,3,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.4 | 0.8 | 16.7 |
| Tobias Harris (SAS) | 98% | 24.0<br><sub>26,23,22,28,25</sub> | 10.4<br><sub>16,5,8,11,12</sub> |  | 5.7<br><sub>3,8,8,7,7</sub> |  | 1.8<br><sub>2,4,1,3,1</sub> |  | 0.9<br><sub>3,0,1,2,2</sub> |  | 1.0 | 0.5 | 1.0 | 17.9 |
| Carter Bryant (SAS) | 99% | 19.0<br><sub>27,17,16,25,21</sub> | 6.7<br><sub>19,8,5,21,18</sub> |  | 3.2<br><sub>8,1,4,3,3</sub> |  | 1.2<br><sub>1,0,0,2,1</sub> |  | 1.0<br><sub>4,1,1,4,3</sub> |  | 0.7 | 0.4 | 0.7 | 11.2 |
| Luke Kornet (SAS) | 99% | 14.9<br><sub>22,4,13,22,20</sub> | 4.0<br><sub>6,0,4,2,8</sub> |  | 4.4<br><sub>5,1,3,6,6</sub> |  | 1.1<br><sub>3,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.4 | 9.5 |
| Ja'Kobi Gillespie (SAS) | 91% | 12.5<br><sub>15,13,11,18,18</sub> | 3.6<br><sub>2,2,5,7,3</sub> |  | 1.1<br><sub>1,0,0,5,0</sub> |  | 1.4<br><sub>1,2,0,4,3</sub> |  | 0.4<br><sub>0,0,1,1,1</sub> |  | 0.6 | 0.1 | 0.3 | 6.2 |
| Harrison Barnes (SAS) | 63% | 9.5<br><sub>6,3,-,18,-</sub> | 3.1<br><sub>0,0,-,6,-</sub> |  | 1.1<br><sub>0,1,-,1,-</sub> |  | 0.7<br><sub>0,0,-,2,-</sub> |  | 0.3<br><sub>0,0,-,2,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.9 |
| Jordan McLaughlin (SAS) | 80% | 8.9<br><sub>14,4,-,-,8</sub> | 2.4<br><sub>4,0,-,-,0</sub> |  | 1.4<br><sub>1,0,-,-,2</sub> |  | 1.3<br><sub>1,2,-,-,2</sub> |  | 0.1<br><sub>1,0,-,-,0</sub> |  | 0.6 | 0.1 | 0.4 | 5.2 |
| Tarris Reed Jr. (SAS) | 63% | 7.9<br><sub>21,10,-,17,-</sub> | 2.6<br><sub>6,3,-,7,-</sub> |  | 3.3<br><sub>9,1,-,9,-</sub> |  | 0.4<br><sub>2,0,-,2,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.2 | 0.4 | 0.5 | 6.3 |
| David Jones Garcia (SAS) | 63% | 6.2<br><sub>10,-,-,7,-</sub> | 2.9<br><sub>2,-,-,6,-</sub> |  | 1.4<br><sub>4,-,-,1,-</sub> |  | 1.0<br><sub>3,-,-,1,-</sub> |  | 0.1<br><sub>0,-,-,1,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.4 |
| AJ Dybantsa (WAS) | 99% | 37.4<br><sub>35,33,34,32,32</sub> | 21.1<br><sub>23,18,25,12,19</sub> | 17.5 · –<br><sub>o 54% · u 46%</sub> | 7.5<br><sub>6,5,3,4,7</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.0<br><sub>5,4,5,3,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,1,0,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 0.5 | 3.0 | 32.5 |
| Trae Young (WAS) | 99% | 35.6<br><sub>34,33,34,34,32</sub> | 21.0<br><sub>12,19,13,24,17</sub> | 17.5 · –<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>4,3,5,5,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 10.0<br><sub>11,6,10,13,9</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>1,2,1,5,2</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.2 | 0.2 | 3.5 | 34.2 |
| Tre Johnson (WAS) | 99% | 28.7<br><sub>13,24,23,18,28</sub> | 13.4<br><sub>3,15,13,7,12</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>2,3,2,2,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>0,3,2,1,5</sub> |  | 2.0<br><sub>1,3,3,1,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.7 | 0.1 | 1.4 | 18.3 |
| Will Riley (WAS) | 100% | 28.0<br><sub>26,26,42,22,-</sub> | 12.6<br><sub>13,6,24,6,-</sub> | 10.5 · – | 3.4<br><sub>4,1,9,2,-</sub> | 2.5 | 2.0<br><sub>2,3,2,3,-</sub> |  | 1.3<br><sub>1,1,4,1,-</sub> | 1.5 | 0.9 | 0.3 | 1.4 | 18.0 |
| Bilal Coulibaly (WAS) | 99% | 27.9<br><sub>26,25,19,20,30</sub> | 9.4<br><sub>8,15,0,2,9</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>2,6,1,1,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>0,2,4,2,1</sub> |  | 0.9<br><sub>1,3,0,0,1</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.1 | 0.7 | 1.2 | 15.3 |
| Bub Carrington (WAS) | 88% | 25.9<br><sub>4,6,23,26,24</sub> | 9.7<br><sub>0,0,9,14,4</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>1,1,2,4,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>0,0,5,2,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>0,0,3,4,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.2 | 1.4 | 16.0 |
| John Ukomadu (WAS) | 63% | 24.7<br><sub>-,-,17,14,26</sub> | 9.1<br><sub>-,-,7,8,6</sub> |  | 5.7<br><sub>-,-,6,9,2</sub> |  | 1.7<br><sub>-,-,1,1,2</sub> |  | 0.9<br><sub>-,-,0,2,1</sub> |  | 1.1 | 0.7 | 1.2 | 16.5 |
| Deandre Ayton (WAS) | 58% | 18.8<br><sub>-,17,15,-,12</sub> | 6.3<br><sub>-,4,8,-,0</sub> |  | 6.1<br><sub>-,5,5,-,4</sub> |  | 0.9<br><sub>-,1,2,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.4 | 0.5 | 0.7 | 13.2 |
| Khris Middleton (WAS) | 52% | 18.8<br><sub>6,9,-,-,-</sub> | 6.5<br><sub>0,0,-,-,-</sub> |  | 3.0<br><sub>1,1,-,-,-</sub> |  | 1.7<br><sub>0,0,-,-,-</sub> |  | 0.7<br><sub>0,0,-,-,-</sub> |  | 0.6 | 0.1 | 1.1 | 11.2 |
| Tre Mann (WAS) | 52% | 16.4<br><sub>-,-,-,9,22</sub> | 5.9<br><sub>-,-,-,3,6</sub> |  | 2.2<br><sub>-,-,-,1,5</sub> |  | 1.8<br><sub>-,-,-,1,2</sub> |  | 0.7<br><sub>-,-,-,1,1</sub> |  | 0.7 | 0.1 | 0.8 | 9.9 |
| Anthony Gill (WAS) | 38% | 13.8<br><sub>-,-,-,-,1</sub> | 4.3<br><sub>-,-,-,-,3</sub> |  | 2.5<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,1</sub> |  | 0.4 | 0.2 | 0.5 | 7.7 |
| Felix Okpara (WAS) | 52% | 11.9<br><sub>-,-,2,-,-</sub> | 3.1<br><sub>-,-,0,-,-</sub> |  | 3.0<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.4 | 0.5 | 6.8 |

</details>


### ORL @ DET
Out: John Collins (DET), Cade Cunningham (DET), Taurean Prince (DET), Paolo Banchero (ORL), Goga Bitadze (ORL), Jonathan Isaac (ORL), Noah Penda (ORL), Franz Wagner (ORL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Isaiah Joe 3PM under 2.5 | ORL @ DET | draftkings | 2.22 | 2.21 | 1.83 | 54.5% | 42.1% | 45.3% | +0.5% | +21.1% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 105.6–111.1 | ORL 35% | 2.87 / 1.53 | DET -5.5 | 216.5 | DET -7.5 covers 44%; o211.5 61% |
| Expected (weighted by chance each plays) | 105.6–111.2 | ORL 34% | 2.90 / 1.53 | DET -5.5 | 216.5 | DET -7.5 covers 44%; o211.5 61% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Elijah Harkless (DET) | Questionable | 55% | 8.2 | 2.6 | 0.9 | 1.6 | 0.1 | 0.4 | 0.1 | 0.6 | 5.2 | small |

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Desmond Bane | 99% | 34.4<br><sub>27,39,38,29,27</sub> | 19.9<br><sub>30,28,29,19,3</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>2,3,2,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>2,4,6,3,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.1<br><sub>7,4,3,3,0</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.5 | 2.2 | 27.0 |
| Tristan da Silva | 99% | 33.9<br><sub>31,39,35,28,35</sub> | 14.2<br><sub>13,10,17,16,10</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>4,6,3,3,8</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>2,3,0,2,1</sub> |  | 2.4<br><sub>3,2,3,2,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.3 | 1.6 | 20.6 |
| Anthony Black | 99% | 32.4<br><sub>28,34,37,36,30</sub> | 13.4<br><sub>11,19,18,20,5</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>5,3,7,7,5</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 4.4<br><sub>4,3,6,5,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.3<br><sub>1,3,1,1,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.6 | 0.8 | 2.7 | 22.4 |
| Wendell Carter Jr. | 99% | 32.1<br><sub>26,35,36,28,28</sub> | 11.2<br><sub>15,10,7,13,6</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 8.3<br><sub>7,3,12,8,6</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>2,2,4,6,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9<br><sub>0,1,1,2,0</sub> |  | 0.8 | 0.8 | 1.5 | 21.5 |
| Jalen Suggs | 99% | 31.7<br><sub>25,35,33,31,32</sub> | 15.0<br><sub>22,15,8,9,10</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>2,7,7,2,3</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>11,9,3,3,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>2,3,1,1,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.7 | 0.6 | 3.2 | 24.9 |
| Nikola Vucevic | 97% | 24.6<br><sub>26,25,28,26,25</sub> | 9.0<br><sub>18,16,7,2,11</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 7.1<br><sub>7,8,12,7,7</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>3,1,4,4,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0<br><sub>2,3,1,0,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.6 | 0.6 | 1.1 | 18.4 |
| Kevin Porter Jr. | 96% | 20.8<br><sub>19,15,5,24,24</sub> | 11.3<br><sub>12,10,3,27,19</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>3,2,2,8,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 3.3<br><sub>2,3,0,4,4</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 0.7<br><sub>1,0,1,4,0</sub> |  | 1.1 | 0.3 | 2.0 | 18.2 |
| Jamal Cain | 83% | 17.9<br><sub>6,1,11,16,24</sub> | 6.0<br><sub>5,0,5,4,9</sub> |  | 3.6<br><sub>5,1,5,1,5</sub> |  | 0.7<br><sub>0,0,1,0,1</sub> |  | 0.6<br><sub>1,0,1,0,0</sub> |  | 0.5 | 0.3 | 0.8 | 10.3 |
| Jevon Carter | 91% | 12.4<br><sub>17,4,17,11,4</sub> | 3.9<br><sub>0,0,0,0,2</sub> |  | 1.2<br><sub>4,0,1,1,0</sub> |  | 1.2<br><sub>1,2,0,1,0</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.1 | 0.4 | 6.3 |
| Jase Richardson | 64% | 10.9<br><sub>12,-,-,-,4</sub> | 3.8<br><sub>3,-,-,-,0</sub> |  | 1.1<br><sub>0,-,-,-,0</sub> |  | 1.2<br><sub>3,-,-,-,1</sub> |  | 0.3<br><sub>1,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.5 | 6.1 |
| Colin Castleton | 64% | 7.7<br><sub>17,12,-,5,4</sub> | 2.5<br><sub>2,6,-,0,4</sub> |  | 2.1<br><sub>3,6,-,0,0</sub> |  | 0.5<br><sub>1,1,-,0,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.2 | 0.4 | 5.1 |
| Alex Morales | 66% | 7.5<br><sub>6,1,-,5,4</sub> | 1.9<br><sub>5,0,-,3,0</sub> |  | 1.2<br><sub>0,0,-,1,0</sub> |  | 0.5<br><sub>1,0,-,0,0</sub> |  | 0.1<br><sub>0,0,-,1,0</sub> |  | 0.2 | 0.1 | 0.4 | 3.6 |

</details>

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 32.7<br><sub>36,21,37,29,33</sub> | 15.3<br><sub>21,10,9,9,15</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>5,4,4,0,4</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 5.3<br><sub>6,4,13,5,7</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>5,2,0,1,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.1 | 0.2 | 1.9 | 23.9 |
| Duncan Robinson | 99% | 30.4<br><sub>33,22,31,31,26</sub> | 14.4<br><sub>22,8,16,12,11</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>5,1,2,4,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>2,5,2,2,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.7<br><sub>5,2,4,4,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.3 | 1.0 | 19.3 |
| Isaiah Joe | 99% | 29.7<br><sub>30,24,32,32,31</sub> | 14.6<br><sub>14,17,28,13,20</sub> | 15.5 · –<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>0,1,0,5,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>8,2,3,3,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>4,2,7,1,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.4 | 0.2 | 1.2 | 20.3 |
| Ausar Thompson | 99% | 29.4<br><sub>31,23,24,37,23</sub> | 11.5<br><sub>12,7,12,10,10</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 7.5<br><sub>5,8,3,15,6</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>13,2,5,9,5</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 0.1<br><sub>0,1,0,0,0</sub> |  | 1.8 | 1.2 | 1.8 | 24.3 |
| Kevin Huerter | 99% | 26.9<br><sub>25,25,29,32,24</sub> | 11.0<br><sub>8,12,7,19,12</sub> | 8.5 · –<br><sub>o 55% · u 45%</sub> | 3.0<br><sub>3,5,1,6,0</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 3.2<br><sub>2,7,3,4,2</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>0,2,1,4,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.5 | 1.3 | 17.3 |
| Paul Reed | 96% | 22.7<br><sub>21,16,21,26,22</sub> | 10.7<br><sub>12,10,8,15,2</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 6.3<br><sub>8,7,5,11,5</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>2,0,3,1,2</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 1.3 | 1.3 | 1.2 | 18.8 |
| Ronald Holland II | 99% | 19.6<br><sub>12,15,23,17,24</sub> | 9.0<br><sub>9,7,16,15,11</sub> |  | 3.8<br><sub>2,1,8,2,6</sub> |  | 1.4<br><sub>1,0,1,0,0</sub> |  | 0.7<br><sub>1,0,1,0,1</sub> |  | 0.9 | 0.5 | 1.0 | 14.2 |
| Jalen Duren | 76% | 19.4<br><sub>-,-,-,-,16</sub> | 10.9<br><sub>-,-,-,-,12</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 6.8<br><sub>-,-,-,-,11</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>-,-,-,-,1</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.8 | 1.5 | 19.4 |
| Ebuka Okorie | 91% | 13.0<br><sub>12,20,13,18,17</sub> | 6.7<br><sub>6,14,8,5,12</sub> |  | 0.9<br><sub>0,4,0,2,0</sub> |  | 1.4<br><sub>1,1,0,4,5</sub> |  | 0.5<br><sub>0,0,0,1,2</sub> |  | 0.5 | 0.1 | 0.7 | 9.1 |
| Tolu Smith | 72% | 12.7<br><sub>-,11,24,-,10</sub> | 4.1<br><sub>-,2,8,-,1</sub> |  | 4.1<br><sub>-,3,9,-,1</sub> |  | 0.7<br><sub>-,1,0,-,2</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.5 | 0.6 | 8.9 |
| Javonte Green | 99% | 11.4<br><sub>9,21,7,5,7</sub> | 4.3<br><sub>6,0,3,2,6</sub> |  | 1.6<br><sub>0,1,0,0,0</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 0.5<br><sub>2,0,0,0,2</sub> |  | 0.6 | 0.2 | 0.3 | 6.3 |
| Chaz Lanier | 64% | 7.5<br><sub>-,8,-,5,6</sub> | 2.7<br><sub>-,0,-,0,3</sub> |  | 0.6<br><sub>-,0,-,1,1</sub> |  | 0.4<br><sub>-,0,-,0,0</sub> |  | 0.3<br><sub>-,0,-,0,1</sub> |  | 0.2 | 0.0 | 0.1 | 3.7 |
| Isaac Jones | 43% | 6.0<br><sub>-,-,-,9,-</sub> | 2.0<br><sub>-,-,-,4,-</sub> |  | 1.7<br><sub>-,-,-,2,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.3 | 3.9 |

</details>


### LAC @ TOR
Out: Scottie Barnes (TOR), Trayce Jackson-Davis (TOR), Kawhi Leonard (TOR), Bradley Beal (LAC)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 107.2–108.3 | LAC 47% | 2.13 / 1.89 | TOR -1.5 | 215.5 | TOR -8.5 covers 30%; o217.5 45% |
| Expected (weighted by chance each plays) | 106.7–110.7 | LAC 39% | 2.58 / 1.63 | TOR -4.5 | 217.5 | TOR -8.5 covers 39%; o217.5 49% |
| if Immanuel Quickley plays | 106.0–111.1 | LAC 36% | 2.80 / 1.55 | TOR -5.5 | 216.5 | TOR -8.5 covers 41%; o217.5 49% |
| if Jakob Poeltl plays | 105.9–110.4 | LAC 37% | 2.68 / 1.60 | TOR -4.5 | 216.5 | TOR -8.5 covers 39%; o217.5 47% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Immanuel Quickley (TOR) | Questionable | 55% | 33.0 | 20.6 | 4.0 | 7.6 | 2.6 | 1.2 | 0.1 | 2.1 | 32.2 | full tables below |
| Jakob Poeltl (TOR) | Questionable | 55% | 28.5 | 14.1 | 8.4 | 2.4 | 0.0 | 0.9 | 1.0 | 1.8 | 24.9 | full tables below |
| Kevin McCullar Jr. (TOR) | Day-To-Day | 70% | 12.1 | 4.1 | 2.2 | 1.4 | 0.3 | 0.6 | 0.1 | 0.6 | 7.8 | small |
| Baba Miller (LAC) | Day-To-Day | 70% | 18.4 | 7.6 | 3.3 | 1.6 | 0.4 | 0.6 | 0.6 | 1.4 | 12.5 | small |

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 99% | 32.7<br><sub>24,36,29,-,35</sub> | 17.7<br><sub>6,11,19,-,18</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>3,3,1,-,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 3.7<br><sub>0,6,0,-,6</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>1,1,2,-,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.6 | 2.9 | 25.9 |
| Aaron Gordon | 99% | 29.1<br><sub>23,32,22,30,29</sub> | 12.1<br><sub>13,19,10,13,21</sub> | 13.5 · –<br><sub>o 44% · u 56%</sub> | 5.6<br><sub>7,4,6,7,10</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>1,5,3,7,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0<br><sub>0,2,0,1,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.6 | 0.5 | 1.6 | 20.6 |
| Darius Garland | 99% | 29.0<br><sub>-,8,-,-,-</sub> | 16.6<br><sub>-,2,-,-,-</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>-,0,-,-,-</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 6.1<br><sub>-,2,-,-,-</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>-,0,-,-,-</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.2 | 3.4 | 24.7 |
| Max Strus | 99% | 28.0<br><sub>20,37,20,33,31</sub> | 9.5<br><sub>5,18,5,11,14</sub> |  | 4.7<br><sub>4,12,3,9,5</sub> |  | 2.6<br><sub>1,4,2,4,4</sub> |  | 1.7<br><sub>1,4,0,1,4</sub> |  | 0.7 | 0.2 | 1.5 | 16.8 |
| Brook Lopez | 99% | 25.5<br><sub>20,22,22,35,23</sub> | 11.3<br><sub>12,18,14,21,3</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>0,7,2,9,7</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>1,3,0,2,2</sub> |  | 1.6<br><sub>4,5,1,6,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.6 | 1.3 | 1.1 | 17.7 |
| Keaton Wagler | 99% | 24.0<br><sub>31,-,17,24,29</sub> | 11.6<br><sub>7,-,7,19,21</sub> |  | 3.3<br><sub>5,-,4,5,3</sub> |  | 2.2<br><sub>2,-,1,5,1</sub> |  | 1.3<br><sub>0,-,0,4,4</sub> |  | 0.7 | 0.2 | 1.8 | 17.1 |
| Kobe Sanders | 97% | 23.0<br><sub>19,26,18,29,27</sub> | 7.8<br><sub>4,16,4,15,6</sub> |  | 2.3<br><sub>1,4,2,1,2</sub> |  | 1.5<br><sub>2,0,2,1,1</sub> |  | 1.1<br><sub>0,4,1,5,2</sub> |  | 0.8 | 0.2 | 1.2 | 11.6 |
| Gradey Dick | 88% | 16.3<br><sub>19,13,20,21,15</sub> | 6.3<br><sub>2,5,7,14,3</sub> |  | 2.8<br><sub>11,3,6,4,0</sub> |  | 0.9<br><sub>3,3,2,0,1</sub> |  | 0.6<br><sub>0,1,0,2,1</sub> |  | 0.6 | 0.1 | 0.9 | 10.0 |
| Yanic Konan Niederhauser | 96% | 15.1<br><sub>20,15,14,13,17</sub> | 5.6<br><sub>10,8,7,9,6</sub> |  | 4.3<br><sub>6,5,5,2,7</sub> |  | 0.5<br><sub>0,0,2,0,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.3 | 1.0 | 1.1 | 10.5 |
| Jalen Pickett | 71% | 13.8<br><sub>23,17,25,21,15</sub> | 4.7<br><sub>5,6,7,6,7</sub> |  | 1.7<br><sub>0,0,3,3,3</sub> |  | 2.4<br><sub>5,5,7,3,6</sub> |  | 0.5<br><sub>1,0,2,0,1</sub> |  | 0.4 | 0.1 | 0.7 | 8.7 |
| Isaiah Jackson | 76% | 11.8<br><sub>-,-,-,-,-</sub> | 4.8<br><sub>-,-,-,-,-</sub> |  | 3.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.8 | 0.7 | 9.0 |
| Cam Christie | 63% | 11.7<br><sub>9,6,9,30,-</sub> | 4.0<br><sub>11,0,2,7,-</sub> |  | 1.5<br><sub>3,0,1,2,-</sub> |  | 0.9<br><sub>1,1,1,3,-</sub> |  | 0.3<br><sub>3,0,0,1,-</sub> |  | 0.4 | 0.1 | 0.6 | 6.3 |
| Zeke Nnaji | 38% | 7.7<br><sub>-,-,7,-,-</sub> | 3.0<br><sub>-,-,2,-,-</sub> |  | 1.6<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.4 | 0.4 | 5.0 |
| Nick Martinelli | 64% | 7.7<br><sub>9,-,7,5,-</sub> | 3.5<br><sub>6,-,6,2,-</sub> |  | 2.0<br><sub>1,-,2,1,-</sub> |  | 0.5<br><sub>0,-,0,0,-</sub> |  | 0.2<br><sub>0,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.0 |

</details>

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett | 99% | 36.8<br><sub>33,29,38,36,36</sub> | 26.2<br><sub>9,19,28,27,35</sub> | 22.5 · –<br><sub>o 52% · u 48%</sub> | 6.8<br><sub>5,3,9,4,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 6.0<br><sub>3,3,5,5,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>1,2,1,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.9 | 0.3 | 3.3 | 39.0 |
| Ja'Kobe Walter | 99% | 35.1<br><sub>31,21,37,21,37</sub> | 15.1<br><sub>5,5,5,9,9</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>5,0,1,1,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>2,0,3,0,1</sub> |  | 2.5<br><sub>1,1,1,3,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.5 | 0.2 | 1.4 | 21.9 |
| Collin Murray-Boyles | 91% | 32.8<br><sub>35,25,27,30,31</sub> | 17.6<br><sub>22,14,12,14,16</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 8.3<br><sub>11,6,9,13,7</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>4,4,2,2,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.6<br><sub>1,1,1,0,1</sub> |  | 1.9 | 1.5 | 2.4 | 29.6 |
| Jamal Shead | 99% | 31.2<br><sub>33,23,17,25,34</sub> | 12.3<br><sub>8,14,0,2,17</sub> |  | 2.7<br><sub>5,2,2,3,5</sub> |  | 8.0<br><sub>4,4,4,5,10</sub> |  | 1.2<br><sub>0,1,0,0,1</sub> |  | 1.2 | 0.3 | 2.4 | 23.0 |
| Allen Graves | 99% | 28.9<br><sub>24,29,29,18,25</sub> | 9.0<br><sub>2,3,9,2,5</sub> |  | 5.9<br><sub>4,8,7,5,2</sub> |  | 1.3<br><sub>0,1,0,0,1</sub> |  | 0.9<br><sub>0,0,1,0,1</sub> |  | 1.0 | 0.4 | 0.8 | 16.3 |
| Jamison Battle | 71% | 25.4<br><sub>24,-,-,22,14</sub> | 11.8<br><sub>11,-,-,5,8</sub> |  | 4.6<br><sub>3,-,-,5,5</sub> |  | 1.1<br><sub>0,-,-,0,1</sub> |  | 2.1<br><sub>3,-,-,1,2</sub> |  | 0.6 | 0.1 | 0.8 | 17.5 |
| Alijah Martin | 98% | 19.5<br><sub>16,22,15,17,10</sub> | 7.0<br><sub>3,11,0,6,0</sub> |  | 2.9<br><sub>4,3,1,2,1</sub> |  | 1.4<br><sub>0,1,1,1,0</sub> |  | 0.8<br><sub>1,2,0,2,0</sub> |  | 0.7 | 0.2 | 1.0 | 11.3 |
| Tyreke Key | 38% | 16.2<br><sub>-,18,-,-,-</sub> | 4.5<br><sub>-,3,-,-,-</sub> |  | 2.0<br><sub>-,2,-,-,-</sub> |  | 1.3<br><sub>-,1,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 1.0 | 0.2 | 0.9 | 7.7 |
| Nate Bittle | 88% | 13.8<br><sub>4,25,7,5,8</sub> | 5.2<br><sub>2,20,4,0,0</sub> |  | 2.8<br><sub>3,2,2,1,3</sub> |  | 0.7<br><sub>0,1,0,0,0</sub> |  | 0.6<br><sub>0,6,0,0,0</sub> |  | 0.4 | 0.8 | 0.7 | 8.7 |
| Jaden Bradley | 63% | 13.6<br><sub>-,-,-,3,14</sub> | 4.2<br><sub>-,-,-,0,4</sub> |  | 1.8<br><sub>-,-,-,0,3</sub> |  | 1.8<br><sub>-,-,-,0,2</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.1 | 0.9 | 7.8 |
| Malachi Smith | 67% | 13.2<br><sub>4,15,11,3,-</sub> | 4.4<br><sub>0,3,4,0,-</sub> |  | 1.9<br><sub>0,2,0,0,-</sub> |  | 1.7<br><sub>0,4,1,0,-</sub> |  | 0.4<br><sub>0,1,0,0,-</sub> |  | 0.5 | 0.1 | 0.4 | 7.9 |
| Kyle Anderson | 52% | 12.4<br><sub>-,12,-,3,-</sub> | 3.6<br><sub>-,0,-,0,-</sub> |  | 2.3<br><sub>-,1,-,0,-</sub> |  | 2.1<br><sub>-,2,-,0,-</sub> |  | 0.0<br><sub>-,0,-,0,-</sub> |  | 0.6 | 0.4 | 0.6 | 8.0 |

</details>

<details><summary>if Jakob Poeltl plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram (LAC) | 99% | 32.7<br><sub>24,36,29,-,35</sub> | 17.6<br><sub>6,11,19,-,18</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>3,3,1,-,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 3.7<br><sub>0,6,0,-,6</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>1,1,2,-,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.8 | 0.6 | 2.9 | 25.8 |
| Darius Garland (LAC) | 99% | 29.0<br><sub>-,8,-,-,-</sub> | 16.5<br><sub>-,2,-,-,-</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>-,0,-,-,-</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 6.1<br><sub>-,2,-,-,-</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>-,0,-,-,-</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.2 | 3.4 | 24.7 |
| Aaron Gordon (LAC) | 99% | 29.0<br><sub>23,32,22,30,29</sub> | 12.0<br><sub>13,19,10,13,21</sub> | 13.5 · –<br><sub>o 44% · u 56%</sub> | 5.6<br><sub>7,4,6,7,10</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>1,5,3,7,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0<br><sub>0,2,0,1,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.6 | 0.5 | 1.6 | 20.4 |
| Max Strus (LAC) | 99% | 27.9<br><sub>20,37,20,33,31</sub> | 9.4<br><sub>5,18,5,11,14</sub> |  | 4.7<br><sub>4,12,3,9,5</sub> |  | 2.6<br><sub>1,4,2,4,4</sub> |  | 1.7<br><sub>1,4,0,1,4</sub> |  | 0.7 | 0.2 | 1.5 | 16.7 |
| Brook Lopez (LAC) | 99% | 25.4<br><sub>20,22,22,35,23</sub> | 11.2<br><sub>12,18,14,21,3</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>0,7,2,9,7</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>1,3,0,2,2</sub> |  | 1.6<br><sub>4,5,1,6,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.6 | 1.3 | 1.1 | 17.6 |
| Keaton Wagler (LAC) | 99% | 24.0<br><sub>31,-,17,24,29</sub> | 11.6<br><sub>7,-,7,19,21</sub> |  | 3.4<br><sub>5,-,4,5,3</sub> |  | 2.2<br><sub>2,-,1,5,1</sub> |  | 1.4<br><sub>0,-,0,4,4</sub> |  | 0.7 | 0.2 | 1.8 | 17.2 |
| Kobe Sanders (LAC) | 97% | 23.1<br><sub>19,26,18,29,27</sub> | 7.8<br><sub>4,16,4,15,6</sub> |  | 2.3<br><sub>1,4,2,1,2</sub> |  | 1.5<br><sub>2,0,2,1,1</sub> |  | 1.1<br><sub>0,4,1,5,2</sub> |  | 0.8 | 0.2 | 1.2 | 11.6 |
| Gradey Dick (LAC) | 88% | 16.3<br><sub>19,13,20,21,15</sub> | 6.3<br><sub>2,5,7,14,3</sub> |  | 2.8<br><sub>11,3,6,4,0</sub> |  | 0.9<br><sub>3,3,2,0,1</sub> |  | 0.6<br><sub>0,1,0,2,1</sub> |  | 0.6 | 0.1 | 0.9 | 9.9 |
| Yanic Konan Niederhauser (LAC) | 96% | 15.0<br><sub>20,15,14,13,17</sub> | 5.6<br><sub>10,8,7,9,6</sub> |  | 4.3<br><sub>6,5,5,2,7</sub> |  | 0.5<br><sub>0,0,2,0,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.3 | 0.9 | 1.1 | 10.4 |
| Jalen Pickett (LAC) | 71% | 13.7<br><sub>23,17,25,21,15</sub> | 4.6<br><sub>5,6,7,6,7</sub> |  | 1.7<br><sub>0,0,3,3,3</sub> |  | 2.3<br><sub>5,5,7,3,6</sub> |  | 0.5<br><sub>1,0,2,0,1</sub> |  | 0.4 | 0.1 | 0.7 | 8.6 |
| Isaiah Jackson (LAC) | 76% | 11.7<br><sub>-,-,-,-,-</sub> | 4.7<br><sub>-,-,-,-,-</sub> |  | 3.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.7 | 0.8 | 8.9 |
| Cam Christie (LAC) | 63% | 11.6<br><sub>9,6,9,30,-</sub> | 4.0<br><sub>11,0,2,7,-</sub> |  | 1.5<br><sub>3,0,1,2,-</sub> |  | 0.9<br><sub>1,1,1,3,-</sub> |  | 0.3<br><sub>3,0,0,1,-</sub> |  | 0.4 | 0.1 | 0.6 | 6.3 |
| Nick Martinelli (LAC) | 64% | 7.6<br><sub>9,-,7,5,-</sub> | 3.4<br><sub>6,-,6,2,-</sub> |  | 1.9<br><sub>1,-,2,1,-</sub> |  | 0.5<br><sub>0,-,0,0,-</sub> |  | 0.1<br><sub>0,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.8 |
| Zeke Nnaji (LAC) | 38% | 7.6<br><sub>-,-,7,-,-</sub> | 2.9<br><sub>-,-,2,-,-</sub> |  | 1.6<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.4 | 0.4 | 4.8 |
| RJ Barrett (TOR) | 99% | 36.2<br><sub>33,29,38,36,36</sub> | 25.6<br><sub>9,19,28,27,35</sub> | 22.5 · –<br><sub>o 52% · u 48%</sub> | 6.6<br><sub>5,3,9,4,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 5.7<br><sub>3,3,5,5,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>1,2,1,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.8 | 0.3 | 3.2 | 38.0 |
| Ja'Kobe Walter (TOR) | 99% | 33.3<br><sub>31,21,37,21,37</sub> | 13.3<br><sub>5,5,5,9,9</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>5,0,1,1,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>2,0,3,0,1</sub> |  | 2.2<br><sub>1,1,1,3,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.2 | 1.2 | 19.6 |
| Collin Murray-Boyles (TOR) | 91% | 30.7<br><sub>35,25,27,30,31</sub> | 15.8<br><sub>22,14,12,14,16</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 7.6<br><sub>11,6,9,13,7</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>4,4,2,2,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.6<br><sub>1,1,1,0,1</sub> |  | 1.8 | 1.4 | 2.2 | 26.9 |
| Jamal Shead (TOR) | 99% | 29.9<br><sub>33,23,17,25,34</sub> | 11.2<br><sub>8,14,0,2,17</sub> |  | 2.5<br><sub>5,2,2,3,5</sub> |  | 7.6<br><sub>4,4,4,5,10</sub> |  | 1.2<br><sub>0,1,0,0,1</sub> |  | 1.2 | 0.2 | 2.2 | 21.4 |
| Jakob Poeltl (TOR) | 100% | 28.5<br><sub>-,-,24,29,31</sub> | 14.1<br><sub>-,-,5,20,19</sub> | 11.5 · – | 8.4<br><sub>-,-,9,9,9</sub> | 7.5 | 2.4<br><sub>-,-,0,4,2</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.9 | 1.0 | 1.8 | 24.9 |
| Allen Graves (TOR) | 99% | 26.8<br><sub>24,29,29,18,25</sub> | 7.8<br><sub>2,3,9,2,5</sub> |  | 5.5<br><sub>4,8,7,5,2</sub> |  | 1.2<br><sub>0,1,0,0,1</sub> |  | 0.9<br><sub>0,0,1,0,1</sub> |  | 0.9 | 0.4 | 0.8 | 14.5 |
| Jamison Battle (TOR) | 71% | 22.7<br><sub>24,-,-,22,14</sub> | 10.4<br><sub>11,-,-,5,8</sub> |  | 4.0<br><sub>3,-,-,5,5</sub> |  | 0.9<br><sub>0,-,-,0,1</sub> |  | 1.8<br><sub>3,-,-,1,2</sub> |  | 0.5 | 0.1 | 0.7 | 15.4 |
| Alijah Martin (TOR) | 98% | 15.8<br><sub>16,22,15,17,10</sub> | 5.5<br><sub>3,11,0,6,0</sub> |  | 2.3<br><sub>4,3,1,2,1</sub> |  | 1.1<br><sub>0,1,1,1,0</sub> |  | 0.6<br><sub>1,2,0,2,0</sub> |  | 0.6 | 0.1 | 0.9 | 8.9 |
| Tyreke Key (TOR) | 38% | 13.5<br><sub>-,18,-,-,-</sub> | 3.5<br><sub>-,3,-,-,-</sub> |  | 1.5<br><sub>-,2,-,-,-</sub> |  | 1.0<br><sub>-,1,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.7 | 0.1 | 0.8 | 6.0 |
| Jaden Bradley (TOR) | 63% | 12.5<br><sub>-,-,-,3,14</sub> | 4.0<br><sub>-,-,-,0,4</sub> |  | 1.6<br><sub>-,-,-,0,3</sub> |  | 1.7<br><sub>-,-,-,0,2</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.1 | 0.9 | 7.3 |
| Malachi Smith (TOR) | 67% | 10.8<br><sub>4,15,11,3,-</sub> | 3.5<br><sub>0,3,4,0,-</sub> |  | 1.4<br><sub>0,2,0,0,-</sub> |  | 1.4<br><sub>0,4,1,0,-</sub> |  | 0.3<br><sub>0,1,0,0,-</sub> |  | 0.4 | 0.1 | 0.4 | 6.4 |
| Nate Bittle (TOR) | 88% | 10.1<br><sub>4,25,7,5,8</sub> | 4.2<br><sub>2,20,4,0,0</sub> |  | 2.0<br><sub>3,2,2,1,3</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.5<br><sub>0,6,0,0,0</sub> |  | 0.3 | 0.6 | 0.5 | 6.8 |
| Kyle Anderson (TOR) | 52% | 9.5<br><sub>-,12,-,3,-</sub> | 2.8<br><sub>-,0,-,0,-</sub> |  | 1.8<br><sub>-,1,-,0,-</sub> |  | 1.7<br><sub>-,2,-,0,-</sub> |  | 0.0<br><sub>-,0,-,0,-</sub> |  | 0.4 | 0.3 | 0.5 | 6.3 |

</details>

<details><summary>if Immanuel Quickley plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram (LAC) | 99% | 32.7<br><sub>24,36,29,-,35</sub> | 17.6<br><sub>6,11,19,-,18</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>3,3,1,-,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 3.7<br><sub>0,6,0,-,6</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>1,1,2,-,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.7 | 2.9 | 25.8 |
| Darius Garland (LAC) | 99% | 29.0<br><sub>-,8,-,-,-</sub> | 16.6<br><sub>-,2,-,-,-</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>-,0,-,-,-</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 6.1<br><sub>-,2,-,-,-</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>-,0,-,-,-</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.2 | 3.4 | 24.8 |
| Aaron Gordon (LAC) | 99% | 29.0<br><sub>23,32,22,30,29</sub> | 12.1<br><sub>13,19,10,13,21</sub> | 13.5 · –<br><sub>o 44% · u 56%</sub> | 5.6<br><sub>7,4,6,7,10</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>1,5,3,7,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>0,2,0,1,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.6 | 0.4 | 1.6 | 20.5 |
| Max Strus (LAC) | 99% | 27.9<br><sub>20,37,20,33,31</sub> | 9.4<br><sub>5,18,5,11,14</sub> |  | 4.7<br><sub>4,12,3,9,5</sub> |  | 2.6<br><sub>1,4,2,4,4</sub> |  | 1.6<br><sub>1,4,0,1,4</sub> |  | 0.7 | 0.2 | 1.5 | 16.7 |
| Brook Lopez (LAC) | 99% | 25.4<br><sub>20,22,22,35,23</sub> | 11.3<br><sub>12,18,14,21,3</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>0,7,2,9,7</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>1,3,0,2,2</sub> |  | 1.6<br><sub>4,5,1,6,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.6 | 1.3 | 1.1 | 17.6 |
| Keaton Wagler (LAC) | 99% | 24.0<br><sub>31,-,17,24,29</sub> | 11.5<br><sub>7,-,7,19,21</sub> |  | 3.4<br><sub>5,-,4,5,3</sub> |  | 2.2<br><sub>2,-,1,5,1</sub> |  | 1.4<br><sub>0,-,0,4,4</sub> |  | 0.7 | 0.2 | 1.8 | 17.1 |
| Kobe Sanders (LAC) | 97% | 23.1<br><sub>19,26,18,29,27</sub> | 7.7<br><sub>4,16,4,15,6</sub> |  | 2.3<br><sub>1,4,2,1,2</sub> |  | 1.5<br><sub>2,0,2,1,1</sub> |  | 1.1<br><sub>0,4,1,5,2</sub> |  | 0.8 | 0.2 | 1.2 | 11.5 |
| Gradey Dick (LAC) | 88% | 16.3<br><sub>19,13,20,21,15</sub> | 6.3<br><sub>2,5,7,14,3</sub> |  | 2.8<br><sub>11,3,6,4,0</sub> |  | 0.9<br><sub>3,3,2,0,1</sub> |  | 0.6<br><sub>0,1,0,2,1</sub> |  | 0.6 | 0.1 | 0.9 | 10.0 |
| Yanic Konan Niederhauser (LAC) | 96% | 15.1<br><sub>20,15,14,13,17</sub> | 5.6<br><sub>10,8,7,9,6</sub> |  | 4.3<br><sub>6,5,5,2,7</sub> |  | 0.5<br><sub>0,0,2,0,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.3 | 1.0 | 1.1 | 10.4 |
| Jalen Pickett (LAC) | 71% | 13.6<br><sub>23,17,25,21,15</sub> | 4.6<br><sub>5,6,7,6,7</sub> |  | 1.6<br><sub>0,0,3,3,3</sub> |  | 2.3<br><sub>5,5,7,3,6</sub> |  | 0.5<br><sub>1,0,2,0,1</sub> |  | 0.4 | 0.1 | 0.7 | 8.5 |
| Isaiah Jackson (LAC) | 76% | 11.7<br><sub>-,-,-,-,-</sub> | 4.7<br><sub>-,-,-,-,-</sub> |  | 3.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.7 | 0.8 | 8.9 |
| Cam Christie (LAC) | 63% | 11.6<br><sub>9,6,9,30,-</sub> | 4.0<br><sub>11,0,2,7,-</sub> |  | 1.5<br><sub>3,0,1,2,-</sub> |  | 0.9<br><sub>1,1,1,3,-</sub> |  | 0.3<br><sub>3,0,0,1,-</sub> |  | 0.4 | 0.1 | 0.6 | 6.3 |
| Nick Martinelli (LAC) | 64% | 7.7<br><sub>9,-,7,5,-</sub> | 3.5<br><sub>6,-,6,2,-</sub> |  | 1.9<br><sub>1,-,2,1,-</sub> |  | 0.5<br><sub>0,-,0,0,-</sub> |  | 0.2<br><sub>0,-,0,0,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Zeke Nnaji (LAC) | 38% | 7.7<br><sub>-,-,7,-,-</sub> | 2.9<br><sub>-,-,2,-,-</sub> |  | 1.6<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.4 | 0.4 | 4.9 |
| RJ Barrett (TOR) | 99% | 35.5<br><sub>33,29,38,36,36</sub> | 24.8<br><sub>9,19,28,27,35</sub> | 22.5 · –<br><sub>o 52% · u 48%</sub> | 6.6<br><sub>5,3,9,4,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 5.0<br><sub>3,3,5,5,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>1,2,1,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.8 | 0.3 | 2.9 | 36.4 |
| Immanuel Quickley (TOR) | 100% | 33.0<br><sub>35,21,35,30,-</sub> | 20.6<br><sub>40,12,17,23,-</sub> | 17.5 · – | 4.0<br><sub>3,4,5,4,-</sub> | 3.5 | 7.6<br><sub>6,4,6,10,-</sub> | 7.5 | 2.6<br><sub>4,2,0,3,-</sub> | 2.5 | 1.2 | 0.1 | 2.1 | 32.2 |
| Ja'Kobe Walter (TOR) | 99% | 32.4<br><sub>31,21,37,21,37</sub> | 12.4<br><sub>5,5,5,9,9</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>5,0,1,1,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>2,0,3,0,1</sub> |  | 2.1<br><sub>1,1,1,3,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.2 | 1.0 | 18.3 |
| Collin Murray-Boyles (TOR) | 91% | 30.2<br><sub>35,25,27,30,31</sub> | 14.9<br><sub>22,14,12,14,16</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 7.7<br><sub>11,6,9,13,7</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>4,4,2,2,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.6<br><sub>1,1,1,0,1</sub> |  | 1.8 | 1.4 | 2.0 | 25.7 |
| Jamal Shead (TOR) | 99% | 27.9<br><sub>33,23,17,25,34</sub> | 9.9<br><sub>8,14,0,2,17</sub> |  | 2.4<br><sub>5,2,2,3,5</sub> |  | 6.6<br><sub>4,4,4,5,10</sub> |  | 1.0<br><sub>0,1,0,0,1</sub> |  | 1.1 | 0.2 | 1.9 | 18.9 |
| Allen Graves (TOR) | 99% | 26.2<br><sub>24,29,29,18,25</sub> | 7.6<br><sub>2,3,9,2,5</sub> |  | 5.4<br><sub>4,8,7,5,2</sub> |  | 1.1<br><sub>0,1,0,0,1</sub> |  | 0.8<br><sub>0,0,1,0,1</sub> |  | 0.9 | 0.4 | 0.7 | 14.2 |
| Jamison Battle (TOR) | 71% | 22.0<br><sub>24,-,-,22,14</sub> | 9.8<br><sub>11,-,-,5,8</sub> |  | 4.0<br><sub>3,-,-,5,5</sub> |  | 0.9<br><sub>0,-,-,0,1</sub> |  | 1.7<br><sub>3,-,-,1,2</sub> |  | 0.5 | 0.1 | 0.6 | 14.6 |
| Alijah Martin (TOR) | 98% | 14.2<br><sub>16,22,15,17,10</sub> | 4.9<br><sub>3,11,0,6,0</sub> |  | 2.1<br><sub>4,3,1,2,1</sub> |  | 0.9<br><sub>0,1,1,1,0</sub> |  | 0.5<br><sub>1,2,0,2,0</sub> |  | 0.5 | 0.1 | 0.7 | 7.9 |
| Tyreke Key (TOR) | 38% | 12.5<br><sub>-,18,-,-,-</sub> | 3.3<br><sub>-,3,-,-,-</sub> |  | 1.5<br><sub>-,2,-,-,-</sub> |  | 0.9<br><sub>-,1,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.8 | 0.2 | 0.7 | 5.7 |
| Nate Bittle (TOR) | 88% | 10.2<br><sub>4,25,7,5,8</sub> | 4.1<br><sub>2,20,4,0,0</sub> |  | 2.1<br><sub>3,2,2,1,3</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.5<br><sub>0,6,0,0,0</sub> |  | 0.3 | 0.6 | 0.5 | 6.7 |
| Jaden Bradley (TOR) | 63% | 10.1<br><sub>-,-,-,3,14</sub> | 3.2<br><sub>-,-,-,0,4</sub> |  | 1.3<br><sub>-,-,-,0,3</sub> |  | 1.3<br><sub>-,-,-,0,2</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.1 | 0.7 | 5.8 |
| Malachi Smith (TOR) | 67% | 9.5<br><sub>4,15,11,3,-</sub> | 3.0<br><sub>0,3,4,0,-</sub> |  | 1.3<br><sub>0,2,0,0,-</sub> |  | 1.1<br><sub>0,4,1,0,-</sub> |  | 0.2<br><sub>0,1,0,0,-</sub> |  | 0.4 | 0.1 | 0.3 | 5.5 |
| Kyle Anderson (TOR) | 52% | 8.7<br><sub>-,12,-,3,-</sub> | 2.6<br><sub>-,0,-,0,-</sub> |  | 1.7<br><sub>-,1,-,0,-</sub> |  | 1.5<br><sub>-,2,-,0,-</sub> |  | 0.0<br><sub>-,0,-,0,-</sub> |  | 0.4 | 0.3 | 0.4 | 5.8 |

</details>


### PHI @ MIL
Out: Jaime Jaquez Jr. (MIL), Kyle Kuzma (MIL), Myles Turner (MIL), Ariel Hukporti (PHI)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 114.9–104.6 | PHI 77% | 1.30 / 4.33 | MIL +10.5 | 219.5 | MIL +11.5 covers 53%; o226.5 35% |
| Expected (weighted by chance each plays) | 115.3–106.1 | PHI 75% | 1.34 / 3.97 | MIL +9.5 | 221.5 | MIL +11.5 covers 57%; o226.5 39% |
| if Ryan Rollins plays | 115.0–106.5 | PHI 73% | 1.37 / 3.68 | MIL +8.5 | 221.5 | MIL +11.5 covers 59%; o226.5 39% |
| if Kentavious Caldwell-Pope plays | 115.2–105.4 | PHI 76% | 1.32 / 4.13 | MIL +9.5 | 220.5 | MIL +11.5 covers 55%; o226.5 37% |
| if VJ Edgecombe plays | 116.2–104.5 | PHI 80% | 1.25 / 4.92 | MIL +11.5 | 220.5 | MIL +11.5 covers 49%; o226.5 38% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ryan Rollins (MIL) | Day-To-Day | 70% | 28.8 | 15.6 | 4.5 | 5.1 | 2.1 | 1.2 | 0.3 | 2.7 | 25.1 | full tables below |
| Kentavious Caldwell-Pope (PHI) | Questionable | 55% | 21.3 | 5.2 | 2.1 | 1.4 | 0.8 | 1.0 | 0.2 | 0.5 | 8.7 | full tables below |
| VJ Edgecombe (PHI) | Questionable | 55% | 31.9 | 12.5 | 5.0 | 4.3 | 1.5 | 1.6 | 0.5 | 1.3 | 21.8 | full tables below |

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 98% | 36.3<br><sub>31,37,39,23,38</sub> | 24.5<br><sub>17,29,39,18,34</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>6,4,5,2,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 5.9<br><sub>2,4,8,9,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.8<br><sub>0,2,7,3,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.5 | 0.6 | 1.9 | 34.2 |
| LeBron James | 99% | 33.7<br><sub>-,32,-,23,-</sub> | 18.4<br><sub>-,24,-,16,-</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 6.9<br><sub>-,12,-,10,-</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 7.0<br><sub>-,6,-,11,-</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>-,2,-,3,-</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.5 | 2.4 | 32.3 |
| Jaylen Brown | 99% | 33.1<br><sub>31,26,31,-,37</sub> | 21.6<br><sub>20,12,12,-,36</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>5,3,8,-,6</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>6,3,1,-,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>2,0,0,-,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.4 | 2.5 | 31.2 |
| Joel Embiid | 99% | 33.0<br><sub>-,-,31,28,-</sub> | 23.1<br><sub>-,-,16,18,-</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 9.3<br><sub>-,-,10,11,-</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>-,-,4,1,-</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 0.8<br><sub>-,-,1,0,-</sub> |  | 1.0 | 1.1 | 2.6 | 37.2 |
| Dean Wade | 96% | 23.4<br><sub>23,22,21,15,26</sub> | 3.9<br><sub>6,5,5,6,3</sub> |  | 4.2<br><sub>5,4,3,2,6</sub> |  | 1.4<br><sub>2,3,0,0,2</sub> |  | 0.6<br><sub>2,1,1,2,1</sub> |  | 0.9 | 0.3 | 0.4 | 9.4 |
| Dominick Barlow | 96% | 22.8<br><sub>13,23,26,29,29</sub> | 7.4<br><sub>4,10,6,22,5</sub> |  | 4.6<br><sub>1,4,4,3,3</sub> |  | 1.1<br><sub>0,0,1,2,4</sub> |  | 0.2<br><sub>0,0,0,2,0</sub> |  | 0.9 | 0.8 | 0.6 | 13.1 |
| Anfernee Simons | 99% | 22.6<br><sub>26,18,20,26,24</sub> | 9.1<br><sub>12,9,17,5,15</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>2,1,4,2,3</sub> |  | 1.7<br><sub>2,4,1,3,0</sub> |  | 1.8<br><sub>2,3,5,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.6 | 0.1 | 0.7 | 12.7 |
| Adem Bona | 99% | 15.4<br><sub>19,17,14,18,19</sub> | 3.5<br><sub>8,4,2,5,2</sub> |  | 4.7<br><sub>5,2,5,13,6</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 0.6 | 8.7 |
| Jabari Walker | 88% | 12.1<br><sub>20,5,-,12,12</sub> | 4.2<br><sub>9,0,-,6,3</sub> |  | 3.3<br><sub>1,3,-,3,3</sub> |  | 0.6<br><sub>0,1,-,0,0</sub> |  | 0.4<br><sub>2,0,-,2,1</sub> |  | 0.4 | 0.1 | 0.4 | 8.1 |
| Justin Edwards | 52% | 8.8<br><sub>7,4,-,11,-</sub> | 3.6<br><sub>5,0,-,9,-</sub> |  | 1.1<br><sub>2,1,-,1,-</sub> |  | 0.6<br><sub>1,0,-,0,-</sub> |  | 0.4<br><sub>1,0,-,1,-</sub> |  | 0.4 | 0.1 | 0.3 | 5.3 |
| Labaron Philon Jr. | 67% | 8.7<br><sub>7,4,-,15,2</sub> | 3.5<br><sub>0,0,-,7,0</sub> |  | 0.9<br><sub>0,0,-,1,0</sub> |  | 1.1<br><sub>2,1,-,3,0</sub> |  | 0.3<br><sub>0,0,-,1,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.5 |
| Rayan Rupert | 58% | 8.2<br><sub>5,-,-,-,-</sub> | 2.9<br><sub>2,-,-,-,-</sub> |  | 1.8<br><sub>1,-,-,-,-</sub> |  | 0.6<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 5.3 |
| Caleb Love | 52% | 7.0<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.0 |
| Tacko Fall | 52% | 6.8<br><sub>8,4,-,-,-</sub> | 2.3<br><sub>2,6,-,-,-</sub> |  | 2.0<br><sub>0,3,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.5 | 0.4 | 4.6 |

</details>

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 88% | 33.6<br><sub>-,-,-,30,36</sub> | 22.4<br><sub>-,-,-,13,21</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>-,-,-,7,7</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 5.8<br><sub>-,-,-,4,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>-,-,-,3,5</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.2 | 3.3 | 33.0 |
| Brayden Burries | 99% | 33.2<br><sub>33,33,36,24,37</sub> | 17.4<br><sub>4,18,15,16,24</sub> |  | 6.5<br><sub>6,5,7,2,5</sub> |  | 4.5<br><sub>4,1,2,1,4</sub> |  | 1.7<br><sub>0,3,1,2,3</sub> |  | 1.4 | 0.3 | 2.4 | 28.4 |
| Kel'el Ware | 99% | 31.6<br><sub>32,25,33,31,36</sub> | 15.9<br><sub>20,12,19,16,17</sub> | 16.5 · –<br><sub>o 45% · u 55%</sub> | 10.6<br><sub>6,10,19,11,10</sub> | 10.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>2,2,2,2,4</sub> |  | 1.1<br><sub>2,1,1,0,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 1.2 | 2.0 | 29.0 |
| AJ Green | 98% | 29.3<br><sub>19,31,32,29,33</sub> | 11.1<br><sub>1,15,12,6,6</sub> |  | 3.1<br><sub>4,4,5,1,1</sub> |  | 2.2<br><sub>1,1,2,0,5</sub> |  | 2.4<br><sub>0,5,3,2,2</sub> |  | 0.6 | 0.2 | 1.2 | 16.4 |
| Nate Ament | 99% | 25.1<br><sub>-,19,-,18,27</sub> | 9.2<br><sub>-,4,-,9,11</sub> |  | 4.0<br><sub>-,1,-,3,5</sub> |  | 1.2<br><sub>-,4,-,0,0</sub> |  | 1.1<br><sub>-,0,-,1,3</sub> |  | 0.6 | 0.3 | 1.4 | 14.4 |
| Ousmane Dieng | 96% | 24.4<br><sub>24,27,23,-,23</sub> | 9.5<br><sub>9,12,0,-,9</sub> |  | 4.0<br><sub>7,4,1,-,3</sub> |  | 4.4<br><sub>7,6,4,-,5</sub> |  | 1.1<br><sub>1,0,0,-,1</sub> |  | 0.6 | 0.4 | 1.9 | 17.9 |
| Pete Nance | 99% | 22.1<br><sub>20,30,26,16,11</sub> | 6.5<br><sub>4,5,4,3,3</sub> |  | 3.2<br><sub>1,3,3,1,2</sub> |  | 1.5<br><sub>1,2,1,0,0</sub> |  | 0.9<br><sub>0,0,1,1,1</sub> |  | 0.4 | 0.3 | 0.9 | 11.2 |
| Kasparas Jakucionis | 67% | 19.6<br><sub>14,-,-,26,17</sub> | 9.2<br><sub>1,-,-,16,13</sub> |  | 2.9<br><sub>4,-,-,4,3</sub> |  | 3.5<br><sub>1,-,-,6,2</sub> |  | 1.0<br><sub>0,-,-,1,2</sub> |  | 0.8 | 0.1 | 1.8 | 15.6 |
| Caris LeVert | 52% | 18.2<br><sub>-,-,-,-,-</sub> | 5.7<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.4 | 0.9 | 10.0 |
| Cormac Ryan | 67% | 16.1<br><sub>14,1,-,5,6</sub> | 7.4<br><sub>5,0,-,0,0</sub> |  | 2.0<br><sub>2,0,-,0,0</sub> |  | 1.5<br><sub>1,0,-,2,1</sub> |  | 1.1<br><sub>1,0,-,0,0</sub> |  | 0.6 | 0.2 | 1.1 | 10.9 |
| Jericho Sims | 72% | 14.8<br><sub>-,20,14,16,12</sub> | 3.1<br><sub>-,6,2,5,0</sub> |  | 4.0<br><sub>-,8,1,1,2</sub> |  | 1.4<br><sub>-,0,2,1,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.9 | 8.6 |
| Bogoljub Markovic | 52% | 13.1<br><sub>-,1,7,17,-</sub> | 2.7<br><sub>-,0,0,2,-</sub> |  | 2.8<br><sub>-,1,1,4,-</sub> |  | 0.8<br><sub>-,0,0,2,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.2 | 0.5 | 6.3 |
| Kam Jones | 48% | 8.9<br><sub>-,1,-,-,-</sub> | 2.3<br><sub>-,2,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 1.9<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.2 |

</details>

<details><summary>if Ryan Rollins plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro (MIL) | 88% | 32.5<br><sub>-,-,-,30,36</sub> | 20.6<br><sub>-,-,-,13,21</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>-,-,-,7,7</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 4.9<br><sub>-,-,-,4,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.8<br><sub>-,-,-,3,5</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.2 | 3.0 | 30.1 |
| Brayden Burries (MIL) | 99% | 30.5<br><sub>33,33,36,24,37</sub> | 15.6<br><sub>4,18,15,16,24</sub> |  | 6.2<br><sub>6,5,7,2,5</sub> |  | 3.6<br><sub>4,1,2,1,4</sub> |  | 1.6<br><sub>0,3,1,2,3</sub> |  | 1.3 | 0.2 | 2.0 | 25.4 |
| Kel'el Ware (MIL) | 99% | 30.3<br><sub>32,25,33,31,36</sub> | 14.8<br><sub>20,12,19,16,17</sub> | 16.5 · –<br><sub>o 45% · u 55%</sub> | 10.7<br><sub>6,10,19,11,10</sub> | 10.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>2,2,2,2,4</sub> |  | 1.1<br><sub>2,1,1,0,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.7 | 1.2 | 1.7 | 27.8 |
| Ryan Rollins (MIL) | 100% | 28.8<br><sub>29,33,37,25,-</sub> | 15.6<br><sub>24,20,21,6,-</sub> |  | 4.5<br><sub>7,3,5,3,-</sub> |  | 5.1<br><sub>5,6,4,5,-</sub> |  | 2.1<br><sub>4,2,2,0,-</sub> |  | 1.2 | 0.3 | 2.7 | 25.1 |
| AJ Green (MIL) | 98% | 25.0<br><sub>19,31,32,29,33</sub> | 9.5<br><sub>1,15,12,6,6</sub> |  | 2.6<br><sub>4,4,5,1,1</sub> |  | 1.8<br><sub>1,1,2,0,5</sub> |  | 2.0<br><sub>0,5,3,2,2</sub> |  | 0.5 | 0.2 | 0.8 | 13.9 |
| Nate Ament (MIL) | 99% | 22.3<br><sub>-,19,-,18,27</sub> | 8.0<br><sub>-,4,-,9,11</sub> |  | 3.6<br><sub>-,1,-,3,5</sub> |  | 1.1<br><sub>-,4,-,0,0</sub> |  | 0.9<br><sub>-,0,-,1,3</sub> |  | 0.5 | 0.3 | 1.2 | 12.7 |
| Ousmane Dieng (MIL) | 96% | 22.3<br><sub>24,27,23,-,23</sub> | 8.1<br><sub>9,12,0,-,9</sub> |  | 3.6<br><sub>7,4,1,-,3</sub> |  | 3.8<br><sub>7,6,4,-,5</sub> |  | 0.9<br><sub>1,0,0,-,1</sub> |  | 0.6 | 0.3 | 1.7 | 15.6 |
| Pete Nance (MIL) | 99% | 17.9<br><sub>20,30,26,16,11</sub> | 5.2<br><sub>4,5,4,3,3</sub> |  | 2.6<br><sub>1,3,3,1,2</sub> |  | 1.2<br><sub>1,2,1,0,0</sub> |  | 0.7<br><sub>0,0,1,1,1</sub> |  | 0.3 | 0.3 | 0.7 | 9.0 |
| Kasparas Jakucionis (MIL) | 67% | 16.8<br><sub>14,-,-,26,17</sub> | 7.8<br><sub>1,-,-,16,13</sub> |  | 2.6<br><sub>4,-,-,4,3</sub> |  | 2.8<br><sub>1,-,-,6,2</sub> |  | 0.8<br><sub>0,-,-,1,2</sub> |  | 0.7 | 0.1 | 1.5 | 13.1 |
| Jericho Sims (MIL) | 72% | 13.0<br><sub>-,20,14,16,12</sub> | 2.7<br><sub>-,6,2,5,0</sub> |  | 3.6<br><sub>-,8,1,1,2</sub> |  | 1.2<br><sub>-,0,2,1,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.2 | 0.2 | 0.8 | 7.4 |
| Caris LeVert (MIL) | 52% | 12.8<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.3 | 0.6 | 6.9 |
| Cormac Ryan (MIL) | 67% | 11.3<br><sub>14,1,-,5,6</sub> | 5.4<br><sub>5,0,-,0,0</sub> |  | 1.4<br><sub>2,0,-,0,0</sub> |  | 1.0<br><sub>1,0,-,2,1</sub> |  | 0.7<br><sub>1,0,-,0,0</sub> |  | 0.4 | 0.2 | 0.7 | 7.8 |
| Bogoljub Markovic (MIL) | 52% | 8.7<br><sub>-,1,7,17,-</sub> | 1.8<br><sub>-,0,0,2,-</sub> |  | 1.8<br><sub>-,1,1,4,-</sub> |  | 0.6<br><sub>-,0,0,2,-</sub> |  | 0.1<br><sub>-,0,0,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.1 |
| Kam Jones (MIL) | 48% | 7.0<br><sub>-,1,-,-,-</sub> | 2.0<br><sub>-,2,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 1.6<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 4.4 |
| Tyrese Maxey (PHI) | 98% | 36.4<br><sub>31,37,39,23,38</sub> | 24.6<br><sub>17,29,39,18,34</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>6,4,5,2,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 6.0<br><sub>2,4,8,9,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.8<br><sub>0,2,7,3,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.5 | 0.6 | 1.9 | 34.2 |
| LeBron James (PHI) | 99% | 33.8<br><sub>-,32,-,23,-</sub> | 18.3<br><sub>-,24,-,16,-</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 7.0<br><sub>-,12,-,10,-</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 7.0<br><sub>-,6,-,11,-</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>-,2,-,3,-</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.3 | 0.5 | 2.4 | 32.3 |
| Jaylen Brown (PHI) | 99% | 33.0<br><sub>31,26,31,-,37</sub> | 21.6<br><sub>20,12,12,-,36</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>5,3,8,-,6</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>6,3,1,-,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>2,0,0,-,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.4 | 2.5 | 31.1 |
| Joel Embiid (PHI) | 99% | 33.0<br><sub>-,-,31,28,-</sub> | 23.1<br><sub>-,-,16,18,-</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 9.3<br><sub>-,-,10,11,-</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>-,-,4,1,-</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 0.8<br><sub>-,-,1,0,-</sub> |  | 1.0 | 1.1 | 2.6 | 37.2 |
| Dean Wade (PHI) | 96% | 23.4<br><sub>23,22,21,15,26</sub> | 3.9<br><sub>6,5,5,6,3</sub> |  | 4.2<br><sub>5,4,3,2,6</sub> |  | 1.4<br><sub>2,3,0,0,2</sub> |  | 0.6<br><sub>2,1,1,2,1</sub> |  | 0.9 | 0.3 | 0.4 | 9.4 |
| Dominick Barlow (PHI) | 96% | 22.8<br><sub>13,23,26,29,29</sub> | 7.4<br><sub>4,10,6,22,5</sub> |  | 4.6<br><sub>1,4,4,3,3</sub> |  | 1.1<br><sub>0,0,1,2,4</sub> |  | 0.2<br><sub>0,0,0,2,0</sub> |  | 0.9 | 0.8 | 0.7 | 13.2 |
| Anfernee Simons (PHI) | 99% | 22.5<br><sub>26,18,20,26,24</sub> | 9.1<br><sub>12,9,17,5,15</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>2,1,4,2,3</sub> |  | 1.6<br><sub>2,4,1,3,0</sub> |  | 1.8<br><sub>2,3,5,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.6 | 0.1 | 0.7 | 12.6 |
| Adem Bona (PHI) | 99% | 15.5<br><sub>19,17,14,18,19</sub> | 3.5<br><sub>8,4,2,5,2</sub> |  | 4.7<br><sub>5,2,5,13,6</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 0.6 | 8.8 |
| Jabari Walker (PHI) | 88% | 12.3<br><sub>20,5,-,12,12</sub> | 4.3<br><sub>9,0,-,6,3</sub> |  | 3.3<br><sub>1,3,-,3,3</sub> |  | 0.7<br><sub>0,1,-,0,0</sub> |  | 0.4<br><sub>2,0,-,2,1</sub> |  | 0.4 | 0.1 | 0.4 | 8.2 |
| Justin Edwards (PHI) | 52% | 8.9<br><sub>7,4,-,11,-</sub> | 3.7<br><sub>5,0,-,9,-</sub> |  | 1.1<br><sub>2,1,-,1,-</sub> |  | 0.5<br><sub>1,0,-,0,-</sub> |  | 0.4<br><sub>1,0,-,1,-</sub> |  | 0.4 | 0.1 | 0.3 | 5.3 |
| Labaron Philon Jr. (PHI) | 67% | 8.7<br><sub>7,4,-,15,2</sub> | 3.5<br><sub>0,0,-,7,0</sub> |  | 0.9<br><sub>0,0,-,1,0</sub> |  | 1.1<br><sub>2,1,-,3,0</sub> |  | 0.3<br><sub>0,0,-,1,0</sub> |  | 0.3 | 0.1 | 0.4 | 5.5 |
| Rayan Rupert (PHI) | 58% | 8.1<br><sub>5,-,-,-,-</sub> | 2.8<br><sub>2,-,-,-,-</sub> |  | 1.8<br><sub>1,-,-,-,-</sub> |  | 0.6<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 5.2 |
| Caleb Love (PHI) | 52% | 7.0<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.0 |
| Tacko Fall (PHI) | 52% | 6.8<br><sub>8,4,-,-,-</sub> | 2.3<br><sub>2,6,-,-,-</sub> |  | 2.1<br><sub>0,3,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.5 | 0.4 | 4.6 |

</details>

<details><summary>if VJ Edgecombe plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro (MIL) | 88% | 33.6<br><sub>-,-,-,30,36</sub> | 22.3<br><sub>-,-,-,13,21</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>-,-,-,7,7</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 5.8<br><sub>-,-,-,4,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>-,-,-,3,5</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.2 | 3.3 | 32.9 |
| Brayden Burries (MIL) | 99% | 33.3<br><sub>33,33,36,24,37</sub> | 17.3<br><sub>4,18,15,16,24</sub> |  | 6.5<br><sub>6,5,7,2,5</sub> |  | 4.5<br><sub>4,1,2,1,4</sub> |  | 1.7<br><sub>0,3,1,2,3</sub> |  | 1.4 | 0.2 | 2.4 | 28.3 |
| Kel'el Ware (MIL) | 99% | 31.7<br><sub>32,25,33,31,36</sub> | 15.9<br><sub>20,12,19,16,17</sub> | 16.5 · –<br><sub>o 45% · u 55%</sub> | 10.7<br><sub>6,10,19,11,10</sub> | 10.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>2,2,2,2,4</sub> |  | 1.2<br><sub>2,1,1,0,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 1.2 | 1.9 | 29.1 |
| AJ Green (MIL) | 98% | 29.2<br><sub>19,31,32,29,33</sub> | 11.1<br><sub>1,15,12,6,6</sub> |  | 3.1<br><sub>4,4,5,1,1</sub> |  | 2.3<br><sub>1,1,2,0,5</sub> |  | 2.4<br><sub>0,5,3,2,2</sub> |  | 0.6 | 0.2 | 1.1 | 16.4 |
| Nate Ament (MIL) | 99% | 25.1<br><sub>-,19,-,18,27</sub> | 9.1<br><sub>-,4,-,9,11</sub> |  | 4.0<br><sub>-,1,-,3,5</sub> |  | 1.2<br><sub>-,4,-,0,0</sub> |  | 1.1<br><sub>-,0,-,1,3</sub> |  | 0.6 | 0.3 | 1.4 | 14.4 |
| Ousmane Dieng (MIL) | 96% | 24.3<br><sub>24,27,23,-,23</sub> | 9.4<br><sub>9,12,0,-,9</sub> |  | 3.9<br><sub>7,4,1,-,3</sub> |  | 4.4<br><sub>7,6,4,-,5</sub> |  | 1.1<br><sub>1,0,0,-,1</sub> |  | 0.6 | 0.4 | 1.9 | 17.8 |
| Pete Nance (MIL) | 99% | 22.1<br><sub>20,30,26,16,11</sub> | 6.5<br><sub>4,5,4,3,3</sub> |  | 3.2<br><sub>1,3,3,1,2</sub> |  | 1.5<br><sub>1,2,1,0,0</sub> |  | 0.9<br><sub>0,0,1,1,1</sub> |  | 0.4 | 0.3 | 0.9 | 11.2 |
| Kasparas Jakucionis (MIL) | 67% | 19.5<br><sub>14,-,-,26,17</sub> | 9.3<br><sub>1,-,-,16,13</sub> |  | 2.9<br><sub>4,-,-,4,3</sub> |  | 3.5<br><sub>1,-,-,6,2</sub> |  | 1.0<br><sub>0,-,-,1,2</sub> |  | 0.8 | 0.1 | 1.8 | 15.7 |
| Caris LeVert (MIL) | 52% | 18.2<br><sub>-,-,-,-,-</sub> | 5.7<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.4 | 1.0 | 9.9 |
| Cormac Ryan (MIL) | 67% | 16.0<br><sub>14,1,-,5,6</sub> | 7.4<br><sub>5,0,-,0,0</sub> |  | 1.9<br><sub>2,0,-,0,0</sub> |  | 1.5<br><sub>1,0,-,2,1</sub> |  | 1.0<br><sub>1,0,-,0,0</sub> |  | 0.6 | 0.2 | 1.1 | 10.8 |
| Jericho Sims (MIL) | 72% | 14.7<br><sub>-,20,14,16,12</sub> | 3.1<br><sub>-,6,2,5,0</sub> |  | 4.0<br><sub>-,8,1,1,2</sub> |  | 1.4<br><sub>-,0,2,1,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.9 | 8.6 |
| Bogoljub Markovic (MIL) | 52% | 13.0<br><sub>-,1,7,17,-</sub> | 2.7<br><sub>-,0,0,2,-</sub> |  | 2.8<br><sub>-,1,1,4,-</sub> |  | 0.8<br><sub>-,0,0,2,-</sub> |  | 0.1<br><sub>-,0,0,0,-</sub> |  | 0.2 | 0.2 | 0.5 | 6.3 |
| Kam Jones (MIL) | 48% | 8.8<br><sub>-,1,-,-,-</sub> | 2.3<br><sub>-,2,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 1.9<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.2 |
| Tyrese Maxey (PHI) | 98% | 33.7<br><sub>31,37,39,23,38</sub> | 22.6<br><sub>17,29,39,18,34</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>6,4,5,2,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 5.6<br><sub>2,4,8,9,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.5<br><sub>0,2,7,3,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.5 | 1.8 | 31.7 |
| VJ Edgecombe (PHI) | 100% | 31.9<br><sub>29,31,37,30,28</sub> | 12.5<br><sub>7,21,16,16,8</sub> | 12.5 · – | 5.0<br><sub>1,6,5,4,4</sub> | 5.5 | 4.3<br><sub>3,4,4,4,2</sub> | 3.5 | 1.5<br><sub>1,1,4,2,0</sub> | 1.5 | 1.6 | 0.5 | 1.3 | 21.8 |
| LeBron James (PHI) | 99% | 31.1<br><sub>-,32,-,23,-</sub> | 17.2<br><sub>-,24,-,16,-</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 6.4<br><sub>-,12,-,10,-</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 6.8<br><sub>-,6,-,11,-</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>-,2,-,3,-</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.4 | 2.3 | 30.4 |
| Joel Embiid (PHI) | 99% | 30.7<br><sub>-,-,31,28,-</sub> | 21.6<br><sub>-,-,16,18,-</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 8.5<br><sub>-,-,10,11,-</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>-,-,4,1,-</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 0.7<br><sub>-,-,1,0,-</sub> |  | 0.9 | 1.0 | 2.4 | 34.7 |
| Jaylen Brown (PHI) | 99% | 30.5<br><sub>31,26,31,-,37</sub> | 20.0<br><sub>20,12,12,-,36</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.4<br><sub>5,3,8,-,6</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>6,3,1,-,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>2,0,0,-,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.4 | 2.3 | 28.9 |
| Dean Wade (PHI) | 96% | 20.5<br><sub>23,22,21,15,26</sub> | 3.8<br><sub>6,5,5,6,3</sub> |  | 3.7<br><sub>5,4,3,2,6</sub> |  | 1.1<br><sub>2,3,0,0,2</sub> |  | 0.5<br><sub>2,1,1,2,1</sub> |  | 0.8 | 0.3 | 0.3 | 8.7 |
| Anfernee Simons (PHI) | 99% | 19.6<br><sub>26,18,20,26,24</sub> | 8.7<br><sub>12,9,17,5,15</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>2,1,4,2,3</sub> |  | 1.6<br><sub>2,4,1,3,0</sub> |  | 1.6<br><sub>2,3,5,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.5 | 0.1 | 0.6 | 11.9 |
| Dominick Barlow (PHI) | 96% | 19.3<br><sub>13,23,26,29,29</sub> | 7.0<br><sub>4,10,6,22,5</sub> |  | 4.0<br><sub>1,4,4,3,3</sub> |  | 1.0<br><sub>0,0,1,2,4</sub> |  | 0.2<br><sub>0,0,0,2,0</sub> |  | 0.8 | 0.7 | 0.6 | 11.9 |
| Adem Bona (PHI) | 99% | 13.6<br><sub>19,17,14,18,19</sub> | 3.3<br><sub>8,4,2,5,2</sub> |  | 4.2<br><sub>5,2,5,13,6</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 0.5 | 8.0 |
| Jabari Walker (PHI) | 88% | 10.2<br><sub>20,5,-,12,12</sub> | 3.7<br><sub>9,0,-,6,3</sub> |  | 2.8<br><sub>1,3,-,3,3</sub> |  | 0.5<br><sub>0,1,-,0,0</sub> |  | 0.3<br><sub>2,0,-,2,1</sub> |  | 0.4 | 0.1 | 0.4 | 6.9 |
| Justin Edwards (PHI) | 52% | 7.0<br><sub>7,4,-,11,-</sub> | 3.2<br><sub>5,0,-,9,-</sub> |  | 0.9<br><sub>2,1,-,1,-</sub> |  | 0.5<br><sub>1,0,-,0,-</sub> |  | 0.3<br><sub>1,0,-,1,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.6 |
| Rayan Rupert (PHI) | 58% | 6.4<br><sub>5,-,-,-,-</sub> | 2.4<br><sub>2,-,-,-,-</sub> |  | 1.4<br><sub>1,-,-,-,-</sub> |  | 0.5<br><sub>1,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.3 |
| Labaron Philon Jr. (PHI) | 67% | 6.1<br><sub>7,4,-,15,2</sub> | 2.8<br><sub>0,0,-,7,0</sub> |  | 0.7<br><sub>0,0,-,1,0</sub> |  | 0.9<br><sub>2,1,-,3,0</sub> |  | 0.2<br><sub>0,0,-,1,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.4 |
| Tacko Fall (PHI) | 52% | 5.8<br><sub>8,4,-,-,-</sub> | 2.3<br><sub>2,6,-,-,-</sub> |  | 1.8<br><sub>0,3,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.5 | 0.4 | 4.3 |
| Caleb Love (PHI) | 52% | 5.7<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.6 |

</details>

<details><summary>if Kentavious Caldwell-Pope plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro (MIL) | 88% | 33.6<br><sub>-,-,-,30,36</sub> | 22.4<br><sub>-,-,-,13,21</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>-,-,-,7,7</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 5.8<br><sub>-,-,-,4,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>-,-,-,3,5</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.2 | 3.3 | 32.9 |
| Brayden Burries (MIL) | 99% | 33.2<br><sub>33,33,36,24,37</sub> | 17.4<br><sub>4,18,15,16,24</sub> |  | 6.5<br><sub>6,5,7,2,5</sub> |  | 4.5<br><sub>4,1,2,1,4</sub> |  | 1.8<br><sub>0,3,1,2,3</sub> |  | 1.4 | 0.2 | 2.4 | 28.4 |
| Kel'el Ware (MIL) | 99% | 31.7<br><sub>32,25,33,31,36</sub> | 16.0<br><sub>20,12,19,16,17</sub> | 16.5 · –<br><sub>o 45% · u 55%</sub> | 10.7<br><sub>6,10,19,11,10</sub> | 10.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>2,2,2,2,4</sub> |  | 1.2<br><sub>2,1,1,0,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 1.2 | 2.0 | 29.2 |
| AJ Green (MIL) | 98% | 29.2<br><sub>19,31,32,29,33</sub> | 11.1<br><sub>1,15,12,6,6</sub> |  | 3.1<br><sub>4,4,5,1,1</sub> |  | 2.3<br><sub>1,1,2,0,5</sub> |  | 2.4<br><sub>0,5,3,2,2</sub> |  | 0.6 | 0.2 | 1.1 | 16.5 |
| Nate Ament (MIL) | 99% | 25.1<br><sub>-,19,-,18,27</sub> | 9.2<br><sub>-,4,-,9,11</sub> |  | 4.0<br><sub>-,1,-,3,5</sub> |  | 1.2<br><sub>-,4,-,0,0</sub> |  | 1.1<br><sub>-,0,-,1,3</sub> |  | 0.6 | 0.3 | 1.4 | 14.4 |
| Ousmane Dieng (MIL) | 96% | 24.3<br><sub>24,27,23,-,23</sub> | 9.4<br><sub>9,12,0,-,9</sub> |  | 3.9<br><sub>7,4,1,-,3</sub> |  | 4.4<br><sub>7,6,4,-,5</sub> |  | 1.1<br><sub>1,0,0,-,1</sub> |  | 0.6 | 0.4 | 1.9 | 17.8 |
| Pete Nance (MIL) | 99% | 22.1<br><sub>20,30,26,16,11</sub> | 6.5<br><sub>4,5,4,3,3</sub> |  | 3.2<br><sub>1,3,3,1,2</sub> |  | 1.5<br><sub>1,2,1,0,0</sub> |  | 0.9<br><sub>0,0,1,1,1</sub> |  | 0.4 | 0.3 | 0.9 | 11.2 |
| Kasparas Jakucionis (MIL) | 67% | 19.5<br><sub>14,-,-,26,17</sub> | 9.3<br><sub>1,-,-,16,13</sub> |  | 2.9<br><sub>4,-,-,4,3</sub> |  | 3.5<br><sub>1,-,-,6,2</sub> |  | 1.0<br><sub>0,-,-,1,2</sub> |  | 0.8 | 0.1 | 1.8 | 15.7 |
| Caris LeVert (MIL) | 52% | 18.2<br><sub>-,-,-,-,-</sub> | 5.7<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.5 | 1.0 | 9.9 |
| Cormac Ryan (MIL) | 67% | 16.0<br><sub>14,1,-,5,6</sub> | 7.5<br><sub>5,0,-,0,0</sub> |  | 1.9<br><sub>2,0,-,0,0</sub> |  | 1.5<br><sub>1,0,-,2,1</sub> |  | 1.0<br><sub>1,0,-,0,0</sub> |  | 0.6 | 0.2 | 1.1 | 11.0 |
| Jericho Sims (MIL) | 72% | 14.7<br><sub>-,20,14,16,12</sub> | 3.1<br><sub>-,6,2,5,0</sub> |  | 4.1<br><sub>-,8,1,1,2</sub> |  | 1.4<br><sub>-,0,2,1,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.2 | 0.9 | 8.6 |
| Bogoljub Markovic (MIL) | 52% | 13.0<br><sub>-,1,7,17,-</sub> | 2.7<br><sub>-,0,0,2,-</sub> |  | 2.8<br><sub>-,1,1,4,-</sub> |  | 0.8<br><sub>-,0,0,2,-</sub> |  | 0.2<br><sub>-,0,0,0,-</sub> |  | 0.2 | 0.2 | 0.5 | 6.4 |
| Kam Jones (MIL) | 48% | 8.8<br><sub>-,1,-,-,-</sub> | 2.3<br><sub>-,2,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 1.9<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.3 |
| Tyrese Maxey (PHI) | 98% | 33.8<br><sub>31,37,39,23,38</sub> | 23.6<br><sub>17,29,39,18,34</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>6,4,5,2,5</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 5.7<br><sub>2,4,8,9,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.5<br><sub>0,2,7,3,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.5 | 1.9 | 32.8 |
| LeBron James (PHI) | 99% | 31.7<br><sub>-,32,-,23,-</sub> | 17.8<br><sub>-,24,-,16,-</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 6.5<br><sub>-,12,-,10,-</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 6.7<br><sub>-,6,-,11,-</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>-,2,-,3,-</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.4 | 2.4 | 31.0 |
| Jaylen Brown (PHI) | 99% | 31.0<br><sub>31,26,31,-,37</sub> | 20.8<br><sub>20,12,12,-,36</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.4<br><sub>5,3,8,-,6</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>6,3,1,-,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>2,0,0,-,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.4 | 2.3 | 29.8 |
| Joel Embiid (PHI) | 99% | 30.8<br><sub>-,-,31,28,-</sub> | 22.0<br><sub>-,-,16,18,-</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 8.7<br><sub>-,-,10,11,-</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>-,-,4,1,-</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 0.7<br><sub>-,-,1,0,-</sub> |  | 0.9 | 1.0 | 2.5 | 35.4 |
| Dean Wade (PHI) | 96% | 21.4<br><sub>23,22,21,15,26</sub> | 3.8<br><sub>6,5,5,6,3</sub> |  | 3.8<br><sub>5,4,3,2,6</sub> |  | 1.2<br><sub>2,3,0,0,2</sub> |  | 0.5<br><sub>2,1,1,2,1</sub> |  | 0.9 | 0.3 | 0.4 | 8.9 |
| Kentavious Caldwell-Pope (PHI) | 100% | 21.3<br><sub>20,17,21,9,24</sub> | 5.2<br><sub>5,6,6,0,11</sub> | 4.5 · – | 2.1<br><sub>4,3,1,0,1</sub> |  | 1.4<br><sub>1,0,1,0,1</sub> |  | 0.8<br><sub>1,2,1,0,3</sub> |  | 1.0 | 0.2 | 0.5 | 8.7 |
| Anfernee Simons (PHI) | 99% | 21.1<br><sub>26,18,20,26,24</sub> | 9.3<br><sub>12,9,17,5,15</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>2,1,4,2,3</sub> |  | 1.6<br><sub>2,4,1,3,0</sub> |  | 1.7<br><sub>2,3,5,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.6 | 0.1 | 0.6 | 12.7 |
| Dominick Barlow (PHI) | 96% | 21.0<br><sub>13,23,26,29,29</sub> | 7.3<br><sub>4,10,6,22,5</sub> |  | 4.2<br><sub>1,4,4,3,3</sub> |  | 1.1<br><sub>0,0,1,2,4</sub> |  | 0.2<br><sub>0,0,0,2,0</sub> |  | 0.8 | 0.8 | 0.6 | 12.6 |
| Adem Bona (PHI) | 99% | 14.7<br><sub>19,17,14,18,19</sub> | 3.5<br><sub>8,4,2,5,2</sub> |  | 4.6<br><sub>5,2,5,13,6</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 0.5 | 8.7 |
| Jabari Walker (PHI) | 88% | 11.4<br><sub>20,5,-,12,12</sub> | 4.2<br><sub>9,0,-,6,3</sub> |  | 3.1<br><sub>1,3,-,3,3</sub> |  | 0.6<br><sub>0,1,-,0,0</sub> |  | 0.4<br><sub>2,0,-,2,1</sub> |  | 0.4 | 0.1 | 0.4 | 7.9 |
| Justin Edwards (PHI) | 52% | 7.3<br><sub>7,4,-,11,-</sub> | 3.3<br><sub>5,0,-,9,-</sub> |  | 0.9<br><sub>2,1,-,1,-</sub> |  | 0.5<br><sub>1,0,-,0,-</sub> |  | 0.3<br><sub>1,0,-,1,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.7 |
| Rayan Rupert (PHI) | 58% | 6.9<br><sub>5,-,-,-,-</sub> | 2.5<br><sub>2,-,-,-,-</sub> |  | 1.5<br><sub>1,-,-,-,-</sub> |  | 0.6<br><sub>1,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.6 |
| Labaron Philon Jr. (PHI) | 67% | 6.6<br><sub>7,4,-,15,2</sub> | 3.0<br><sub>0,0,-,7,0</sub> |  | 0.7<br><sub>0,0,-,1,0</sub> |  | 1.0<br><sub>2,1,-,3,0</sub> |  | 0.2<br><sub>0,0,-,1,0</sub> |  | 0.2 | 0.1 | 0.4 | 4.6 |
| Tacko Fall (PHI) | 52% | 5.9<br><sub>8,4,-,-,-</sub> | 2.2<br><sub>2,6,-,-,-</sub> |  | 1.9<br><sub>0,3,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.5 | 0.4 | 4.3 |
| Caleb Love (PHI) | 52% | 5.9<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |

</details>


### DAL @ HOU
Out: Kyrie Irving (DAL), Dereck Lively II (DAL), P.J. Washington (DAL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant AST over 3.5 (4+) | DAL @ HOU | draftkings | 1.96 | 1.95 | 1.62 | 61.9% | 47.6% | 51.3% | +0.6% | +21.4% | 0.2% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.0–116.2 | DAL 30% | 3.28 / 1.44 | HOU -7.5 | 225.5 | HOU -14.5 covers 30%; o220.5 60% |
| Expected (weighted by chance each plays) | 108.8–115.6 | DAL 32% | 3.08 / 1.48 | HOU -6.5 | 224.5 | HOU -14.5 covers 29%; o220.5 58% |
| if Tari Eason plays | 109.4–116.5 | DAL 31% | 3.27 / 1.44 | HOU -7.5 | 225.5 | HOU -14.5 covers 30%; o220.5 61% |
| if Caleb Martin plays | 108.7–115.8 | DAL 30% | 3.28 / 1.44 | HOU -7.5 | 224.5 | HOU -14.5 covers 30%; o220.5 58% |
| if Daniel Gafford plays | 107.8–115.0 | DAL 30% | 3.28 / 1.44 | HOU -7.5 | 222.5 | HOU -14.5 covers 30%; o220.5 55% |
| if Cooper Flagg plays | 108.9–115.0 | DAL 33% | 3.02 / 1.49 | HOU -6.5 | 223.5 | HOU -14.5 covers 27%; o220.5 57% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tari Eason (HOU) | Questionable | 55% | 21.9 | 9.4 | 4.9 | 1.4 | 1.0 | 1.1 | 0.8 | 1.2 | 15.8 | full tables below |
| Caleb Martin (DAL) | Doubtful | 20% | 30.2 | 11.8 | 4.7 | 3.8 | 1.4 | 1.3 | 0.4 | 2.0 | 20.3 | full tables below |
| Daniel Gafford (DAL) | Doubtful | 20% | 31.1 | 15.0 | 8.2 | 2.7 | 0.5 | 1.0 | 1.3 | 2.5 | 25.8 | full tables below |
| Cooper Flagg (DAL) | Doubtful | 20% | 36.6 | 29.4 | 7.2 | 8.4 | 1.7 | 1.7 | 1.1 | 4.2 | 45.1 | full tables below |

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Morez Johnson Jr. | 99% | 34.6<br><sub>35,31,33,30,27</sub> | 15.5<br><sub>14,16,14,8,9</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 7.9<br><sub>9,13,5,10,6</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>5,2,2,2,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.6<br><sub>0,0,0,0,1</sub> |  | 1.1 | 0.5 | 2.8 | 26.9 |
| Zaccharie Risacher | 99% | 33.1<br><sub>33,29,35,20,27</sub> | 15.3<br><sub>15,20,14,3,13</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>5,2,7,2,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>2,2,0,1,1</sub> |  | 1.5<br><sub>1,2,0,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.7 | 1.9 | 22.9 |
| Santi Aldama | 99% | 32.2<br><sub>25,19,24,26,32</sub> | 17.7<br><sub>7,6,2,18,24</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>8,3,5,3,5</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>4,3,2,2,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>1,0,0,3,4</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.5 | 2.4 | 27.9 |
| Naji Marshall | 88% | 30.4<br><sub>23,12,-,15,24</sub> | 17.7<br><sub>10,3,-,10,15</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>5,0,-,1,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>2,1,-,1,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>0,1,-,1,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.7 | 0.2 | 2.6 | 25.4 |
| Max Christie | 99% | 29.3<br><sub>12,30,23,22,19</sub> | 14.8<br><sub>3,22,9,11,3</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>2,2,2,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>0,3,0,0,2</sub> |  | 2.4<br><sub>0,6,3,3,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.4 | 1.9 | 20.2 |
| Walter Clayton Jr. | 99% | 29.2<br><sub>19,17,10,8,9</sub> | 15.7<br><sub>14,3,0,0,1</sub> |  | 3.2<br><sub>0,1,0,0,1</sub> |  | 4.8<br><sub>2,5,2,2,0</sub> |  | 2.0<br><sub>2,1,0,0,0</sub> |  | 1.0 | 0.2 | 2.4 | 23.7 |
| Sergio de Larrea | 67% | 26.1<br><sub>-,-,9,9,9</sub> | 9.6<br><sub>-,-,1,2,4</sub> |  | 4.7<br><sub>-,-,3,2,1</sub> |  | 2.9<br><sub>-,-,1,2,2</sub> |  | 0.9<br><sub>-,-,0,0,0</sub> |  | 0.7 | 0.3 | 1.6 | 17.2 |
| Marcus Sasser | 52% | 22.3<br><sub>2,-,2,-,-</sub> | 9.7<br><sub>0,-,0,-,-</sub> |  | 1.9<br><sub>0,-,0,-,-</sub> |  | 2.6<br><sub>0,-,0,-,-</sub> |  | 1.4<br><sub>0,-,0,-,-</sub> |  | 0.8 | 0.1 | 1.4 | 14.2 |
| Moussa Cisse | 64% | 18.5<br><sub>10,5,4,2,-</sub> | 5.5<br><sub>3,0,0,0,-</sub> |  | 6.8<br><sub>6,5,0,0,-</sub> |  | 0.6<br><sub>1,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.6 | 1.2 | 1.1 | 12.9 |
| Tarik Biberovic | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |

</details>

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 99% | 35.6<br><sub>35,30,36,33,-</sub> | 22.2<br><sub>21,26,18,16,-</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>1,6,4,3,-</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>2,3,3,5,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>1,3,0,0,-</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.8 | 2.9 | 31.4 |
| Alperen Sengun | 93% | 35.3<br><sub>36,32,40,38,34</sub> | 21.9<br><sub>26,27,36,28,17</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 9.5<br><sub>10,11,18,8,10</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 7.4<br><sub>7,7,4,6,9</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 0.7<br><sub>2,1,1,1,0</sub> |  | 1.2 | 0.8 | 3.2 | 38.8 |
| Amen Thompson | 98% | 35.1<br><sub>31,30,32,37,38</sub> | 16.4<br><sub>4,20,11,15,15</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>8,4,10,8,7</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 4.1<br><sub>1,3,2,8,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 0.7<br><sub>1,2,0,0,0</sub> |  | 1.4 | 0.7 | 1.9 | 27.7 |
| Jabari Smith Jr. | 99% | 32.8<br><sub>12,-,29,33,38</sub> | 15.0<br><sub>6,-,13,13,28</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>4,-,3,5,2</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>1,-,1,0,3</sub> |  | 2.1<br><sub>0,-,2,3,4</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.7 | 0.9 | 1.1 | 22.9 |
| Fred VanVleet | 91% | 31.2<br><sub>34,24,31,30,-</sub> | 12.2<br><sub>22,2,8,8,-</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>3,3,0,2,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 5.4<br><sub>3,2,5,3,-</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>6,0,2,2,-</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.5 | 1.4 | 20.3 |
| Marcus Smart | 98% | 23.8<br><sub>21,29,16,16,33</sub> | 8.3<br><sub>4,16,0,6,10</sub> |  | 2.4<br><sub>6,5,1,0,3</sub> |  | 2.8<br><sub>2,3,2,2,2</sub> |  | 1.3<br><sub>0,4,0,2,2</sub> |  | 1.1 | 0.5 | 1.5 | 13.5 |
| Reed Sheppard | 99% | 22.0<br><sub>20,17,16,23,31</sub> | 10.2<br><sub>6,3,4,23,15</sub> |  | 2.0<br><sub>2,2,1,1,2</sub> |  | 2.4<br><sub>3,3,0,1,5</sub> |  | 1.8<br><sub>2,1,0,7,3</sub> |  | 1.4 | 0.5 | 1.0 | 14.7 |
| Bogdan Bogdanovic | 67% | 12.4<br><sub>6,13,5,-,21</sub> | 4.9<br><sub>0,3,0,-,11</sub> |  | 1.5<br><sub>0,3,0,-,2</sub> |  | 1.2<br><sub>0,3,1,-,2</sub> |  | 0.7<br><sub>0,1,0,-,1</sub> |  | 0.5 | 0.1 | 0.6 | 7.5 |
| Isaiah Crawford | 80% | 12.3<br><sub>-,5,1,11,21</sub> | 3.5<br><sub>-,0,0,0,3</sub> |  | 2.3<br><sub>-,2,1,0,3</sub> |  | 0.6<br><sub>-,0,0,0,1</sub> |  | 0.3<br><sub>-,0,0,0,1</sub> |  | 0.4 | 0.3 | 0.4 | 6.4 |
| Steven Adams | 58% | 11.9<br><sub>-,13,6,13,-</sub> | 3.2<br><sub>-,2,1,2,-</sub> |  | 4.2<br><sub>-,4,2,3,-</sub> |  | 0.7<br><sub>-,0,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.4 | 0.6 | 8.2 |
| Clint Capela | 64% | 11.5<br><sub>10,-,-,4,12</sub> | 3.3<br><sub>4,-,-,0,4</sub> |  | 4.5<br><sub>9,-,-,2,11</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.7 | 0.5 | 8.5 |
| Jae'Sean Tate | 88% | 8.9<br><sub>6,5,1,4,13</sub> | 2.9<br><sub>0,4,0,2,2</sub> |  | 2.3<br><sub>5,1,0,3,6</sub> |  | 0.7<br><sub>1,0,0,2,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.9 |
| Oscar Tshiebwe | 52% | 6.4<br><sub>-,-,1,-,-</sub> | 2.6<br><sub>-,-,0,-,-</sub> |  | 2.5<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.5 |
| Quadir Copeland | 52% | 6.2<br><sub>-,5,-,-,-</sub> | 2.6<br><sub>-,3,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 3.5 |
| Bruce Thornton | 52% | 6.0<br><sub>-,5,-,-,-</sub> | 3.1<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,1,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |

</details>

<details><summary>if Caleb Martin plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Morez Johnson Jr. (DAL) | 99% | 33.4<br><sub>35,31,33,30,27</sub> | 14.2<br><sub>14,16,14,8,9</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 7.5<br><sub>9,13,5,10,6</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>5,2,2,2,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.5<br><sub>0,0,0,0,1</sub> |  | 1.1 | 0.5 | 2.6 | 25.0 |
| Zaccharie Risacher (DAL) | 99% | 32.3<br><sub>33,29,35,20,27</sub> | 14.5<br><sub>15,20,14,3,13</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>5,2,7,2,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>2,2,0,1,1</sub> |  | 1.4<br><sub>1,2,0,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.7 | 1.8 | 21.6 |
| Santi Aldama (DAL) | 99% | 31.1<br><sub>25,19,24,26,32</sub> | 16.5<br><sub>7,6,2,18,24</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>8,3,5,3,5</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>4,3,2,2,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>1,0,0,3,4</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.5 | 2.3 | 26.1 |
| Caleb Martin (DAL) | 100% | 30.2<br><sub>28,26,28,34,23</sub> | 11.8<br><sub>7,16,26,13,3</sub> |  | 4.7<br><sub>3,1,6,4,5</sub> |  | 3.8<br><sub>5,4,0,3,2</sub> |  | 1.4<br><sub>1,4,4,2,1</sub> |  | 1.3 | 0.4 | 2.0 | 20.3 |
| Naji Marshall (DAL) | 88% | 29.7<br><sub>23,12,-,15,24</sub> | 16.4<br><sub>10,3,-,10,15</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>5,0,-,1,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>2,1,-,1,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>0,1,-,1,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.6 | 0.2 | 2.5 | 24.0 |
| Max Christie (DAL) | 99% | 28.5<br><sub>12,30,23,22,19</sub> | 13.6<br><sub>3,22,9,11,3</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>2,2,2,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>0,3,0,0,2</sub> |  | 2.3<br><sub>0,6,3,3,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.4 | 1.6 | 18.6 |
| Walter Clayton Jr. (DAL) | 99% | 24.9<br><sub>19,17,10,8,9</sub> | 12.1<br><sub>14,3,0,0,1</sub> |  | 2.8<br><sub>0,1,0,0,1</sub> |  | 3.9<br><sub>2,5,2,2,0</sub> |  | 1.6<br><sub>2,1,0,0,0</sub> |  | 0.8 | 0.2 | 1.9 | 18.8 |
| Sergio de Larrea (DAL) | 67% | 21.4<br><sub>-,-,9,9,9</sub> | 7.7<br><sub>-,-,1,2,4</sub> |  | 3.7<br><sub>-,-,3,2,1</sub> |  | 2.4<br><sub>-,-,1,2,2</sub> |  | 0.7<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.2 | 1.2 | 13.8 |
| Marcus Sasser (DAL) | 52% | 18.0<br><sub>2,-,2,-,-</sub> | 7.8<br><sub>0,-,0,-,-</sub> |  | 1.4<br><sub>0,-,0,-,-</sub> |  | 2.1<br><sub>0,-,0,-,-</sub> |  | 1.1<br><sub>0,-,0,-,-</sub> |  | 0.6 | 0.1 | 1.1 | 11.3 |
| Moussa Cisse (DAL) | 64% | 14.5<br><sub>10,5,4,2,-</sub> | 4.2<br><sub>3,0,0,0,-</sub> |  | 5.2<br><sub>6,5,0,0,-</sub> |  | 0.4<br><sub>1,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.9 | 0.8 | 9.9 |
| Tarik Biberovic (DAL) | 30% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Kevin Durant (HOU) | 99% | 35.6<br><sub>35,30,36,33,-</sub> | 22.1<br><sub>21,26,18,16,-</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>1,6,4,3,-</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>2,3,3,5,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>1,3,0,0,-</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.8 | 2.9 | 31.3 |
| Alperen Sengun (HOU) | 93% | 35.3<br><sub>36,32,40,38,34</sub> | 21.9<br><sub>26,27,36,28,17</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 9.6<br><sub>10,11,18,8,10</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 7.4<br><sub>7,7,4,6,9</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 0.7<br><sub>2,1,1,1,0</sub> |  | 1.2 | 0.8 | 3.2 | 38.8 |
| Amen Thompson (HOU) | 98% | 35.2<br><sub>31,30,32,37,38</sub> | 16.4<br><sub>4,20,11,15,15</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>8,4,10,8,7</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 4.2<br><sub>1,3,2,8,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 0.7<br><sub>1,2,0,0,0</sub> |  | 1.4 | 0.6 | 1.9 | 27.7 |
| Jabari Smith Jr. (HOU) | 99% | 32.8<br><sub>12,-,29,33,38</sub> | 14.9<br><sub>6,-,13,13,28</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>4,-,3,5,2</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>1,-,1,0,3</sub> |  | 2.1<br><sub>0,-,2,3,4</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.7 | 0.9 | 1.1 | 22.7 |
| Fred VanVleet (HOU) | 91% | 31.3<br><sub>34,24,31,30,-</sub> | 12.2<br><sub>22,2,8,8,-</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>3,3,0,2,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 5.5<br><sub>3,2,5,3,-</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>6,0,2,2,-</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.4 | 1.3 | 20.4 |
| Marcus Smart (HOU) | 98% | 23.9<br><sub>21,29,16,16,33</sub> | 8.3<br><sub>4,16,0,6,10</sub> |  | 2.5<br><sub>6,5,1,0,3</sub> |  | 2.8<br><sub>2,3,2,2,2</sub> |  | 1.3<br><sub>0,4,0,2,2</sub> |  | 1.1 | 0.5 | 1.5 | 13.6 |
| Reed Sheppard (HOU) | 99% | 22.0<br><sub>20,17,16,23,31</sub> | 10.2<br><sub>6,3,4,23,15</sub> |  | 2.0<br><sub>2,2,1,1,2</sub> |  | 2.5<br><sub>3,3,0,1,5</sub> |  | 1.8<br><sub>2,1,0,7,3</sub> |  | 1.4 | 0.5 | 1.0 | 14.6 |
| Bogdan Bogdanovic (HOU) | 67% | 12.5<br><sub>6,13,5,-,21</sub> | 4.9<br><sub>0,3,0,-,11</sub> |  | 1.5<br><sub>0,3,0,-,2</sub> |  | 1.2<br><sub>0,3,1,-,2</sub> |  | 0.7<br><sub>0,1,0,-,1</sub> |  | 0.5 | 0.1 | 0.6 | 7.6 |
| Isaiah Crawford (HOU) | 80% | 12.3<br><sub>-,5,1,11,21</sub> | 3.4<br><sub>-,0,0,0,3</sub> |  | 2.3<br><sub>-,2,1,0,3</sub> |  | 0.6<br><sub>-,0,0,0,1</sub> |  | 0.3<br><sub>-,0,0,0,1</sub> |  | 0.4 | 0.3 | 0.4 | 6.3 |
| Steven Adams (HOU) | 58% | 11.8<br><sub>-,13,6,13,-</sub> | 3.1<br><sub>-,2,1,2,-</sub> |  | 4.2<br><sub>-,4,2,3,-</sub> |  | 0.7<br><sub>-,0,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.4 | 0.6 | 8.1 |
| Clint Capela (HOU) | 64% | 11.4<br><sub>10,-,-,4,12</sub> | 3.3<br><sub>4,-,-,0,4</sub> |  | 4.5<br><sub>9,-,-,2,11</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.7 | 0.5 | 8.4 |
| Jae'Sean Tate (HOU) | 88% | 8.8<br><sub>6,5,1,4,13</sub> | 2.8<br><sub>0,4,0,2,2</sub> |  | 2.3<br><sub>5,1,0,3,6</sub> |  | 0.7<br><sub>1,0,0,2,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.8 |
| Oscar Tshiebwe (HOU) | 52% | 6.5<br><sub>-,-,1,-,-</sub> | 2.6<br><sub>-,-,0,-,-</sub> |  | 2.6<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.6 |
| Quadir Copeland (HOU) | 52% | 6.3<br><sub>-,5,-,-,-</sub> | 2.6<br><sub>-,3,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 3.5 |
| Bruce Thornton (HOU) | 52% | 5.9<br><sub>-,5,-,-,-</sub> | 3.1<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,1,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |

</details>

<details><summary>if Daniel Gafford plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Morez Johnson Jr. (DAL) | 99% | 33.2<br><sub>35,31,33,30,27</sub> | 13.9<br><sub>14,16,14,8,9</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 7.4<br><sub>9,13,5,10,6</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>5,2,2,2,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.5<br><sub>0,0,0,0,1</sub> |  | 1.1 | 0.5 | 2.6 | 24.5 |
| Zaccharie Risacher (DAL) | 99% | 32.2<br><sub>33,29,35,20,27</sub> | 14.3<br><sub>15,20,14,3,13</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>5,2,7,2,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>2,2,0,1,1</sub> |  | 1.4<br><sub>1,2,0,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.7 | 1.8 | 21.4 |
| Santi Aldama (DAL) | 99% | 31.1<br><sub>25,19,24,26,32</sub> | 16.2<br><sub>7,6,2,18,24</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>8,3,5,3,5</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>4,3,2,2,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>1,0,0,3,4</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.5 | 2.3 | 25.9 |
| Daniel Gafford (DAL) | 100% | 31.1<br><sub>20,33,34,34,32</sub> | 15.0<br><sub>7,13,12,11,4</sub> |  | 8.2<br><sub>5,13,7,7,4</sub> |  | 2.7<br><sub>0,6,5,0,2</sub> |  | 0.5<br><sub>1,1,0,0,0</sub> |  | 1.0 | 1.3 | 2.5 | 25.8 |
| Naji Marshall (DAL) | 88% | 29.0<br><sub>23,12,-,15,24</sub> | 15.4<br><sub>10,3,-,10,15</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>5,0,-,1,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>2,1,-,1,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>0,1,-,1,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.6 | 0.2 | 2.4 | 22.9 |
| Max Christie (DAL) | 99% | 27.7<br><sub>12,30,23,22,19</sub> | 13.1<br><sub>3,22,9,11,3</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>2,2,2,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>0,3,0,0,2</sub> |  | 2.2<br><sub>0,6,3,3,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.4 | 1.5 | 17.9 |
| Walter Clayton Jr. (DAL) | 99% | 24.8<br><sub>19,17,10,8,9</sub> | 12.0<br><sub>14,3,0,0,1</sub> |  | 2.8<br><sub>0,1,0,0,1</sub> |  | 3.9<br><sub>2,5,2,2,0</sub> |  | 1.6<br><sub>2,1,0,0,0</sub> |  | 0.8 | 0.2 | 1.9 | 18.7 |
| Sergio de Larrea (DAL) | 67% | 20.1<br><sub>-,-,9,9,9</sub> | 7.0<br><sub>-,-,1,2,4</sub> |  | 3.4<br><sub>-,-,3,2,1</sub> |  | 2.3<br><sub>-,-,1,2,2</sub> |  | 0.6<br><sub>-,-,0,0,0</sub> |  | 0.5 | 0.2 | 1.2 | 12.7 |
| Marcus Sasser (DAL) | 52% | 17.9<br><sub>2,-,2,-,-</sub> | 7.5<br><sub>0,-,0,-,-</sub> |  | 1.4<br><sub>0,-,0,-,-</sub> |  | 2.0<br><sub>0,-,0,-,-</sub> |  | 1.1<br><sub>0,-,0,-,-</sub> |  | 0.6 | 0.1 | 1.1 | 11.0 |
| Moussa Cisse (DAL) | 64% | 14.1<br><sub>10,5,4,2,-</sub> | 4.1<br><sub>3,0,0,0,-</sub> |  | 5.1<br><sub>6,5,0,0,-</sub> |  | 0.4<br><sub>1,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.9 | 0.8 | 9.6 |
| Tarik Biberovic (DAL) | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Kevin Durant (HOU) | 99% | 35.6<br><sub>35,30,36,33,-</sub> | 22.0<br><sub>21,26,18,16,-</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>1,6,4,3,-</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>2,3,3,5,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>1,3,0,0,-</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.8 | 2.9 | 31.1 |
| Alperen Sengun (HOU) | 93% | 35.4<br><sub>36,32,40,38,34</sub> | 21.9<br><sub>26,27,36,28,17</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 9.5<br><sub>10,11,18,8,10</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 7.4<br><sub>7,7,4,6,9</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 0.7<br><sub>2,1,1,1,0</sub> |  | 1.2 | 0.8 | 3.2 | 38.8 |
| Amen Thompson (HOU) | 98% | 35.1<br><sub>31,30,32,37,38</sub> | 16.4<br><sub>4,20,11,15,15</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>8,4,10,8,7</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 4.2<br><sub>1,3,2,8,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 0.7<br><sub>1,2,0,0,0</sub> |  | 1.4 | 0.7 | 1.9 | 27.8 |
| Jabari Smith Jr. (HOU) | 99% | 32.8<br><sub>12,-,29,33,38</sub> | 14.8<br><sub>6,-,13,13,28</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>4,-,3,5,2</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>1,-,1,0,3</sub> |  | 2.1<br><sub>0,-,2,3,4</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.7 | 0.9 | 1.1 | 22.7 |
| Fred VanVleet (HOU) | 91% | 31.3<br><sub>34,24,31,30,-</sub> | 12.2<br><sub>22,2,8,8,-</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>3,3,0,2,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 5.5<br><sub>3,2,5,3,-</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>6,0,2,2,-</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.5 | 1.3 | 20.4 |
| Marcus Smart (HOU) | 98% | 23.9<br><sub>21,29,16,16,33</sub> | 8.2<br><sub>4,16,0,6,10</sub> |  | 2.5<br><sub>6,5,1,0,3</sub> |  | 2.8<br><sub>2,3,2,2,2</sub> |  | 1.3<br><sub>0,4,0,2,2</sub> |  | 1.1 | 0.4 | 1.5 | 13.5 |
| Reed Sheppard (HOU) | 99% | 21.9<br><sub>20,17,16,23,31</sub> | 10.1<br><sub>6,3,4,23,15</sub> |  | 2.0<br><sub>2,2,1,1,2</sub> |  | 2.4<br><sub>3,3,0,1,5</sub> |  | 1.8<br><sub>2,1,0,7,3</sub> |  | 1.4 | 0.5 | 1.0 | 14.5 |
| Bogdan Bogdanovic (HOU) | 67% | 12.5<br><sub>6,13,5,-,21</sub> | 4.9<br><sub>0,3,0,-,11</sub> |  | 1.5<br><sub>0,3,0,-,2</sub> |  | 1.2<br><sub>0,3,1,-,2</sub> |  | 0.7<br><sub>0,1,0,-,1</sub> |  | 0.5 | 0.1 | 0.6 | 7.6 |
| Isaiah Crawford (HOU) | 80% | 12.4<br><sub>-,5,1,11,21</sub> | 3.5<br><sub>-,0,0,0,3</sub> |  | 2.3<br><sub>-,2,1,0,3</sub> |  | 0.6<br><sub>-,0,0,0,1</sub> |  | 0.3<br><sub>-,0,0,0,1</sub> |  | 0.4 | 0.3 | 0.4 | 6.4 |
| Steven Adams (HOU) | 58% | 11.9<br><sub>-,13,6,13,-</sub> | 3.1<br><sub>-,2,1,2,-</sub> |  | 4.2<br><sub>-,4,2,3,-</sub> |  | 0.7<br><sub>-,0,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.4 | 0.6 | 8.1 |
| Clint Capela (HOU) | 64% | 11.4<br><sub>10,-,-,4,12</sub> | 3.3<br><sub>4,-,-,0,4</sub> |  | 4.5<br><sub>9,-,-,2,11</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.7 | 0.5 | 8.4 |
| Jae'Sean Tate (HOU) | 88% | 8.8<br><sub>6,5,1,4,13</sub> | 2.8<br><sub>0,4,0,2,2</sub> |  | 2.3<br><sub>5,1,0,3,6</sub> |  | 0.7<br><sub>1,0,0,2,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.8 |
| Oscar Tshiebwe (HOU) | 52% | 6.4<br><sub>-,-,1,-,-</sub> | 2.6<br><sub>-,-,0,-,-</sub> |  | 2.5<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.5 |
| Quadir Copeland (HOU) | 52% | 6.2<br><sub>-,5,-,-,-</sub> | 2.5<br><sub>-,3,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 3.4 |
| Bruce Thornton (HOU) | 52% | 5.9<br><sub>-,5,-,-,-</sub> | 3.1<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,1,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |

</details>

<details><summary>if Tari Eason plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Morez Johnson Jr. (DAL) | 99% | 34.5<br><sub>35,31,33,30,27</sub> | 15.5<br><sub>14,16,14,8,9</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 7.9<br><sub>9,13,5,10,6</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>5,2,2,2,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.6<br><sub>0,0,0,0,1</sub> |  | 1.1 | 0.5 | 2.8 | 26.8 |
| Zaccharie Risacher (DAL) | 99% | 33.1<br><sub>33,29,35,20,27</sub> | 15.3<br><sub>15,20,14,3,13</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>5,2,7,2,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>2,2,0,1,1</sub> |  | 1.5<br><sub>1,2,0,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.7 | 1.9 | 22.9 |
| Santi Aldama (DAL) | 99% | 32.3<br><sub>25,19,24,26,32</sub> | 17.8<br><sub>7,6,2,18,24</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>8,3,5,3,5</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>4,3,2,2,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>1,0,0,3,4</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.5 | 2.4 | 27.9 |
| Naji Marshall (DAL) | 88% | 30.4<br><sub>23,12,-,15,24</sub> | 17.6<br><sub>10,3,-,10,15</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>5,0,-,1,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>2,1,-,1,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>0,1,-,1,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.7 | 0.2 | 2.6 | 25.4 |
| Max Christie (DAL) | 99% | 29.3<br><sub>12,30,23,22,19</sub> | 14.8<br><sub>3,22,9,11,3</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>2,2,2,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>0,3,0,0,2</sub> |  | 2.4<br><sub>0,6,3,3,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.4 | 1.8 | 20.1 |
| Walter Clayton Jr. (DAL) | 99% | 29.3<br><sub>19,17,10,8,9</sub> | 15.7<br><sub>14,3,0,0,1</sub> |  | 3.2<br><sub>0,1,0,0,1</sub> |  | 4.7<br><sub>2,5,2,2,0</sub> |  | 2.0<br><sub>2,1,0,0,0</sub> |  | 1.0 | 0.2 | 2.3 | 23.7 |
| Sergio de Larrea (DAL) | 67% | 26.1<br><sub>-,-,9,9,9</sub> | 9.6<br><sub>-,-,1,2,4</sub> |  | 4.7<br><sub>-,-,3,2,1</sub> |  | 2.9<br><sub>-,-,1,2,2</sub> |  | 0.9<br><sub>-,-,0,0,0</sub> |  | 0.7 | 0.3 | 1.6 | 17.1 |
| Marcus Sasser (DAL) | 52% | 22.4<br><sub>2,-,2,-,-</sub> | 9.8<br><sub>0,-,0,-,-</sub> |  | 1.9<br><sub>0,-,0,-,-</sub> |  | 2.6<br><sub>0,-,0,-,-</sub> |  | 1.4<br><sub>0,-,0,-,-</sub> |  | 0.8 | 0.1 | 1.5 | 14.3 |
| Moussa Cisse (DAL) | 64% | 18.7<br><sub>10,5,4,2,-</sub> | 5.6<br><sub>3,0,0,0,-</sub> |  | 6.9<br><sub>6,5,0,0,-</sub> |  | 0.6<br><sub>1,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.6 | 1.1 | 1.1 | 13.1 |
| Tarik Biberovic (DAL) | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Kevin Durant (HOU) | 99% | 33.4<br><sub>35,30,36,33,-</sub> | 21.1<br><sub>21,26,18,16,-</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>1,6,4,3,-</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>2,3,3,5,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>1,3,0,0,-</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.8 | 2.6 | 29.8 |
| Alperen Sengun (HOU) | 93% | 33.0<br><sub>36,32,40,38,34</sub> | 20.9<br><sub>26,27,36,28,17</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 9.0<br><sub>10,11,18,8,10</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 7.2<br><sub>7,7,4,6,9</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 0.7<br><sub>2,1,1,1,0</sub> |  | 1.1 | 0.8 | 3.0 | 37.1 |
| Amen Thompson (HOU) | 98% | 32.5<br><sub>31,30,32,37,38</sub> | 15.8<br><sub>4,20,11,15,15</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 6.6<br><sub>8,4,10,8,7</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 4.1<br><sub>1,3,2,8,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 0.7<br><sub>1,2,0,0,0</sub> |  | 1.3 | 0.6 | 1.9 | 26.5 |
| Jabari Smith Jr. (HOU) | 99% | 29.9<br><sub>12,-,29,33,38</sub> | 13.9<br><sub>6,-,13,13,28</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>4,-,3,5,2</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>1,-,1,0,3</sub> |  | 1.9<br><sub>0,-,2,3,4</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.6 | 0.8 | 1.0 | 21.1 |
| Fred VanVleet (HOU) | 91% | 28.8<br><sub>34,24,31,30,-</sub> | 11.4<br><sub>22,2,8,8,-</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>3,3,0,2,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>3,2,5,3,-</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>6,0,2,2,-</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.4 | 1.3 | 19.3 |
| Tari Eason (HOU) | 100% | 21.9<br><sub>28,28,25,-,-</sub> | 9.4<br><sub>13,12,11,-,-</sub> | 8.5 · – | 4.9<br><sub>3,7,7,-,-</sub> | 5.5 | 1.4<br><sub>2,1,1,-,-</sub> |  | 1.0<br><sub>3,3,0,-,-</sub> | 1.5 | 1.1 | 0.8 | 1.2 | 15.8 |
| Marcus Smart (HOU) | 98% | 21.6<br><sub>21,29,16,16,33</sub> | 7.6<br><sub>4,16,0,6,10</sub> |  | 2.3<br><sub>6,5,1,0,3</sub> |  | 2.6<br><sub>2,3,2,2,2</sub> |  | 1.1<br><sub>0,4,0,2,2</sub> |  | 1.0 | 0.4 | 1.4 | 12.5 |
| Reed Sheppard (HOU) | 99% | 19.9<br><sub>20,17,16,23,31</sub> | 9.7<br><sub>6,3,4,23,15</sub> |  | 1.8<br><sub>2,2,1,1,2</sub> |  | 2.4<br><sub>3,3,0,1,5</sub> |  | 1.7<br><sub>2,1,0,7,3</sub> |  | 1.3 | 0.4 | 1.0 | 13.8 |
| Bogdan Bogdanovic (HOU) | 67% | 11.3<br><sub>6,13,5,-,21</sub> | 4.6<br><sub>0,3,0,-,11</sub> |  | 1.3<br><sub>0,3,0,-,2</sub> |  | 1.2<br><sub>0,3,1,-,2</sub> |  | 0.6<br><sub>0,1,0,-,1</sub> |  | 0.4 | 0.1 | 0.5 | 7.2 |
| Steven Adams (HOU) | 58% | 10.0<br><sub>-,13,6,13,-</sub> | 2.8<br><sub>-,2,1,2,-</sub> |  | 3.7<br><sub>-,4,2,3,-</sub> |  | 0.7<br><sub>-,0,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.3 | 0.6 | 7.2 |
| Clint Capela (HOU) | 64% | 9.5<br><sub>10,-,-,4,12</sub> | 2.9<br><sub>4,-,-,0,4</sub> |  | 3.7<br><sub>9,-,-,2,11</sub> |  | 0.6<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.6 | 0.5 | 7.3 |
| Isaiah Crawford (HOU) | 80% | 8.9<br><sub>-,5,1,11,21</sub> | 2.8<br><sub>-,0,0,0,3</sub> |  | 1.7<br><sub>-,2,1,0,3</sub> |  | 0.5<br><sub>-,0,0,0,1</sub> |  | 0.2<br><sub>-,0,0,0,1</sub> |  | 0.3 | 0.3 | 0.3 | 4.9 |
| Jae'Sean Tate (HOU) | 88% | 7.0<br><sub>6,5,1,4,13</sub> | 2.4<br><sub>0,4,0,2,2</sub> |  | 1.8<br><sub>5,1,0,3,6</sub> |  | 0.6<br><sub>1,0,0,2,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.8 |
| Oscar Tshiebwe (HOU) | 52% | 6.1<br><sub>-,-,1,-,-</sub> | 2.7<br><sub>-,-,0,-,-</sub> |  | 2.5<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.7 |
| Quadir Copeland (HOU) | 52% | 5.8<br><sub>-,5,-,-,-</sub> | 2.7<br><sub>-,3,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.1 | 0.2 | 0.5 | 3.6 |
| Bruce Thornton (HOU) | 52% | 5.7<br><sub>-,5,-,-,-</sub> | 3.2<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,1,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |

</details>

<details><summary>if Cooper Flagg plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg (DAL) | 100% | 36.6<br><sub>33,37,38,40,37</sub> | 29.4<br><sub>48,29,39,41,39</sub> |  | 7.2<br><sub>7,8,7,7,11</sub> |  | 8.4<br><sub>8,7,15,15,10</sub> |  | 1.7<br><sub>2,3,2,0,5</sub> |  | 1.7 | 1.1 | 4.2 | 45.1 |
| Morez Johnson Jr. (DAL) | 99% | 32.2<br><sub>35,31,33,30,27</sub> | 12.4<br><sub>14,16,14,8,9</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 7.2<br><sub>9,13,5,10,6</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>5,2,2,2,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.4<br><sub>0,0,0,0,1</sub> |  | 1.1 | 0.5 | 2.0 | 22.3 |
| Zaccharie Risacher (DAL) | 99% | 31.6<br><sub>33,29,35,20,27</sub> | 12.8<br><sub>15,20,14,3,13</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>5,2,7,2,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>2,2,0,1,1</sub> |  | 1.3<br><sub>1,2,0,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.7 | 1.5 | 19.3 |
| Santi Aldama (DAL) | 99% | 30.5<br><sub>25,19,24,26,32</sub> | 14.5<br><sub>7,6,2,18,24</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>8,3,5,3,5</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>4,3,2,2,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>1,0,0,3,4</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.5 | 1.7 | 23.3 |
| Naji Marshall (DAL) | 88% | 28.8<br><sub>23,12,-,15,24</sub> | 14.2<br><sub>10,3,-,10,15</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>5,0,-,1,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>2,1,-,1,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>0,1,-,1,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.6 | 0.1 | 1.9 | 21.1 |
| Max Christie (DAL) | 99% | 27.1<br><sub>12,30,23,22,19</sub> | 11.3<br><sub>3,22,9,11,3</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>2,2,2,3,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>0,3,0,0,2</sub> |  | 2.0<br><sub>0,6,3,3,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.4 | 1.1 | 15.7 |
| Walter Clayton Jr. (DAL) | 99% | 21.8<br><sub>19,17,10,8,9</sub> | 8.9<br><sub>14,3,0,0,1</sub> |  | 2.5<br><sub>0,1,0,0,1</sub> |  | 3.3<br><sub>2,5,2,2,0</sub> |  | 1.3<br><sub>2,1,0,0,0</sub> |  | 0.7 | 0.2 | 1.5 | 14.7 |
| Sergio de Larrea (DAL) | 67% | 18.9<br><sub>-,-,9,9,9</sub> | 5.9<br><sub>-,-,1,2,4</sub> |  | 3.3<br><sub>-,-,3,2,1</sub> |  | 1.9<br><sub>-,-,1,2,2</sub> |  | 0.5<br><sub>-,-,0,0,0</sub> |  | 0.5 | 0.2 | 0.8 | 11.2 |
| Marcus Sasser (DAL) | 52% | 16.9<br><sub>2,-,2,-,-</sub> | 6.3<br><sub>0,-,0,-,-</sub> |  | 1.3<br><sub>0,-,0,-,-</sub> |  | 1.7<br><sub>0,-,0,-,-</sub> |  | 0.9<br><sub>0,-,0,-,-</sub> |  | 0.5 | 0.1 | 0.8 | 9.4 |
| Moussa Cisse (DAL) | 64% | 13.7<br><sub>10,5,4,2,-</sub> | 3.5<br><sub>3,0,0,0,-</sub> |  | 4.9<br><sub>6,5,0,0,-</sub> |  | 0.4<br><sub>1,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.9 | 0.6 | 8.8 |
| Tarik Biberovic (DAL) | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.8 |
| Kevin Durant (HOU) | 99% | 35.5<br><sub>35,30,36,33,-</sub> | 22.0<br><sub>21,26,18,16,-</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>1,6,4,3,-</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>2,3,3,5,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>1,3,0,0,-</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.8 | 2.9 | 31.1 |
| Alperen Sengun (HOU) | 93% | 35.3<br><sub>36,32,40,38,34</sub> | 21.8<br><sub>26,27,36,28,17</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 9.5<br><sub>10,11,18,8,10</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 7.3<br><sub>7,7,4,6,9</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 0.7<br><sub>2,1,1,1,0</sub> |  | 1.2 | 0.8 | 3.2 | 38.7 |
| Amen Thompson (HOU) | 98% | 35.1<br><sub>31,30,32,37,38</sub> | 16.3<br><sub>4,20,11,15,15</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>8,4,10,8,7</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 4.2<br><sub>1,3,2,8,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 0.7<br><sub>1,2,0,0,0</sub> |  | 1.4 | 0.6 | 1.9 | 27.6 |
| Jabari Smith Jr. (HOU) | 99% | 32.7<br><sub>12,-,29,33,38</sub> | 14.9<br><sub>6,-,13,13,28</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 6.0<br><sub>4,-,3,5,2</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>1,-,1,0,3</sub> |  | 2.1<br><sub>0,-,2,3,4</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.7 | 0.9 | 1.1 | 22.8 |
| Fred VanVleet (HOU) | 91% | 31.2<br><sub>34,24,31,30,-</sub> | 12.2<br><sub>22,2,8,8,-</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>3,3,0,2,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 5.5<br><sub>3,2,5,3,-</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>6,0,2,2,-</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.4 | 1.3 | 20.4 |
| Marcus Smart (HOU) | 98% | 24.0<br><sub>21,29,16,16,33</sub> | 8.3<br><sub>4,16,0,6,10</sub> |  | 2.5<br><sub>6,5,1,0,3</sub> |  | 2.8<br><sub>2,3,2,2,2</sub> |  | 1.3<br><sub>0,4,0,2,2</sub> |  | 1.1 | 0.5 | 1.5 | 13.6 |
| Reed Sheppard (HOU) | 99% | 22.0<br><sub>20,17,16,23,31</sub> | 10.1<br><sub>6,3,4,23,15</sub> |  | 2.0<br><sub>2,2,1,1,2</sub> |  | 2.4<br><sub>3,3,0,1,5</sub> |  | 1.8<br><sub>2,1,0,7,3</sub> |  | 1.4 | 0.5 | 1.0 | 14.5 |
| Bogdan Bogdanovic (HOU) | 67% | 12.5<br><sub>6,13,5,-,21</sub> | 4.9<br><sub>0,3,0,-,11</sub> |  | 1.5<br><sub>0,3,0,-,2</sub> |  | 1.2<br><sub>0,3,1,-,2</sub> |  | 0.7<br><sub>0,1,0,-,1</sub> |  | 0.5 | 0.1 | 0.6 | 7.6 |
| Isaiah Crawford (HOU) | 80% | 12.4<br><sub>-,5,1,11,21</sub> | 3.5<br><sub>-,0,0,0,3</sub> |  | 2.3<br><sub>-,2,1,0,3</sub> |  | 0.6<br><sub>-,0,0,0,1</sub> |  | 0.3<br><sub>-,0,0,0,1</sub> |  | 0.4 | 0.3 | 0.4 | 6.4 |
| Steven Adams (HOU) | 58% | 11.9<br><sub>-,13,6,13,-</sub> | 3.2<br><sub>-,2,1,2,-</sub> |  | 4.2<br><sub>-,4,2,3,-</sub> |  | 0.7<br><sub>-,0,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.4 | 0.6 | 8.1 |
| Clint Capela (HOU) | 64% | 11.4<br><sub>10,-,-,4,12</sub> | 3.3<br><sub>4,-,-,0,4</sub> |  | 4.5<br><sub>9,-,-,2,11</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.8 | 0.5 | 8.4 |
| Jae'Sean Tate (HOU) | 88% | 8.8<br><sub>6,5,1,4,13</sub> | 2.8<br><sub>0,4,0,2,2</sub> |  | 2.3<br><sub>5,1,0,3,6</sub> |  | 0.7<br><sub>1,0,0,2,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.8 |
| Oscar Tshiebwe (HOU) | 52% | 6.4<br><sub>-,-,1,-,-</sub> | 2.5<br><sub>-,-,0,-,-</sub> |  | 2.6<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.6 |
| Quadir Copeland (HOU) | 52% | 6.3<br><sub>-,5,-,-,-</sub> | 2.6<br><sub>-,3,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 3.5 |
| Bruce Thornton (HOU) | 52% | 6.0<br><sub>-,5,-,-,-</sub> | 3.1<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,1,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |

</details>


### BOS @ UTA
Out: Ace Bailey (UTA), Josh Green (UTA), Jaxson Hayes (UTA), Jusuf Nurkic (UTA), Darryn Peterson (UTA)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaren Jackson Jr. PR over 16.5 (17+) | BOS @ UTA | draftkings | 1.87 | 1.86 | 1.55 | 64.6% | 50.1% | 53.8% | +0.6% | +20.8% | 0.2% |
| Jaren Jackson Jr. PTS over 11.5 (12+) | BOS @ UTA | draftkings | 1.79 | 1.79 | 1.51 | 66.1% | 52.5% | 56.0% | +0.4% | +18.5% | 0.1% |
| Keyonte George PTS over 17.5 (18+) | BOS @ UTA | draftkings | 1.88 | 1.88 | 1.58 | 63.4% | 49.7% | 53.2% | +0.3% | +19.6% | 0.1% |
| Keyonte George PA over 25.5 (26+) | BOS @ UTA | draftkings | 1.89 | 1.89 | 1.60 | 62.6% | 49.6% | 52.9% | +0.2% | +18.6% | 0.1% |
| Cam Thomas PA under 16.5 | BOS @ UTA | draftkings | 1.87 | 1.87 | 1.57 | 63.8% | 50.0% | 53.5% | +0.1% | +19.2% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.9–107.0 | BOS 78% | 1.28 / 4.57 | UTA +10.5 | 224.5 | UTA +8.5 covers 43%; o225.5 49% |
| Expected (weighted by chance each plays) | 119.6–107.5 | BOS 81% | 1.24 / 5.19 | UTA +11.5 | 227.5 | UTA +8.5 covers 40%; o225.5 54% |
| if Jayson Tatum plays | 120.6–108.3 | BOS 81% | 1.24 / 5.21 | UTA +12.5 | 228.5 | UTA +8.5 covers 39%; o225.5 57% |
| if Mitchell Robinson plays | 118.2–107.0 | BOS 79% | 1.27 / 4.72 | UTA +11.5 | 225.5 | UTA +8.5 covers 42%; o225.5 49% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | Questionable | 55% | 35.2 | 28.6 | 7.6 | 6.7 | 3.2 | 1.6 | 0.6 | 2.9 | 42.9 | full tables below |
| Mitchell Robinson (BOS) | Questionable | 55% | 20.9 | 5.7 | 7.8 | 1.0 | 0.0 | 0.9 | 1.2 | 0.9 | 14.4 | full tables below |
| Chucky Hepburn (UTA) | Questionable | 55% | 12.6 | 0.4 | 1.4 | 1.9 | 0.0 | 0.4 | 0.2 | 0.6 | 3.7 | small |
| Devin Carter (BOS) | Doubtful | 20% | 9.0 | 4.0 | 1.8 | 1.2 | 0.3 | 0.5 | 0.1 | 0.6 | 6.9 | small |

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Paul George | 91% | 33.3<br><sub>32,43,25,35,33</sub> | 22.1<br><sub>30,21,6,20,25</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 5.4<br><sub>4,3,3,8,5</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 4.5<br><sub>2,1,2,6,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>6,3,2,4,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.2 | 0.4 | 2.6 | 32.0 |
| Derrick White | 98% | 32.6<br><sub>36,38,23,33,28</sub> | 17.8<br><sub>16,15,20,12,5</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>5,9,6,3,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.7<br><sub>7,6,2,7,2</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>3,1,2,2,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.9 | 1.5 | 27.9 |
| Payton Pritchard | 91% | 32.2<br><sub>31,30,27,34,35</sub> | 19.9<br><sub>12,11,19,28,27</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>2,4,2,3,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 5.3<br><sub>4,2,6,5,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.8<br><sub>2,1,3,7,5</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.2 | 1.7 | 28.9 |
| Neemias Queta | 99% | 26.4<br><sub>-,27,28,23,20</sub> | 13.3<br><sub>-,17,15,16,11</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 9.0<br><sub>-,16,9,7,5</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>-,2,3,1,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.4<br><sub>-,3,1,0,1</sub> |  | 0.7 | 1.2 | 1.5 | 25.1 |
| Sam Hauser | 99% | 24.6<br><sub>13,16,15,17,18</sub> | 9.8<br><sub>3,0,3,6,6</sub> |  | 3.7<br><sub>0,2,1,2,3</sub> |  | 1.6<br><sub>4,2,0,1,0</sub> |  | 1.9<br><sub>1,0,1,2,2</sub> |  | 0.7 | 0.2 | 0.4 | 15.1 |
| Baylor Scheierman | 91% | 24.6<br><sub>18,28,16,16,26</sub> | 10.3<br><sub>2,6,13,7,5</sub> |  | 5.7<br><sub>9,4,4,4,8</sub> |  | 2.2<br><sub>1,1,1,4,0</sub> |  | 1.6<br><sub>0,2,3,1,1</sub> |  | 0.9 | 0.1 | 1.1 | 18.2 |
| Jordan Walsh | 97% | 17.7<br><sub>19,15,19,18,7</sub> | 6.7<br><sub>2,7,10,8,2</sub> |  | 4.0<br><sub>4,6,7,3,4</sub> |  | 0.8<br><sub>1,2,1,1,0</sub> |  | 0.8<br><sub>0,1,2,2,0</sub> |  | 0.7 | 0.4 | 0.4 | 11.5 |
| Luka Garza | 77% | 16.3<br><sub>20,-,7,5,5</sub> | 7.6<br><sub>6,-,10,3,3</sub> |  | 3.7<br><sub>3,-,5,1,0</sub> |  | 1.5<br><sub>0,-,1,1,0</sub> |  | 0.8<br><sub>2,-,1,1,1</sub> |  | 0.4 | 0.5 | 0.6 | 12.9 |
| Hugo Gonzalez | 96% | 15.7<br><sub>9,4,12,5,9</sub> | 5.2<br><sub>0,0,3,2,5</sub> |  | 3.4<br><sub>5,0,0,1,2</sub> |  | 0.8<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>0,0,1,0,1</sub> |  | 0.6 | 0.4 | 0.6 | 9.4 |
| Mike Conley | 43% | 14.4<br><sub>-,-,7,-,-</sub> | 5.4<br><sub>-,-,0,-,-</sub> |  | 1.7<br><sub>-,-,1,-,-</sub> |  | 2.8<br><sub>-,-,2,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.7 | 0.2 | 0.7 | 9.9 |
| Ron Harper Jr. | 58% | 12.3<br><sub>-,-,7,-,1</sub> | 4.7<br><sub>-,-,0,-,0</sub> |  | 1.5<br><sub>-,-,1,-,1</sub> |  | 0.7<br><sub>-,-,1,-,0</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.5 | 0.2 | 0.3 | 6.9 |
| Chris Cenac Jr. | 52% | 10.0<br><sub>-,-,5,-,4</sub> | 3.7<br><sub>-,-,2,-,0</sub> |  | 3.0<br><sub>-,-,2,-,1</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.4 | 0.2 | 0.5 | 7.2 |
| Dillon Mitchell | 52% | 8.9<br><sub>-,-,7,-,-</sub> | 7.2<br><sub>-,-,0,-,-</sub> |  | 2.1<br><sub>-,-,3,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 9.8 |
| Amari Williams | 35% | 6.9<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.4 | 4.1 |

</details>

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 35.8<br><sub>36,37,35,38,37</sub> | 21.3<br><sub>21,17,17,21,19</sub> | 17.5 · –<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>6,6,3,1,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 8.2<br><sub>12,17,8,14,11</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>2,1,2,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.2 | 3.6 | 33.2 |
| Lauri Markkanen | 99% | 35.5<br><sub>35,40,37,38,35</sub> | 20.9<br><sub>20,30,19,25,24</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>9,5,8,4,8</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>2,1,2,3,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 3.3<br><sub>3,7,3,6,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.5 | 1.9 | 29.8 |
| Svi Mykhailiuk | 91% | 27.5<br><sub>22,22,21,28,27</sub> | 10.1<br><sub>3,6,6,10,23</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>3,1,0,3,6</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>3,3,0,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.1<br><sub>1,2,2,2,7</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.5 | 0.2 | 1.0 | 15.1 |
| Jaren Jackson Jr. | 98% | 26.3<br><sub>21,19,22,21,20</sub> | 15.2<br><sub>10,8,15,7,8</sub> | 11.5 · –<br><sub>o 56% · u 44%</sub> | 5.1<br><sub>7,5,4,7,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>2,1,1,5,2</sub> |  | 1.4<br><sub>0,0,2,1,0</sub> |  | 0.9 | 0.9 | 2.0 | 22.3 |
| Brice Sensabaugh | 99% | 25.9<br><sub>19,24,21,10,22</sub> | 13.1<br><sub>9,8,7,0,14</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>2,2,1,2,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>0,0,3,0,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.2<br><sub>1,2,1,0,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.2 | 1.4 | 18.9 |
| Mo Bamba | 48% | 22.7<br><sub>-,-,-,-,28</sub> | 6.8<br><sub>-,-,-,-,6</sub> |  | 7.1<br><sub>-,-,-,-,12</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.5 | 1.2 | 0.9 | 15.1 |
| Cam Thomas | 98% | 21.5<br><sub>12,13,24,24,12</sub> | 11.7<br><sub>5,16,18,18,5</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>1,4,2,2,0</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>0,1,5,4,0</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.3<br><sub>1,2,2,0,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.4 | 0.1 | 1.3 | 17.1 |
| Josh Okogie | 99% | 19.8<br><sub>14,17,15,10,16</sub> | 5.5<br><sub>0,3,3,5,0</sub> | 6.5 · –<br><sub>o 43% · u 57%</sub> | 3.1<br><sub>4,3,5,4,0</sub> | 4.5<br><sub>o 39% · u 61%</sub> | 1.1<br><sub>0,1,1,1,0</sub> |  | 0.7<br><sub>0,1,1,1,0</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 0.9 | 0.3 | 0.7 | 9.8 |
| Isaiah Collier | 67% | 17.5<br><sub>-,-,6,10,12</sub> | 7.3<br><sub>-,-,4,7,0</sub> |  | 2.4<br><sub>-,-,1,2,1</sub> |  | 4.2<br><sub>-,-,1,4,3</sub> |  | 0.5<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.2 | 1.3 | 13.9 |
| Kyle Filipowski | 48% | 14.9<br><sub>-,-,-,4,-</sub> | 7.0<br><sub>-,-,-,0,-</sub> |  | 4.8<br><sub>-,-,-,1,-</sub> |  | 1.5<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.2 | 0.9 | 13.3 |
| Harrison Ingram | 23% | 11.7<br><sub>-,-,-,-,-</sub> | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 1.4 |
| Jonas Aidoo | 28% | 10.9<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 6.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 7.2 |

</details>

<details><summary>if Jayson Tatum plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 100% | 35.2<br><sub>36,41,30,34,35</sub> | 28.6<br><sub>35,26,30,22,24</sub> | 27.5 · – | 7.6<br><sub>9,6,4,4,6</sub> | 7.5 | 6.7<br><sub>4,4,9,7,10</sub> | 6.5 | 3.2<br><sub>4,2,5,2,2</sub> | 3.5 | 1.6 | 0.6 | 2.9 | 42.9 |
| Paul George (BOS) | 91% | 31.9<br><sub>32,43,25,35,33</sub> | 18.5<br><sub>30,21,6,20,25</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>4,3,3,8,5</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 3.7<br><sub>2,1,2,6,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>6,3,2,4,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.1 | 0.4 | 1.9 | 27.2 |
| Derrick White (BOS) | 98% | 31.8<br><sub>36,38,23,33,28</sub> | 14.5<br><sub>16,15,20,12,5</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>5,9,6,3,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.8<br><sub>7,6,2,7,2</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>3,1,2,2,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.9 | 1.2 | 23.4 |
| Payton Pritchard (BOS) | 91% | 30.5<br><sub>31,30,27,34,35</sub> | 15.7<br><sub>12,11,19,28,27</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>2,4,2,3,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 4.4<br><sub>4,2,6,5,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.4<br><sub>2,1,3,7,5</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.2 | 1.3 | 23.4 |
| Neemias Queta (BOS) | 99% | 23.9<br><sub>-,27,28,23,20</sub> | 11.2<br><sub>-,17,15,16,11</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 7.8<br><sub>-,16,9,7,5</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>-,2,3,1,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.3<br><sub>-,3,1,0,1</sub> |  | 0.7 | 1.2 | 1.2 | 21.1 |
| Baylor Scheierman (BOS) | 91% | 21.7<br><sub>18,28,16,16,26</sub> | 8.0<br><sub>2,6,13,7,5</sub> |  | 4.9<br><sub>9,4,4,4,8</sub> |  | 1.7<br><sub>1,1,1,4,0</sub> |  | 1.2<br><sub>0,2,3,1,1</sub> |  | 0.8 | 0.1 | 0.8 | 14.5 |
| Sam Hauser (BOS) | 99% | 19.1<br><sub>13,16,15,17,18</sub> | 6.6<br><sub>3,0,3,6,6</sub> |  | 2.8<br><sub>0,2,1,2,3</sub> |  | 1.1<br><sub>4,2,0,1,0</sub> |  | 1.2<br><sub>1,0,1,2,2</sub> |  | 0.5 | 0.2 | 0.3 | 10.6 |
| Jordan Walsh (BOS) | 97% | 13.9<br><sub>19,15,19,18,7</sub> | 5.0<br><sub>2,7,10,8,2</sub> |  | 3.0<br><sub>4,6,7,3,4</sub> |  | 0.6<br><sub>1,2,1,1,0</sub> |  | 0.6<br><sub>0,1,2,2,0</sub> |  | 0.5 | 0.3 | 0.3 | 8.7 |
| Luka Garza (BOS) | 77% | 12.0<br><sub>20,-,7,5,5</sub> | 5.4<br><sub>6,-,10,3,3</sub> |  | 2.7<br><sub>3,-,5,1,0</sub> |  | 1.0<br><sub>0,-,1,1,0</sub> |  | 0.5<br><sub>2,-,1,1,1</sub> |  | 0.3 | 0.3 | 0.4 | 9.1 |
| Hugo Gonzalez (BOS) | 96% | 12.0<br><sub>9,4,12,5,9</sub> | 3.7<br><sub>0,0,3,2,5</sub> |  | 2.5<br><sub>5,0,0,1,2</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.3<br><sub>0,0,1,0,1</sub> |  | 0.5 | 0.3 | 0.4 | 6.8 |
| Mike Conley (BOS) | 43% | 10.9<br><sub>-,-,7,-,-</sub> | 3.8<br><sub>-,-,0,-,-</sub> |  | 1.3<br><sub>-,-,1,-,-</sub> |  | 2.0<br><sub>-,-,2,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 7.0 |
| Ron Harper Jr. (BOS) | 58% | 8.1<br><sub>-,-,7,-,1</sub> | 3.0<br><sub>-,-,0,-,0</sub> |  | 1.0<br><sub>-,-,1,-,1</sub> |  | 0.4<br><sub>-,-,1,-,0</sub> |  | 0.3<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.1 | 0.2 | 4.5 |
| Chris Cenac Jr. (BOS) | 52% | 6.3<br><sub>-,-,5,-,4</sub> | 2.5<br><sub>-,-,2,-,0</sub> |  | 1.9<br><sub>-,-,2,-,1</sub> |  | 0.3<br><sub>-,-,0,-,0</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.1 | 0.4 | 4.8 |
| Dillon Mitchell (BOS) | 52% | 6.3<br><sub>-,-,7,-,-</sub> | 5.0<br><sub>-,-,0,-,-</sub> |  | 1.6<br><sub>-,-,3,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.9 |
| Amari Williams (BOS) | 35% | 5.2<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.4 | 3.3 |
| Keyonte George (UTA) | 99% | 35.8<br><sub>36,37,35,38,37</sub> | 21.6<br><sub>21,17,17,21,19</sub> | 17.5 · –<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>6,6,3,1,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 8.2<br><sub>12,17,8,14,11</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>2,1,2,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.2 | 3.6 | 33.5 |
| Lauri Markkanen (UTA) | 99% | 35.4<br><sub>35,40,37,38,35</sub> | 21.0<br><sub>20,30,19,25,24</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>9,5,8,4,8</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>2,1,2,3,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 3.3<br><sub>3,7,3,6,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.5 | 1.9 | 29.9 |
| Svi Mykhailiuk (UTA) | 91% | 27.4<br><sub>22,22,21,28,27</sub> | 10.0<br><sub>3,6,6,10,23</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>3,1,0,3,6</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>3,3,0,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.1<br><sub>1,2,2,2,7</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.5 | 0.2 | 1.0 | 15.1 |
| Jaren Jackson Jr. (UTA) | 98% | 26.1<br><sub>21,19,22,21,20</sub> | 15.1<br><sub>10,8,15,7,8</sub> | 11.5 · –<br><sub>o 56% · u 44%</sub> | 5.1<br><sub>7,5,4,7,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>2,1,1,5,2</sub> |  | 1.4<br><sub>0,0,2,1,0</sub> |  | 0.9 | 0.9 | 2.0 | 22.2 |
| Brice Sensabaugh (UTA) | 99% | 25.8<br><sub>19,24,21,10,22</sub> | 13.1<br><sub>9,8,7,0,14</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>2,2,1,2,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>0,0,3,0,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.2<br><sub>1,2,1,0,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.2 | 1.4 | 18.9 |
| Mo Bamba (UTA) | 48% | 22.8<br><sub>-,-,-,-,28</sub> | 6.8<br><sub>-,-,-,-,6</sub> |  | 7.1<br><sub>-,-,-,-,12</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.5 | 1.2 | 0.9 | 15.0 |
| Cam Thomas (UTA) | 98% | 21.5<br><sub>12,13,24,24,12</sub> | 11.7<br><sub>5,16,18,18,5</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>1,4,2,2,0</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>0,1,5,4,0</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.3<br><sub>1,2,2,0,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.4 | 0.1 | 1.3 | 17.1 |
| Josh Okogie (UTA) | 99% | 19.8<br><sub>14,17,15,10,16</sub> | 5.6<br><sub>0,3,3,5,0</sub> | 6.5 · –<br><sub>o 43% · u 57%</sub> | 3.2<br><sub>4,3,5,4,0</sub> | 4.5<br><sub>o 39% · u 61%</sub> | 1.1<br><sub>0,1,1,1,0</sub> |  | 0.7<br><sub>0,1,1,1,0</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 0.9 | 0.3 | 0.8 | 9.8 |
| Isaiah Collier (UTA) | 67% | 17.5<br><sub>-,-,6,10,12</sub> | 7.4<br><sub>-,-,4,7,0</sub> |  | 2.4<br><sub>-,-,1,2,1</sub> |  | 4.2<br><sub>-,-,1,4,3</sub> |  | 0.5<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.2 | 1.3 | 14.0 |
| Kyle Filipowski (UTA) | 48% | 14.9<br><sub>-,-,-,4,-</sub> | 7.1<br><sub>-,-,-,0,-</sub> |  | 4.8<br><sub>-,-,-,1,-</sub> |  | 1.5<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.2 | 0.9 | 13.4 |
| Harrison Ingram (UTA) | 23% | 11.6<br><sub>-,-,-,-,-</sub> | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 1.4 |
| Jonas Aidoo (UTA) | 28% | 11.0<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 6.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 7.1 |

</details>

<details><summary>if Mitchell Robinson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Paul George (BOS) | 91% | 32.5<br><sub>32,43,25,35,33</sub> | 22.0<br><sub>30,21,6,20,25</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 5.1<br><sub>4,3,3,8,5</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 4.5<br><sub>2,1,2,6,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>6,3,2,4,4</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.2 | 0.4 | 2.5 | 31.5 |
| Derrick White (BOS) | 98% | 31.7<br><sub>36,38,23,33,28</sub> | 17.7<br><sub>16,15,20,12,5</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>5,9,6,3,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.5<br><sub>7,6,2,7,2</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>3,1,2,2,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.8 | 1.6 | 27.4 |
| Payton Pritchard (BOS) | 91% | 31.4<br><sub>31,30,27,34,35</sub> | 19.4<br><sub>12,11,19,28,27</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>2,4,2,3,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 5.2<br><sub>4,2,6,5,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.7<br><sub>2,1,3,7,5</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.1 | 1.8 | 28.0 |
| Neemias Queta (BOS) | 99% | 24.4<br><sub>-,27,28,23,20</sub> | 12.5<br><sub>-,17,15,16,11</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 8.2<br><sub>-,16,9,7,5</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>-,2,3,1,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.3<br><sub>-,3,1,0,1</sub> |  | 0.6 | 1.1 | 1.5 | 23.1 |
| Baylor Scheierman (BOS) | 91% | 23.0<br><sub>18,28,16,16,26</sub> | 9.7<br><sub>2,6,13,7,5</sub> |  | 5.2<br><sub>9,4,4,4,8</sub> |  | 2.1<br><sub>1,1,1,4,0</sub> |  | 1.5<br><sub>0,2,3,1,1</sub> |  | 0.9 | 0.1 | 1.1 | 17.0 |
| Sam Hauser (BOS) | 99% | 22.3<br><sub>13,16,15,17,18</sub> | 9.1<br><sub>3,0,3,6,6</sub> |  | 3.2<br><sub>0,2,1,2,3</sub> |  | 1.6<br><sub>4,2,0,1,0</sub> |  | 1.7<br><sub>1,0,1,2,2</sub> |  | 0.6 | 0.2 | 0.5 | 13.9 |
| Mitchell Robinson (BOS) | 100% | 20.9<br><sub>26,24,14,20,19</sub> | 5.7<br><sub>12,4,0,10,2</sub> |  | 7.8<br><sub>11,11,6,6,7</sub> |  | 1.0<br><sub>4,0,1,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 0.9 | 14.4 |
| Jordan Walsh (BOS) | 97% | 15.7<br><sub>19,15,19,18,7</sub> | 6.2<br><sub>2,7,10,8,2</sub> |  | 3.4<br><sub>4,6,7,3,4</sub> |  | 0.8<br><sub>1,2,1,1,0</sub> |  | 0.7<br><sub>0,1,2,2,0</sub> |  | 0.6 | 0.3 | 0.4 | 10.4 |
| Hugo Gonzalez (BOS) | 96% | 13.5<br><sub>9,4,12,5,9</sub> | 4.4<br><sub>0,0,3,2,5</sub> |  | 2.9<br><sub>5,0,0,1,2</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>0,0,1,0,1</sub> |  | 0.5 | 0.3 | 0.6 | 7.9 |
| Luka Garza (BOS) | 77% | 12.7<br><sub>20,-,7,5,5</sub> | 6.2<br><sub>6,-,10,3,3</sub> |  | 2.9<br><sub>3,-,5,1,0</sub> |  | 1.2<br><sub>0,-,1,1,0</sub> |  | 0.6<br><sub>2,-,1,1,1</sub> |  | 0.3 | 0.4 | 0.5 | 10.3 |
| Mike Conley (BOS) | 43% | 12.2<br><sub>-,-,7,-,-</sub> | 4.6<br><sub>-,-,0,-,-</sub> |  | 1.4<br><sub>-,-,1,-,-</sub> |  | 2.4<br><sub>-,-,2,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.7 | 0.1 | 0.6 | 8.4 |
| Ron Harper Jr. (BOS) | 58% | 9.8<br><sub>-,-,7,-,1</sub> | 3.9<br><sub>-,-,0,-,0</sub> |  | 1.2<br><sub>-,-,1,-,1</sub> |  | 0.6<br><sub>-,-,1,-,0</sub> |  | 0.5<br><sub>-,-,0,-,0</sub> |  | 0.4 | 0.2 | 0.3 | 5.6 |
| Chris Cenac Jr. (BOS) | 52% | 8.2<br><sub>-,-,5,-,4</sub> | 3.1<br><sub>-,-,2,-,0</sub> |  | 2.5<br><sub>-,-,2,-,1</sub> |  | 0.5<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.2 | 0.5 | 6.0 |
| Dillon Mitchell (BOS) | 52% | 7.9<br><sub>-,-,7,-,-</sub> | 6.6<br><sub>-,-,0,-,-</sub> |  | 1.9<br><sub>-,-,3,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 8.9 |
| Amari Williams (BOS) | 35% | 6.1<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 3.7 |
| Keyonte George (UTA) | 99% | 35.8<br><sub>36,37,35,38,37</sub> | 21.3<br><sub>21,17,17,21,19</sub> | 17.5 · –<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>6,6,3,1,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 8.2<br><sub>12,17,8,14,11</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>2,1,2,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.2 | 3.6 | 33.2 |
| Lauri Markkanen (UTA) | 99% | 35.4<br><sub>35,40,37,38,35</sub> | 20.8<br><sub>20,30,19,25,24</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>9,5,8,4,8</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>2,1,2,3,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 3.3<br><sub>3,7,3,6,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.4 | 1.9 | 29.7 |
| Svi Mykhailiuk (UTA) | 91% | 27.5<br><sub>22,22,21,28,27</sub> | 10.0<br><sub>3,6,6,10,23</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>3,1,0,3,6</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>3,3,0,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.1<br><sub>1,2,2,2,7</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.5 | 0.2 | 1.0 | 15.0 |
| Jaren Jackson Jr. (UTA) | 98% | 26.3<br><sub>21,19,22,21,20</sub> | 15.1<br><sub>10,8,15,7,8</sub> | 11.5 · –<br><sub>o 56% · u 44%</sub> | 5.1<br><sub>7,5,4,7,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>2,1,1,5,2</sub> |  | 1.4<br><sub>0,0,2,1,0</sub> |  | 0.9 | 0.9 | 2.0 | 22.2 |
| Brice Sensabaugh (UTA) | 99% | 25.9<br><sub>19,24,21,10,22</sub> | 13.0<br><sub>9,8,7,0,14</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>2,2,1,2,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>0,0,3,0,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.2<br><sub>1,2,1,0,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.2 | 1.4 | 18.9 |
| Mo Bamba (UTA) | 48% | 22.7<br><sub>-,-,-,-,28</sub> | 6.8<br><sub>-,-,-,-,6</sub> |  | 7.1<br><sub>-,-,-,-,12</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.5 | 1.1 | 0.9 | 15.1 |
| Cam Thomas (UTA) | 98% | 21.5<br><sub>12,13,24,24,12</sub> | 11.7<br><sub>5,16,18,18,5</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>1,4,2,2,0</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>0,1,5,4,0</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.3<br><sub>1,2,2,0,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.5 | 0.1 | 1.4 | 17.0 |
| Josh Okogie (UTA) | 99% | 19.8<br><sub>14,17,15,10,16</sub> | 5.5<br><sub>0,3,3,5,0</sub> | 6.5 · –<br><sub>o 43% · u 57%</sub> | 3.2<br><sub>4,3,5,4,0</sub> | 4.5<br><sub>o 39% · u 61%</sub> | 1.1<br><sub>0,1,1,1,0</sub> |  | 0.7<br><sub>0,1,1,1,0</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 0.9 | 0.3 | 0.8 | 9.8 |
| Isaiah Collier (UTA) | 67% | 17.5<br><sub>-,-,6,10,12</sub> | 7.3<br><sub>-,-,4,7,0</sub> |  | 2.4<br><sub>-,-,1,2,1</sub> |  | 4.2<br><sub>-,-,1,4,3</sub> |  | 0.5<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.2 | 1.3 | 13.9 |
| Kyle Filipowski (UTA) | 48% | 14.9<br><sub>-,-,-,4,-</sub> | 7.0<br><sub>-,-,-,0,-</sub> |  | 4.7<br><sub>-,-,-,1,-</sub> |  | 1.5<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.2 | 0.9 | 13.3 |
| Harrison Ingram (UTA) | 23% | 11.7<br><sub>-,-,-,-,-</sub> | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 1.5 |
| Jonas Aidoo (UTA) | 28% | 10.9<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 6.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 7.1 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2027-01-01/`._
