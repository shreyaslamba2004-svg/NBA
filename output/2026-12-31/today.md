# NBA model · Thu 31 Dec 2026 (US date)

Updated **Fri 01 Jan, 11:22 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-31/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Quentin Grimes AST over 3.5 (4+) | LAL @ NOP | draftkings | 3.70 | 3.51 | 2.65 | 37.8% | 25.3% | 28.5% | +5.3% | +39.8% | 0.5% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson PR over 49.5 (50+) | NYK @ PHX | draftkings | 24.00 | 19.19 | 11.08 | 9.0% | 3.9% | 5.2% | +25.0% | +116.5% | 0.3% |
| Jalen Brunson PR over 44.5 (45+) | NYK @ PHX | draftkings | 12.60 | 10.50 | 6.40 | 15.6% | 7.4% | 9.5% | +19.9% | +96.8% | 0.4% |
| Karl-Anthony Towns AST over 7.5 (8+) | NYK @ PHX | draftkings | 16.20 | 13.95 | 8.90 | 11.2% | 5.8% | 7.2% | +16.1% | +82.0% | 0.3% |
| Quentin Grimes REB over 5.5 (6+) | LAL @ NOP | draftkings | 10.20 | 9.02 | 5.99 | 16.7% | 9.2% | 11.1% | +13.1% | +70.3% | 0.4% |
| Derik Queen REB over 13.5 (14+) | LAL @ NOP | draftkings | 19.40 | 17.45 | 11.92 | 8.4% | 4.8% | 5.7% | +11.2% | +62.8% | 0.1% |
| Jalen Brunson PR over 39.5 (40+) | NYK @ PHX | draftkings | 6.23 | 5.61 | 3.83 | 26.1% | 15.0% | 17.8% | +11.1% | +62.5% | 0.5% |
| Karl-Anthony Towns AST over 5.5 (6+) | NYK @ PHX | draftkings | 5.10 | 4.60 | 3.16 | 31.6% | 18.3% | 21.7% | +10.8% | +61.4% | 0.7% |
| Austin Reaves PA over 44.5 (45+) | LAL @ NOP | draftkings | 15.00 | 13.62 | 9.46 | 10.6% | 6.2% | 7.3% | +10.1% | +58.6% | 0.2% |
| Karl-Anthony Towns PA over 39.5 (40+) | NYK @ PHX | draftkings | 15.60 | 14.31 | 10.10 | 9.9% | 6.0% | 7.0% | +9.0% | +54.4% | 0.2% |
| Quentin Grimes AST over 5.5 (6+) | LAL @ NOP | draftkings | 13.80 | 12.71 | 9.05 | 11.1% | 6.8% | 7.9% | +8.6% | +52.5% | 0.2% |
| Quentin Grimes PRA over 24.5 (25+) | LAL @ NOP | draftkings | 6.03 | 5.57 | 4.00 | 25.0% | 15.5% | 17.9% | +8.2% | +50.9% | 0.4% |
| Quentin Grimes PRA over 29.5 (30+) | LAL @ NOP | draftkings | 14.00 | 13.00 | 9.40 | 10.6% | 6.7% | 7.7% | +7.7% | +49.0% | 0.1% |
| Shai Gilgeous-Alexander AST over 11.5 (12+) | MIA @ OKC | draftkings | 22.00 | 20.45 | 14.81 | 6.8% | 4.2% | 4.9% | +7.6% | +48.5% | 0.1% |
| Bennett Stirtz PRA over 24.5 (25+) | MIA @ OKC | draftkings | 13.40 | 12.50 | 9.11 | 11.0% | 7.0% | 8.0% | +7.2% | +47.0% | 0.1% |
| Bennett Stirtz PA over 19.5 (20+) | MIA @ OKC | draftkings | 9.60 | 8.99 | 6.60 | 15.2% | 9.7% | 11.1% | +6.8% | +45.4% | 0.2% |
| Bam Adebayo REB over 13.5 (14+) | MIA @ OKC | draftkings | 11.20 | 10.53 | 7.78 | 12.8% | 8.3% | 9.5% | +6.4% | +43.9% | 0.2% |
| Shai Gilgeous-Alexander AST over 9.5 (10+) | MIA @ OKC | draftkings | 8.30 | 7.81 | 5.78 | 17.3% | 11.3% | 12.8% | +6.3% | +43.6% | 0.2% |
| Austin Reaves PRA over 54.5 (55+) | LAL @ NOP | draftkings | 26.00 | 24.45 | 18.15 | 5.5% | 3.6% | 4.1% | +6.2% | +43.3% | 0.1% |
| Bennett Stirtz PRA over 19.5 (20+) | MIA @ OKC | draftkings | 5.22 | 4.94 | 3.71 | 27.0% | 17.9% | 20.2% | +5.6% | +40.9% | 0.3% |
| Jalen Brunson AST over 9.5 (10+) | NYK @ PHX | draftkings | 9.20 | 8.72 | 6.55 | 15.3% | 10.2% | 11.5% | +5.5% | +40.4% | 0.2% |
| Karl-Anthony Towns PA over 34.5 (35+) | NYK @ PHX | draftkings | 7.30 | 6.93 | 5.21 | 19.2% | 12.8% | 14.4% | +5.4% | +40.0% | 0.2% |
| Austin Reaves PA over 49.5 (50+) | LAL @ NOP | draftkings | 26.00 | 24.69 | 18.62 | 5.4% | 3.6% | 4.0% | +5.3% | +39.6% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bobby Portis PTS over 5.5 (6+) | MIA @ OKC | tab | 1.90 | 1.79 | 2.13 | 47.0% | 59.0% | 56.0% | +6.4% | -10.6% | 1.8% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Quentin Grimes REB over 3.5 (4+) | LAL @ NOP | draftkings | 3.01 | 2.85 | 2.13 | 46.9% | 31.1% | 35.1% | +5.7% | +41.2% | 0.7% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| LAL @ NOP | Fri 01 Jan 12:00 | 121.9–105.9 | LAL 87% | 1.15 / 7.79 | NOP +15.5 | 227.5 | NOP +10.5 covers 35%; o226.5 52% |
| MIA @ OKC | Fri 01 Jan 12:00 | 113.8–117.6 | MIA 39% | 2.59 / 1.63 | OKC -4.5 | 231.5 | OKC -2.5 covers 55%; o226.5 60% |
| NYK @ PHX | Fri 01 Jan 13:00 | 108.8–106.3 | NYK 58% | 1.74 / 2.35 | PHX +2.5 | 214.5 | PHX +1.5 covers 46%; o214.5 51% |

### LAL @ NOP
Out: Herbert Jones (NOP), Michael Porter Jr. (NOP), Zion Williamson (NOP), Walker Kessler (LAL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ziaire Williams PTS over 7.5 (8+) | LAL @ NOP | draftkings | 2.51 | 2.41 | 2.63 | 38.0% | 42.6% | 41.4% | +4.0% | -4.6% | 0.7% |
| Quentin Grimes PTS over 10.5 (11+) | LAL @ NOP | ladbrokes_au | 1.88 | 1.82 | 1.54 | 65.1% | 51.3% | 54.8% | +2.9% | +22.2% | 0.8% |
| Quentin Grimes AST over 2.5 (3+) | LAL @ NOP | draftkings | 2.12 | 2.09 | 1.71 | 58.4% | 44.1% | 47.8% | +1.2% | +23.8% | 0.3% |
| Quentin Grimes PA over 13.5 (14+) | LAL @ NOP | draftkings | 1.86 | 1.86 | 1.55 | 64.3% | 50.3% | 53.9% | +0.3% | +19.8% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 121.9–105.9 | LAL 87% | 1.15 / 7.79 | NOP +15.5 | 227.5 | NOP +10.5 covers 35%; o226.5 52% |
| Expected (weighted by chance each plays) | 120.9–106.8 | LAL 84% | 1.19 / 6.22 | NOP +14.5 | 227.5 | NOP +10.5 covers 40%; o226.5 52% |
| if Saddiq Bey plays | 120.1–107.5 | LAL 81% | 1.23 / 5.40 | NOP +12.5 | 227.5 | NOP +10.5 covers 44%; o226.5 52% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Chris Manon (LAL) | Day-To-Day | 70% | 5.8 | 1.7 | 1.2 | 0.3 | 0.1 | 0.3 | 0.1 | 0.2 | 3.2 | small |
| Saddiq Bey (NOP) | Questionable | 55% | 29.3 | 16.0 | 4.6 | 2.2 | 2.1 | 1.1 | 0.2 | 1.1 | 22.8 | full tables below |

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 36.5<br><sub>37,27,34,36,35</sub> | 25.3<br><sub>16,18,25,40,19</sub> | 23.5 · 23.5<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>2,3,7,3,2</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 5.7<br><sub>6,4,6,9,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>0,1,1,4,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.5 | 3.0 | 35.4 |
| Luka Doncic | 99% | 36.2<br><sub>36,24,-,-,35</sub> | 36.6<br><sub>39,24,-,-,40</sub> | 33.5 · 33.5<br><sub>o 51% · u 49%</sub> | 6.6<br><sub>6,2,-,-,3</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 7.9<br><sub>7,8,-,-,10</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>5,4,-,-,6</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.8 | 0.6 | 4.4 | 51.1 |
| Quentin Grimes | 99% | 31.2<br><sub>20,22,32,36,30</sub> | 13.7<br><sub>3,4,18,23,21</sub> | 11.5 · 10.5<br><sub>o 55% · u 45%</sub> | 3.6<br><sub>3,4,2,3,6</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>0,2,5,5,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>0,0,3,3,7</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.4 | 1.6 | 20.4 |
| Jake LaRavia | 99% | 25.5<br><sub>33,18,28,24,18</sub> | 7.0<br><sub>9,4,5,8,15</sub> | 6.5 · 6.5<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>5,3,5,4,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>1,0,1,3,1</sub> |  | 0.8<br><sub>1,1,1,1,2</sub> |  | 1.2 | 0.6 | 0.9 | 13.1 |
| Matisse Thybulle | 99% | 23.9<br><sub>23,16,27,29,24</sub> | 5.5<br><sub>3,0,13,4,0</sub> | 5.5 · 5.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>1,4,2,1,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>3,0,0,2,2</sub> |  | 0.9<br><sub>1,0,3,1,0</sub> |  | 2.3 | 0.8 | 0.8 | 9.4 |
| Ziaire Williams | 99% | 19.6<br><sub>23,18,19,18,16</sub> | 6.9<br><sub>5,16,4,10,2</sub> | 5.5 · 6.5<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>3,1,2,4,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>1,0,0,2,0</sub> |  | 0.9<br><sub>1,2,0,2,0</sub> |  | 0.8 | 0.3 | 0.7 | 10.6 |
| Sandro Mamukelashvili | 99% | 17.7<br><sub>11,16,13,16,20</sub> | 6.7<br><sub>5,7,7,6,8</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 4.1<br><sub>2,6,1,4,5</sub> |  | 1.2<br><sub>0,0,0,3,2</sub> |  | 0.7<br><sub>1,2,1,0,0</sub> |  | 0.6 | 0.5 | 0.6 | 12.0 |
| Collin Sexton | 99% | 15.7<br><sub>12,13,20,20,8</sub> | 9.0<br><sub>10,10,14,11,6</sub> |  | 1.7<br><sub>1,0,4,1,0</sub> |  | 1.9<br><sub>1,1,5,1,3</sub> |  | 0.9<br><sub>2,2,2,1,0</sub> |  | 0.6 | 0.2 | 1.2 | 12.6 |
| Carson Cooper | 52% | 13.7<br><sub>-,-,-,14,15</sub> | 3.2<br><sub>-,-,-,0,4</sub> |  | 3.8<br><sub>-,-,-,5,1</sub> |  | 1.1<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.5 | 0.7 | 8.1 |
| Jarred Vanderbilt | 52% | 11.0<br><sub>11,11,14,-,-</sub> | 2.2<br><sub>2,0,2,-,-</sub> |  | 3.6<br><sub>4,6,6,-,-</sub> |  | 0.8<br><sub>1,2,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.7 | 0.2 | 0.5 | 6.6 |
| Adou Thiero | 91% | 9.4<br><sub>-,16,9,12,2</sub> | 2.6<br><sub>-,3,0,3,0</sub> |  | 2.1<br><sub>-,6,1,3,0</sub> |  | 0.5<br><sub>-,1,0,0,0</sub> |  | 0.1<br><sub>-,0,0,1,0</sub> |  | 0.4 | 0.5 | 0.5 | 5.2 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| AK Okereke | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Kevon Looney | 25% | 8.0<br><sub>-,7,-,-,-</sub> | 1.8<br><sub>-,2,-,-,-</sub> |  | 3.4<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.3 | 0.2 | 5.7 |
| Cameron Carr | 58% | 7.7<br><sub>-,12,5,-,-</sub> | 3.5<br><sub>-,11,2,-,-</sub> |  | 1.1<br><sub>-,2,1,-,-</sub> |  | 0.5<br><sub>-,1,1,-,-</sub> |  | 0.4<br><sub>-,3,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.1 |
| Jaden Hardy | 52% | 6.4<br><sub>-,6,6,-,2</sub> | 3.6<br><sub>-,6,0,-,3</sub> |  | 0.7<br><sub>-,0,0,-,1</sub> |  | 0.6<br><sub>-,2,1,-,0</sub> |  | 0.4<br><sub>-,2,0,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 4.9 |
| Bronny James | 52% | 6.0<br><sub>-,9,6,-,2</sub> | 2.0<br><sub>-,0,7,-,0</sub> |  | 0.5<br><sub>-,0,1,-,0</sub> |  | 0.2<br><sub>-,0,0,-,0</sub> |  | 0.1<br><sub>-,0,1,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 2.7 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jeremiah Fears | 99% | 34.4<br><sub>36,39,32,29,30</sub> | 19.4<br><sub>16,24,15,14,8</sub> | 16.5 · 18.5<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>3,5,5,4,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 5.9<br><sub>5,6,4,6,3</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>0,2,0,0,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.5 | 0.5 | 3.4 | 29.8 |
| Jalen Green | 99% | 31.7<br><sub>34,35,19,27,28</sub> | 19.4<br><sub>16,19,11,14,19</sub> | 16.5 · 18.5<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>4,0,1,1,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 3.7<br><sub>5,1,0,1,1</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 2.0<br><sub>2,2,1,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.3 | 2.8 | 26.8 |
| Bryce McGowens | 91% | 29.1<br><sub>14,23,18,7,27</sub> | 11.3<br><sub>2,9,0,0,2</sub> | – · 10.5<br><sub>o 55% · u 45%</sub> | 3.3<br><sub>3,1,2,0,3</sub> |  | 1.9<br><sub>1,1,0,0,1</sub> |  | 1.2<br><sub>0,0,0,0,0</sub> |  | 1.3 | 0.3 | 1.3 | 16.5 |
| Derik Queen | 99% | 27.9<br><sub>16,25,15,20,21</sub> | 14.9<br><sub>2,7,8,6,15</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 8.7<br><sub>4,6,5,9,10</sub> |  | 3.3<br><sub>3,3,2,5,6</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 1.4 | 1.2 | 2.8 | 26.9 |
| Bennedict Mathurin | 88% | 27.0<br><sub>-,-,-,10,25</sub> | 13.9<br><sub>-,-,-,6,20</sub> |  | 4.2<br><sub>-,-,-,1,3</sub> |  | 2.0<br><sub>-,-,-,1,1</sub> |  | 1.1<br><sub>-,-,-,1,2</sub> |  | 0.7 | 0.2 | 1.8 | 20.1 |
| Trendon Watford | 98% | 26.6<br><sub>20,22,7,16,20</sub> | 8.8<br><sub>12,5,0,3,2</sub> |  | 5.1<br><sub>3,6,0,2,5</sub> |  | 2.2<br><sub>0,3,0,1,1</sub> |  | 0.6<br><sub>2,0,0,1,0</sub> |  | 0.8 | 0.5 | 1.6 | 16.1 |
| Yves Missi | 99% | 22.6<br><sub>23,19,17,6,7</sub> | 7.4<br><sub>7,2,6,2,2</sub> |  | 7.4<br><sub>6,6,6,2,3</sub> |  | 1.3<br><sub>0,4,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.1 | 16.1 |
| DeAndre Jordan | 64% | 21.8<br><sub>-,1,17,15,19</sub> | 5.5<br><sub>-,0,2,0,7</sub> |  | 8.1<br><sub>-,0,7,6,5</sub> |  | 1.2<br><sub>-,0,0,0,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.6 | 0.6 | 1.0 | 14.7 |
| Karlo Matkovic | 67% | 20.0<br><sub>-,-,-,3,7</sub> | 6.8<br><sub>-,-,-,2,2</sub> |  | 4.3<br><sub>-,-,-,1,1</sub> |  | 0.9<br><sub>-,-,-,0,1</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.7 | 0.8 | 12.1 |
| Jaron Pierre Jr. | 54% | 18.8<br><sub>-,-,-,-,-</sub> | 8.1<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.2 | 1.1 | 12.2 |
| Terance Mann | 58% | 15.8<br><sub>-,-,-,8,7</sub> | 3.6<br><sub>-,-,-,6,2</sub> |  | 1.8<br><sub>-,-,-,1,0</sub> |  | 1.3<br><sub>-,-,-,1,0</sub> |  | 0.3<br><sub>-,-,-,2,0</sub> |  | 0.5 | 0.2 | 0.7 | 6.8 |

</details>

<details><summary>if Saddiq Bey plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves (LAL) | 99% | 36.5<br><sub>37,27,34,36,35</sub> | 25.1<br><sub>16,18,25,40,19</sub> | 23.5 · 23.5<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>2,3,7,3,2</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 5.7<br><sub>6,4,6,9,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>0,1,1,4,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.4 | 3.0 | 35.2 |
| Luka Doncic (LAL) | 99% | 36.3<br><sub>36,24,-,-,35</sub> | 36.5<br><sub>39,24,-,-,40</sub> | 33.5 · 33.5<br><sub>o 51% · u 49%</sub> | 6.6<br><sub>6,2,-,-,3</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 7.9<br><sub>7,8,-,-,10</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>5,4,-,-,6</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.8 | 0.6 | 4.4 | 51.0 |
| Quentin Grimes (LAL) | 99% | 31.1<br><sub>20,22,32,36,30</sub> | 13.4<br><sub>3,4,18,23,21</sub> | 11.5 · 10.5<br><sub>o 55% · u 45%</sub> | 3.6<br><sub>3,4,2,3,6</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>0,2,5,5,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>0,0,3,3,7</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.4 | 1.6 | 20.1 |
| Jake LaRavia (LAL) | 99% | 25.4<br><sub>33,18,28,24,18</sub> | 6.9<br><sub>9,4,5,8,15</sub> | 6.5 · 6.5<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>5,3,5,4,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>1,0,1,3,1</sub> |  | 0.8<br><sub>1,1,1,1,2</sub> |  | 1.2 | 0.6 | 0.9 | 13.0 |
| Matisse Thybulle (LAL) | 99% | 23.8<br><sub>23,16,27,29,24</sub> | 5.5<br><sub>3,0,13,4,0</sub> | 5.5 · 5.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>1,4,2,1,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.1<br><sub>3,0,0,2,2</sub> |  | 0.9<br><sub>1,0,3,1,0</sub> |  | 2.3 | 0.8 | 0.8 | 9.4 |
| Ziaire Williams (LAL) | 99% | 19.6<br><sub>23,18,19,18,16</sub> | 6.8<br><sub>5,16,4,10,2</sub> | 5.5 · 6.5<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>3,1,2,4,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>1,0,0,2,0</sub> |  | 0.9<br><sub>1,2,0,2,0</sub> |  | 0.8 | 0.3 | 0.7 | 10.5 |
| Sandro Mamukelashvili (LAL) | 99% | 17.6<br><sub>11,16,13,16,20</sub> | 6.6<br><sub>5,7,7,6,8</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 4.1<br><sub>2,6,1,4,5</sub> |  | 1.2<br><sub>0,0,0,3,2</sub> |  | 0.7<br><sub>1,2,1,0,0</sub> |  | 0.6 | 0.5 | 0.6 | 11.9 |
| Collin Sexton (LAL) | 99% | 15.8<br><sub>12,13,20,20,8</sub> | 9.0<br><sub>10,10,14,11,6</sub> |  | 1.7<br><sub>1,0,4,1,0</sub> |  | 1.9<br><sub>1,1,5,1,3</sub> |  | 0.9<br><sub>2,2,2,1,0</sub> |  | 0.7 | 0.2 | 1.2 | 12.5 |
| Carson Cooper (LAL) | 52% | 13.8<br><sub>-,-,-,14,15</sub> | 3.2<br><sub>-,-,-,0,4</sub> |  | 3.8<br><sub>-,-,-,5,1</sub> |  | 1.1<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.5 | 0.7 | 8.1 |
| Jarred Vanderbilt (LAL) | 52% | 11.2<br><sub>11,11,14,-,-</sub> | 2.2<br><sub>2,0,2,-,-</sub> |  | 3.6<br><sub>4,6,6,-,-</sub> |  | 0.8<br><sub>1,2,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.8 | 0.2 | 0.5 | 6.6 |
| Adou Thiero (LAL) | 91% | 9.5<br><sub>-,16,9,12,2</sub> | 2.6<br><sub>-,3,0,3,0</sub> |  | 2.1<br><sub>-,6,1,3,0</sub> |  | 0.5<br><sub>-,1,0,0,0</sub> |  | 0.1<br><sub>-,0,0,1,0</sub> |  | 0.4 | 0.5 | 0.5 | 5.1 |
| AK Okereke (LAL) | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 6.0 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Kevon Looney (LAL) | 25% | 8.1<br><sub>-,7,-,-,-</sub> | 1.8<br><sub>-,2,-,-,-</sub> |  | 3.4<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.3 | 0.2 | 5.7 |
| Cameron Carr (LAL) | 58% | 7.6<br><sub>-,12,5,-,-</sub> | 3.4<br><sub>-,11,2,-,-</sub> |  | 1.1<br><sub>-,2,1,-,-</sub> |  | 0.5<br><sub>-,1,1,-,-</sub> |  | 0.4<br><sub>-,3,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.0 |
| Jaden Hardy (LAL) | 52% | 6.5<br><sub>-,6,6,-,2</sub> | 3.6<br><sub>-,6,0,-,3</sub> |  | 0.7<br><sub>-,0,0,-,1</sub> |  | 0.6<br><sub>-,2,1,-,0</sub> |  | 0.4<br><sub>-,2,0,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 5.0 |
| Bronny James (LAL) | 52% | 6.0<br><sub>-,9,6,-,2</sub> | 1.9<br><sub>-,0,7,-,0</sub> |  | 0.5<br><sub>-,0,1,-,0</sub> |  | 0.3<br><sub>-,0,0,-,0</sub> |  | 0.1<br><sub>-,0,1,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 2.6 |
| Jeremiah Fears (NOP) | 99% | 33.4<br><sub>36,39,32,29,30</sub> | 18.0<br><sub>16,24,15,14,8</sub> | 16.5 · 18.5<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>3,5,5,4,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 5.6<br><sub>5,6,4,6,3</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>0,2,0,0,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.4 | 0.5 | 3.0 | 27.8 |
| Jalen Green (NOP) | 99% | 30.9<br><sub>34,35,19,27,28</sub> | 17.8<br><sub>16,19,11,14,19</sub> | 16.5 · 18.5<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>4,0,1,1,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 3.4<br><sub>5,1,0,1,1</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.9<br><sub>2,2,1,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.1 | 0.3 | 2.4 | 24.7 |
| Saddiq Bey (NOP) | 100% | 29.3<br><sub>26,31,25,23,-</sub> | 16.0<br><sub>13,16,17,16,-</sub> | 14.5 · 15.5 | 4.6<br><sub>4,6,8,3,-</sub> | 3.5 | 2.2<br><sub>1,2,2,2,-</sub> | 2.5 | 2.1<br><sub>3,2,2,2,-</sub> | 2.5 | 1.1 | 0.2 | 1.1 | 22.8 |
| Bryce McGowens (NOP) | 91% | 26.0<br><sub>14,23,18,7,27</sub> | 9.5<br><sub>2,9,0,0,2</sub> | – · 10.5<br><sub>o 55% · u 45%</sub> | 2.9<br><sub>3,1,2,0,3</sub> |  | 1.7<br><sub>1,1,0,0,1</sub> |  | 1.0<br><sub>0,0,0,0,0</sub> |  | 1.2 | 0.3 | 1.0 | 14.0 |
| Derik Queen (NOP) | 99% | 25.5<br><sub>16,25,15,20,21</sub> | 12.3<br><sub>2,7,8,6,15</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 7.8<br><sub>4,6,5,9,10</sub> |  | 3.0<br><sub>3,3,2,5,6</sub> |  | 0.4<br><sub>0,1,0,0,0</sub> |  | 1.2 | 1.1 | 2.5 | 23.2 |
| Bennedict Mathurin (NOP) | 88% | 23.6<br><sub>-,-,-,10,25</sub> | 11.2<br><sub>-,-,-,6,20</sub> |  | 3.5<br><sub>-,-,-,1,3</sub> |  | 1.8<br><sub>-,-,-,1,1</sub> |  | 0.9<br><sub>-,-,-,1,2</sub> |  | 0.6 | 0.2 | 1.5 | 16.6 |
| Trendon Watford (NOP) | 98% | 22.5<br><sub>20,22,7,16,20</sub> | 7.2<br><sub>12,5,0,3,2</sub> |  | 4.1<br><sub>3,6,0,2,5</sub> |  | 1.9<br><sub>0,3,0,1,1</sub> |  | 0.4<br><sub>2,0,0,1,0</sub> |  | 0.6 | 0.5 | 1.2 | 13.1 |
| Yves Missi (NOP) | 99% | 19.6<br><sub>23,19,17,6,7</sub> | 6.2<br><sub>7,2,6,2,2</sub> |  | 6.3<br><sub>6,6,6,2,3</sub> |  | 1.1<br><sub>0,4,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.9 | 13.7 |
| DeAndre Jordan (NOP) | 64% | 17.7<br><sub>-,1,17,15,19</sub> | 4.7<br><sub>-,0,2,0,7</sub> |  | 6.5<br><sub>-,0,7,6,5</sub> |  | 1.0<br><sub>-,0,0,0,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.5 | 0.5 | 0.8 | 12.1 |
| Karlo Matkovic (NOP) | 67% | 15.7<br><sub>-,-,-,3,7</sub> | 5.4<br><sub>-,-,-,2,2</sub> |  | 3.4<br><sub>-,-,-,1,1</sub> |  | 0.7<br><sub>-,-,-,0,1</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.6 | 0.7 | 9.5 |
| Jaron Pierre Jr. (NOP) | 54% | 15.3<br><sub>-,-,-,-,-</sub> | 6.1<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.9 | 9.5 |
| Terance Mann (NOP) | 58% | 13.6<br><sub>-,-,-,8,7</sub> | 3.0<br><sub>-,-,-,6,2</sub> |  | 1.5<br><sub>-,-,-,1,0</sub> |  | 1.1<br><sub>-,-,-,1,0</sub> |  | 0.3<br><sub>-,-,-,2,0</sub> |  | 0.4 | 0.1 | 0.6 | 5.7 |

</details>


### MIA @ OKC
Out: Chet Holmgren (OKC), Ajay Mitchell (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Tim Hardaway Jr. (MIA)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Klay Thompson PTS under 13.5 | MIA @ OKC | unibet | 1.88 | 1.84 | 1.64 | 60.9% | 52.2% | 54.4% | +2.1% | +14.2% | 0.6% |
| Bennett Stirtz PTS over 8.5 (9+) | MIA @ OKC | unibet | 1.91 | 1.88 | 1.59 | 62.7% | 49.9% | 53.2% | +1.5% | +19.8% | 0.4% |

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bam Adebayo | 99% | 35.5<br><sub>36,28,22,36,36</sub> | 19.2<br><sub>24,4,10,26,17</sub> | 18.5 · 18.5<br><sub>o 49% · u 51%</sub> | 9.4<br><sub>8,6,7,10,6</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>0,7,2,6,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>0,0,0,1,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.6 | 2.1 | 32.2 |
| Davion Mitchell | 91% | 35.0<br><sub>33,32,20,37,37</sub> | 13.3<br><sub>14,12,4,11,11</sub> | 11.5 · 12.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>3,2,3,2,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 8.1<br><sub>9,9,2,6,9</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>1,1,1,1,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.2 | 2.3 | 24.2 |
| Giannis Antetokounmpo | 97% | 34.2<br><sub>29,25,28,35,34</sub> | 25.8<br><sub>24,28,21,27,12</sub> | 25.5 · 25.5<br><sub>o 49% · u 51%</sub> | 12.3<br><sub>9,9,7,10,9</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>4,3,1,5,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 0.8<br><sub>1,2,2,3,0</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 1.0 | 1.1 | 3.3 | 43.5 |
| Klay Thompson | 99% | 25.2<br><sub>30,23,19,22,26</sub> | 12.7<br><sub>18,14,2,16,13</sub> | 12.5 · 13.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>1,3,2,1,1</sub> |  | 1.7<br><sub>2,1,2,0,1</sub> |  | 2.5<br><sub>4,3,0,3,4</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.5 | 0.6 | 1.0 | 16.4 |
| Pelle Larsson | 98% | 24.9<br><sub>33,24,18,25,18</sub> | 10.1<br><sub>20,11,4,13,10</sub> | 9.5 · 9.5<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>10,0,1,4,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>2,4,0,2,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.9<br><sub>2,2,0,1,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.7 | 0.2 | 1.5 | 15.4 |
| Andrew Wiggins | 88% | 17.4<br><sub>18,14,27,24,6</sub> | 7.0<br><sub>5,7,9,8,0</sub> | 5.5 · 5.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>1,1,3,2,0</sub> |  | 1.1<br><sub>3,1,0,0,1</sub> |  | 0.9<br><sub>1,1,1,2,0</sub> |  | 0.5 | 0.4 | 0.8 | 10.4 |
| Nikola Jovic | 96% | 16.7<br><sub>22,17,18,12,22</sub> | 6.3<br><sub>10,4,5,2,6</sub> |  | 2.8<br><sub>2,2,0,2,4</sub> |  | 2.1<br><sub>4,0,2,3,4</sub> |  | 0.8<br><sub>2,1,1,0,1</sub> |  | 0.4 | 0.3 | 0.9 | 11.2 |
| Ryan Conwell | 99% | 15.3<br><sub>15,13,18,26,4</sub> | 5.9<br><sub>3,8,3,9,0</sub> | 6.5 · 6.5<br><sub>o 44% · u 56%</sub> | 1.2<br><sub>1,1,2,1,0</sub> |  | 1.1<br><sub>4,0,4,2,0</sub> |  | 0.9<br><sub>1,2,1,2,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.1 | 0.7 | 8.2 |
| Myron Gardner | 67% | 14.1<br><sub>5,16,8,-,26</sub> | 5.0<br><sub>2,5,6,-,17</sub> |  | 3.2<br><sub>2,2,1,-,7</sub> |  | 0.9<br><sub>0,1,0,-,1</sub> |  | 0.7<br><sub>0,1,2,-,5</sub> |  | 0.5 | 0.3 | 0.7 | 9.2 |
| Bobby Portis | 99% | 12.8<br><sub>19,16,20,12,4</sub> | 5.9<br><sub>8,2,8,11,0</sub> | 5.5 · –<br><sub>o 56% · u 44%</sub> | 3.4<br><sub>4,4,2,4,0</sub> |  | 0.7<br><sub>1,1,2,1,1</sub> |  | 0.8<br><sub>2,0,2,3,0</sub> |  | 0.3 | 0.2 | 0.5 | 10.1 |
| Dru Smith | 76% | 11.8<br><sub>-,7,24,10,9</sub> | 3.3<br><sub>-,0,7,0,5</sub> |  | 1.5<br><sub>-,0,4,2,1</sub> |  | 1.8<br><sub>-,2,4,6,0</sub> |  | 0.2<br><sub>-,0,1,0,1</sub> |  | 0.8 | 0.2 | 0.7 | 6.7 |
| Simone Fontecchio | 48% | 7.5<br><sub>-,7,4,-,-</sub> | 3.5<br><sub>-,0,0,-,-</sub> |  | 1.3<br><sub>-,2,1,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.3 |
| Keshad Johnson | 52% | 6.1<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.5 |
| Nick Richards | 48% | 5.9<br><sub>-,7,4,-,-</sub> | 2.8<br><sub>-,2,0,-,-</sub> |  | 2.0<br><sub>-,2,1,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.1 | 0.2 | 0.5 | 5.1 |

</details>

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 35.2<br><sub>36,35,38,-,35</sub> | 34.9<br><sub>31,20,38,-,40</sub> | 31.5 · 31.5<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>2,4,4,-,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 6.8<br><sub>4,4,7,-,9</sub> | 5.5<br><sub>o 58% · u 42%</sub> | 2.1<br><sub>1,3,2,-,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.4 | 1.0 | 2.6 | 45.9 |
| Jared McCain | 99% | 31.4<br><sub>31,34,34,31,32</sub> | 19.4<br><sub>15,22,31,29,16</sub> | 17.5 · 18.5<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>4,5,5,5,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.2<br><sub>2,3,1,5,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 3.0<br><sub>2,4,5,5,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.2 | 1.5 | 24.8 |
| Isaiah Hartenstein | 72% | 29.2<br><sub>34,32,32,-,32</sub> | 10.1<br><sub>19,13,8,-,16</sub> | 10.5 · 9.5<br><sub>o 52% · u 48%</sub> | 11.3<br><sub>12,11,9,-,8</sub> | 11.5<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>2,6,2,-,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 0.4<br><sub>2,1,2,-,2</sub> | 0.5<br><sub>o 35% · u 65%</sub> | 1.0 | 0.8 | 1.7 | 25.2 |
| Aday Mara | 91% | 27.3<br><sub>30,31,25,29,30</sub> | 13.1<br><sub>16,25,13,13,13</sub> | 12.5 · 12.5<br><sub>o 49% · u 51%</sub> | 8.9<br><sub>7,7,10,6,11</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>6,7,0,2,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.1<br><sub>0,0,0,1,0</sub> |  | 0.6 | 1.8 | 1.6 | 24.5 |
| Kenrich Williams | 99% | 25.5<br><sub>26,32,28,24,23</sub> | 9.9<br><sub>14,10,2,10,5</sub> | 8.5 · 9.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>2,8,6,3,1</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>0,5,3,2,0</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.4<br><sub>2,2,0,1,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.2 | 0.7 | 16.4 |
| Bennett Stirtz | 99% | 24.5<br><sub>25,24,18,36,24</sub> | 10.9<br><sub>5,10,2,19,13</sub> | 8.5 · 8.5<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>2,5,1,5,4</sub> |  | 2.4<br><sub>3,3,2,8,1</sub> |  | 1.8<br><sub>1,2,0,3,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.2 | 0.7 | 16.0 |
| Alex Caruso | 58% | 24.3<br><sub>-,-,30,-,29</sub> | 10.7<br><sub>-,-,7,-,11</sub> | 10.5 · 10.5<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>-,-,2,-,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>-,-,5,-,6</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>-,-,0,-,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.3 | 0.5 | 1.2 | 17.5 |
| Micah Peavy | 76% | 15.2<br><sub>-,4,16,31,-</sub> | 3.8<br><sub>-,0,7,8,-</sub> |  | 3.1<br><sub>-,1,2,7,-</sub> |  | 0.7<br><sub>-,0,1,2,-</sub> |  | 0.3<br><sub>-,0,2,0,-</sub> |  | 0.5 | 0.2 | 0.5 | 7.6 |
| Nikola Topic | 96% | 15.1<br><sub>17,13,12,22,17</sub> | 6.0<br><sub>5,2,6,20,2</sub> |  | 1.9<br><sub>2,4,2,3,1</sub> |  | 2.6<br><sub>3,2,4,1,2</sub> |  | 0.5<br><sub>1,0,0,5,0</sub> |  | 0.6 | 0.1 | 1.3 | 10.4 |
| Nique Clifford | 96% | 14.5<br><sub>20,23,7,18,13</sub> | 4.5<br><sub>12,6,0,2,0</sub> |  | 2.3<br><sub>1,2,1,4,1</sub> |  | 0.9<br><sub>2,1,1,0,1</sub> |  | 0.3<br><sub>2,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.6 | 7.7 |
| Jaylin Williams | 52% | 13.8<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.5 | 9.1 |
| Josh Dix | 72% | 11.8<br><sub>16,11,-,26,4</sub> | 2.7<br><sub>0,0,-,8,0</sub> |  | 1.5<br><sub>5,0,-,6,0</sub> |  | 0.8<br><sub>2,1,-,1,0</sub> |  | 0.2<br><sub>0,0,-,2,0</sub> |  | 0.3 | 0.1 | 0.3 | 5.0 |
| Brooks Barnhizer | 66% | 7.2<br><sub>4,-,-,23,1</sub> | 2.4<br><sub>0,-,-,10,0</sub> |  | 1.7<br><sub>1,-,-,1,0</sub> |  | 0.5<br><sub>0,-,-,1,0</sub> |  | 0.1<br><sub>0,-,-,1,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.6 |

</details>


### NYK @ PHX
Out: Dillon Brooks (PHX), Mark Williams (PHX), OG Anunoby (NYK), Mohamed Diawara (NYK), Miles McBride (NYK), Landry Shamet (NYK)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.8–106.3 | NYK 58% | 1.74 / 2.35 | PHX +2.5 | 214.5 | PHX +1.5 covers 46%; o214.5 51% |
| Expected (weighted by chance each plays) | 109.1–107.1 | NYK 56% | 1.79 / 2.27 | PHX +2.5 | 215.5 | PHX +1.5 covers 47%; o214.5 53% |
| if Dejounte Murray plays | 109.3–108.1 | NYK 54% | 1.86 / 2.16 | PHX +1.5 | 217.5 | PHX +1.5 covers 49%; o214.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Nickel (NYK) | Day-To-Day | 70% | 8.3 | 3.1 | 0.3 | 0.6 | 0.3 | 0.3 | 0.2 | 0.3 | 4.0 | small |
| Dejounte Murray (PHX) | Questionable | 55% | 25.7 | 12.4 | 3.5 | 4.0 | 1.1 | 1.0 | 0.2 | 2.3 | 19.9 | full tables below |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 37.8<br><sub>-,38,38,36,39</sub> | 30.0<br><sub>-,29,32,27,23</sub> | 26.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>-,2,7,3,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 6.5<br><sub>-,7,5,7,6</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>-,2,1,1,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.2 | 3.1 | 39.8 |
| Mikal Bridges | 99% | 36.6<br><sub>36,40,38,36,33</sub> | 16.5<br><sub>14,27,0,27,14</sub> | 14.5 · –<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>6,1,6,0,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>5,4,5,2,0</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>2,7,0,3,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.2 | 0.6 | 1.6 | 23.7 |
| Karl-Anthony Towns | 99% | 35.4<br><sub>36,38,35,35,37</sub> | 22.3<br><sub>22,22,15,24,20</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 13.1<br><sub>19,15,11,13,13</sub> | 13.5<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>6,3,2,4,8</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.7 | 3.0 | 39.9 |
| Josh Hart | 99% | 35.4<br><sub>35,41,33,35,35</sub> | 11.3<br><sub>9,11,17,3,15</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 7.5<br><sub>8,7,10,11,7</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>4,9,3,6,6</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>2,1,3,1,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.3 | 1.8 | 24.0 |
| Jose Alvarado | 91% | 21.0<br><sub>29,16,24,16,13</sub> | 7.8<br><sub>10,6,9,7,2</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>3,1,3,2,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>5,0,1,4,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>2,2,1,1,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.2 | 1.0 | 12.9 |
| Jordan Clarkson | 88% | 17.5<br><sub>-,-,15,14,10</sub> | 7.9<br><sub>-,-,4,3,5</sub> |  | 2.3<br><sub>-,-,2,2,2</sub> |  | 1.2<br><sub>-,-,0,2,0</sub> |  | 0.7<br><sub>-,-,0,1,1</sub> |  | 0.4 | 0.1 | 0.9 | 11.4 |
| Tyler Kolek | 67% | 16.0<br><sub>20,10,2,1,-</sub> | 5.5<br><sub>13,0,0,0,-</sub> |  | 2.0<br><sub>1,2,1,0,-</sub> |  | 3.4<br><sub>2,2,1,0,-</sub> |  | 0.7<br><sub>3,0,0,0,-</sub> |  | 0.5 | 0.1 | 0.8 | 10.9 |
| Pacome Dadiet | 88% | 15.9<br><sub>14,17,10,6,3</sub> | 5.5<br><sub>12,2,4,2,0</sub> |  | 2.0<br><sub>0,1,1,1,0</sub> |  | 1.0<br><sub>1,1,0,0,0</sub> |  | 0.6<br><sub>3,0,0,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 8.5 |
| James Wiseman | 91% | 14.4<br><sub>12,8,10,13,8</sub> | 4.8<br><sub>2,5,2,2,6</sub> |  | 4.5<br><sub>2,2,2,5,2</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.6 | 0.8 | 10.0 |
| Dalton Knecht | 52% | 14.4<br><sub>17,-,-,1,-</sub> | 5.0<br><sub>3,-,-,0,-</sub> |  | 2.1<br><sub>3,-,-,0,-</sub> |  | 0.8<br><sub>0,-,-,0,-</sub> |  | 0.7<br><sub>1,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.5 | 7.9 |
| Andre Drummond | 38% | 13.7<br><sub>-,2,-,-,-</sub> | 4.0<br><sub>-,0,-,-,-</sub> |  | 5.8<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.6 | 0.8 | 10.6 |
| Jaden Akins | 38% | 9.1<br><sub>6,-,-,-,-</sub> | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 1.3 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 36.9<br><sub>37,28,38,39,38</sub> | 28.3<br><sub>40,26,31,32,36</sub> | 28.5 · –<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>4,2,5,1,1</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 5.5<br><sub>7,1,4,4,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>3,2,4,5,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.3 | 3.3 | 37.1 |
| Miles Bridges | 99% | 34.6<br><sub>38,27,38,35,40</sub> | 18.5<br><sub>23,8,16,21,33</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 6.5<br><sub>4,4,5,8,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>1,0,4,2,6</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>3,0,2,1,6</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.8 | 0.5 | 1.4 | 28.1 |
| Collin Gillespie | 99% | 27.9<br><sub>-,-,27,17,27</sub> | 12.4<br><sub>-,-,14,11,19</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>-,-,3,0,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 4.2<br><sub>-,-,5,2,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>-,-,4,2,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.2 | 1.5 | 20.0 |
| Jordan Goodwin | 99% | 26.1<br><sub>24,24,26,23,27</sub> | 9.6<br><sub>9,6,16,1,3</sub> |  | 5.0<br><sub>6,3,3,5,7</sub> |  | 2.6<br><sub>2,2,2,3,1</sub> |  | 1.6<br><sub>2,2,3,0,1</sub> |  | 1.2 | 0.3 | 0.8 | 17.2 |
| Ryan Dunn | 99% | 23.1<br><sub>18,21,23,29,20</sub> | 6.0<br><sub>4,6,7,14,3</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>1,5,5,7,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.4<br><sub>0,0,2,3,2</sub> |  | 0.7<br><sub>0,0,1,1,1</sub> |  | 0.9 | 0.5 | 0.7 | 12.2 |
| Oso Ighodaro | 99% | 23.1<br><sub>23,27,29,18,13</sub> | 5.8<br><sub>4,4,4,4,4</sub> |  | 4.9<br><sub>9,4,1,3,6</sub> |  | 2.3<br><sub>3,3,2,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.7 | 1.0 | 13.0 |
| Khaman Maluach | 99% | 22.6<br><sub>23,17,18,29,19</sub> | 7.3<br><sub>2,4,10,2,2</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>7,4,6,9,8</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 0.9<br><sub>1,0,0,2,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.1 | 1.1 | 15.3 |
| Luke Kennard | 99% | 20.1<br><sub>18,13,15,15,21</sub> | 7.4<br><sub>12,0,2,2,9</sub> |  | 2.1<br><sub>2,1,2,1,1</sub> |  | 1.6<br><sub>2,1,0,2,1</sub> |  | 1.1<br><sub>2,0,0,0,3</sub> |  | 0.5 | 0.1 | 0.7 | 11.1 |
| Jamaree Bouyea | 63% | 12.7<br><sub>15,31,-,2,-</sub> | 4.6<br><sub>6,11,-,0,-</sub> |  | 1.5<br><sub>1,4,-,0,-</sub> |  | 1.9<br><sub>4,2,-,0,-</sub> |  | 0.2<br><sub>0,1,-,0,-</sub> |  | 0.5 | 0.2 | 0.6 | 8.1 |
| Rasheer Fleming | 91% | 11.3<br><sub>13,22,4,5,6</sub> | 3.5<br><sub>1,7,0,0,0</sub> |  | 2.2<br><sub>5,5,1,1,2</sub> |  | 0.3<br><sub>0,1,0,0,0</sub> |  | 0.4<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.3 | 0.4 | 6.0 |
| Drew Timme | 88% | 11.0<br><sub>-,-,-,-,9</sub> | 3.9<br><sub>-,-,-,-,5</sub> |  | 1.9<br><sub>-,-,-,-,2</sub> |  | 0.8<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,1</sub> |  | 0.3 | 0.1 | 0.6 | 6.7 |
| Pat Spencer | 47% | 8.2<br><sub>-,9,-,-,-</sub> | 3.0<br><sub>-,7,-,-,-</sub> |  | 1.1<br><sub>-,1,-,-,-</sub> |  | 1.4<br><sub>-,1,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.4 |
| Duop Reath | 48% | 6.5<br><sub>-,4,-,-,-</sub> | 2.5<br><sub>-,0,-,-,-</sub> |  | 1.3<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.1 |

</details>

<details><summary>if Dejounte Murray plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson (NYK) | 99% | 37.7<br><sub>-,38,38,36,39</sub> | 29.9<br><sub>-,29,32,27,23</sub> | 26.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>-,2,7,3,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 6.5<br><sub>-,7,5,7,6</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>-,2,1,1,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.2 | 3.1 | 39.8 |
| Mikal Bridges (NYK) | 99% | 36.7<br><sub>36,40,38,36,33</sub> | 16.7<br><sub>14,27,0,27,14</sub> | 14.5 · –<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>6,1,6,0,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>5,4,5,2,0</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>2,7,0,3,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.2 | 0.6 | 1.6 | 23.9 |
| Karl-Anthony Towns (NYK) | 99% | 35.5<br><sub>36,38,35,35,37</sub> | 22.4<br><sub>22,22,15,24,20</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 13.1<br><sub>19,15,11,13,13</sub> | 13.5<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>6,3,2,4,8</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.7 | 3.0 | 40.1 |
| Josh Hart (NYK) | 99% | 35.4<br><sub>35,41,33,35,35</sub> | 11.3<br><sub>9,11,17,3,15</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 7.5<br><sub>8,7,10,11,7</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>4,9,3,6,6</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>2,1,3,1,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.3 | 1.8 | 24.0 |
| Jose Alvarado (NYK) | 91% | 21.0<br><sub>29,16,24,16,13</sub> | 7.9<br><sub>10,6,9,7,2</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>3,1,3,2,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>5,0,1,4,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>2,2,1,1,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.9 | 0.2 | 1.0 | 13.1 |
| Jordan Clarkson (NYK) | 88% | 17.5<br><sub>-,-,15,14,10</sub> | 7.9<br><sub>-,-,4,3,5</sub> |  | 2.3<br><sub>-,-,2,2,2</sub> |  | 1.2<br><sub>-,-,0,2,0</sub> |  | 0.7<br><sub>-,-,0,1,1</sub> |  | 0.5 | 0.1 | 0.9 | 11.4 |
| Tyler Kolek (NYK) | 67% | 15.9<br><sub>20,10,2,1,-</sub> | 5.6<br><sub>13,0,0,0,-</sub> |  | 2.0<br><sub>1,2,1,0,-</sub> |  | 3.4<br><sub>2,2,1,0,-</sub> |  | 0.7<br><sub>3,0,0,0,-</sub> |  | 0.5 | 0.1 | 0.9 | 11.0 |
| Pacome Dadiet (NYK) | 88% | 15.8<br><sub>14,17,10,6,3</sub> | 5.5<br><sub>12,2,4,2,0</sub> |  | 1.9<br><sub>0,1,1,1,0</sub> |  | 1.0<br><sub>1,1,0,0,0</sub> |  | 0.7<br><sub>3,0,0,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 8.4 |
| Dalton Knecht (NYK) | 52% | 14.4<br><sub>17,-,-,1,-</sub> | 5.0<br><sub>3,-,-,0,-</sub> |  | 2.1<br><sub>3,-,-,0,-</sub> |  | 0.7<br><sub>0,-,-,0,-</sub> |  | 0.7<br><sub>1,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.5 | 7.9 |
| James Wiseman (NYK) | 91% | 14.3<br><sub>12,8,10,13,8</sub> | 4.8<br><sub>2,5,2,2,6</sub> |  | 4.5<br><sub>2,2,2,5,2</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.6 | 0.8 | 9.9 |
| Andre Drummond (NYK) | 38% | 13.5<br><sub>-,2,-,-,-</sub> | 3.9<br><sub>-,0,-,-,-</sub> |  | 5.8<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.5 | 0.6 | 0.8 | 10.5 |
| Jaden Akins (NYK) | 38% | 9.0<br><sub>6,-,-,-,-</sub> | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 1.3 |
| Devin Booker (PHX) | 99% | 35.5<br><sub>37,28,38,39,38</sub> | 26.5<br><sub>40,26,31,32,36</sub> | 28.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>4,2,5,1,1</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 5.2<br><sub>7,1,4,4,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>3,2,4,5,5</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.2 | 3.0 | 34.9 |
| Miles Bridges (PHX) | 99% | 32.8<br><sub>38,27,38,35,40</sub> | 17.1<br><sub>23,8,16,21,33</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 6.2<br><sub>4,4,5,8,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>1,0,4,2,6</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>3,0,2,1,6</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.4 | 1.3 | 26.0 |
| Dejounte Murray (PHX) | 100% | 25.7<br><sub>31,17,22,30,21</sub> | 12.4<br><sub>18,3,9,23,9</sub> | 11.5 · – | 3.5<br><sub>5,2,0,2,1</sub> | 3.5 | 4.0<br><sub>5,3,1,6,3</sub> | 3.5 | 1.1<br><sub>0,1,1,3,1</sub> | 1.5 | 1.0 | 0.2 | 2.3 | 19.9 |
| Collin Gillespie (PHX) | 99% | 25.4<br><sub>-,-,27,17,27</sub> | 11.1<br><sub>-,-,14,11,19</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>-,-,3,0,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.7<br><sub>-,-,5,2,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>-,-,4,2,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.2 | 1.3 | 17.9 |
| Jordan Goodwin (PHX) | 99% | 23.0<br><sub>24,24,26,23,27</sub> | 8.1<br><sub>9,6,16,1,3</sub> |  | 4.4<br><sub>6,3,3,5,7</sub> |  | 2.2<br><sub>2,2,2,3,1</sub> |  | 1.3<br><sub>2,2,3,0,1</sub> |  | 1.1 | 0.2 | 0.8 | 14.7 |
| Ryan Dunn (PHX) | 99% | 20.7<br><sub>18,21,23,29,20</sub> | 5.6<br><sub>4,6,7,14,3</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>1,5,5,7,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>0,0,2,3,2</sub> |  | 0.6<br><sub>0,0,1,1,1</sub> |  | 0.8 | 0.4 | 0.6 | 11.2 |
| Khaman Maluach (PHX) | 99% | 20.7<br><sub>23,17,18,29,19</sub> | 6.8<br><sub>2,4,10,2,2</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 6.5<br><sub>7,4,6,9,8</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 0.7<br><sub>1,0,0,2,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.0 | 1.0 | 14.0 |
| Oso Ighodaro (PHX) | 99% | 20.0<br><sub>23,27,29,18,13</sub> | 5.1<br><sub>4,4,4,4,4</sub> |  | 4.2<br><sub>9,4,1,3,6</sub> |  | 1.9<br><sub>3,3,2,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.6 | 0.9 | 11.3 |
| Luke Kennard (PHX) | 99% | 17.0<br><sub>18,13,15,15,21</sub> | 6.1<br><sub>12,0,2,2,9</sub> |  | 1.8<br><sub>2,1,2,1,1</sub> |  | 1.3<br><sub>2,1,0,2,1</sub> |  | 0.8<br><sub>2,0,0,0,3</sub> |  | 0.4 | 0.1 | 0.6 | 9.2 |
| Jamaree Bouyea (PHX) | 63% | 8.5<br><sub>15,31,-,2,-</sub> | 3.1<br><sub>6,11,-,0,-</sub> |  | 1.1<br><sub>1,4,-,0,-</sub> |  | 1.2<br><sub>4,2,-,0,-</sub> |  | 0.1<br><sub>0,1,-,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.4 |
| Rasheer Fleming (PHX) | 91% | 8.0<br><sub>13,22,4,5,6</sub> | 2.6<br><sub>1,7,0,0,0</sub> |  | 1.6<br><sub>5,5,1,1,2</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.4 |
| Drew Timme (PHX) | 88% | 7.9<br><sub>-,-,-,-,9</sub> | 3.0<br><sub>-,-,-,-,5</sub> |  | 1.3<br><sub>-,-,-,-,2</sub> |  | 0.6<br><sub>-,-,-,-,1</sub> |  | 0.2<br><sub>-,-,-,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 4.9 |
| Pat Spencer (PHX) | 47% | 6.4<br><sub>-,9,-,-,-</sub> | 2.4<br><sub>-,7,-,-,-</sub> |  | 0.9<br><sub>-,1,-,-,-</sub> |  | 1.0<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 4.3 |
| Duop Reath (PHX) | 48% | 5.7<br><sub>-,4,-,-,-</sub> | 2.2<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-31/`._
