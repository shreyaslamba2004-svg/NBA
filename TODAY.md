# NBA model · Tue 01 Dec 2026 (US date)

Updated **Wed 02 Dec, 05:11 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-01/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

2 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| MIN @ POR | player points | Scoot Henderson projected 19.8 pts vs DraftKings line 12.5 | minutes 34 vs 24 this season; scoring 0.58/min vs 0.45 this season, 0.57 last season; teammates out: Krejci, Lillard, Sharpe (~69 min a game) |
| MIN @ POR | player points | Ja Morant projected 24.1 pts vs DraftKings line 18.5 | minutes 31 vs 26 this season; new team (was MEM last season); scoring 0.77/min vs 0.66 this season, 0.68 last season; teammates out: Krejci, Lillard, Sharpe (~69 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rudy Gobert PA over 10.5 (11+) | MIN @ POR | draftkings | 2.00 | 1.88 | 1.54 | 64.7% | 50.0% | 53.2% | +6.4% | +29.5% | 1.6% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tre Jones PRA over 29.5 (30+) | NYK @ CHI | draftkings | 13.20 | 10.38 | 5.33 | 18.8% | 7.1% | 9.6% | +27.1% | +147.6% | 0.5% |
| Tre Jones PA over 29.5 (30+) | NYK @ CHI | draftkings | 22.00 | 17.70 | 9.35 | 10.7% | 4.2% | 5.7% | +24.4% | +135.2% | 0.3% |
| Tre Jones PRA over 34.5 (35+) | NYK @ CHI | draftkings | 25.00 | 20.83 | 11.61 | 8.6% | 3.7% | 4.8% | +20.0% | +115.4% | 0.2% |
| Scottie Barnes AST over 9.5 (10+) | TOR @ HOU | draftkings | 14.60 | 12.20 | 6.82 | 14.7% | 6.4% | 8.2% | +19.8% | +114.1% | 0.4% |
| Tre Jones AST over 7.5 (8+) | NYK @ CHI | draftkings | 8.80 | 7.50 | 4.34 | 23.1% | 10.6% | 13.3% | +17.3% | +102.9% | 0.5% |
| Tre Jones PTS over 19.5 (20+) | NYK @ CHI | draftkings | 11.20 | 9.55 | 5.52 | 18.1% | 8.3% | 10.5% | +17.3% | +102.9% | 0.4% |
| Tre Jones PTS over 24.5 (25+) | NYK @ CHI | draftkings | 28.00 | 24.10 | 14.16 | 7.1% | 3.3% | 4.2% | +16.2% | +97.7% | 0.1% |
| Draymond Green AST over 9.5 (10+) | UTA @ GSW | draftkings | 16.40 | 14.12 | 8.31 | 12.0% | 5.7% | 7.1% | +16.1% | +97.4% | 0.3% |
| Tre Jones AST over 9.5 (10+) | NYK @ CHI | draftkings | 21.00 | 18.21 | 10.87 | 9.2% | 4.5% | 5.5% | +15.2% | +93.1% | 0.2% |
| Tyrese Maxey PA over 44.5 (45+) | MEM @ PHI | draftkings | 15.40 | 13.61 | 8.38 | 11.9% | 6.1% | 7.3% | +13.1% | +83.7% | 0.2% |
| Tyrese Maxey AST over 9.5 (10+) | MEM @ PHI | draftkings | 14.00 | 12.48 | 7.82 | 12.8% | 6.7% | 8.0% | +12.1% | +79.1% | 0.2% |
| Devin Booker AST over 9.5 (10+) | LAC @ PHX | draftkings | 14.40 | 12.97 | 8.29 | 12.1% | 6.5% | 7.7% | +10.9% | +73.7% | 0.2% |
| Tyrese Maxey PTS over 39.5 (40+) | MEM @ PHI | draftkings | 19.60 | 17.76 | 11.44 | 8.7% | 4.8% | 5.6% | +10.4% | +71.3% | 0.1% |
| Scottie Barnes AST over 7.5 (8+) | TOR @ HOU | draftkings | 5.14 | 4.66 | 3.02 | 33.1% | 18.2% | 21.4% | +10.2% | +70.4% | 0.6% |
| Donovan Mitchell PTS over 44.5 (45+) | IND @ CLE | draftkings | 22.00 | 20.08 | 13.15 | 7.6% | 4.2% | 5.0% | +9.6% | +67.3% | 0.1% |
| Draymond Green AST over 7.5 (8+) | UTA @ GSW | draftkings | 6.04 | 5.52 | 3.62 | 27.6% | 15.5% | 18.1% | +9.5% | +66.8% | 0.5% |
| Donovan Mitchell PA over 49.5 (50+) | IND @ CLE | draftkings | 19.00 | 17.36 | 11.40 | 8.8% | 4.9% | 5.8% | +9.4% | +66.6% | 0.1% |
| Devin Booker PRA over 54.5 (55+) | LAC @ PHX | draftkings | 23.00 | 21.05 | 13.83 | 7.2% | 4.1% | 4.8% | +9.3% | +66.4% | 0.1% |
| Keyonte George AST over 9.5 (10+) | UTA @ GSW | draftkings | 8.90 | 8.16 | 5.40 | 18.5% | 10.5% | 12.2% | +9.0% | +64.9% | 0.3% |
| Devin Booker PRA over 49.5 (50+) | LAC @ PHX | draftkings | 12.40 | 11.45 | 7.70 | 13.0% | 7.5% | 8.7% | +8.2% | +61.1% | 0.2% |
| Giannis Antetokounmpo PTS over 49.5 (50+) | ATL @ MIA | draftkings | 24.00 | 22.42 | 15.45 | 6.5% | 3.9% | 4.5% | +6.9% | +55.3% | 0.1% |
| Josh Giddey AST over 13.5 (14+) | NYK @ CHI | draftkings | 14.60 | 13.68 | 9.44 | 10.6% | 6.4% | 7.3% | +6.8% | +54.6% | 0.1% |
| Donovan Clingan AST over 5.5 (6+) | MIN @ POR | draftkings | 17.80 | 16.75 | 11.72 | 8.5% | 5.2% | 6.0% | +6.2% | +51.9% | 0.1% |
| Keyonte George AST over 11.5 (12+) | UTA @ GSW | draftkings | 21.00 | 19.76 | 13.83 | 7.2% | 4.5% | 5.1% | +6.2% | +51.9% | 0.1% |
| Charles Bassey BLK over 2.5 (3+) | UTA @ GSW | draftkings | 7.90 | 7.44 | 5.21 | 19.2% | 11.8% | 13.4% | +6.2% | +51.7% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Scoot Henderson PRA over 24.5 (25+) | MIN @ POR | draftkings | 3.95 | Deni Avdija | 60.1% | 40.5% | +11.8% |
| Scoot Henderson PA over 19.5 (20+) | MIN @ POR | draftkings | 3.23 | Deni Avdija | 65.4% | 47.0% | +9.1% |
| Tre Jones PRA over 19.5 (20+) | NYK @ CHI | draftkings | 2.75 | Leonard Miller | 62.7% | 56.4% | +8.8% |
| Reed Sheppard PRA under 17.5 | TOR @ HOU | draftkings | 1.87 | Fred VanVleet | 71.0% | 84.5% | +6.3% |
| Reed Sheppard PA under 14.5 | TOR @ HOU | draftkings | 1.94 | Fred VanVleet | 67.4% | 81.4% | +6.2% |
| Reed Sheppard RA under 5.5 | TOR @ HOU | draftkings | 2.00 | Fred VanVleet | 63.3% | 78.2% | +6.0% |
| ATL to win | ATL @ MIA | draftkings | 2.24 | Nickeil Alexander-Walker | 35.6% | 46.5% | +5.8% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tre Jones AST over 5.5 (6+) | NYK @ CHI | draftkings | 3.37 | 3.14 | 2.14 | 46.7% | 27.7% | 31.9% | +7.4% | +57.3% | 0.8% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| IND @ CLE | Wed 02 Dec 11:00 | 114.3–119.7 | IND 35% | 2.85 / 1.54 | CLE -5.5 | 233.5 | CLE -3.5 covers 56%; o238.5 40% |
| MEM @ PHI | Wed 02 Dec 11:00 | 114.0–117.4 | MEM 40% | 2.49 / 1.67 | PHI -3.5 | 231.5 | PHI -3.5 covers 51%; o225.5 62% |
| ATL @ MIA | Wed 02 Dec 11:30 | 115.0–120.1 | ATL 36% | 2.81 / 1.55 | MIA -5.5 | 234.5 | MIA -3.5 covers 55%; o235.5 49% |
| NYK @ CHI | Wed 02 Dec 12:00 | 117.8–109.7 | NYK 71% | 1.40 / 3.50 | CHI +8.5 | 227.5 | CHI +8.5 covers 51%; o221.5 62% |
| TOR @ HOU | Wed 02 Dec 12:30 | 109.0–112.6 | TOR 40% | 2.52 / 1.66 | HOU -3.5 | 221.5 | HOU -5.5 covers 45%; o214.5 65% |
| LAC @ PHX | Wed 02 Dec 13:00 | 109.4–114.8 | LAC 35% | 2.86 / 1.54 | PHX -5.5 | 224.5 | PHX -6.5 covers 47%; o222.5 53% |
| MIN @ POR | Wed 02 Dec 15:00 | 113.0–112.1 | MIN 52% | 1.91 / 2.10 | POR +1.5 | 224.5 | POR -2.5 covers 41%; o216.5 68% |
| UTA @ GSW | Wed 02 Dec 14:00 | 110.6–113.8 | UTA 41% | 2.42 / 1.70 | GSW -3.5 | 224.5 | GSW -4.5 covers 47%; o215.5 68% |

### IND @ CLE
Out: Evan Mobley (CLE), Norchad Omier (CLE), Nae'Qwan Tomlin (CLE), Johnny Furphy (IND), Ben Sheppard (IND)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 114.3–119.7 | IND 35% | 2.85 / 1.54 | CLE -5.5 | 233.5 | CLE -3.5 covers 56%; o238.5 40% |
| Expected (weighted by chance each plays) | 114.8–119.9 | IND 36% | 2.81 / 1.55 | CLE -5.5 | 234.5 | CLE -3.5 covers 55%; o238.5 42% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| T.J. McConnell (IND) | Questionable | 55% | 12.3 | 6.3 | 1.8 | 4.0 | 0.1 | 0.6 | 0.1 | 0.9 | 12.0 | small |

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 96% | 30.9<br><sub>26,32,38,26,38</sub> | 14.5<br><sub>12,16,15,14,9</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>3,2,2,4,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 7.9<br><sub>8,8,6,3,9</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>3,2,2,2,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.1 | 2.3 | 25.1 |
| Pascal Siakam | 97% | 30.6<br><sub>30,33,35,25,30</sub> | 20.6<br><sub>21,25,20,11,14</sub> | 21.5 · –<br><sub>o 46% · u 54%</sub> | 5.6<br><sub>7,6,8,2,5</sub> | 6.5<br><sub>o 42% · u 58%</sub> | 3.4<br><sub>2,1,5,2,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.5<br><sub>2,3,2,0,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.3 | 1.8 | 29.6 |
| Tyrese Haliburton | 91% | 27.5<br><sub>-,-,-,-,-</sub> | 15.8<br><sub>-,-,-,-,-</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 7.9<br><sub>-,-,-,-,-</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.5 | 1.8 | 27.2 |
| Aaron Nesmith | 86% | 26.9<br><sub>29,32,-,24,35</sub> | 11.2<br><sub>2,9,-,6,19</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>10,2,-,4,6</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>7,2,-,0,4</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>0,0,-,0,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.4 | 1.1 | 16.9 |
| Ivica Zubac | 91% | 25.9<br><sub>27,31,26,24,34</sub> | 11.6<br><sub>21,10,14,5,14</sub> | 13.5 · –<br><sub>o 45% · u 55%</sub> | 9.7<br><sub>10,14,15,16,16</sub> | 11.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>2,1,1,2,4</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 1.4 | 23.1 |
| Kelly Oubre Jr. | 96% | 25.1<br><sub>23,27,28,17,37</sub> | 11.5<br><sub>17,15,20,8,19</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>6,5,4,3,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>0,0,2,0,0</sub> |  | 1.2<br><sub>3,0,4,0,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.5 | 0.9 | 16.6 |
| Obi Toppin | 93% | 18.3<br><sub>26,22,24,15,22</sub> | 10.1<br><sub>17,9,17,2,15</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>3,5,6,3,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>2,1,4,1,0</sub> |  | 1.2<br><sub>2,0,2,0,3</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.5 | 0.2 | 0.9 | 15.3 |
| Quenton Jackson | 99% | 17.2<br><sub>18,17,20,23,-</sub> | 7.2<br><sub>3,2,9,9,-</sub> |  | 2.4<br><sub>2,1,3,4,-</sub> |  | 2.6<br><sub>2,3,0,1,-</sub> |  | 0.7<br><sub>1,0,1,1,-</sub> |  | 0.9 | 0.1 | 1.0 | 12.2 |
| Jalen Slawson | 96% | 12.7<br><sub>14,14,20,21,13</sub> | 4.2<br><sub>4,7,16,4,2</sub> |  | 2.7<br><sub>2,3,10,6,2</sub> |  | 1.3<br><sub>2,0,2,4,1</sub> |  | 0.3<br><sub>0,0,3,0,0</sub> |  | 0.7 | 0.6 | 0.6 | 8.3 |
| Jarace Walker | 91% | 11.9<br><sub>11,1,14,15,10</sub> | 4.8<br><sub>8,0,4,6,3</sub> |  | 2.6<br><sub>1,0,8,5,0</sub> |  | 1.3<br><sub>3,0,3,3,1</sub> |  | 0.5<br><sub>1,0,0,0,1</sub> |  | 0.5 | 0.2 | 0.7 | 8.7 |
| Braden Smith | 67% | 9.7<br><sub>11,18,24,21,-</sub> | 3.0<br><sub>5,6,6,2,-</sub> |  | 1.1<br><sub>3,1,2,1,-</sub> |  | 1.8<br><sub>5,4,6,1,-</sub> |  | 0.2<br><sub>1,0,1,0,-</sub> |  | 0.5 | 0.1 | 0.6 | 5.9 |
| Jay Huff | 64% | 9.0<br><sub>1,1,-,22,-</sub> | 4.1<br><sub>0,2,-,18,-</sub> |  | 1.7<br><sub>0,0,-,1,-</sub> |  | 0.6<br><sub>0,0,-,0,-</sub> |  | 0.4<br><sub>0,0,-,2,-</sub> |  | 0.2 | 0.5 | 0.4 | 6.4 |
| Larry Nance Jr. | 98% | 8.4<br><sub>11,11,4,8,10</sub> | 2.9<br><sub>7,5,0,2,4</sub> |  | 1.7<br><sub>2,3,0,2,5</sub> |  | 0.6<br><sub>0,0,0,2,0</sub> |  | 0.2<br><sub>1,1,0,0,0</sub> |  | 0.4 | 0.1 | 0.3 | 5.2 |
| Kobe Brown | 88% | 7.5<br><sub>-,-,7,-,-</sub> | 2.7<br><sub>-,-,4,-,-</sub> |  | 1.4<br><sub>-,-,0,-,-</sub> |  | 0.7<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.7 |

</details>

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| James Harden | 99% | 33.5<br><sub>36,40,37,36,34</sub> | 20.7<br><sub>14,51,21,28,20</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>6,6,6,1,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 6.7<br><sub>9,6,5,5,9</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>3,7,3,1,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.5 | 3.0 | 32.1 |
| Donovan Mitchell | 99% | 32.9<br><sub>35,29,37,34,35</sub> | 27.8<br><sub>34,20,28,30,27</sub> | 26.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>4,3,3,4,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>3,3,5,4,9</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.8<br><sub>2,2,1,1,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.5 | 0.4 | 2.6 | 37.6 |
| Jarrett Allen | 91% | 28.6<br><sub>30,31,29,32,33</sub> | 14.7<br><sub>19,6,16,10,21</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 9.0<br><sub>9,8,4,5,11</sub> | 9.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>4,4,0,1,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.1 | 1.3 | 25.5 |
| Peyton Watson | 91% | 26.4<br><sub>-,29,29,27,27</sub> | 12.0<br><sub>-,15,8,8,11</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>-,4,10,5,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>-,3,3,2,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3<br><sub>-,3,1,2,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.8 | 1.5 | 1.4 | 18.9 |
| Sam Merrill | 98% | 21.7<br><sub>23,25,25,24,20</sub> | 8.1<br><sub>7,6,12,5,3</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>2,1,3,1,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>3,1,2,0,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>1,2,2,1,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.7 | 0.1 | 0.6 | 12.1 |
| Meleek Thomas | 98% | 21.6<br><sub>22,20,21,16,24</sub> | 10.5<br><sub>14,4,13,8,18</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>2,1,3,3,1</sub> |  | 1.8<br><sub>2,4,2,1,2</sub> |  | 1.6<br><sub>4,0,1,2,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.2 | 0.9 | 15.0 |
| Jaylon Tyson | 98% | 21.2<br><sub>-,-,12,29,25</sub> | 8.4<br><sub>-,-,0,6,4</sub> | 10.5 · –<br><sub>o 45% · u 55%</sub> | 3.8<br><sub>-,-,2,6,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>-,-,0,4,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1<br><sub>-,-,0,2,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.3 | 0.9 | 14.2 |
| Tyrese Proctor | 98% | 18.7<br><sub>26,24,21,16,17</sub> | 8.2<br><sub>8,5,4,2,10</sub> |  | 2.6<br><sub>1,1,2,3,0</sub> |  | 2.2<br><sub>1,2,2,1,1</sub> |  | 1.1<br><sub>2,1,0,0,1</sub> |  | 0.7 | 0.1 | 0.8 | 13.0 |
| Mario Hezonja | 99% | 13.9<br><sub>28,20,12,10,11</sub> | 5.8<br><sub>16,10,4,0,3</sub> |  | 3.9<br><sub>7,10,5,3,2</sub> |  | 1.2<br><sub>5,3,0,0,1</sub> |  | 0.6<br><sub>2,2,0,0,1</sub> |  | 0.4 | 0.2 | 0.6 | 10.9 |
| Thomas Bryant | 91% | 13.8<br><sub>12,16,8,16,12</sub> | 7.0<br><sub>5,9,0,5,2</sub> |  | 4.3<br><sub>4,6,2,8,4</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 0.7<br><sub>1,2,0,1,0</sub> |  | 0.4 | 0.4 | 0.5 | 12.0 |
| Craig Porter Jr. | 48% | 9.5<br><sub>12,-,-,-,-</sub> | 2.4<br><sub>2,-,-,-,-</sub> |  | 1.9<br><sub>3,-,-,-,-</sub> |  | 1.8<br><sub>1,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.5 | 0.3 | 0.5 | 6.0 |
| Khalifa Diop | 16% | 8.4<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.8 |
| Riley Minix | 48% | 7.9<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.3 |

</details>


### MEM @ PHI
Out: Jaylen Brown (PHI), Justin Edwards (PHI), Ariel Hukporti (PHI), Dean Wade (PHI), Cameron Boozer (MEM), Zach Edey (MEM), Jerami Grant (MEM), GG Jackson (MEM), Scotty Pippen Jr. (MEM)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 114.0–117.4 | MEM 40% | 2.49 / 1.67 | PHI -3.5 | 231.5 | PHI -3.5 covers 51%; o225.5 62% |
| Expected (weighted by chance each plays) | 114.3–117.2 | MEM 41% | 2.41 / 1.71 | PHI -3.5 | 231.5 | PHI -3.5 covers 49%; o225.5 63% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Isaiah Stewart (MEM) | Questionable | 55% | 19.2 | 9.3 | 4.2 | 1.0 | 0.7 | 0.3 | 1.0 | 0.9 | 14.5 | small |

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 99% | 31.6<br><sub>30,30,26,28,31</sub> | 18.9<br><sub>23,16,14,22,16</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 8.3<br><sub>7,9,10,3,13</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 3.4<br><sub>2,3,1,3,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>4,0,0,2,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.6 | 2.0 | 30.6 |
| Ty Jerome | 99% | 29.7<br><sub>27,29,25,27,27</sub> | 23.8<br><sub>18,29,17,18,11</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>4,4,5,1,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 5.1<br><sub>6,3,7,3,4</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.5<br><sub>3,7,1,2,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.2 | 2.7 | 32.6 |
| Kris Murray | 96% | 29.5<br><sub>12,32,32,29,33</sub> | 8.0<br><sub>7,9,8,6,15</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 4.0<br><sub>0,3,4,6,1</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>0,1,3,2,3</sub> |  | 0.7<br><sub>1,1,0,0,1</sub> |  | 1.2 | 0.7 | 0.8 | 13.8 |
| Jaylen Wells | 99% | 28.5<br><sub>25,20,27,25,27</sub> | 13.1<br><sub>8,8,19,10,13</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>1,2,6,3,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>0,0,1,2,1</sub> |  | 1.8<br><sub>0,2,3,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.2 | 1.0 | 18.2 |
| Cam Spencer | 99% | 26.8<br><sub>30,21,24,28,26</sub> | 13.1<br><sub>9,24,16,16,6</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>5,1,0,6,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 5.8<br><sub>5,5,4,4,6</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>0,3,2,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.2 | 1.5 | 22.2 |
| Taylor Hendricks | 96% | 25.7<br><sub>27,24,25,20,23</sub> | 11.9<br><sub>5,3,5,7,14</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>7,4,0,3,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.3<br><sub>2,1,1,0,0</sub> |  | 1.4<br><sub>0,1,0,1,3</sub> |  | 0.9 | 0.7 | 1.1 | 18.2 |
| Javon Small | 98% | 21.2<br><sub>-,19,17,17,15</sub> | 10.0<br><sub>-,3,8,19,2</sub> |  | 3.1<br><sub>-,3,2,1,1</sub> |  | 3.8<br><sub>-,5,1,2,2</sub> |  | 1.2<br><sub>-,0,2,3,0</sub> |  | 0.7 | 0.2 | 1.3 | 16.9 |
| Olivier-Maxence Prosper | 91% | 19.5<br><sub>23,19,19,18,7</sub> | 9.8<br><sub>7,6,9,5,0</sub> |  | 3.9<br><sub>6,3,4,3,2</sub> |  | 1.0<br><sub>0,0,2,0,0</sub> |  | 0.8<br><sub>0,0,1,1,0</sub> |  | 0.7 | 0.3 | 0.8 | 14.6 |
| Jahmai Mashack | 64% | 16.6<br><sub>22,-,4,-,19</sub> | 3.9<br><sub>0,-,0,-,3</sub> |  | 2.2<br><sub>2,-,0,-,2</sub> |  | 1.8<br><sub>1,-,0,-,2</sub> |  | 0.3<br><sub>0,-,0,-,0</sub> |  | 0.7 | 0.3 | 0.9 | 8.0 |
| Lawson Lovering | 63% | 14.1<br><sub>-,-,-,20,13</sub> | 3.4<br><sub>-,-,-,2,1</sub> |  | 3.3<br><sub>-,-,-,3,2</sub> |  | 0.8<br><sub>-,-,-,1,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.4 | 0.8 | 7.5 |
| Quinten Post | 67% | 13.9<br><sub>-,3,14,14,-</sub> | 5.3<br><sub>-,0,0,4,-</sub> |  | 3.0<br><sub>-,0,4,5,-</sub> |  | 0.6<br><sub>-,0,0,2,-</sub> |  | 0.6<br><sub>-,0,0,1,-</sub> |  | 0.4 | 0.3 | 0.5 | 8.9 |

</details>

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 91% | 37.2<br><sub>36,35,37,29,26</sub> | 25.3<br><sub>17,22,30,14,17</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>4,2,4,1,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 6.2<br><sub>4,5,6,6,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>0,2,3,0,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.6 | 2.4 | 35.2 |
| VJ Edgecombe | 98% | 36.1<br><sub>38,35,36,32,31</sub> | 15.2<br><sub>16,12,18,9,14</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 6.1<br><sub>3,7,6,5,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.6<br><sub>6,7,5,7,7</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>1,1,2,1,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.5 | 0.5 | 1.6 | 25.9 |
| LeBron James | 99% | 34.0<br><sub>35,30,35,27,-</sub> | 18.9<br><sub>21,23,25,21,-</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 7.1<br><sub>6,6,10,7,-</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>6,3,12,6,-</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>0,4,4,3,-</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.7 | 2.9 | 32.7 |
| Joel Embiid | 99% | 33.5<br><sub>34,-,-,28,-</sub> | 25.0<br><sub>26,-,-,14,-</sub> | 22.5 · –<br><sub>o 53% · u 47%</sub> | 9.3<br><sub>17,-,-,11,-</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>9,-,-,3,-</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 0.9<br><sub>0,-,-,1,-</sub> |  | 0.9 | 1.4 | 3.1 | 39.1 |
| Kentavious Caldwell-Pope | 99% | 26.3<br><sub>35,17,28,21,25</sub> | 6.4<br><sub>11,2,5,8,14</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 2.8<br><sub>1,3,1,0,2</sub> |  | 1.9<br><sub>2,1,3,1,4</sub> |  | 0.9<br><sub>3,0,1,2,2</sub> |  | 1.0 | 0.3 | 0.7 | 11.0 |
| Anfernee Simons | 99% | 23.4<br><sub>26,18,15,25,18</sub> | 10.9<br><sub>18,3,6,19,9</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>0,0,1,2,1</sub> |  | 1.6<br><sub>1,0,1,3,0</sub> |  | 2.0<br><sub>4,0,2,5,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.5 | 0.1 | 0.8 | 14.6 |
| Jabari Walker | 96% | 21.0<br><sub>20,20,17,23,23</sub> | 7.8<br><sub>9,10,7,4,6</sub> |  | 5.5<br><sub>7,5,2,4,5</sub> |  | 1.2<br><sub>4,2,1,1,0</sub> |  | 0.7<br><sub>0,0,1,1,0</sub> |  | 0.7 | 0.3 | 0.8 | 14.4 |
| Dominick Barlow | 62% | 16.7<br><sub>11,16,16,18,-</sub> | 5.9<br><sub>12,6,9,12,-</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>4,2,8,8,-</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 0.8<br><sub>1,0,0,1,-</sub> |  | 0.1<br><sub>1,0,0,0,-</sub> |  | 0.6 | 0.9 | 0.6 | 10.7 |
| Adem Bona | 98% | 16.3<br><sub>-,5,13,14,27</sub> | 4.2<br><sub>-,4,0,0,8</sub> |  | 4.5<br><sub>-,2,6,3,7</sub> |  | 0.7<br><sub>-,0,0,0,2</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.5 | 1.1 | 0.9 | 9.4 |
| Rayan Rupert | 48% | 14.8<br><sub>-,-,-,-,27</sub> | 5.3<br><sub>-,-,-,-,10</sub> |  | 3.0<br><sub>-,-,-,-,7</sub> |  | 1.0<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,1</sub> |  | 0.8 | 0.1 | 0.8 | 9.2 |
| Labaron Philon Jr. | 72% | 12.9<br><sub>6,3,-,11,21</sub> | 5.0<br><sub>2,2,-,3,8</sub> |  | 1.4<br><sub>0,1,-,0,2</sub> |  | 1.3<br><sub>0,1,-,2,2</sub> |  | 0.5<br><sub>0,0,-,1,0</sub> |  | 0.3 | 0.1 | 0.7 | 7.7 |
| Caleb Love | 52% | 9.3<br><sub>-,-,-,-,16</sub> | 3.4<br><sub>-,-,-,-,2</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.5 |
| Tacko Fall | 58% | 9.2<br><sub>-,-,-,4,14</sub> | 2.3<br><sub>-,-,-,4,2</sub> |  | 2.6<br><sub>-,-,-,1,2</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.2 | 0.7 | 0.4 | 5.3 |

</details>


### ATL @ MIA
Out: Mouhamed Gueye (ATL), Jock Landale (ATL), CJ McCollum (ATL), Asa Newell (ATL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 115.0–120.1 | ATL 36% | 2.81 / 1.55 | MIA -5.5 | 234.5 | MIA -3.5 covers 55%; o235.5 49% |
| Expected (weighted by chance each plays) | 116.2–120.0 | ATL 39% | 2.54 / 1.65 | MIA -3.5 | 236.5 | MIA -3.5 covers 51%; o235.5 51% |
| if Pelle Larsson plays | 114.5–120.8 | ATL 33% | 3.06 / 1.49 | MIA -6.5 | 235.5 | MIA -3.5 covers 58%; o235.5 49% |
| if Nickeil Alexander-Walker plays | 117.3–118.5 | ATL 47% | 2.15 / 1.87 | MIA -1.5 | 235.5 | MIA -3.5 covers 44%; o235.5 50% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Wilson (ATL) | Doubtful | 20% | 14.9 | 6.3 | 2.5 | 1.1 | 0.6 | 0.4 | 0.1 | 0.9 | 9.9 | small |
| Pelle Larsson (MIA) | Questionable | 55% | 27.8 | 11.0 | 3.5 | 3.3 | 1.0 | 1.0 | 0.2 | 1.9 | 17.7 | full tables below |
| Nickeil Alexander-Walker (ATL) | Questionable | 55% | 33.5 | 22.7 | 3.6 | 3.6 | 3.2 | 1.1 | 0.4 | 2.1 | 29.9 | full tables below |
| Rafael Castro (ATL) | Doubtful | 20% | 8.6 | 3.6 | 1.6 | 0.8 | 0.2 | 0.3 | 0.2 | 0.4 | 6.0 | small |

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Johnson | 99% | 36.4<br><sub>34,36,30,36,29</sub> | 25.8<br><sub>16,26,12,24,26</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 10.3<br><sub>12,6,11,12,12</sub> | 9.5<br><sub>o 52% · u 48%</sub> | 7.6<br><sub>11,6,0,3,7</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>1,3,0,2,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.5 | 3.9 | 43.8 |
| Dyson Daniels | 99% | 34.8<br><sub>37,35,39,37,29</sub> | 13.4<br><sub>10,11,5,5,17</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 7.9<br><sub>10,8,14,6,9</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 6.8<br><sub>4,10,8,5,6</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 0.8<br><sub>0,1,0,1,4</sub> |  | 2.5 | 0.4 | 2.0 | 28.1 |
| Onyeka Okongwu | 99% | 33.1<br><sub>36,34,29,33,27</sub> | 17.1<br><sub>28,16,6,4,11</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 8.6<br><sub>9,7,9,9,8</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 3.2<br><sub>2,1,2,2,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>5,2,1,0,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.9 | 1.9 | 28.8 |
| Luguentz Dort | 99% | 32.5<br><sub>31,23,31,29,28</sub> | 13.7<br><sub>16,2,16,14,16</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>3,1,7,2,6</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>0,0,1,1,1</sub> |  | 2.1<br><sub>3,0,2,2,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.2 | 0.3 | 1.3 | 19.9 |
| Kingston Flemings | 67% | 30.0<br><sub>-,-,27,25,30</sub> | 10.4<br><sub>-,-,10,2,4</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>-,-,5,3,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 5.3<br><sub>-,-,6,2,7</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 0.9<br><sub>-,-,1,0,0</sub> |  | 1.0 | 0.3 | 2.7 | 19.2 |
| Aaron Wiggins | 98% | 28.6<br><sub>26,34,19,21,22</sub> | 16.8<br><sub>14,19,9,11,15</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>3,2,6,0,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.8<br><sub>1,3,1,2,4</sub> |  | 2.5<br><sub>4,4,1,3,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.3 | 1.7 | 23.2 |
| Zuby Ejiofor | 88% | 20.0<br><sub>12,14,19,15,21</sub> | 7.3<br><sub>3,5,4,3,10</sub> |  | 4.4<br><sub>3,2,4,1,5</sub> |  | 1.7<br><sub>0,2,1,2,1</sub> |  | 0.7<br><sub>1,0,0,1,1</sub> |  | 0.7 | 0.4 | 0.9 | 13.4 |
| Corey Kispert | 84% | 18.8<br><sub>17,16,19,12,19</sub> | 10.7<br><sub>8,7,18,4,12</sub> |  | 2.8<br><sub>1,3,4,0,10</sub> |  | 1.7<br><sub>2,0,3,1,3</sub> |  | 1.5<br><sub>2,1,4,0,2</sub> |  | 0.3 | 0.2 | 0.8 | 15.2 |
| RayJ Dennis | 58% | 13.8<br><sub>10,13,-,-,4</sub> | 5.8<br><sub>3,8,-,-,0</sub> |  | 2.1<br><sub>3,4,-,-,0</sub> |  | 2.4<br><sub>5,2,-,-,0</sub> |  | 0.7<br><sub>1,0,-,-,0</sub> |  | 0.6 | 0.2 | 1.0 | 10.3 |
| Dorian Finney-Smith | 52% | 9.9<br><sub>5,3,-,-,4</sub> | 2.5<br><sub>0,0,-,-,2</sub> |  | 1.6<br><sub>2,0,-,-,1</sub> |  | 0.6<br><sub>0,1,-,-,0</sub> |  | 0.2<br><sub>0,0,-,-,0</sub> |  | 0.4 | 0.1 | 0.4 | 4.7 |

</details>

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell | 99% | 37.5<br><sub>36,34,40,36,37</sub> | 15.3<br><sub>24,14,20,12,14</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>2,4,4,1,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 8.5<br><sub>6,3,10,9,9</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>6,1,3,1,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.3 | 0.3 | 2.6 | 26.8 |
| Bam Adebayo | 99% | 36.4<br><sub>30,37,35,37,38</sub> | 20.6<br><sub>26,24,17,25,19</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 10.4<br><sub>4,15,11,7,9</sub> | 9.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>2,12,3,0,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.3<br><sub>3,0,1,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.7 | 0.8 | 1.9 | 34.9 |
| Giannis Antetokounmpo | 92% | 34.8<br><sub>32,-,36,32,32</sub> | 30.4<br><sub>27,-,32,22,36</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 13.5<br><sub>14,-,14,23,9</sub> | 12.5<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>9,-,4,3,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 0.5<br><sub>0,-,0,0,0</sub> |  | 1.1 | 1.1 | 3.7 | 49.7 |
| Klay Thompson | 91% | 28.4<br><sub>23,23,31,21,30</sub> | 14.3<br><sub>13,9,7,6,17</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>1,6,0,2,3</sub> |  | 2.0<br><sub>1,4,1,7,1</sub> |  | 2.8<br><sub>4,3,1,2,3</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 0.7 | 0.6 | 1.1 | 18.5 |
| Andrew Wiggins | 99% | 26.4<br><sub>26,22,24,24,22</sub> | 10.3<br><sub>11,5,8,7,9</sub> |  | 3.6<br><sub>2,2,2,4,2</sub> |  | 1.8<br><sub>2,1,2,2,2</sub> |  | 1.3<br><sub>1,1,0,1,1</sub> |  | 0.9 | 0.9 | 1.1 | 15.6 |
| Ryan Conwell | 96% | 22.4<br><sub>26,29,18,25,18</sub> | 8.3<br><sub>13,10,7,8,6</sub> |  | 2.3<br><sub>3,1,1,2,2</sub> |  | 1.4<br><sub>1,1,1,1,3</sub> |  | 1.2<br><sub>3,2,1,2,2</sub> |  | 0.8 | 0.2 | 0.9 | 12.0 |
| Bobby Portis | 99% | 18.2<br><sub>17,21,15,15,18</sub> | 8.0<br><sub>9,10,5,9,8</sub> |  | 5.0<br><sub>3,8,5,2,9</sub> |  | 1.0<br><sub>0,1,1,0,0</sub> |  | 1.0<br><sub>1,1,1,1,2</sub> |  | 0.6 | 0.2 | 0.7 | 14.0 |
| Tim Hardaway Jr. | 58% | 13.3<br><sub>-,-,-,9,4</sub> | 5.2<br><sub>-,-,-,3,0</sub> |  | 1.4<br><sub>-,-,-,0,0</sub> |  | 0.6<br><sub>-,-,-,1,0</sub> |  | 0.7<br><sub>-,-,-,1,0</sub> |  | 0.3 | 0.1 | 0.5 | 7.3 |
| Nikola Jovic | 48% | 12.0<br><sub>14,19,-,-,-</sub> | 4.2<br><sub>4,15,-,-,-</sub> |  | 2.3<br><sub>1,8,-,-,-</sub> |  | 1.2<br><sub>4,3,-,-,-</sub> |  | 0.5<br><sub>1,3,-,-,-</sub> |  | 0.4 | 0.3 | 0.7 | 7.8 |
| Myron Gardner | 86% | 11.4<br><sub>-,11,5,11,10</sub> | 3.7<br><sub>-,4,0,5,3</sub> |  | 2.8<br><sub>-,1,2,1,1</sub> |  | 0.9<br><sub>-,0,0,0,0</sub> |  | 0.4<br><sub>-,0,0,1,1</sub> |  | 0.3 | 0.3 | 0.5 | 7.4 |
| Simone Fontecchio | 58% | 11.1<br><sub>18,15,6,-,-</sub> | 5.0<br><sub>6,11,0,-,-</sub> |  | 2.0<br><sub>5,0,1,-,-</sub> |  | 0.7<br><sub>1,0,1,-,-</sub> |  | 0.6<br><sub>2,1,0,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 7.8 |
| Dru Smith | 26% | 9.8<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.2 | 0.6 | 5.8 |
| Keshad Johnson | 52% | 7.1<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.2 |
| Vladislav Goldin | 58% | 6.6 | 2.0 |  | 1.9 |  | 0.6 |  | 0.0 |  | 0.2 | 0.5 | 0.5 | 4.5 |
| Nick Richards | 38% | 6.6<br><sub>1,-,-,-,-</sub> | 2.4<br><sub>0,-,-,-,-</sub> |  | 2.4<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.5 | 5.0 |
| Tre Donaldson | 58% | 6.0<br><sub>1,-,-,-,-</sub> | 2.4<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 1.2 | 3.2 |

</details>

<details><summary>if Nickeil Alexander-Walker plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Johnson (ATL) | 99% | 35.9<br><sub>34,36,30,36,29</sub> | 23.1<br><sub>16,26,12,24,26</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 10.3<br><sub>12,6,11,12,12</sub> | 9.5<br><sub>o 52% · u 48%</sub> | 7.3<br><sub>11,6,0,3,7</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>1,3,0,2,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.5 | 3.4 | 40.7 |
| Dyson Daniels (ATL) | 99% | 34.6<br><sub>37,35,39,37,29</sub> | 11.4<br><sub>10,11,5,5,17</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 8.2<br><sub>10,8,14,6,9</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 6.5<br><sub>4,10,8,5,6</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 0.6<br><sub>0,1,0,1,4</sub> |  | 2.5 | 0.5 | 1.8 | 26.1 |
| Nickeil Alexander-Walker (ATL) | 100% | 33.5<br><sub>32,32,28,32,27</sub> | 22.7<br><sub>19,17,27,20,19</sub> | 21.5 · – | 3.6<br><sub>4,4,2,4,2</sub> | 3.5 | 3.6<br><sub>7,3,1,3,2</sub> | 2.5 | 3.2<br><sub>3,2,6,2,3</sub> | 3.5 | 1.1 | 0.4 | 2.1 | 29.9 |
| Onyeka Okongwu (ATL) | 99% | 33.0<br><sub>36,34,29,33,27</sub> | 15.0<br><sub>28,16,6,4,11</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 8.7<br><sub>9,7,9,9,8</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.8<br><sub>2,1,2,2,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>5,2,1,0,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.9 | 1.7 | 26.5 |
| Luguentz Dort (ATL) | 99% | 28.5<br><sub>31,23,31,29,28</sub> | 11.2<br><sub>16,2,16,14,16</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>3,1,7,2,6</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>0,0,1,1,1</sub> |  | 1.7<br><sub>3,0,2,2,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.3 | 1.0 | 16.6 |
| Kingston Flemings (ATL) | 67% | 26.7<br><sub>-,-,27,25,30</sub> | 8.8<br><sub>-,-,10,2,4</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>-,-,5,3,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 4.8<br><sub>-,-,6,2,7</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 0.7<br><sub>-,-,1,0,0</sub> |  | 0.9 | 0.3 | 2.3 | 16.8 |
| Aaron Wiggins (ATL) | 98% | 25.7<br><sub>26,34,19,21,22</sub> | 13.5<br><sub>14,19,9,11,15</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>3,2,6,0,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>1,3,1,2,4</sub> |  | 2.1<br><sub>4,4,1,3,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.3 | 1.4 | 19.1 |
| Zuby Ejiofor (ATL) | 88% | 16.8<br><sub>12,14,19,15,21</sub> | 5.7<br><sub>3,5,4,3,10</sub> |  | 3.7<br><sub>3,2,4,1,5</sub> |  | 1.3<br><sub>0,2,1,2,1</sub> |  | 0.5<br><sub>1,0,0,1,1</sub> |  | 0.6 | 0.3 | 0.7 | 10.8 |
| Corey Kispert (ATL) | 84% | 16.3<br><sub>17,16,19,12,19</sub> | 8.6<br><sub>8,7,18,4,12</sub> |  | 2.4<br><sub>1,3,4,0,10</sub> |  | 1.5<br><sub>2,0,3,1,3</sub> |  | 1.2<br><sub>2,1,4,0,2</sub> |  | 0.3 | 0.1 | 0.7 | 12.5 |
| RayJ Dennis (ATL) | 58% | 8.7<br><sub>10,13,-,-,4</sub> | 3.5<br><sub>3,8,-,-,0</sub> |  | 1.4<br><sub>3,4,-,-,0</sub> |  | 1.5<br><sub>5,2,-,-,0</sub> |  | 0.3<br><sub>1,0,-,-,0</sub> |  | 0.3 | 0.1 | 0.7 | 6.4 |
| Dorian Finney-Smith (ATL) | 52% | 7.0<br><sub>5,3,-,-,4</sub> | 1.9<br><sub>0,0,-,-,2</sub> |  | 1.1<br><sub>2,0,-,-,1</sub> |  | 0.4<br><sub>0,1,-,-,0</sub> |  | 0.1<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.4 |
| Davion Mitchell (MIA) | 99% | 37.7<br><sub>36,34,40,36,37</sub> | 15.3<br><sub>24,14,20,12,14</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>2,4,4,1,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 8.5<br><sub>6,3,10,9,9</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>6,1,3,1,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.3 | 0.3 | 2.7 | 26.8 |
| Bam Adebayo (MIA) | 99% | 36.3<br><sub>30,37,35,37,38</sub> | 20.6<br><sub>26,24,17,25,19</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 10.4<br><sub>4,15,11,7,9</sub> | 9.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>2,12,3,0,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.3<br><sub>3,0,1,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.7 | 0.8 | 1.9 | 34.9 |
| Giannis Antetokounmpo (MIA) | 92% | 34.7<br><sub>32,-,36,32,32</sub> | 30.0<br><sub>27,-,32,22,36</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 13.5<br><sub>14,-,14,23,9</sub> | 12.5<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>9,-,4,3,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 0.4<br><sub>0,-,0,0,0</sub> |  | 1.1 | 1.1 | 3.7 | 49.2 |
| Klay Thompson (MIA) | 91% | 28.5<br><sub>23,23,31,21,30</sub> | 14.2<br><sub>13,9,7,6,17</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>1,6,0,2,3</sub> |  | 2.0<br><sub>1,4,1,7,1</sub> |  | 2.7<br><sub>4,3,1,2,3</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 0.7 | 0.6 | 1.1 | 18.4 |
| Andrew Wiggins (MIA) | 99% | 26.3<br><sub>26,22,24,24,22</sub> | 10.2<br><sub>11,5,8,7,9</sub> |  | 3.6<br><sub>2,2,2,4,2</sub> |  | 1.8<br><sub>2,1,2,2,2</sub> |  | 1.3<br><sub>1,1,0,1,1</sub> |  | 0.9 | 0.9 | 1.1 | 15.6 |
| Ryan Conwell (MIA) | 96% | 22.4<br><sub>26,29,18,25,18</sub> | 8.3<br><sub>13,10,7,8,6</sub> |  | 2.2<br><sub>3,1,1,2,2</sub> |  | 1.4<br><sub>1,1,1,1,3</sub> |  | 1.2<br><sub>3,2,1,2,2</sub> |  | 0.8 | 0.2 | 0.9 | 12.0 |
| Bobby Portis (MIA) | 99% | 18.2<br><sub>17,21,15,15,18</sub> | 8.0<br><sub>9,10,5,9,8</sub> |  | 5.0<br><sub>3,8,5,2,9</sub> |  | 1.0<br><sub>0,1,1,0,0</sub> |  | 1.0<br><sub>1,1,1,1,2</sub> |  | 0.6 | 0.2 | 0.7 | 13.9 |
| Tim Hardaway Jr. (MIA) | 58% | 13.2<br><sub>-,-,-,9,4</sub> | 5.2<br><sub>-,-,-,3,0</sub> |  | 1.4<br><sub>-,-,-,0,0</sub> |  | 0.6<br><sub>-,-,-,1,0</sub> |  | 0.7<br><sub>-,-,-,1,0</sub> |  | 0.3 | 0.1 | 0.5 | 7.2 |
| Nikola Jovic (MIA) | 48% | 12.0<br><sub>14,19,-,-,-</sub> | 4.2<br><sub>4,15,-,-,-</sub> |  | 2.3<br><sub>1,8,-,-,-</sub> |  | 1.2<br><sub>4,3,-,-,-</sub> |  | 0.5<br><sub>1,3,-,-,-</sub> |  | 0.4 | 0.3 | 0.7 | 7.7 |
| Myron Gardner (MIA) | 86% | 11.4<br><sub>-,11,5,11,10</sub> | 3.7<br><sub>-,4,0,5,3</sub> |  | 2.8<br><sub>-,1,2,1,1</sub> |  | 0.9<br><sub>-,0,0,0,0</sub> |  | 0.4<br><sub>-,0,0,1,1</sub> |  | 0.3 | 0.3 | 0.5 | 7.4 |
| Simone Fontecchio (MIA) | 58% | 11.1<br><sub>18,15,6,-,-</sub> | 5.0<br><sub>6,11,0,-,-</sub> |  | 2.0<br><sub>5,0,1,-,-</sub> |  | 0.7<br><sub>1,0,1,-,-</sub> |  | 0.6<br><sub>2,1,0,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 7.7 |
| Dru Smith (MIA) | 26% | 9.8<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.2 | 0.5 | 5.7 |
| Keshad Johnson (MIA) | 52% | 7.1<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.2 |
| Vladislav Goldin (MIA) | 58% | 6.6 | 2.0 |  | 1.9 |  | 0.6 |  | 0.0 |  | 0.2 | 0.5 | 0.5 | 4.4 |
| Nick Richards (MIA) | 38% | 6.5<br><sub>1,-,-,-,-</sub> | 2.3<br><sub>0,-,-,-,-</sub> |  | 2.4<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.5 | 5.0 |
| Tre Donaldson (MIA) | 58% | 6.0<br><sub>1,-,-,-,-</sub> | 2.5<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 1.3 | 3.2 |

</details>

<details><summary>if Pelle Larsson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Johnson (ATL) | 99% | 36.4<br><sub>34,36,30,36,29</sub> | 25.9<br><sub>16,26,12,24,26</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 10.4<br><sub>12,6,11,12,12</sub> | 9.5<br><sub>o 52% · u 48%</sub> | 7.6<br><sub>11,6,0,3,7</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>1,3,0,2,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.5 | 3.9 | 43.9 |
| Dyson Daniels (ATL) | 99% | 34.8<br><sub>37,35,39,37,29</sub> | 13.5<br><sub>10,11,5,5,17</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 7.9<br><sub>10,8,14,6,9</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 6.8<br><sub>4,10,8,5,6</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 0.8<br><sub>0,1,0,1,4</sub> |  | 2.5 | 0.4 | 2.0 | 28.2 |
| Onyeka Okongwu (ATL) | 99% | 33.1<br><sub>36,34,29,33,27</sub> | 17.1<br><sub>28,16,6,4,11</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 8.5<br><sub>9,7,9,9,8</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 3.2<br><sub>2,1,2,2,5</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>5,2,1,0,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.9 | 1.9 | 28.8 |
| Luguentz Dort (ATL) | 99% | 32.4<br><sub>31,23,31,29,28</sub> | 13.6<br><sub>16,2,16,14,16</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>3,1,7,2,6</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>0,0,1,1,1</sub> |  | 2.1<br><sub>3,0,2,2,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.2 | 0.3 | 1.3 | 19.9 |
| Kingston Flemings (ATL) | 67% | 30.0<br><sub>-,-,27,25,30</sub> | 10.3<br><sub>-,-,10,2,4</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>-,-,5,3,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 5.3<br><sub>-,-,6,2,7</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 0.8<br><sub>-,-,1,0,0</sub> |  | 1.0 | 0.3 | 2.7 | 19.1 |
| Aaron Wiggins (ATL) | 98% | 28.5<br><sub>26,34,19,21,22</sub> | 16.7<br><sub>14,19,9,11,15</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>3,2,6,0,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.8<br><sub>1,3,1,2,4</sub> |  | 2.5<br><sub>4,4,1,3,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.3 | 1.7 | 23.1 |
| Zuby Ejiofor (ATL) | 88% | 19.9<br><sub>12,14,19,15,21</sub> | 7.2<br><sub>3,5,4,3,10</sub> |  | 4.3<br><sub>3,2,4,1,5</sub> |  | 1.7<br><sub>0,2,1,2,1</sub> |  | 0.7<br><sub>1,0,0,1,1</sub> |  | 0.7 | 0.4 | 0.9 | 13.2 |
| Corey Kispert (ATL) | 84% | 18.9<br><sub>17,16,19,12,19</sub> | 10.7<br><sub>8,7,18,4,12</sub> |  | 2.8<br><sub>1,3,4,0,10</sub> |  | 1.7<br><sub>2,0,3,1,3</sub> |  | 1.5<br><sub>2,1,4,0,2</sub> |  | 0.3 | 0.2 | 0.8 | 15.2 |
| RayJ Dennis (ATL) | 58% | 13.8<br><sub>10,13,-,-,4</sub> | 5.8<br><sub>3,8,-,-,0</sub> |  | 2.1<br><sub>3,4,-,-,0</sub> |  | 2.3<br><sub>5,2,-,-,0</sub> |  | 0.7<br><sub>1,0,-,-,0</sub> |  | 0.6 | 0.2 | 1.0 | 10.2 |
| Dorian Finney-Smith (ATL) | 52% | 9.8<br><sub>5,3,-,-,4</sub> | 2.6<br><sub>0,0,-,-,2</sub> |  | 1.6<br><sub>2,0,-,-,1</sub> |  | 0.6<br><sub>0,1,-,-,0</sub> |  | 0.2<br><sub>0,0,-,-,0</sub> |  | 0.4 | 0.1 | 0.4 | 4.7 |
| Davion Mitchell (MIA) | 99% | 35.4<br><sub>36,34,40,36,37</sub> | 14.4<br><sub>24,14,20,12,14</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>2,4,4,1,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 8.3<br><sub>6,3,10,9,9</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>6,1,3,1,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.3 | 2.6 | 25.6 |
| Bam Adebayo (MIA) | 99% | 35.0<br><sub>30,37,35,37,38</sub> | 20.6<br><sub>26,24,17,25,19</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 10.1<br><sub>4,15,11,7,9</sub> | 9.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>2,12,3,0,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.3<br><sub>3,0,1,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.6 | 0.7 | 1.8 | 34.6 |
| Giannis Antetokounmpo (MIA) | 92% | 33.9<br><sub>32,-,36,32,32</sub> | 29.9<br><sub>27,-,32,22,36</sub> | 29.5 · –<br><sub>o 49% · u 51%</sub> | 13.4<br><sub>14,-,14,23,9</sub> | 12.5<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>9,-,4,3,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 0.5<br><sub>0,-,0,0,0</sub> |  | 1.1 | 1.1 | 3.5 | 48.8 |
| Pelle Larsson (MIA) | 100% | 27.8<br><sub>15,30,28,30,30</sub> | 11.0<br><sub>4,21,8,11,12</sub> | 11.5 · – | 3.5<br><sub>2,3,4,1,4</sub> | 2.5 | 3.3<br><sub>2,5,1,3,5</sub> | 2.5 | 1.0<br><sub>1,3,1,1,2</sub> | 1.5 | 1.0 | 0.2 | 1.9 | 17.7 |
| Klay Thompson (MIA) | 91% | 24.7<br><sub>23,23,31,21,30</sub> | 12.2<br><sub>13,9,7,6,17</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>1,6,0,2,3</sub> |  | 1.9<br><sub>1,4,1,7,1</sub> |  | 2.4<br><sub>4,3,1,2,3</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 0.6 | 0.6 | 1.0 | 16.0 |
| Andrew Wiggins (MIA) | 99% | 23.8<br><sub>26,22,24,24,22</sub> | 9.6<br><sub>11,5,8,7,9</sub> |  | 3.3<br><sub>2,2,2,4,2</sub> |  | 1.6<br><sub>2,1,2,2,2</sub> |  | 1.2<br><sub>1,1,0,1,1</sub> |  | 0.8 | 0.8 | 1.0 | 14.5 |
| Ryan Conwell (MIA) | 96% | 18.0<br><sub>26,29,18,25,18</sub> | 6.7<br><sub>13,10,7,8,6</sub> |  | 1.8<br><sub>3,1,1,2,2</sub> |  | 1.2<br><sub>1,1,1,1,3</sub> |  | 1.0<br><sub>3,2,1,2,2</sub> |  | 0.7 | 0.1 | 0.8 | 9.7 |
| Bobby Portis (MIA) | 99% | 15.7<br><sub>17,21,15,15,18</sub> | 6.8<br><sub>9,10,5,9,8</sub> |  | 4.4<br><sub>3,8,5,2,9</sub> |  | 0.9<br><sub>0,1,1,0,0</sub> |  | 0.8<br><sub>1,1,1,1,2</sub> |  | 0.5 | 0.2 | 0.6 | 12.1 |
| Myron Gardner (MIA) | 86% | 9.1<br><sub>-,11,5,11,10</sub> | 3.1<br><sub>-,4,0,5,3</sub> |  | 2.3<br><sub>-,1,2,1,1</sub> |  | 0.7<br><sub>-,0,0,0,0</sub> |  | 0.3<br><sub>-,0,0,1,1</sub> |  | 0.3 | 0.2 | 0.5 | 6.2 |
| Tim Hardaway Jr. (MIA) | 58% | 9.0<br><sub>-,-,-,9,4</sub> | 3.6<br><sub>-,-,-,3,0</sub> |  | 1.0<br><sub>-,-,-,0,0</sub> |  | 0.5<br><sub>-,-,-,1,0</sub> |  | 0.4<br><sub>-,-,-,1,0</sub> |  | 0.2 | 0.1 | 0.3 | 5.0 |
| Nikola Jovic (MIA) | 48% | 8.6<br><sub>14,19,-,-,-</sub> | 3.2<br><sub>4,15,-,-,-</sub> |  | 1.8<br><sub>1,8,-,-,-</sub> |  | 1.0<br><sub>4,3,-,-,-</sub> |  | 0.3<br><sub>1,3,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 6.0 |
| Simone Fontecchio (MIA) | 58% | 8.0<br><sub>18,15,6,-,-</sub> | 3.7<br><sub>6,11,0,-,-</sub> |  | 1.5<br><sub>5,0,1,-,-</sub> |  | 0.6<br><sub>1,0,1,-,-</sub> |  | 0.4<br><sub>2,1,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.8 |
| Dru Smith (MIA) | 26% | 6.8<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 4.2 |
| Keshad Johnson (MIA) | 52% | 6.1<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.0 |
| Nick Richards (MIA) | 38% | 5.8<br><sub>1,-,-,-,-</sub> | 2.5<br><sub>0,-,-,-,-</sub> |  | 2.1<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 4.9 |
| Vladislav Goldin (MIA) | 58% | 5.3 | 1.8 |  | 1.6 |  | 0.5 |  | 0.0 |  | 0.1 | 0.3 | 0.4 | 3.9 |
| Tre Donaldson (MIA) | 58% | 5.2<br><sub>1,-,-,-,-</sub> | 2.5<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 1.2 | 3.1 |

</details>


### NYK @ CHI
Out: Tobe Awaka (CHI), Norman Powell (CHI), Jaylin Sellers (CHI), Caleb Wilson (CHI), Andre Drummond (NYK)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.8–109.7 | NYK 71% | 1.40 / 3.50 | CHI +8.5 | 227.5 | CHI +8.5 covers 51%; o221.5 62% |
| Expected (weighted by chance each plays) | 117.8–109.5 | NYK 71% | 1.40 / 3.50 | CHI +8.5 | 226.5 | CHI +8.5 covers 51%; o221.5 62% |
| if Josh Hart plays | 118.2–109.1 | NYK 74% | 1.36 / 3.81 | CHI +9.5 | 227.5 | CHI +8.5 covers 48%; o221.5 62% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Josh Hart (NYK) | Questionable | 55% | 29.4 | 8.5 | 7.1 | 4.7 | 1.1 | 1.5 | 0.2 | 1.4 | 20.3 | full tables below |
| Leonard Miller (CHI) | Questionable | 55% | 9.9 | 4.3 | 2.3 | 0.6 | 0.3 | 0.3 | 0.3 | 0.5 | 7.2 | small |
| Jordan Clarkson (NYK) | Questionable | 55% | 12.2 | 5.8 | 1.7 | 0.9 | 0.4 | 0.5 | 0.1 | 0.6 | 8.5 | small |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 35.9<br><sub>36,32,36,40,31</sub> | 28.6<br><sub>30,22,19,27,20</sub> | 26.5 · –<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>7,3,3,3,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 6.7<br><sub>5,7,5,8,3</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>6,1,2,2,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.2 | 2.3 | 38.7 |
| OG Anunoby | 99% | 34.8<br><sub>-,-,-,-,32</sub> | 17.9<br><sub>-,-,-,-,10</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 5.9<br><sub>-,-,-,-,5</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>-,-,-,-,1</sub> |  | 2.1<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.6 | 1.0 | 1.6 | 25.8 |
| Karl-Anthony Towns | 99% | 33.5<br><sub>-,29,33,34,33</sub> | 21.8<br><sub>-,30,12,19,27</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 13.8<br><sub>-,13,10,10,11</sub> | 13.5<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>-,5,7,4,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.9<br><sub>-,4,1,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.9 | 2.7 | 39.9 |
| Mikal Bridges | 99% | 31.5<br><sub>28,31,37,34,29</sub> | 11.7<br><sub>12,8,19,16,6</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>2,3,8,6,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>3,1,2,2,5</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.3<br><sub>2,2,1,2,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.6 | 1.1 | 18.7 |
| Landry Shamet | 99% | 31.0<br><sub>36,32,30,38,28</sub> | 11.9<br><sub>20,17,11,13,9</sub> |  | 2.4<br><sub>1,2,2,7,0</sub> |  | 1.9<br><sub>3,3,0,3,0</sub> |  | 2.1<br><sub>6,3,3,1,2</sub> |  | 0.9 | 0.2 | 0.8 | 16.2 |
| Miles McBride | 84% | 19.2<br><sub>14,-,-,-,18</sub> | 7.4<br><sub>3,-,-,-,13</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>0,-,-,-,3</sub> |  | 1.5<br><sub>1,-,-,-,1</sub> |  | 1.3<br><sub>1,-,-,-,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.2 | 0.4 | 10.7 |
| Jose Alvarado | 91% | 17.7<br><sub>15,22,19,15,15</sub> | 6.6<br><sub>8,11,21,7,3</sub> |  | 2.2<br><sub>2,1,1,2,2</sub> |  | 3.1<br><sub>2,3,3,2,3</sub> |  | 1.0<br><sub>2,3,5,1,1</sub> |  | 0.9 | 0.2 | 0.9 | 11.9 |
| Pacome Dadiet | 71% | 15.7<br><sub>11,17,14,21,19</sub> | 6.1<br><sub>5,5,7,4,8</sub> |  | 2.3<br><sub>0,2,1,3,1</sub> |  | 1.3<br><sub>2,0,2,1,3</sub> |  | 0.7<br><sub>1,1,1,0,2</sub> |  | 0.6 | 0.1 | 0.5 | 9.7 |
| Tyler Kolek | 98% | 14.4<br><sub>13,11,7,8,9</sub> | 4.5<br><sub>7,8,0,2,2</sub> |  | 2.0<br><sub>3,3,1,0,1</sub> |  | 3.8<br><sub>0,0,2,0,3</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 0.6 | 0.1 | 0.7 | 10.3 |
| James Wiseman | 64% | 13.6<br><sub>25,-,6,14,15</sub> | 5.2<br><sub>5,-,6,11,5</sub> |  | 4.8<br><sub>6,-,7,1,9</sub> |  | 0.6<br><sub>2,-,0,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.3 | 0.7 | 0.9 | 10.6 |
| Mohamed Diawara | 67% | 9.4<br><sub>-,8,4,3,4</sub> | 3.1<br><sub>-,0,3,0,0</sub> |  | 1.7<br><sub>-,2,1,1,0</sub> |  | 1.1<br><sub>-,0,1,1,0</sub> |  | 0.3<br><sub>-,0,1,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 5.9 |
| Jaden Akins | 30% | 7.5<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 0.9 |
| Dalton Knecht | 52% | 7.5<br><sub>3,-,-,-,-</sub> | 2.8<br><sub>0,-,-,-,-</sub> |  | 1.5<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.8 |
| Tyler Nickel | 52% | 6.8<br><sub>-,-,9,1,-</sub> | 2.2<br><sub>-,-,5,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.5<br><sub>-,-,0,0,-</sub> |  | 0.2<br><sub>-,-,1,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 2.9 |

</details>

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matas Buzelis | 99% | 31.3<br><sub>25,38,27,34,35</sub> | 17.2<br><sub>9,21,15,24,22</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>5,5,6,5,7</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>1,3,0,0,0</sub> |  | 2.3<br><sub>1,4,4,0,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.6 | 1.1 | 2.0 | 24.6 |
| Josh Giddey | 99% | 30.0<br><sub>23,41,22,34,-</sub> | 13.0<br><sub>2,23,4,12,-</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>6,14,2,11,-</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 8.6<br><sub>7,22,11,7,-</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>0,2,0,0,-</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.5 | 3.0 | 28.7 |
| Jalen Smith | 99% | 28.5<br><sub>-,34,25,-,30</sub> | 13.6<br><sub>-,26,11,-,9</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 8.3<br><sub>-,4,6,-,12</sub> | 6.5<br><sub>o 58% · u 42%</sub> | 2.1<br><sub>-,1,4,-,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>-,6,1,-,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.6 | 1.1 | 1.1 | 24.0 |
| Isaac Okoro | 99% | 27.4<br><sub>29,42,27,31,24</sub> | 9.3<br><sub>9,11,12,10,4</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>7,1,4,3,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>1,2,3,0,1</sub> |  | 1.2<br><sub>1,2,3,1,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.7 | 0.4 | 0.9 | 13.8 |
| Tre Jones | 99% | 26.4<br><sub>25,12,27,20,36</sub> | 14.3<br><sub>12,9,16,10,19</sub> | 9.5 · –<br><sub>o 57% · u 43%</sub> | 3.0<br><sub>1,2,4,4,2</sub> |  | 5.6<br><sub>7,4,9,8,8</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 0.6<br><sub>0,0,1,0,0</sub> |  | 1.0 | 0.2 | 1.6 | 22.9 |
| Buddy Hield | 91% | 25.9<br><sub>23,40,27,27,32</sub> | 12.2<br><sub>15,33,17,9,19</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>4,7,5,4,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>0,6,0,4,8</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>4,7,4,3,5</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.3 | 1.2 | 18.3 |
| Nic Claxton | 98% | 21.1<br><sub>29,-,23,29,18</sub> | 7.9<br><sub>11,-,6,10,7</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>7,-,6,2,2</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>1,-,0,0,1</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.5 | 0.9 | 1.0 | 14.5 |
| Patrick Williams | 91% | 21.0<br><sub>23,16,19,15,24</sub> | 7.9<br><sub>6,2,7,11,5</sub> |  | 3.0<br><sub>3,2,5,1,4</sub> |  | 1.4<br><sub>1,0,2,0,1</sub> |  | 1.1<br><sub>0,0,1,3,1</sub> |  | 0.7 | 0.4 | 1.0 | 12.2 |
| Jordan Hawkins | 76% | 15.9<br><sub>-,14,18,21,16</sub> | 7.2<br><sub>-,6,19,10,10</sub> |  | 1.9<br><sub>-,1,1,3,3</sub> |  | 1.0<br><sub>-,1,2,2,0</sub> |  | 1.0<br><sub>-,2,4,3,1</sub> |  | 0.3 | 0.2 | 0.7 | 10.1 |
| Zach Collins | 58% | 14.0<br><sub>15,17,-,19,-</sub> | 5.2<br><sub>6,5,-,6,-</sub> |  | 3.4<br><sub>2,1,-,3,-</sub> |  | 1.3<br><sub>4,0,-,2,-</sub> |  | 0.4<br><sub>0,1,-,2,-</sub> |  | 0.3 | 0.4 | 0.7 | 10.0 |
| Noa Essengue | 98% | 12.9<br><sub>15,11,4,11,13</sub> | 5.3<br><sub>8,9,6,5,6</sub> |  | 2.6<br><sub>4,4,2,0,3</sub> |  | 0.7<br><sub>0,0,0,2,1</sub> |  | 0.5<br><sub>2,1,1,1,0</sub> |  | 0.5 | 0.2 | 0.6 | 8.6 |
| Dailyn Swain | 52% | 8.9<br><sub>-,-,-,-,12</sub> | 3.6<br><sub>-,-,-,-,7</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,1</sub> |  | 0.3 | 0.1 | 0.6 | 5.8 |
| Orlando Robinson | 25% | 7.9<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |

</details>

<details><summary>if Josh Hart plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matas Buzelis (CHI) | 99% | 31.4<br><sub>25,38,27,34,35</sub> | 17.3<br><sub>9,21,15,24,22</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>5,5,6,5,7</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.7<br><sub>1,3,0,0,0</sub> |  | 2.3<br><sub>1,4,4,0,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.6 | 1.1 | 2.0 | 24.7 |
| Josh Giddey (CHI) | 99% | 30.0<br><sub>23,41,22,34,-</sub> | 13.0<br><sub>2,23,4,12,-</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>6,14,2,11,-</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 8.7<br><sub>7,22,11,7,-</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>0,2,0,0,-</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.5 | 3.0 | 28.7 |
| Jalen Smith (CHI) | 99% | 28.4<br><sub>-,34,25,-,30</sub> | 13.6<br><sub>-,26,11,-,9</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 8.3<br><sub>-,4,6,-,12</sub> | 6.5<br><sub>o 58% · u 42%</sub> | 2.0<br><sub>-,1,4,-,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>-,6,1,-,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.6 | 1.0 | 1.1 | 23.9 |
| Isaac Okoro (CHI) | 99% | 27.5<br><sub>29,42,27,31,24</sub> | 9.4<br><sub>9,11,12,10,4</sub> | 9.5 · –<br><sub>o 46% · u 54%</sub> | 2.9<br><sub>7,1,4,3,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>1,2,3,0,1</sub> |  | 1.2<br><sub>1,2,3,1,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.7 | 0.4 | 0.9 | 13.9 |
| Tre Jones (CHI) | 99% | 26.3<br><sub>25,12,27,20,36</sub> | 14.2<br><sub>12,9,16,10,19</sub> | 9.5 · –<br><sub>o 57% · u 43%</sub> | 2.9<br><sub>1,2,4,4,2</sub> |  | 5.7<br><sub>7,4,9,8,8</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 0.6<br><sub>0,0,1,0,0</sub> |  | 1.0 | 0.2 | 1.6 | 22.8 |
| Buddy Hield (CHI) | 91% | 25.9<br><sub>23,40,27,27,32</sub> | 12.2<br><sub>15,33,17,9,19</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>4,7,5,4,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>0,6,0,4,8</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>4,7,4,3,5</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.3 | 1.2 | 18.2 |
| Nic Claxton (CHI) | 98% | 21.1<br><sub>29,-,23,29,18</sub> | 7.9<br><sub>11,-,6,10,7</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>7,-,6,2,2</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>1,-,0,0,1</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.5 | 0.9 | 1.0 | 14.5 |
| Patrick Williams (CHI) | 91% | 20.9<br><sub>23,16,19,15,24</sub> | 7.9<br><sub>6,2,7,11,5</sub> |  | 3.0<br><sub>3,2,5,1,4</sub> |  | 1.4<br><sub>1,0,2,0,1</sub> |  | 1.1<br><sub>0,0,1,3,1</sub> |  | 0.7 | 0.4 | 1.0 | 12.2 |
| Jordan Hawkins (CHI) | 76% | 15.9<br><sub>-,14,18,21,16</sub> | 7.2<br><sub>-,6,19,10,10</sub> |  | 1.9<br><sub>-,1,1,3,3</sub> |  | 1.0<br><sub>-,1,2,2,0</sub> |  | 1.0<br><sub>-,2,4,3,1</sub> |  | 0.3 | 0.2 | 0.7 | 10.1 |
| Zach Collins (CHI) | 58% | 14.1<br><sub>15,17,-,19,-</sub> | 5.3<br><sub>6,5,-,6,-</sub> |  | 3.4<br><sub>2,1,-,3,-</sub> |  | 1.3<br><sub>4,0,-,2,-</sub> |  | 0.4<br><sub>0,1,-,2,-</sub> |  | 0.3 | 0.4 | 0.7 | 10.0 |
| Noa Essengue (CHI) | 98% | 13.0<br><sub>15,11,4,11,13</sub> | 5.2<br><sub>8,9,6,5,6</sub> |  | 2.6<br><sub>4,4,2,0,3</sub> |  | 0.7<br><sub>0,0,0,2,1</sub> |  | 0.5<br><sub>2,1,1,1,0</sub> |  | 0.5 | 0.2 | 0.6 | 8.5 |
| Dailyn Swain (CHI) | 52% | 8.9<br><sub>-,-,-,-,12</sub> | 3.6<br><sub>-,-,-,-,7</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,1</sub> |  | 0.3 | 0.1 | 0.6 | 5.8 |
| Orlando Robinson (CHI) | 25% | 7.9<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.8 |
| Jalen Brunson (NYK) | 99% | 32.8<br><sub>36,32,36,40,31</sub> | 25.7<br><sub>30,22,19,27,20</sub> | 26.5 · –<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>7,3,3,3,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 6.1<br><sub>5,7,5,8,3</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>6,1,2,2,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.1 | 2.2 | 34.8 |
| OG Anunoby (NYK) | 99% | 32.2<br><sub>-,-,-,-,32</sub> | 17.3<br><sub>-,-,-,-,10</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 5.2<br><sub>-,-,-,-,5</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>-,-,-,-,1</sub> |  | 2.0<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.5 | 0.9 | 1.5 | 24.3 |
| Karl-Anthony Towns (NYK) | 99% | 30.8<br><sub>-,29,33,34,33</sub> | 20.6<br><sub>-,30,12,19,27</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 12.6<br><sub>-,13,10,10,11</sub> | 13.5<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>-,5,7,4,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.7<br><sub>-,4,1,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.8 | 2.6 | 37.4 |
| Josh Hart (NYK) | 100% | 29.4<br><sub>35,39,36,32,-</sub> | 8.5<br><sub>0,10,15,6,-</sub> | 9.5 · – | 7.1<br><sub>8,11,7,9,-</sub> | 6.5 | 4.7<br><sub>6,10,11,8,-</sub> | 4.5 | 1.1<br><sub>0,0,1,1,-</sub> | 1.5 | 1.5 | 0.2 | 1.4 | 20.3 |
| Mikal Bridges (NYK) | 99% | 28.4<br><sub>28,31,37,34,29</sub> | 10.8<br><sub>12,8,19,16,6</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>2,3,8,6,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>3,1,2,2,5</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>2,2,1,2,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.5 | 1.0 | 17.1 |
| Landry Shamet (NYK) | 99% | 27.3<br><sub>36,32,30,38,28</sub> | 10.7<br><sub>20,17,11,13,9</sub> |  | 1.9<br><sub>1,2,2,7,0</sub> |  | 1.6<br><sub>3,3,0,3,0</sub> |  | 1.8<br><sub>6,3,3,1,2</sub> |  | 0.8 | 0.2 | 0.7 | 14.2 |
| Miles McBride (NYK) | 84% | 16.2<br><sub>14,-,-,-,18</sub> | 6.6<br><sub>3,-,-,-,13</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>0,-,-,-,3</sub> |  | 1.3<br><sub>1,-,-,-,1</sub> |  | 1.1<br><sub>1,-,-,-,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.6 | 0.2 | 0.4 | 9.3 |
| Jose Alvarado (NYK) | 91% | 14.6<br><sub>15,22,19,15,15</sub> | 5.7<br><sub>8,11,21,7,3</sub> |  | 1.8<br><sub>2,1,1,2,2</sub> |  | 2.6<br><sub>2,3,3,2,3</sub> |  | 0.8<br><sub>2,3,5,1,1</sub> |  | 0.8 | 0.1 | 0.8 | 10.1 |
| Pacome Dadiet (NYK) | 71% | 13.7<br><sub>11,17,14,21,19</sub> | 5.7<br><sub>5,5,7,4,8</sub> |  | 2.0<br><sub>0,2,1,3,1</sub> |  | 1.1<br><sub>2,0,2,1,3</sub> |  | 0.6<br><sub>1,1,1,0,2</sub> |  | 0.5 | 0.1 | 0.4 | 8.9 |
| James Wiseman (NYK) | 64% | 12.5<br><sub>25,-,6,14,15</sub> | 5.2<br><sub>5,-,6,11,5</sub> |  | 4.3<br><sub>6,-,7,1,9</sub> |  | 0.6<br><sub>2,-,0,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.2 | 0.6 | 0.9 | 10.1 |
| Tyler Kolek (NYK) | 98% | 11.7<br><sub>13,11,7,8,9</sub> | 4.0<br><sub>7,8,0,2,2</sub> |  | 1.7<br><sub>3,3,1,0,1</sub> |  | 3.2<br><sub>0,0,2,0,3</sub> |  | 0.4<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 8.9 |
| Mohamed Diawara (NYK) | 67% | 7.8<br><sub>-,8,4,3,4</sub> | 3.0<br><sub>-,0,3,0,0</sub> |  | 1.4<br><sub>-,2,1,1,0</sub> |  | 0.9<br><sub>-,0,1,1,0</sub> |  | 0.2<br><sub>-,0,1,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 5.4 |
| Jaden Akins (NYK) | 30% | 6.7<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 0.8 |
| Dalton Knecht (NYK) | 52% | 6.3<br><sub>3,-,-,-,-</sub> | 2.9<br><sub>0,-,-,-,-</sub> |  | 1.3<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.5 |
| Tyler Nickel (NYK) | 52% | 5.9<br><sub>-,-,9,1,-</sub> | 2.2<br><sub>-,-,5,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.4<br><sub>-,-,0,0,-</sub> |  | 0.2<br><sub>-,-,1,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.8 |

</details>


### TOR @ HOU
Out: RJ Barrett (TOR), Kawhi Leonard (TOR)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.0–112.6 | TOR 40% | 2.52 / 1.66 | HOU -3.5 | 221.5 | HOU -5.5 covers 45%; o214.5 65% |
| Expected (weighted by chance each plays) | 108.9–113.0 | TOR 38% | 2.65 / 1.61 | HOU -4.5 | 222.5 | HOU -5.5 covers 47%; o214.5 66% |
| if Fred VanVleet plays | 108.8–113.4 | TOR 37% | 2.70 / 1.59 | HOU -4.5 | 222.5 | HOU -5.5 covers 48%; o214.5 66% |
| if Allen Graves plays | 109.0–112.4 | TOR 40% | 2.51 / 1.66 | HOU -3.5 | 221.5 | HOU -5.5 covers 45%; o214.5 65% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Isaiah Crawford (HOU) | Day-To-Day | 70% | 8.8 | 2.7 | 1.7 | 0.4 | 0.2 | 0.2 | 0.2 | 0.3 | 4.8 | small |
| Fred VanVleet (HOU) | Day-To-Day | 70% | 32.4 | 13.1 | 2.9 | 5.2 | 2.3 | 1.1 | 0.5 | 1.4 | 21.2 | full tables below |
| Allen Graves (TOR) | Questionable | 55% | 24.6 | 7.8 | 4.2 | 1.1 | 1.0 | 0.9 | 0.4 | 0.7 | 13.0 | full tables below |

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scottie Barnes | 98% | 37.5<br><sub>-,37,38,36,38</sub> | 26.8<br><sub>-,29,31,34,41</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>-,5,5,1,10</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 6.5<br><sub>-,5,8,5,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>-,0,2,2,2</sub> |  | 1.6 | 1.3 | 3.1 | 40.4 |
| Immanuel Quickley | 96% | 34.9<br><sub>34,33,32,38,33</sub> | 19.4<br><sub>24,18,13,24,18</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>3,3,3,10,1</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 7.2<br><sub>5,10,6,14,14</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>4,3,2,4,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.3 | 0.1 | 1.8 | 30.5 |
| Ja'Kobe Walter | 99% | 34.0<br><sub>38,33,36,24,36</sub> | 13.2<br><sub>18,8,15,3,15</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>7,3,6,3,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>6,3,2,3,2</sub> |  | 2.2<br><sub>3,2,2,0,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.3 | 1.1 | 19.2 |
| Jakob Poeltl | 97% | 30.0<br><sub>29,32,28,35,27</sub> | 11.5<br><sub>8,10,15,17,6</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 8.5<br><sub>9,9,10,9,7</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>5,3,3,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.3 | 0.9 | 1.5 | 22.5 |
| Collin Murray-Boyles | 88% | 28.6<br><sub>5,-,24,25,27</sub> | 12.5<br><sub>1,-,6,19,18</sub> |  | 5.9<br><sub>2,-,10,7,5</sub> |  | 2.1<br><sub>1,-,1,1,0</sub> |  | 0.5<br><sub>0,-,0,1,0</sub> |  | 1.4 | 1.1 | 1.7 | 20.5 |
| Jamal Shead | 99% | 24.3<br><sub>24,15,26,18,20</sub> | 8.4<br><sub>15,0,11,4,4</sub> |  | 1.9<br><sub>1,1,2,2,3</sub> |  | 5.9<br><sub>6,4,6,7,6</sub> |  | 1.0<br><sub>1,0,3,0,0</sub> |  | 0.9 | 0.2 | 1.6 | 16.2 |
| Jamison Battle | 99% | 23.6<br><sub>33,20,13,23,21</sub> | 9.9<br><sub>19,10,13,9,2</sub> |  | 3.1<br><sub>5,5,2,3,4</sub> |  | 0.8<br><sub>0,0,0,0,1</sub> |  | 1.6<br><sub>5,2,3,1,0</sub> |  | 0.6 | 0.1 | 0.6 | 13.8 |
| Trayce Jackson-Davis | 64% | 14.6<br><sub>17,16,5,-,11</sub> | 4.9<br><sub>3,8,0,-,7</sub> |  | 4.3<br><sub>7,2,2,-,3</sub> |  | 0.9<br><sub>1,1,0,-,1</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.7 | 0.7 | 0.6 | 10.2 |
| Alijah Martin | 98% | 12.7<br><sub>17,16,8,7,5</sub> | 4.5<br><sub>2,0,0,5,0</sub> |  | 1.7<br><sub>2,2,2,0,0</sub> |  | 0.8<br><sub>0,1,0,0,0</sub> |  | 0.4<br><sub>0,0,0,1,0</sub> |  | 0.5 | 0.2 | 0.7 | 7.0 |
| Kyle Anderson | 38% | 12.2<br><sub>4,-,-,-,-</sub> | 3.5<br><sub>0,-,-,-,-</sub> |  | 2.2<br><sub>0,-,-,-,-</sub> |  | 2.0<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.6 | 0.4 | 0.6 | 7.6 |
| Malachi Smith | 58% | 9.6<br><sub>8,5,-,-,-</sub> | 3.1<br><sub>0,2,-,-,-</sub> |  | 1.4<br><sub>1,0,-,-,-</sub> |  | 1.2<br><sub>3,1,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.7 |
| Kevin McCullar Jr. | 16% | 9.3<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 5.3 |
| Jaden Bradley | 35% | 8.5<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 5.5 |
| Nate Bittle | 3% | 8.5 | 3.6 |  | 1.5 |  | 0.8 |  | 0.3 |  | 0.3 | 0.1 | 0.4 | 6.0 |

</details>

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Amen Thompson | 91% | 36.3<br><sub>26,28,36,26,39</sub> | 17.7<br><sub>22,20,18,20,22</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>6,4,10,5,6</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 4.3<br><sub>0,5,4,5,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 0.4<br><sub>0,1,0,0,2</sub> |  | 1.3 | 0.8 | 2.3 | 29.2 |
| Kevin Durant | 99% | 35.9<br><sub>35,33,33,25,32</sub> | 22.8<br><sub>16,32,20,16,15</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>4,9,10,2,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 4.2<br><sub>4,4,2,4,0</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>0,4,1,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.8 | 0.8 | 3.1 | 32.3 |
| Alperen Sengun | 97% | 35.3<br><sub>36,31,32,31,36</sub> | 22.0<br><sub>28,20,23,21,27</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 9.0<br><sub>11,8,11,7,3</sub> | 9.5<br><sub>o 44% · u 56%</sub> | 6.6<br><sub>10,7,11,4,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 0.8<br><sub>1,1,3,0,1</sub> | 0.5<br><sub>o 50% · u 50%</sub> | 1.1 | 1.0 | 3.0 | 37.6 |
| Jabari Smith Jr. | 99% | 35.3<br><sub>32,28,32,27,36</sub> | 15.8<br><sub>21,13,13,17,18</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 6.6<br><sub>4,6,4,6,11</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>3,2,1,0,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>3,1,2,4,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.9 | 1.2 | 24.2 |
| Marcus Smart | 86% | 25.0<br><sub>23,25,18,21,25</sub> | 7.8<br><sub>3,4,4,6,2</sub> |  | 2.4<br><sub>2,3,3,3,1</sub> |  | 2.9<br><sub>2,3,3,6,5</sub> |  | 1.1<br><sub>1,0,0,2,0</sub> |  | 1.1 | 0.4 | 1.6 | 13.1 |
| Tari Eason | 99% | 24.4<br><sub>23,22,15,23,14</sub> | 9.6<br><sub>7,10,7,15,2</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 5.3<br><sub>6,4,2,4,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>1,4,0,4,2</sub> |  | 1.1<br><sub>1,2,1,3,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.7 | 1.2 | 16.4 |
| Reed Sheppard | 96% | 22.0<br><sub>14,17,15,19,16</sub> | 9.7<br><sub>0,5,7,9,13</sub> | 11.5 · –<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>2,3,1,3,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.8<br><sub>0,5,1,6,0</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.7<br><sub>0,1,1,2,3</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.5 | 1.1 | 14.5 |
| Steven Adams | 52% | 16.8<br><sub>12,16,16,-,-</sub> | 4.5<br><sub>2,4,6,-,-</sub> |  | 5.8<br><sub>2,6,7,-,-</sub> |  | 1.0<br><sub>2,0,1,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.6 | 0.8 | 11.2 |
| Bogdan Bogdanovic | 76% | 14.1<br><sub>5,9,10,13,-</sub> | 5.0<br><sub>0,2,5,2,-</sub> |  | 1.6<br><sub>1,1,0,3,-</sub> |  | 1.3<br><sub>0,2,1,2,-</sub> |  | 0.7<br><sub>0,0,1,0,-</sub> |  | 0.3 | 0.1 | 0.7 | 7.9 |
| Clint Capela | 52% | 12.8<br><sub>-,-,-,8,12</sub> | 3.3<br><sub>-,-,-,2,2</sub> |  | 4.1<br><sub>-,-,-,3,4</sub> |  | 0.9<br><sub>-,-,-,2,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.8 | 0.6 | 8.3 |
| Oscar Tshiebwe | 64% | 9.6<br><sub>-,-,-,7,-</sub> | 3.4<br><sub>-,-,-,0,-</sub> |  | 3.9<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.3 | 0.5 | 7.9 |
| Quadir Copeland | 2% | 8.8 | 3.7 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.5 | 6.0 |
| Julian Phillips | 3% | 8.0 | 2.5 |  | 0.8 |  | 0.3 |  | 0.2 |  | 0.4 | 0.1 | 0.3 | 3.6 |
| Bruce Thornton | 52% | 7.9<br><sub>-,-,-,6,-</sub> | 3.5<br><sub>-,-,-,6,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,2,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.4 |
| Jae'Sean Tate | 52% | 7.6<br><sub>-,-,-,4,-</sub> | 2.2<br><sub>-,-,-,2,-</sub> |  | 1.6<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |

</details>

<details><summary>if Fred VanVleet plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant (HOU) | 99% | 35.0<br><sub>35,33,33,25,32</sub> | 21.8<br><sub>16,32,20,16,15</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>4,9,10,2,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 4.0<br><sub>4,4,2,4,0</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>0,4,1,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.8 | 0.8 | 3.1 | 31.2 |
| Amen Thompson (HOU) | 91% | 34.5<br><sub>26,28,36,26,39</sub> | 16.5<br><sub>22,20,18,20,22</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 7.0<br><sub>6,4,10,5,6</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 3.9<br><sub>0,5,4,5,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 0.3<br><sub>0,1,0,0,2</sub> |  | 1.2 | 0.8 | 2.1 | 27.4 |
| Alperen Sengun (HOU) | 97% | 34.4<br><sub>36,31,32,31,36</sub> | 21.0<br><sub>28,20,23,21,27</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 8.9<br><sub>11,8,11,7,3</sub> | 9.5<br><sub>o 44% · u 56%</sub> | 6.3<br><sub>10,7,11,4,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 0.8<br><sub>1,1,3,0,1</sub> | 0.5<br><sub>o 50% · u 50%</sub> | 1.1 | 1.1 | 3.0 | 36.3 |
| Jabari Smith Jr. (HOU) | 99% | 33.9<br><sub>32,28,32,27,36</sub> | 14.9<br><sub>21,13,13,17,18</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 6.4<br><sub>4,6,4,6,11</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>3,2,1,0,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>3,1,2,4,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.6 | 0.8 | 1.2 | 23.0 |
| Fred VanVleet (HOU) | 100% | 32.4<br><sub>33,31,34,23,32</sub> | 13.1<br><sub>25,6,13,13,9</sub> |  | 2.9<br><sub>1,2,3,3,1</sub> |  | 5.2<br><sub>9,4,6,3,10</sub> |  | 2.3<br><sub>3,2,3,3,2</sub> |  | 1.1 | 0.5 | 1.4 | 21.2 |
| Marcus Smart (HOU) | 86% | 20.8<br><sub>23,25,18,21,25</sub> | 6.3<br><sub>3,4,4,6,2</sub> |  | 2.1<br><sub>2,3,3,3,1</sub> |  | 2.3<br><sub>2,3,3,6,5</sub> |  | 0.8<br><sub>1,0,0,2,0</sub> |  | 1.0 | 0.4 | 1.4 | 10.7 |
| Tari Eason (HOU) | 99% | 20.0<br><sub>23,22,15,23,14</sub> | 8.1<br><sub>7,10,7,15,2</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 4.5<br><sub>6,4,2,4,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>1,4,0,4,2</sub> |  | 0.9<br><sub>1,2,1,3,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.6 | 1.0 | 13.7 |
| Reed Sheppard (HOU) | 96% | 17.6<br><sub>14,17,15,19,16</sub> | 7.8<br><sub>0,5,7,9,13</sub> | 11.5 · –<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>2,3,1,3,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>0,5,1,6,0</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.3<br><sub>0,1,1,2,3</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.8 | 0.4 | 0.9 | 11.6 |
| Steven Adams (HOU) | 52% | 13.0<br><sub>12,16,16,-,-</sub> | 3.5<br><sub>2,4,6,-,-</sub> |  | 4.6<br><sub>2,6,7,-,-</sub> |  | 0.8<br><sub>2,0,1,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.4 | 0.4 | 0.7 | 8.9 |
| Clint Capela (HOU) | 52% | 11.2<br><sub>-,-,-,8,12</sub> | 3.1<br><sub>-,-,-,2,2</sub> |  | 3.8<br><sub>-,-,-,3,4</sub> |  | 0.8<br><sub>-,-,-,2,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.7 | 0.5 | 7.7 |
| Bogdan Bogdanovic (HOU) | 76% | 9.5<br><sub>5,9,10,13,-</sub> | 3.5<br><sub>0,2,5,2,-</sub> |  | 1.1<br><sub>1,1,0,3,-</sub> |  | 0.9<br><sub>0,2,1,2,-</sub> |  | 0.4<br><sub>0,0,1,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.5 |
| Quadir Copeland (HOU) | 2% | 8.5 | 3.6 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Oscar Tshiebwe (HOU) | 64% | 7.2<br><sub>-,-,-,7,-</sub> | 2.8<br><sub>-,-,-,0,-</sub> |  | 2.9<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.1 |
| Bruce Thornton (HOU) | 52% | 6.0<br><sub>-,-,-,6,-</sub> | 2.9<br><sub>-,-,-,6,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,2,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |
| Jae'Sean Tate (HOU) | 52% | 5.8<br><sub>-,-,-,4,-</sub> | 1.8<br><sub>-,-,-,2,-</sub> |  | 1.3<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.4 |
| Julian Phillips (HOU) | 3% | 5.5 | 1.7 |  | 0.6 |  | 0.3 |  | 0.1 |  | 0.2 | 0.1 | 0.2 | 2.6 |
| Scottie Barnes (TOR) | 98% | 37.5<br><sub>-,37,38,36,38</sub> | 26.8<br><sub>-,29,31,34,41</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>-,5,5,1,10</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 6.5<br><sub>-,5,8,5,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>-,0,2,2,2</sub> |  | 1.6 | 1.3 | 3.1 | 40.4 |
| Immanuel Quickley (TOR) | 96% | 34.9<br><sub>34,33,32,38,33</sub> | 19.3<br><sub>24,18,13,24,18</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>3,3,3,10,1</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 7.2<br><sub>5,10,6,14,14</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>4,3,2,4,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.3 | 0.1 | 1.8 | 30.3 |
| Ja'Kobe Walter (TOR) | 99% | 34.1<br><sub>38,33,36,24,36</sub> | 13.1<br><sub>18,8,15,3,15</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>7,3,6,3,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>6,3,2,3,2</sub> |  | 2.2<br><sub>3,2,2,0,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.5 | 0.3 | 1.1 | 19.2 |
| Jakob Poeltl (TOR) | 97% | 30.0<br><sub>29,32,28,35,27</sub> | 11.6<br><sub>8,10,15,17,6</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 8.4<br><sub>9,9,10,9,7</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>5,3,3,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.3 | 0.9 | 1.5 | 22.5 |
| Collin Murray-Boyles (TOR) | 88% | 28.6<br><sub>5,-,24,25,27</sub> | 12.5<br><sub>1,-,6,19,18</sub> |  | 5.9<br><sub>2,-,10,7,5</sub> |  | 2.0<br><sub>1,-,1,1,0</sub> |  | 0.5<br><sub>0,-,0,1,0</sub> |  | 1.4 | 1.2 | 1.7 | 20.4 |
| Jamal Shead (TOR) | 99% | 24.4<br><sub>24,15,26,18,20</sub> | 8.4<br><sub>15,0,11,4,4</sub> |  | 2.0<br><sub>1,1,2,2,3</sub> |  | 5.9<br><sub>6,4,6,7,6</sub> |  | 1.0<br><sub>1,0,3,0,0</sub> |  | 0.9 | 0.2 | 1.6 | 16.2 |
| Jamison Battle (TOR) | 99% | 23.7<br><sub>33,20,13,23,21</sub> | 9.8<br><sub>19,10,13,9,2</sub> |  | 3.1<br><sub>5,5,2,3,4</sub> |  | 0.8<br><sub>0,0,0,0,1</sub> |  | 1.6<br><sub>5,2,3,1,0</sub> |  | 0.6 | 0.1 | 0.6 | 13.7 |
| Trayce Jackson-Davis (TOR) | 64% | 14.4<br><sub>17,16,5,-,11</sub> | 4.9<br><sub>3,8,0,-,7</sub> |  | 4.3<br><sub>7,2,2,-,3</sub> |  | 0.9<br><sub>1,1,0,-,1</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.7 | 0.7 | 0.6 | 10.1 |
| Alijah Martin (TOR) | 98% | 12.8<br><sub>17,16,8,7,5</sub> | 4.5<br><sub>2,0,0,5,0</sub> |  | 1.7<br><sub>2,2,2,0,0</sub> |  | 0.8<br><sub>0,1,0,0,0</sub> |  | 0.4<br><sub>0,0,0,1,0</sub> |  | 0.5 | 0.2 | 0.7 | 7.0 |
| Kyle Anderson (TOR) | 38% | 12.2<br><sub>4,-,-,-,-</sub> | 3.4<br><sub>0,-,-,-,-</sub> |  | 2.2<br><sub>0,-,-,-,-</sub> |  | 2.0<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.6 | 0.4 | 0.6 | 7.6 |
| Malachi Smith (TOR) | 58% | 9.6<br><sub>8,5,-,-,-</sub> | 3.1<br><sub>0,2,-,-,-</sub> |  | 1.4<br><sub>1,0,-,-,-</sub> |  | 1.2<br><sub>3,1,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.7 |
| Kevin McCullar Jr. (TOR) | 16% | 9.4<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.1 | 0.5 | 5.4 |
| Nate Bittle (TOR) | 3% | 8.4 | 3.6 |  | 1.5 |  | 0.7 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 5.8 |
| Jaden Bradley (TOR) | 35% | 8.4<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 5.4 |

</details>

<details><summary>if Allen Graves plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Amen Thompson (HOU) | 91% | 36.3<br><sub>26,28,36,26,39</sub> | 17.5<br><sub>22,20,18,20,22</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>6,4,10,5,6</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 4.4<br><sub>0,5,4,5,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 0.4<br><sub>0,1,0,0,2</sub> |  | 1.2 | 0.8 | 2.3 | 29.1 |
| Kevin Durant (HOU) | 99% | 35.9<br><sub>35,33,33,25,32</sub> | 22.8<br><sub>16,32,20,16,15</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>4,9,10,2,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 4.1<br><sub>4,4,2,4,0</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>0,4,1,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.8 | 0.8 | 3.1 | 32.4 |
| Jabari Smith Jr. (HOU) | 99% | 35.4<br><sub>32,28,32,27,36</sub> | 15.7<br><sub>21,13,13,17,18</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 6.6<br><sub>4,6,4,6,11</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>3,2,1,0,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>3,1,2,4,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.9 | 1.2 | 24.2 |
| Alperen Sengun (HOU) | 97% | 35.1<br><sub>36,31,32,31,36</sub> | 21.8<br><sub>28,20,23,21,27</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 8.9<br><sub>11,8,11,7,3</sub> | 9.5<br><sub>o 44% · u 56%</sub> | 6.6<br><sub>10,7,11,4,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 0.8<br><sub>1,1,3,0,1</sub> | 0.5<br><sub>o 50% · u 50%</sub> | 1.1 | 1.0 | 3.0 | 37.3 |
| Marcus Smart (HOU) | 86% | 25.0<br><sub>23,25,18,21,25</sub> | 7.8<br><sub>3,4,4,6,2</sub> |  | 2.4<br><sub>2,3,3,3,1</sub> |  | 2.9<br><sub>2,3,3,6,5</sub> |  | 1.1<br><sub>1,0,0,2,0</sub> |  | 1.1 | 0.4 | 1.6 | 13.1 |
| Tari Eason (HOU) | 99% | 24.4<br><sub>23,22,15,23,14</sub> | 9.6<br><sub>7,10,7,15,2</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 5.3<br><sub>6,4,2,4,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>1,4,0,4,2</sub> |  | 1.1<br><sub>1,2,1,3,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.7 | 1.2 | 16.4 |
| Reed Sheppard (HOU) | 96% | 22.0<br><sub>14,17,15,19,16</sub> | 9.7<br><sub>0,5,7,9,13</sub> | 11.5 · –<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>2,3,1,3,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.9<br><sub>0,5,1,6,0</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 1.7<br><sub>0,1,1,2,3</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.5 | 1.1 | 14.6 |
| Steven Adams (HOU) | 52% | 16.7<br><sub>12,16,16,-,-</sub> | 4.5<br><sub>2,4,6,-,-</sub> |  | 5.8<br><sub>2,6,7,-,-</sub> |  | 1.0<br><sub>2,0,1,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.6 | 0.9 | 11.2 |
| Bogdan Bogdanovic (HOU) | 76% | 14.1<br><sub>5,9,10,13,-</sub> | 5.1<br><sub>0,2,5,2,-</sub> |  | 1.6<br><sub>1,1,0,3,-</sub> |  | 1.3<br><sub>0,2,1,2,-</sub> |  | 0.7<br><sub>0,0,1,0,-</sub> |  | 0.3 | 0.1 | 0.7 | 7.9 |
| Clint Capela (HOU) | 52% | 12.8<br><sub>-,-,-,8,12</sub> | 3.3<br><sub>-,-,-,2,2</sub> |  | 4.2<br><sub>-,-,-,3,4</sub> |  | 0.9<br><sub>-,-,-,2,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.8 | 0.6 | 8.4 |
| Oscar Tshiebwe (HOU) | 64% | 9.5<br><sub>-,-,-,7,-</sub> | 3.4<br><sub>-,-,-,0,-</sub> |  | 3.9<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.5 | 7.8 |
| Quadir Copeland (HOU) | 2% | 8.8 | 3.7 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.2 | 0.1 | 0.4 | 6.0 |
| Bruce Thornton (HOU) | 52% | 7.9<br><sub>-,-,-,6,-</sub> | 3.5<br><sub>-,-,-,6,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,2,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.4 |
| Julian Phillips (HOU) | 3% | 7.8 | 2.4 |  | 0.9 |  | 0.3 |  | 0.2 |  | 0.4 | 0.1 | 0.3 | 3.7 |
| Jae'Sean Tate (HOU) | 52% | 7.7<br><sub>-,-,-,4,-</sub> | 2.2<br><sub>-,-,-,2,-</sub> |  | 1.6<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.3 |
| Scottie Barnes (TOR) | 98% | 36.3<br><sub>-,37,38,36,38</sub> | 24.6<br><sub>-,29,31,34,41</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 6.8<br><sub>-,5,5,1,10</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 6.4<br><sub>-,5,8,5,4</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>-,0,2,2,2</sub> |  | 1.6 | 1.3 | 3.0 | 37.8 |
| Immanuel Quickley (TOR) | 96% | 33.4<br><sub>34,33,32,38,33</sub> | 18.7<br><sub>24,18,13,24,18</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>3,3,3,10,1</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 7.0<br><sub>5,10,6,14,14</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>4,3,2,4,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.1 | 1.7 | 29.4 |
| Ja'Kobe Walter (TOR) | 99% | 32.6<br><sub>38,33,36,24,36</sub> | 12.5<br><sub>18,8,15,3,15</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>7,3,6,3,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>6,3,2,3,2</sub> |  | 2.1<br><sub>3,2,2,0,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.3 | 1.0 | 18.3 |
| Jakob Poeltl (TOR) | 97% | 27.7<br><sub>29,32,28,35,27</sub> | 10.7<br><sub>8,10,15,17,6</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 7.7<br><sub>9,9,10,9,7</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>5,3,3,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.2 | 0.9 | 1.5 | 20.8 |
| Collin Murray-Boyles (TOR) | 88% | 26.1<br><sub>5,-,24,25,27</sub> | 11.4<br><sub>1,-,6,19,18</sub> |  | 5.4<br><sub>2,-,10,7,5</sub> |  | 1.9<br><sub>1,-,1,1,0</sub> |  | 0.4<br><sub>0,-,0,1,0</sub> |  | 1.3 | 1.1 | 1.6 | 18.7 |
| Allen Graves (TOR) | 100% | 24.6<br><sub>31,33,31,33,23</sub> | 7.8<br><sub>9,20,7,9,7</sub> | 7.5 · – | 4.2<br><sub>4,10,2,9,3</sub> | 4.5 | 1.1<br><sub>0,1,0,1,1</sub> |  | 1.0<br><sub>1,2,2,3,1</sub> | 1.5 | 0.9 | 0.4 | 0.7 | 13.0 |
| Jamal Shead (TOR) | 99% | 22.2<br><sub>24,15,26,18,20</sub> | 7.8<br><sub>15,0,11,4,4</sub> |  | 1.7<br><sub>1,1,2,2,3</sub> |  | 5.5<br><sub>6,4,6,7,6</sub> |  | 0.9<br><sub>1,0,3,0,0</sub> |  | 0.9 | 0.2 | 1.6 | 14.9 |
| Jamison Battle (TOR) | 99% | 20.9<br><sub>33,20,13,23,21</sub> | 8.9<br><sub>19,10,13,9,2</sub> |  | 2.7<br><sub>5,5,2,3,4</sub> |  | 0.7<br><sub>0,0,0,0,1</sub> |  | 1.4<br><sub>5,2,3,1,0</sub> |  | 0.5 | 0.1 | 0.6 | 12.4 |
| Trayce Jackson-Davis (TOR) | 64% | 11.5<br><sub>17,16,5,-,11</sub> | 4.1<br><sub>3,8,0,-,7</sub> |  | 3.4<br><sub>7,2,2,-,3</sub> |  | 0.8<br><sub>1,1,0,-,1</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.6 | 0.5 | 0.5 | 8.3 |
| Alijah Martin (TOR) | 98% | 9.8<br><sub>17,16,8,7,5</sub> | 3.5<br><sub>2,0,0,5,0</sub> |  | 1.3<br><sub>2,2,2,0,0</sub> |  | 0.6<br><sub>0,1,0,0,0</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.4 | 0.1 | 0.6 | 5.4 |
| Nate Bittle (TOR) | 3% | 8.5 | 3.5 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.2 | 0.2 | 0.4 | 5.8 |
| Kyle Anderson (TOR) | 38% | 8.2<br><sub>4,-,-,-,-</sub> | 2.4<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.4 | 5.3 |
| Malachi Smith (TOR) | 58% | 7.7<br><sub>8,5,-,-,-</sub> | 2.7<br><sub>0,2,-,-,-</sub> |  | 1.1<br><sub>1,0,-,-,-</sub> |  | 1.0<br><sub>3,1,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.8 |
| Kevin McCullar Jr. (TOR) | 16% | 7.2<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.3 |
| Jaden Bradley (TOR) | 35% | 6.7<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.5 |

</details>


### LAC @ PHX
Out: Mark Williams (PHX), Bradley Beal (LAC)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.4–114.8 | LAC 35% | 2.86 / 1.54 | PHX -5.5 | 224.5 | PHX -6.5 covers 47%; o222.5 53% |
| Expected (weighted by chance each plays) | 109.5–114.8 | LAC 35% | 2.87 / 1.53 | PHX -5.5 | 223.5 | PHX -6.5 covers 47%; o222.5 53% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Yanic Konan Niederhauser (LAC) | Questionable | 55% | 9.0 | 2.9 | 2.3 | 0.5 | 0.0 | 0.3 | 0.4 | 0.6 | 5.7 | small |

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland | 99% | 32.9<br><sub>32,34,29,32,34</sub> | 20.6<br><sub>16,26,12,19,10</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>1,1,3,3,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 6.6<br><sub>2,8,4,9,8</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>2,4,2,3,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.2 | 3.3 | 29.8 |
| Rui Hachimura | 99% | 31.0<br><sub>29,29,37,38,33</sub> | 13.8<br><sub>19,19,14,14,19</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>8,3,12,7,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>1,3,5,4,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>4,2,1,4,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.3 | 1.2 | 20.8 |
| Brandon Ingram | 98% | 30.2<br><sub>-,27,26,32,30</sub> | 17.0<br><sub>-,16,18,15,8</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>-,7,5,5,7</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 3.4<br><sub>-,4,4,3,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>-,0,2,0,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.5 | 2.5 | 25.6 |
| Derrick Jones Jr. | 99% | 26.0<br><sub>26,23,23,29,26</sub> | 9.0<br><sub>4,7,4,12,16</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>7,4,2,3,7</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>1,3,1,0,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.0<br><sub>1,1,0,1,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.9 | 0.7 | 1.0 | 14.2 |
| Brook Lopez | 99% | 24.9<br><sub>25,21,18,28,28</sub> | 12.6<br><sub>21,3,6,17,14</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>6,4,3,6,6</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>0,1,1,1,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>1,1,1,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 1.0 | 1.2 | 19.2 |
| Max Strus | 98% | 23.4<br><sub>29,26,21,23,25</sub> | 8.4<br><sub>5,8,0,9,12</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 3.8<br><sub>6,0,6,6,3</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>3,2,0,3,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>1,1,0,3,4</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.1 | 1.1 | 14.6 |
| Kris Dunn | 99% | 21.8<br><sub>19,23,22,22,21</sub> | 6.1<br><sub>3,9,12,2,9</sub> | 4.5 · –<br><sub>o 55% · u 45%</sub> | 3.3<br><sub>4,5,6,7,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 3.1<br><sub>5,4,4,4,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 0.6<br><sub>1,0,0,0,1</sub> |  | 1.5 | 0.3 | 1.1 | 12.5 |
| Keaton Wagler | 99% | 18.6<br><sub>19,17,21,14,19</sub> | 8.2<br><sub>7,2,12,5,4</sub> |  | 2.7<br><sub>7,1,2,4,2</sub> |  | 2.2<br><sub>3,2,0,0,4</sub> |  | 1.0<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.1 | 1.6 | 13.2 |
| Isaiah Jackson | 99% | 14.3<br><sub>4,18,7,10,17</sub> | 6.2<br><sub>0,6,4,9,11</sub> |  | 4.2<br><sub>0,6,1,5,4</sub> |  | 1.1<br><sub>0,2,0,1,2</sub> |  | 0.1<br><sub>0,0,0,0,1</sub> |  | 0.7 | 0.8 | 0.9 | 11.4 |
| Kobe Sanders | 99% | 11.6<br><sub>19,12,5,3,6</sub> | 4.1<br><sub>9,6,0,0,0</sub> |  | 1.4<br><sub>3,0,0,0,2</sub> |  | 1.0<br><sub>1,0,0,0,0</sub> |  | 0.5<br><sub>3,2,0,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 6.5 |
| Gradey Dick | 58% | 9.5<br><sub>16,-,5,-,-</sub> | 3.9<br><sub>6,-,2,-,-</sub> |  | 1.5<br><sub>5,-,2,-,-</sub> |  | 0.5<br><sub>2,-,0,-,-</sub> |  | 0.3<br><sub>0,-,0,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 6.0 |
| Baba Miller | 63% | 7.8<br><sub>3,1,5,-,-</sub> | 3.9<br><sub>1,0,9,-,-</sub> |  | 1.3<br><sub>0,0,1,-,-</sub> |  | 0.9<br><sub>1,0,1,-,-</sub> |  | 0.2<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.1 |
| Jalen Pickett | 48% | 6.3<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |
| Blake Wesley | 52% | 6.1<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.0 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 35.6<br><sub>38,42,36,38,35</sub> | 26.5<br><sub>23,22,25,31,23</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>2,5,0,5,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 6.1<br><sub>3,8,5,5,2</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>1,2,2,5,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.9 | 0.2 | 3.2 | 36.1 |
| Dillon Brooks | 99% | 29.0<br><sub>25,34,31,28,28</sub> | 15.7<br><sub>18,16,12,12,13</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>3,5,6,3,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>3,7,4,3,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>2,2,0,0,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.1 | 1.3 | 21.8 |
| Miles Bridges | 99% | 28.5<br><sub>25,35,25,30,31</sub> | 13.4<br><sub>18,14,2,13,14</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 6.5<br><sub>9,11,8,5,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>4,5,4,0,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>1,2,0,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.4 | 1.1 | 22.9 |
| Jalen Green | 99% | 26.8<br><sub>25,37,35,19,24</sub> | 14.9<br><sub>14,25,16,5,15</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>4,3,4,1,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>3,0,5,0,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>1,3,0,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.3 | 2.1 | 21.6 |
| Oso Ighodaro | 99% | 25.2<br><sub>27,30,20,33,27</sub> | 7.1<br><sub>3,7,13,5,10</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>7,4,2,5,6</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>3,1,2,7,5</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.7 | 1.3 | 16.3 |
| Collin Gillespie | 99% | 25.2<br><sub>27,30,22,30,28</sub> | 10.7<br><sub>16,18,5,14,10</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>4,3,4,9,6</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>5,3,2,3,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>3,3,0,2,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.1 | 1.3 | 18.1 |
| Jordan Goodwin | 99% | 20.0<br><sub>28,18,17,25,22</sub> | 8.0<br><sub>5,6,11,8,13</sub> | 8.5 · –<br><sub>o 45% · u 55%</sub> | 4.2<br><sub>9,2,5,4,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>4,2,0,5,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.2<br><sub>1,2,2,2,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.2 | 0.7 | 14.6 |
| Khaman Maluach | 99% | 17.4<br><sub>18,16,25,15,21</sub> | 7.1<br><sub>9,8,12,6,7</sub> |  | 5.5<br><sub>6,6,6,4,7</sub> |  | 0.6<br><sub>1,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.9 | 1.0 | 13.3 |
| Luke Kennard | 99% | 15.0<br><sub>15,14,19,11,14</sub> | 5.8<br><sub>5,4,8,6,0</sub> |  | 1.6<br><sub>0,1,1,2,0</sub> |  | 1.5<br><sub>0,2,2,1,1</sub> |  | 0.8<br><sub>1,0,1,2,0</sub> |  | 0.4 | 0.1 | 0.6 | 8.9 |
| Ryan Dunn | 99% | 12.8<br><sub>9,9,10,12,11</sub> | 3.7<br><sub>0,3,0,9,0</sub> |  | 3.1<br><sub>5,2,2,5,2</sub> |  | 0.9<br><sub>0,0,1,2,2</sub> |  | 0.3<br><sub>0,1,0,2,0</sub> |  | 0.5 | 0.3 | 0.5 | 7.8 |
| Pat Spencer | 38% | 7.0<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.7 |
| Rasheer Fleming | 30% | 6.7<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.1 |
| Jamaree Bouyea | 30% | 6.4<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.5 |
| Drew Timme | 3% | 6.2 | 2.6 |  | 1.1 |  | 0.7 |  | 0.1 |  | 0.2 | 0.1 | 0.4 | 4.4 |
| Duop Reath | 38% | 6.1<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.2 |
| Koa Peat | 48% | 6.0<br><sub>3,-,-,-,-</sub> | 3.0<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 4.6 |

</details>


### MIN @ POR
Out: Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR), LaMelo Ball (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rudy Gobert PA over 10.5 (11+) | MIN @ POR | draftkings | 2.00 | 1.88 | 1.54 | 64.7% | 50.0% | 53.2% | +6.4% | +29.5% | 1.6% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 113.0–112.1 | MIN 52% | 1.91 / 2.10 | POR +1.5 | 224.5 | POR -2.5 covers 41%; o216.5 68% |
| Expected (weighted by chance each plays) | 112.9–113.3 | MIN 50% | 2.02 / 1.98 | POR +0.5 | 225.5 | POR -2.5 covers 44%; o216.5 69% |
| if Deni Avdija plays | 113.0–114.0 | MIN 48% | 2.10 / 1.91 | POR -1.5 | 226.5 | POR -2.5 covers 46%; o216.5 71% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Robert Williams III (POR) | Questionable | 55% | 19.5 | 7.2 | 7.0 | 1.4 | 0.1 | 0.7 | 1.5 | 1.0 | 15.6 | small |
| Deni Avdija (POR) | Questionable | 55% | 33.7 | 24.2 | 6.9 | 5.7 | 1.9 | 0.9 | 0.6 | 3.7 | 36.8 | full tables below |
| Chris Youngblood (POR) | Questionable | 55% | 15.3 | 6.3 | 2.0 | 1.1 | 0.9 | 0.5 | 0.2 | 0.8 | 9.4 | small |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 36.2<br><sub>34,30,35,37,38</sub> | 21.2<br><sub>19,23,16,27,34</sub> | 19.5 · –<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>2,3,3,4,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 4.4<br><sub>2,5,4,8,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>1,4,4,4,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.5 | 0.4 | 2.8 | 30.2 |
| Jaden McDaniels | 99% | 35.3<br><sub>36,34,37,29,29</sub> | 18.5<br><sub>25,34,32,13,6</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>5,10,10,8,3</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>4,6,5,2,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>1,4,4,1,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.5 | 1.0 | 2.2 | 27.8 |
| Jonathan Kuminga | 91% | 33.6<br><sub>37,26,32,40,32</sub> | 16.1<br><sub>16,15,7,19,14</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 5.7<br><sub>4,5,5,6,5</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>2,4,1,1,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>2,1,0,1,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.7 | 2.1 | 24.3 |
| Rudy Gobert | 99% | 31.7<br><sub>32,27,32,35,26</sub> | 10.9<br><sub>7,7,9,13,15</sub> | 8.5 · –<br><sub>o 55% · u 45%</sub> | 10.4<br><sub>11,6,7,5,11</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,3,0,6,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.3 | 1.5 | 23.6 |
| Terrence Shannon Jr. | 99% | 29.4<br><sub>26,24,20,30,30</sub> | 15.2<br><sub>15,17,8,14,12</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>5,1,2,6,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>2,5,3,4,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>3,2,0,0,1</sub> |  | 0.9 | 0.1 | 1.8 | 22.1 |
| Bones Hyland | 99% | 23.6<br><sub>16,16,17,28,24</sub> | 13.5<br><sub>7,14,9,16,15</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>0,2,1,4,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 3.9<br><sub>4,6,2,4,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>1,4,1,4,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.4 | 1.8 | 19.8 |
| Trey Lyles | 99% | 22.0<br><sub>12,24,23,23,21</sub> | 7.1<br><sub>3,9,9,5,9</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>3,3,10,3,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>1,2,1,2,2</sub> |  | 0.9<br><sub>1,0,3,1,1</sub> |  | 0.6 | 0.3 | 0.7 | 13.1 |
| Joan Beringer | 98% | 18.0<br><sub>16,19,16,13,22</sub> | 5.5<br><sub>0,0,4,2,4</sub> |  | 5.8<br><sub>4,4,5,4,6</sub> |  | 0.6<br><sub>0,0,1,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.6 | 0.7 | 11.9 |
| Zyon Pullin | 63% | 15.0<br><sub>-,2,-,5,19</sub> | 5.4<br><sub>-,4,-,0,7</sub> |  | 2.2<br><sub>-,2,-,0,4</sub> |  | 1.9<br><sub>-,1,-,0,3</sub> |  | 0.2<br><sub>-,0,-,0,0</sub> |  | 0.6 | 0.1 | 0.8 | 9.5 |
| Cody Williams | 38% | 7.3<br><sub>-,2,-,-,-</sub> | 0.1<br><sub>-,0,-,-,-</sub> |  | 1.0<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 1.5 |
| Rocco Zikarsky | 35% | 7.3<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.6 | 0.4 | 5.2 |
| Isaiah Evans | 38% | 6.4<br><sub>-,2,-,-,-</sub> | 2.8<br><sub>-,2,-,-,-</sub> |  | 1.2<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.4 |
| Johni Broome | 36% | 5.9<br><sub>-,2,-,-,-</sub> | 2.2<br><sub>-,0,-,-,-</sub> |  | 1.5<br><sub>-,1,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.1 |

</details>

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jrue Holiday | 99% | 34.9<br><sub>31,28,32,34,34</sub> | 20.6<br><sub>13,18,11,12,20</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>9,2,6,4,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 6.3<br><sub>7,5,7,6,0</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>1,4,3,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.3 | 3.1 | 32.1 |
| Sidy Cissoko | 99% | 34.3<br><sub>23,24,30,30,36</sub> | 12.1<br><sub>11,5,16,4,18</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>2,4,4,3,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.6<br><sub>1,0,2,2,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>3,1,4,0,2</sub> | 1.5<br><sub>o 44% · u 55%</sub> | 1.2 | 0.7 | 1.6 | 19.5 |
| Scoot Henderson | 99% | 33.9<br><sub>23,26,23,31,34</sub> | 19.8<br><sub>3,17,10,18,20</sub> | 12.5 · –<br><sub>o 55% · u 45%</sub> | 4.0<br><sub>1,3,5,6,5</sub> |  | 4.0<br><sub>1,3,1,7,4</sub> |  | 2.2<br><sub>0,3,1,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.3 | 3.1 | 27.8 |
| Toumani Camara | 99% | 33.9<br><sub>35,29,31,31,33</sub> | 14.1<br><sub>6,5,8,20,6</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 5.2<br><sub>5,5,4,8,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>0,3,2,2,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>1,1,1,4,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.6 | 1.8 | 21.4 |
| Donovan Clingan | 99% | 32.1<br><sub>31,29,21,31,36</sub> | 15.1<br><sub>22,15,5,10,11</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 13.2<br><sub>13,18,8,12,13</sub> | 12.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>4,5,2,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>3,1,0,1,2</sub> |  | 0.8 | 2.5 | 1.9 | 31.3 |
| Ja Morant | 52% | 31.1<br><sub>-,-,-,-,28</sub> | 24.1<br><sub>-,-,-,-,24</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 7.7<br><sub>-,-,-,-,10</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.4 | 4.0 | 35.8 |
| Jayson Kent | 67% | 17.9<br><sub>3,14,6,15,-</sub> | 6.6<br><sub>0,9,0,3,-</sub> |  | 2.5<br><sub>1,2,3,2,-</sub> |  | 0.7<br><sub>0,1,0,0,-</sub> |  | 0.9<br><sub>0,3,0,1,-</sub> |  | 0.7 | 0.2 | 0.7 | 9.9 |
| Micah Potter | 63% | 17.2<br><sub>-,3,-,13,17</sub> | 7.4<br><sub>-,0,-,11,6</sub> |  | 4.7<br><sub>-,0,-,4,5</sub> |  | 1.0<br><sub>-,0,-,0,2</sub> |  | 0.9<br><sub>-,0,-,2,2</sub> |  | 0.4 | 0.4 | 0.8 | 13.0 |
| Branden Carlson | 84% | 15.4<br><sub>9,6,-,1,8</sub> | 4.6<br><sub>2,0,-,0,0</sub> |  | 3.6<br><sub>1,3,-,0,2</sub> |  | 0.7<br><sub>0,0,-,0,1</sub> |  | 0.4<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.7 | 0.8 | 9.0 |
| John Tonje | 52% | 11.9<br><sub>-,3,-,1,-</sub> | 4.5<br><sub>-,2,-,0,-</sub> |  | 2.4<br><sub>-,0,-,0,-</sub> |  | 1.3<br><sub>-,1,-,0,-</sub> |  | 0.5<br><sub>-,0,-,0,-</sub> |  | 0.5 | 0.2 | 0.5 | 8.1 |

</details>

<details><summary>if Deni Avdija plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu (MIN) | 99% | 36.2<br><sub>34,30,35,37,38</sub> | 21.2<br><sub>19,23,16,27,34</sub> | 19.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>2,3,3,4,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 4.4<br><sub>2,5,4,8,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>1,4,4,4,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.5 | 0.4 | 2.8 | 30.2 |
| Jaden McDaniels (MIN) | 99% | 35.3<br><sub>36,34,37,29,29</sub> | 18.6<br><sub>25,34,32,13,6</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>5,10,10,8,3</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>4,6,5,2,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>1,4,4,1,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.5 | 1.0 | 2.2 | 27.8 |
| Jonathan Kuminga (MIN) | 91% | 33.6<br><sub>37,26,32,40,32</sub> | 16.1<br><sub>16,15,7,19,14</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 5.7<br><sub>4,5,5,6,5</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>2,4,1,1,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>2,1,0,1,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.7 | 2.1 | 24.3 |
| Rudy Gobert (MIN) | 99% | 31.7<br><sub>32,27,32,35,26</sub> | 10.9<br><sub>7,7,9,13,15</sub> | 8.5 · –<br><sub>o 55% · u 45%</sub> | 10.5<br><sub>11,6,7,5,11</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,3,0,6,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.3 | 1.5 | 23.6 |
| Terrence Shannon Jr. (MIN) | 99% | 29.5<br><sub>26,24,20,30,30</sub> | 15.2<br><sub>15,17,8,14,12</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>5,1,2,6,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>2,5,3,4,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>3,2,0,0,1</sub> |  | 0.9 | 0.1 | 1.8 | 22.1 |
| Bones Hyland (MIN) | 99% | 23.6<br><sub>16,16,17,28,24</sub> | 13.5<br><sub>7,14,9,16,15</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>0,2,1,4,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 3.9<br><sub>4,6,2,4,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>1,4,1,4,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.4 | 1.8 | 19.8 |
| Trey Lyles (MIN) | 99% | 22.0<br><sub>12,24,23,23,21</sub> | 7.1<br><sub>3,9,9,5,9</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>3,3,10,3,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>1,2,1,2,2</sub> |  | 0.9<br><sub>1,0,3,1,1</sub> |  | 0.6 | 0.3 | 0.7 | 13.0 |
| Joan Beringer (MIN) | 98% | 18.0<br><sub>16,19,16,13,22</sub> | 5.5<br><sub>0,0,4,2,4</sub> |  | 5.7<br><sub>4,4,5,4,6</sub> |  | 0.6<br><sub>0,0,1,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.6 | 0.7 | 11.8 |
| Zyon Pullin (MIN) | 63% | 14.9<br><sub>-,2,-,5,19</sub> | 5.4<br><sub>-,4,-,0,7</sub> |  | 2.1<br><sub>-,2,-,0,4</sub> |  | 1.9<br><sub>-,1,-,0,3</sub> |  | 0.2<br><sub>-,0,-,0,0</sub> |  | 0.6 | 0.1 | 0.8 | 9.4 |
| Cody Williams (MIN) | 38% | 7.5<br><sub>-,2,-,-,-</sub> | 0.1<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 1.5 |
| Rocco Zikarsky (MIN) | 35% | 7.3<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.6 | 0.4 | 5.1 |
| Isaiah Evans (MIN) | 38% | 6.4<br><sub>-,2,-,-,-</sub> | 2.7<br><sub>-,2,-,-,-</sub> |  | 1.2<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.3 |
| Johni Broome (MIN) | 36% | 5.9<br><sub>-,2,-,-,-</sub> | 2.2<br><sub>-,0,-,-,-</sub> |  | 1.5<br><sub>-,1,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.1 |
| Jrue Holiday (POR) | 99% | 34.0<br><sub>31,28,32,34,34</sub> | 17.4<br><sub>13,18,11,12,20</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>9,2,6,4,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.3<br><sub>7,5,7,6,0</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>1,4,3,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.3 | 0.3 | 2.6 | 27.5 |
| Deni Avdija (POR) | 100% | 33.7<br><sub>36,30,36,37,15</sub> | 24.2<br><sub>20,31,33,26,7</sub> | 23.5 · – | 6.9<br><sub>9,3,12,7,7</sub> | 6.5 | 5.7<br><sub>5,7,7,7,0</sub> | 5.5 | 1.9<br><sub>2,5,5,0,0</sub> | 1.5 | 0.9 | 0.6 | 3.7 | 36.8 |
| Toumani Camara (POR) | 99% | 33.6<br><sub>35,29,31,31,33</sub> | 12.0<br><sub>6,5,8,20,6</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 4.9<br><sub>5,5,4,8,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>0,3,2,2,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>1,1,1,4,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.6 | 1.4 | 18.7 |
| Sidy Cissoko (POR) | 99% | 33.1<br><sub>23,24,30,30,36</sub> | 10.1<br><sub>11,5,16,4,18</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>2,4,4,3,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>1,0,2,2,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>3,1,4,0,2</sub> | 1.5<br><sub>o 44% · u 55%</sub> | 1.1 | 0.6 | 1.3 | 16.5 |
| Donovan Clingan (POR) | 99% | 32.5<br><sub>31,29,21,31,36</sub> | 13.3<br><sub>22,15,5,10,11</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 12.8<br><sub>13,18,8,12,13</sub> | 12.5<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>4,5,2,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>3,1,0,1,2</sub> |  | 0.7 | 2.7 | 1.6 | 28.9 |
| Scoot Henderson (POR) | 99% | 32.1<br><sub>23,26,23,31,34</sub> | 16.6<br><sub>3,17,10,18,20</sub> | 12.5 · –<br><sub>o 55% · u 45%</sub> | 3.6<br><sub>1,3,5,6,5</sub> |  | 3.2<br><sub>1,3,1,7,4</sub> |  | 1.9<br><sub>0,3,1,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.3 | 2.5 | 23.4 |
| Ja Morant (POR) | 52% | 29.9<br><sub>-,-,-,-,28</sub> | 20.6<br><sub>-,-,-,-,24</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 6.7<br><sub>-,-,-,-,10</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.3 | 3.6 | 31.0 |
| Micah Potter (POR) | 63% | 14.8<br><sub>-,3,-,13,17</sub> | 6.0<br><sub>-,0,-,11,6</sub> |  | 3.9<br><sub>-,0,-,4,5</sub> |  | 0.8<br><sub>-,0,-,0,2</sub> |  | 0.7<br><sub>-,0,-,2,2</sub> |  | 0.3 | 0.3 | 0.7 | 10.7 |
| Jayson Kent (POR) | 67% | 13.6<br><sub>3,14,6,15,-</sub> | 4.4<br><sub>0,9,0,3,-</sub> |  | 1.9<br><sub>1,2,3,2,-</sub> |  | 0.5<br><sub>0,1,0,0,-</sub> |  | 0.6<br><sub>0,3,0,1,-</sub> |  | 0.5 | 0.1 | 0.5 | 6.8 |
| Branden Carlson (POR) | 84% | 10.9<br><sub>9,6,-,1,8</sub> | 2.9<br><sub>2,0,-,0,0</sub> |  | 2.5<br><sub>1,3,-,0,2</sub> |  | 0.5<br><sub>0,0,-,0,1</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.5 | 0.6 | 5.9 |
| John Tonje (POR) | 52% | 7.7<br><sub>-,3,-,1,-</sub> | 3.0<br><sub>-,2,-,0,-</sub> |  | 1.6<br><sub>-,0,-,0,-</sub> |  | 0.8<br><sub>-,1,-,0,-</sub> |  | 0.3<br><sub>-,0,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.4 |

</details>


### UTA @ GSW
Out: Jimmy Butler III (GSW), Stephen Curry (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW), Jaren Jackson Jr. (UTA), Lauri Markkanen (UTA), Svi Mykhailiuk (UTA)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.6–113.8 | UTA 41% | 2.42 / 1.70 | GSW -3.5 | 224.5 | GSW -4.5 covers 47%; o215.5 68% |
| Expected (weighted by chance each plays) | 109.7–115.4 | UTA 34% | 2.91 / 1.52 | GSW -5.5 | 224.5 | GSW -4.5 covers 54%; o215.5 70% |
| if Gui Santos plays | 110.4–114.6 | UTA 38% | 2.62 / 1.62 | GSW -4.5 | 224.5 | GSW -4.5 covers 50%; o215.5 69% |
| if Brandin Podziemski plays | 109.8–115.3 | UTA 35% | 2.87 / 1.53 | GSW -5.5 | 224.5 | GSW -4.5 covers 53%; o215.5 69% |
| if De'Anthony Melton plays | 110.3–114.7 | UTA 38% | 2.64 / 1.61 | GSW -4.5 | 224.5 | GSW -4.5 covers 50%; o215.5 69% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Gui Santos (GSW) | Questionable | 55% | 21.4 | 10.3 | 4.4 | 2.5 | 1.0 | 0.9 | 0.3 | 1.2 | 17.2 | full tables below |
| Brandin Podziemski (GSW) | Questionable | 55% | 34.1 | 20.1 | 5.2 | 4.5 | 2.6 | 1.2 | 0.3 | 1.9 | 29.9 | full tables below |
| De'Anthony Melton (GSW) | Questionable | 55% | 29.1 | 15.4 | 4.5 | 4.6 | 2.5 | 1.8 | 0.5 | 2.2 | 24.5 | full tables below |

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 36.1<br><sub>36,26,33,38,39</sub> | 23.1<br><sub>14,15,14,25,32</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>3,5,4,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 6.9<br><sub>6,7,2,4,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>0,2,2,5,7</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.2 | 3.6 | 34.1 |
| Ace Bailey | 99% | 32.5<br><sub>24,33,33,24,34</sub> | 15.6<br><sub>7,16,18,8,18</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>7,5,5,3,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>1,2,1,1,3</sub> |  | 2.0<br><sub>0,3,1,1,4</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.8 | 2.1 | 23.5 |
| Darryn Peterson | 99% | 32.5<br><sub>32,25,29,34,33</sub> | 17.4<br><sub>20,6,13,20,19</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>10,3,6,5,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>8,5,5,3,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>0,0,0,1,2</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.5 | 2.5 | 26.6 |
| Josh Green | 98% | 24.4<br><sub>29,23,19,24,29</sub> | 6.0<br><sub>8,0,8,0,6</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>4,1,2,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>0,0,1,1,2</sub> |  | 0.8<br><sub>2,0,2,0,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.9 | 0.2 | 0.9 | 9.8 |
| Jusuf Nurkic | 88% | 22.9<br><sub>-,-,-,18,21</sub> | 10.1<br><sub>-,-,-,5,10</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 9.2<br><sub>-,-,-,6,13</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>-,-,-,11,13</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 0.7<br><sub>-,-,-,1,2</sub> |  | 1.0 | 0.6 | 2.0 | 24.2 |
| Brice Sensabaugh | 99% | 22.0<br><sub>26,17,17,20,26</sub> | 13.1<br><sub>18,10,6,12,12</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>3,3,4,4,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>1,2,1,3,3</sub> |  | 1.9<br><sub>5,2,0,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.2 | 1.8 | 18.6 |
| Jaxson Hayes | 91% | 21.0<br><sub>28,12,-,22,20</sub> | 8.1<br><sub>18,8,-,12,1</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 5.5<br><sub>14,3,-,5,6</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>0,1,-,1,2</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.7 | 0.8 | 1.1 | 14.8 |
| Mo Bamba | 96% | 18.2<br><sub>20,23,29,-,4</sub> | 6.0<br><sub>2,6,6,-,2</sub> |  | 6.2<br><sub>2,10,7,-,2</sub> |  | 0.9<br><sub>0,1,2,-,0</sub> |  | 0.3<br><sub>0,0,0,-,0</sub> |  | 0.4 | 1.2 | 0.8 | 13.1 |
| Josh Okogie | 98% | 17.0<br><sub>17,14,9,12,20</sub> | 4.8<br><sub>3,1,0,1,8</sub> |  | 2.5<br><sub>2,4,0,0,2</sub> |  | 0.9<br><sub>2,0,0,0,0</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.9 | 0.2 | 0.7 | 8.3 |
| Isaiah Collier | 52% | 16.1<br><sub>-,13,18,-,-</sub> | 7.2<br><sub>-,10,4,-,-</sub> |  | 2.3<br><sub>-,2,2,-,-</sub> |  | 4.3<br><sub>-,7,1,-,-</sub> |  | 0.3<br><sub>-,1,0,-,-</sub> |  | 0.7 | 0.2 | 1.4 | 13.8 |
| Kyle Filipowski | 72% | 15.1<br><sub>-,9,24,21,14</sub> | 8.0<br><sub>-,2,21,6,4</sub> |  | 4.8<br><sub>-,4,12,6,7</sub> |  | 2.0<br><sub>-,3,4,5,2</sub> |  | 0.5<br><sub>-,0,1,0,0</sub> |  | 0.6 | 0.3 | 1.2 | 14.8 |
| Cam Thomas | 3% | 14.4 | 8.5 |  | 1.3 |  | 1.8 |  | 0.7 |  | 0.5 | 0.1 | 1.2 | 11.6 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Yaxel Lendeborg | 99% | 34.6<br><sub>33,34,31,30,38</sub> | 24.2<br><sub>11,12,15,18,26</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 8.1<br><sub>8,8,8,7,8</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>7,3,2,2,6</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>1,1,0,1,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.8 | 3.4 | 37.0 |
| Draymond Green | 98% | 28.0<br><sub>-,27,26,27,26</sub> | 7.1<br><sub>-,9,6,3,6</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 5.7<br><sub>-,6,4,5,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 6.2<br><sub>-,3,11,2,2</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 0.9<br><sub>-,3,2,0,2</sub> |  | 1.0 | 0.7 | 2.5 | 19.0 |
| Will Richard | 99% | 26.6<br><sub>27,17,17,22,9</sub> | 9.7<br><sub>15,3,3,2,3</sub> |  | 3.4<br><sub>5,2,2,2,2</sub> |  | 2.0<br><sub>0,2,1,2,1</sub> |  | 1.2<br><sub>1,1,1,0,1</sub> |  | 1.4 | 0.2 | 1.1 | 15.1 |
| Charles Bassey | 98% | 25.4<br><sub>25,26,22,23,23</sub> | 14.1<br><sub>16,13,10,12,17</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 10.1<br><sub>13,9,7,5,12</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>1,3,1,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.6 | 1.6 | 25.6 |
| Brandon Williams | 91% | 24.9<br><sub>-,-,13,13,14</sub> | 17.4<br><sub>-,-,14,6,9</sub> |  | 3.2<br><sub>-,-,2,2,3</sub> |  | 4.6<br><sub>-,-,3,2,5</sub> |  | 0.8<br><sub>-,-,0,1,1</sub> |  | 1.1 | 0.5 | 2.0 | 25.2 |
| Georges Niang | 98% | 24.2<br><sub>15,8,19,14,20</sub> | 12.0<br><sub>5,0,11,0,9</sub> |  | 3.6<br><sub>2,1,3,0,4</sub> |  | 1.9<br><sub>0,0,2,0,2</sub> |  | 2.0<br><sub>1,0,3,0,3</sub> |  | 0.6 | 0.2 | 1.1 | 17.5 |
| Gary Payton II | 93% | 23.4<br><sub>24,13,17,17,12</sub> | 11.2<br><sub>2,8,9,7,2</sub> |  | 4.1<br><sub>1,1,3,3,1</sub> |  | 2.1<br><sub>1,0,1,2,1</sub> |  | 0.8<br><sub>0,0,1,1,0</sub> |  | 1.5 | 0.3 | 1.0 | 17.5 |
| Al Horford | 99% | 22.6<br><sub>17,18,13,20,16</sub> | 8.1<br><sub>3,7,2,6,2</sub> |  | 5.2<br><sub>2,3,2,9,7</sub> |  | 2.9<br><sub>2,2,2,4,1</sub> |  | 1.3<br><sub>0,1,0,2,0</sub> |  | 0.6 | 1.1 | 0.8 | 16.1 |
| LJ Cryer | 63% | 20.4<br><sub>12,11,-,2,-</sub> | 10.5<br><sub>9,3,-,2,-</sub> |  | 1.7<br><sub>0,0,-,0,-</sub> |  | 2.4<br><sub>1,2,-,0,-</sub> |  | 1.9<br><sub>1,1,-,0,-</sub> |  | 0.5 | 0.1 | 1.0 | 14.6 |
| Graham Ike | 72% | 14.2<br><sub>4,-,-,-,-</sub> | 6.1<br><sub>5,-,-,-,-</sub> |  | 3.5<br><sub>0,-,-,-,-</sub> |  | 1.5<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.5 | 0.7 | 0.7 | 11.1 |
| Malevy Leons | 52% | 13.8<br><sub>4,-,-,2,-</sub> | 4.0<br><sub>0,-,-,0,-</sub> |  | 2.8<br><sub>2,-,-,0,-</sub> |  | 0.8<br><sub>1,-,-,0,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.6 | 0.5 | 0.6 | 7.6 |

</details>

<details><summary>if De'Anthony Melton plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Yaxel Lendeborg (GSW) | 99% | 34.1<br><sub>33,34,31,30,38</sub> | 22.9<br><sub>11,12,15,18,26</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 7.7<br><sub>8,8,8,7,8</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>7,3,2,2,6</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>1,1,0,1,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.8 | 3.2 | 34.8 |
| De'Anthony Melton (GSW) | 100% | 29.1<br><sub>25,27,27,27,30</sub> | 15.4<br><sub>9,2,24,17,3</sub> | 11.5 · – | 4.5<br><sub>1,3,4,7,6</sub> | 3.5 | 4.6<br><sub>5,7,7,3,9</sub> | 3.5 | 2.5<br><sub>1,0,8,5,1</sub> | 2.5 | 1.8 | 0.5 | 2.2 | 24.5 |
| Draymond Green (GSW) | 98% | 27.9<br><sub>-,27,26,27,26</sub> | 6.5<br><sub>-,9,6,3,6</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 5.5<br><sub>-,6,4,5,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 6.0<br><sub>-,3,11,2,2</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 0.8<br><sub>-,3,2,0,2</sub> |  | 1.1 | 0.7 | 2.3 | 18.0 |
| Charles Bassey (GSW) | 98% | 23.9<br><sub>25,26,22,23,23</sub> | 12.4<br><sub>16,13,10,12,17</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 9.4<br><sub>13,9,7,5,12</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>1,3,1,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.5 | 1.4 | 23.1 |
| Will Richard (GSW) | 99% | 22.9<br><sub>27,17,17,22,9</sub> | 8.0<br><sub>15,3,3,2,3</sub> |  | 2.9<br><sub>5,2,2,2,2</sub> |  | 1.5<br><sub>0,2,1,2,1</sub> |  | 1.0<br><sub>1,1,1,0,1</sub> |  | 1.2 | 0.2 | 0.9 | 12.4 |
| Georges Niang (GSW) | 98% | 21.3<br><sub>15,8,19,14,20</sub> | 10.3<br><sub>5,0,11,0,9</sub> |  | 3.2<br><sub>2,1,3,0,4</sub> |  | 1.6<br><sub>0,0,2,0,2</sub> |  | 1.6<br><sub>1,0,3,0,3</sub> |  | 0.5 | 0.2 | 0.9 | 15.1 |
| Brandon Williams (GSW) | 91% | 21.3<br><sub>-,-,13,13,14</sub> | 14.8<br><sub>-,-,14,6,9</sub> |  | 2.8<br><sub>-,-,2,2,3</sub> |  | 3.9<br><sub>-,-,3,2,5</sub> |  | 0.7<br><sub>-,-,0,1,1</sub> |  | 0.9 | 0.4 | 1.7 | 21.5 |
| Al Horford (GSW) | 99% | 20.3<br><sub>17,18,13,20,16</sub> | 7.0<br><sub>3,7,2,6,2</sub> |  | 4.8<br><sub>2,3,2,9,7</sub> |  | 2.4<br><sub>2,2,2,4,1</sub> |  | 1.0<br><sub>0,1,0,2,0</sub> |  | 0.6 | 1.0 | 0.6 | 14.2 |
| Gary Payton II (GSW) | 93% | 19.7<br><sub>24,13,17,17,12</sub> | 8.9<br><sub>2,8,9,7,2</sub> |  | 3.5<br><sub>1,1,3,3,1</sub> |  | 1.6<br><sub>1,0,1,2,1</sub> |  | 0.7<br><sub>0,0,1,1,0</sub> |  | 1.2 | 0.3 | 0.8 | 14.0 |
| LJ Cryer (GSW) | 63% | 16.0<br><sub>12,11,-,2,-</sub> | 7.8<br><sub>9,3,-,2,-</sub> |  | 1.4<br><sub>0,0,-,0,-</sub> |  | 1.9<br><sub>1,2,-,0,-</sub> |  | 1.4<br><sub>1,1,-,0,-</sub> |  | 0.4 | 0.1 | 0.7 | 11.1 |
| Graham Ike (GSW) | 72% | 12.4<br><sub>4,-,-,-,-</sub> | 5.3<br><sub>5,-,-,-,-</sub> |  | 3.1<br><sub>0,-,-,-,-</sub> |  | 1.3<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.6 | 0.7 | 9.7 |
| Malevy Leons (GSW) | 52% | 11.0<br><sub>4,-,-,2,-</sub> | 3.1<br><sub>0,-,-,0,-</sub> |  | 2.2<br><sub>2,-,-,0,-</sub> |  | 0.6<br><sub>1,-,-,0,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.5 | 0.4 | 0.5 | 6.0 |
| Keyonte George (UTA) | 99% | 36.0<br><sub>36,26,33,38,39</sub> | 23.0<br><sub>14,15,14,25,32</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>3,5,4,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 6.9<br><sub>6,7,2,4,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>0,2,2,5,7</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.2 | 3.6 | 34.0 |
| Darryn Peterson (UTA) | 99% | 32.6<br><sub>32,25,29,34,33</sub> | 17.4<br><sub>20,6,13,20,19</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>10,3,6,5,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>8,5,5,3,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>0,0,0,1,2</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.2 | 0.5 | 2.5 | 26.6 |
| Ace Bailey (UTA) | 99% | 32.5<br><sub>24,33,33,24,34</sub> | 15.5<br><sub>7,16,18,8,18</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>7,5,5,3,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>1,2,1,1,3</sub> |  | 2.0<br><sub>0,3,1,1,4</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.8 | 2.1 | 23.3 |
| Josh Green (UTA) | 98% | 24.5<br><sub>29,23,19,24,29</sub> | 5.9<br><sub>8,0,8,0,6</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>4,1,2,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>0,0,1,1,2</sub> |  | 0.8<br><sub>2,0,2,0,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.9 | 0.2 | 0.9 | 9.8 |
| Jusuf Nurkic (UTA) | 88% | 22.8<br><sub>-,-,-,18,21</sub> | 10.1<br><sub>-,-,-,5,10</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 9.1<br><sub>-,-,-,6,13</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>-,-,-,11,13</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 0.7<br><sub>-,-,-,1,2</sub> |  | 1.0 | 0.6 | 2.0 | 24.0 |
| Brice Sensabaugh (UTA) | 99% | 22.0<br><sub>26,17,17,20,26</sub> | 13.1<br><sub>18,10,6,12,12</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>3,3,4,4,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>1,2,1,3,3</sub> |  | 1.9<br><sub>5,2,0,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.2 | 1.8 | 18.7 |
| Jaxson Hayes (UTA) | 91% | 21.0<br><sub>28,12,-,22,20</sub> | 8.1<br><sub>18,8,-,12,1</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 5.5<br><sub>14,3,-,5,6</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>0,1,-,1,2</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.7 | 0.8 | 1.2 | 14.8 |
| Mo Bamba (UTA) | 96% | 18.2<br><sub>20,23,29,-,4</sub> | 6.0<br><sub>2,6,6,-,2</sub> |  | 6.2<br><sub>2,10,7,-,2</sub> |  | 0.9<br><sub>0,1,2,-,0</sub> |  | 0.3<br><sub>0,0,0,-,0</sub> |  | 0.4 | 1.2 | 0.9 | 13.1 |
| Josh Okogie (UTA) | 98% | 16.9<br><sub>17,14,9,12,20</sub> | 4.7<br><sub>3,1,0,1,8</sub> |  | 2.5<br><sub>2,4,0,0,2</sub> |  | 0.9<br><sub>2,0,0,0,0</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.9 | 0.2 | 0.7 | 8.2 |
| Isaiah Collier (UTA) | 52% | 16.1<br><sub>-,13,18,-,-</sub> | 7.3<br><sub>-,10,4,-,-</sub> |  | 2.2<br><sub>-,2,2,-,-</sub> |  | 4.2<br><sub>-,7,1,-,-</sub> |  | 0.3<br><sub>-,1,0,-,-</sub> |  | 0.8 | 0.2 | 1.4 | 13.7 |
| Kyle Filipowski (UTA) | 72% | 15.0<br><sub>-,9,24,21,14</sub> | 7.9<br><sub>-,2,21,6,4</sub> |  | 4.8<br><sub>-,4,12,6,7</sub> |  | 2.0<br><sub>-,3,4,5,2</sub> |  | 0.6<br><sub>-,0,1,0,0</sub> |  | 0.6 | 0.3 | 1.1 | 14.6 |
| Cam Thomas (UTA) | 3% | 14.0 | 8.0 |  | 1.3 |  | 1.8 |  | 0.7 |  | 0.4 | 0.1 | 1.2 | 11.1 |

</details>

<details><summary>if Gui Santos plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Yaxel Lendeborg (GSW) | 99% | 33.8<br><sub>33,34,31,30,38</sub> | 23.4<br><sub>11,12,15,18,26</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 7.7<br><sub>8,8,8,7,8</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>7,3,2,2,6</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>1,1,0,1,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.8 | 3.3 | 35.8 |
| Draymond Green (GSW) | 98% | 27.6<br><sub>-,27,26,27,26</sub> | 6.9<br><sub>-,9,6,3,6</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 5.4<br><sub>-,6,4,5,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 6.0<br><sub>-,3,11,2,2</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 0.9<br><sub>-,3,2,0,2</sub> |  | 1.0 | 0.8 | 2.3 | 18.4 |
| Charles Bassey (GSW) | 98% | 24.7<br><sub>25,26,22,23,23</sub> | 13.2<br><sub>16,13,10,12,17</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 9.7<br><sub>13,9,7,5,12</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>1,3,1,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.6 | 1.5 | 24.3 |
| Will Richard (GSW) | 99% | 24.3<br><sub>27,17,17,22,9</sub> | 8.6<br><sub>15,3,3,2,3</sub> |  | 3.0<br><sub>5,2,2,2,2</sub> |  | 1.7<br><sub>0,2,1,2,1</sub> |  | 1.1<br><sub>1,1,1,0,1</sub> |  | 1.3 | 0.2 | 1.0 | 13.3 |
| Brandon Williams (GSW) | 91% | 22.6<br><sub>-,-,13,13,14</sub> | 16.0<br><sub>-,-,14,6,9</sub> |  | 3.0<br><sub>-,-,2,2,3</sub> |  | 4.3<br><sub>-,-,3,2,5</sub> |  | 0.7<br><sub>-,-,0,1,1</sub> |  | 1.0 | 0.4 | 1.8 | 23.3 |
| Georges Niang (GSW) | 98% | 21.9<br><sub>15,8,19,14,20</sub> | 10.8<br><sub>5,0,11,0,9</sub> |  | 3.3<br><sub>2,1,3,0,4</sub> |  | 1.6<br><sub>0,0,2,0,2</sub> |  | 1.7<br><sub>1,0,3,0,3</sub> |  | 0.5 | 0.2 | 0.9 | 15.7 |
| Gui Santos (GSW) | 100% | 21.4<br><sub>23,23,24,8,17</sub> | 10.3<br><sub>8,13,22,5,4</sub> | 8.5 · – | 4.4<br><sub>3,5,3,2,0</sub> | 3.5 | 2.5<br><sub>0,3,1,0,2</sub> | 1.5 | 1.0<br><sub>0,3,2,1,0</sub> |  | 0.9 | 0.3 | 1.2 | 17.2 |
| Al Horford (GSW) | 99% | 20.9<br><sub>17,18,13,20,16</sub> | 7.2<br><sub>3,7,2,6,2</sub> |  | 4.9<br><sub>2,3,2,9,7</sub> |  | 2.6<br><sub>2,2,2,4,1</sub> |  | 1.1<br><sub>0,1,0,2,0</sub> |  | 0.6 | 1.1 | 0.7 | 14.7 |
| Gary Payton II (GSW) | 93% | 20.6<br><sub>24,13,17,17,12</sub> | 9.4<br><sub>2,8,9,7,2</sub> |  | 3.6<br><sub>1,1,3,3,1</sub> |  | 1.8<br><sub>1,0,1,2,1</sub> |  | 0.7<br><sub>0,0,1,1,0</sub> |  | 1.3 | 0.3 | 0.9 | 14.9 |
| LJ Cryer (GSW) | 63% | 17.7<br><sub>12,11,-,2,-</sub> | 9.0<br><sub>9,3,-,2,-</sub> |  | 1.5<br><sub>0,0,-,0,-</sub> |  | 2.1<br><sub>1,2,-,0,-</sub> |  | 1.6<br><sub>1,1,-,0,-</sub> |  | 0.4 | 0.1 | 0.8 | 12.6 |
| Graham Ike (GSW) | 72% | 11.3<br><sub>4,-,-,-,-</sub> | 4.9<br><sub>5,-,-,-,-</sub> |  | 2.8<br><sub>0,-,-,-,-</sub> |  | 1.2<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.5 | 0.6 | 8.9 |
| Malevy Leons (GSW) | 52% | 9.9<br><sub>4,-,-,2,-</sub> | 2.7<br><sub>0,-,-,0,-</sub> |  | 2.0<br><sub>2,-,-,0,-</sub> |  | 0.6<br><sub>1,-,-,0,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.4 | 0.3 | 0.4 | 5.3 |
| Keyonte George (UTA) | 99% | 36.0<br><sub>36,26,33,38,39</sub> | 23.0<br><sub>14,15,14,25,32</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>3,5,4,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 6.9<br><sub>6,7,2,4,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>0,2,2,5,7</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.2 | 3.5 | 34.0 |
| Darryn Peterson (UTA) | 99% | 32.6<br><sub>32,25,29,34,33</sub> | 17.5<br><sub>20,6,13,20,19</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>10,3,6,5,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>8,5,5,3,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>0,0,0,1,2</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.2 | 0.5 | 2.5 | 26.7 |
| Ace Bailey (UTA) | 99% | 32.5<br><sub>24,33,33,24,34</sub> | 15.5<br><sub>7,16,18,8,18</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>7,5,5,3,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>1,2,1,1,3</sub> |  | 2.0<br><sub>0,3,1,1,4</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.7 | 2.1 | 23.4 |
| Josh Green (UTA) | 98% | 24.4<br><sub>29,23,19,24,29</sub> | 6.0<br><sub>8,0,8,0,6</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>4,1,2,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>0,0,1,1,2</sub> |  | 0.8<br><sub>2,0,2,0,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.9 | 0.2 | 0.9 | 9.8 |
| Jusuf Nurkic (UTA) | 88% | 22.8<br><sub>-,-,-,18,21</sub> | 10.1<br><sub>-,-,-,5,10</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 9.1<br><sub>-,-,-,6,13</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>-,-,-,11,13</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 0.7<br><sub>-,-,-,1,2</sub> |  | 1.0 | 0.6 | 2.0 | 24.1 |
| Brice Sensabaugh (UTA) | 99% | 22.0<br><sub>26,17,17,20,26</sub> | 13.0<br><sub>18,10,6,12,12</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>3,3,4,4,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>1,2,1,3,3</sub> |  | 1.9<br><sub>5,2,0,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.2 | 1.8 | 18.6 |
| Jaxson Hayes (UTA) | 91% | 21.0<br><sub>28,12,-,22,20</sub> | 8.1<br><sub>18,8,-,12,1</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 5.5<br><sub>14,3,-,5,6</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>0,1,-,1,2</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.7 | 0.8 | 1.1 | 14.7 |
| Mo Bamba (UTA) | 96% | 18.2<br><sub>20,23,29,-,4</sub> | 6.0<br><sub>2,6,6,-,2</sub> |  | 6.2<br><sub>2,10,7,-,2</sub> |  | 0.9<br><sub>0,1,2,-,0</sub> |  | 0.3<br><sub>0,0,0,-,0</sub> |  | 0.4 | 1.2 | 0.8 | 13.2 |
| Josh Okogie (UTA) | 98% | 16.9<br><sub>17,14,9,12,20</sub> | 4.7<br><sub>3,1,0,1,8</sub> |  | 2.5<br><sub>2,4,0,0,2</sub> |  | 0.9<br><sub>2,0,0,0,0</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.9 | 0.2 | 0.7 | 8.1 |
| Isaiah Collier (UTA) | 52% | 16.0<br><sub>-,13,18,-,-</sub> | 7.2<br><sub>-,10,4,-,-</sub> |  | 2.3<br><sub>-,2,2,-,-</sub> |  | 4.2<br><sub>-,7,1,-,-</sub> |  | 0.3<br><sub>-,1,0,-,-</sub> |  | 0.7 | 0.2 | 1.4 | 13.7 |
| Kyle Filipowski (UTA) | 72% | 15.0<br><sub>-,9,24,21,14</sub> | 7.9<br><sub>-,2,21,6,4</sub> |  | 4.8<br><sub>-,4,12,6,7</sub> |  | 2.0<br><sub>-,3,4,5,2</sub> |  | 0.5<br><sub>-,0,1,0,0</sub> |  | 0.6 | 0.3 | 1.2 | 14.6 |
| Cam Thomas (UTA) | 3% | 14.5 | 8.5 |  | 1.3 |  | 1.8 |  | 0.7 |  | 0.5 | 0.1 | 1.2 | 11.6 |

</details>

<details><summary>if Brandin Podziemski plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Yaxel Lendeborg (GSW) | 99% | 34.3<br><sub>33,34,31,30,38</sub> | 22.8<br><sub>11,12,15,18,26</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 7.8<br><sub>8,8,8,7,8</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 4.2<br><sub>7,3,2,2,6</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>1,1,0,1,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.8 | 3.2 | 34.8 |
| Brandin Podziemski (GSW) | 100% | 34.1<br><sub>32,38,32,35,34</sub> | 20.1<br><sub>15,18,13,16,24</sub> | 16.5 · – | 5.2<br><sub>3,7,2,4,2</sub> | 4.5 | 4.5<br><sub>2,2,6,4,2</sub> | 3.5 | 2.6<br><sub>0,4,3,3,5</sub> | 2.5 | 1.2 | 0.3 | 1.9 | 29.9 |
| Draymond Green (GSW) | 98% | 28.2<br><sub>-,27,26,27,26</sub> | 6.4<br><sub>-,9,6,3,6</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 5.7<br><sub>-,6,4,5,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 6.1<br><sub>-,3,11,2,2</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 0.9<br><sub>-,3,2,0,2</sub> |  | 1.1 | 0.7 | 2.3 | 18.2 |
| Charles Bassey (GSW) | 98% | 23.3<br><sub>25,26,22,23,23</sub> | 12.1<br><sub>16,13,10,12,17</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 9.2<br><sub>13,9,7,5,12</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>1,3,1,2,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.5 | 1.4 | 22.6 |
| Will Richard (GSW) | 99% | 21.8<br><sub>27,17,17,22,9</sub> | 7.7<br><sub>15,3,3,2,3</sub> |  | 2.8<br><sub>5,2,2,2,2</sub> |  | 1.5<br><sub>0,2,1,2,1</sub> |  | 0.9<br><sub>1,1,1,0,1</sub> |  | 1.1 | 0.2 | 0.8 | 11.9 |
| Georges Niang (GSW) | 98% | 20.3<br><sub>15,8,19,14,20</sub> | 9.5<br><sub>5,0,11,0,9</sub> |  | 3.1<br><sub>2,1,3,0,4</sub> |  | 1.5<br><sub>0,0,2,0,2</sub> |  | 1.5<br><sub>1,0,3,0,3</sub> |  | 0.5 | 0.2 | 0.8 | 14.1 |
| Brandon Williams (GSW) | 91% | 19.6<br><sub>-,-,13,13,14</sub> | 13.2<br><sub>-,-,14,6,9</sub> |  | 2.6<br><sub>-,-,2,2,3</sub> |  | 3.6<br><sub>-,-,3,2,5</sub> |  | 0.6<br><sub>-,-,0,1,1</sub> |  | 0.9 | 0.4 | 1.6 | 19.5 |
| Al Horford (GSW) | 99% | 19.3<br><sub>17,18,13,20,16</sub> | 6.7<br><sub>3,7,2,6,2</sub> |  | 4.6<br><sub>2,3,2,9,7</sub> |  | 2.3<br><sub>2,2,2,4,1</sub> |  | 1.0<br><sub>0,1,0,2,0</sub> |  | 0.5 | 1.0 | 0.6 | 13.6 |
| Gary Payton II (GSW) | 93% | 18.3<br><sub>24,13,17,17,12</sub> | 8.0<br><sub>2,8,9,7,2</sub> |  | 3.3<br><sub>1,1,3,3,1</sub> |  | 1.5<br><sub>1,0,1,2,1</sub> |  | 0.6<br><sub>0,0,1,1,0</sub> |  | 1.2 | 0.3 | 0.8 | 12.8 |
| LJ Cryer (GSW) | 63% | 14.9<br><sub>12,11,-,2,-</sub> | 7.5<br><sub>9,3,-,2,-</sub> |  | 1.3<br><sub>0,0,-,0,-</sub> |  | 1.8<br><sub>1,2,-,0,-</sub> |  | 1.3<br><sub>1,1,-,0,-</sub> |  | 0.3 | 0.1 | 0.7 | 10.5 |
| Graham Ike (GSW) | 72% | 12.4<br><sub>4,-,-,-,-</sub> | 5.4<br><sub>5,-,-,-,-</sub> |  | 3.0<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.6 | 0.7 | 9.8 |
| Malevy Leons (GSW) | 52% | 9.3<br><sub>4,-,-,2,-</sub> | 2.6<br><sub>0,-,-,0,-</sub> |  | 1.9<br><sub>2,-,-,0,-</sub> |  | 0.6<br><sub>1,-,-,0,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.4 | 0.3 | 0.4 | 5.1 |
| Keyonte George (UTA) | 99% | 36.0<br><sub>36,26,33,38,39</sub> | 22.8<br><sub>14,15,14,25,32</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>3,5,4,4,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 6.9<br><sub>6,7,2,4,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>0,2,2,5,7</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.2 | 3.5 | 33.9 |
| Darryn Peterson (UTA) | 99% | 32.6<br><sub>32,25,29,34,33</sub> | 17.4<br><sub>20,6,13,20,19</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>10,3,6,5,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>8,5,5,3,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>0,0,0,1,2</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.2 | 0.5 | 2.5 | 26.6 |
| Ace Bailey (UTA) | 99% | 32.5<br><sub>24,33,33,24,34</sub> | 15.4<br><sub>7,16,18,8,18</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>7,5,5,3,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>1,2,1,1,3</sub> |  | 2.0<br><sub>0,3,1,1,4</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.8 | 2.1 | 23.2 |
| Josh Green (UTA) | 98% | 24.4<br><sub>29,23,19,24,29</sub> | 5.9<br><sub>8,0,8,0,6</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>4,1,2,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>0,0,1,1,2</sub> |  | 0.8<br><sub>2,0,2,0,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.8 | 0.2 | 0.9 | 9.8 |
| Jusuf Nurkic (UTA) | 88% | 22.8<br><sub>-,-,-,18,21</sub> | 10.0<br><sub>-,-,-,5,10</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 9.1<br><sub>-,-,-,6,13</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>-,-,-,11,13</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 0.7<br><sub>-,-,-,1,2</sub> |  | 1.0 | 0.6 | 2.0 | 24.1 |
| Brice Sensabaugh (UTA) | 99% | 22.0<br><sub>26,17,17,20,26</sub> | 13.0<br><sub>18,10,6,12,12</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>3,3,4,4,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>1,2,1,3,3</sub> |  | 1.9<br><sub>5,2,0,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.2 | 1.8 | 18.6 |
| Jaxson Hayes (UTA) | 91% | 21.1<br><sub>28,12,-,22,20</sub> | 8.1<br><sub>18,8,-,12,1</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 5.5<br><sub>14,3,-,5,6</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>0,1,-,1,2</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.7 | 0.8 | 1.2 | 14.8 |
| Mo Bamba (UTA) | 96% | 18.2<br><sub>20,23,29,-,4</sub> | 6.0<br><sub>2,6,6,-,2</sub> |  | 6.2<br><sub>2,10,7,-,2</sub> |  | 0.9<br><sub>0,1,2,-,0</sub> |  | 0.3<br><sub>0,0,0,-,0</sub> |  | 0.4 | 1.2 | 0.8 | 13.1 |
| Josh Okogie (UTA) | 98% | 16.9<br><sub>17,14,9,12,20</sub> | 4.7<br><sub>3,1,0,1,8</sub> |  | 2.5<br><sub>2,4,0,0,2</sub> |  | 0.9<br><sub>2,0,0,0,0</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.9 | 0.2 | 0.7 | 8.2 |
| Isaiah Collier (UTA) | 52% | 16.1<br><sub>-,13,18,-,-</sub> | 7.2<br><sub>-,10,4,-,-</sub> |  | 2.3<br><sub>-,2,2,-,-</sub> |  | 4.2<br><sub>-,7,1,-,-</sub> |  | 0.3<br><sub>-,1,0,-,-</sub> |  | 0.8 | 0.2 | 1.4 | 13.7 |
| Kyle Filipowski (UTA) | 72% | 15.0<br><sub>-,9,24,21,14</sub> | 7.9<br><sub>-,2,21,6,4</sub> |  | 4.8<br><sub>-,4,12,6,7</sub> |  | 2.0<br><sub>-,3,4,5,2</sub> |  | 0.5<br><sub>-,0,1,0,0</sub> |  | 0.6 | 0.3 | 1.1 | 14.6 |
| Cam Thomas (UTA) | 3% | 14.1 | 8.3 |  | 1.3 |  | 1.7 |  | 0.8 |  | 0.4 | 0.1 | 1.1 | 11.4 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-01/`._
