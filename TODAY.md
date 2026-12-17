# NBA model · Wed 16 Dec 2026 (US date)

Updated **Thu 17 Dec, 11:53 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-16/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| UTA @ CHI | player minutes | Buddy Hield projected 16 min; he's averaged 24 in his last 10 | minutes 16 vs 20 this season; new team (was GSW last season); teammates out: Awaka, Sellers, Wilson (~53 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| MIN to win | LAL @ MIN | draftkings | 1.90 | 1.74 | 1.98 | 50.6% | 57.4% | 57.4% | +9.1% | -3.8% | 2.0% |
| Jabari Smith Jr. PTS over 13.5 (14+) | MIL @ HOU | draftkings | 1.98 | 1.86 | 1.63 | 61.2% | 51.3% | 53.6% | +6.2% | +21.2% | 1.6% |
| Saddiq Bey PRA over 19.5 (20+) | NYK @ NOP | draftkings | 3.95 | 3.72 | 2.69 | 37.2% | 23.7% | 26.9% | +6.0% | +46.8% | 0.5% |
| Kevin Durant AST over 5.5 (6+) | MIL @ HOU | draftkings | 3.77 | 3.57 | 2.59 | 38.5% | 24.8% | 28.0% | +5.7% | +45.3% | 0.5% |
| Tari Eason PR over 19.5 (20+) | MIL @ HOU | draftkings | 3.91 | 3.72 | 2.73 | 36.6% | 23.9% | 26.9% | +5.2% | +43.3% | 0.4% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kel'el Ware AST over 3.5 (4+) | MIL @ HOU | draftkings | 14.60 | 11.59 | 6.32 | 15.8% | 6.4% | 8.6% | +25.9% | +131.2% | 0.5% |
| Amen Thompson AST over 7.5 (8+) | MIL @ HOU | draftkings | 25.00 | 20.58 | 11.75 | 8.5% | 3.7% | 4.9% | +21.6% | +112.7% | 0.2% |
| Kevin Durant PTS over 39.5 (40+) | MIL @ HOU | draftkings | 29.00 | 24.21 | 14.18 | 7.0% | 3.2% | 4.1% | +19.7% | +104.5% | 0.2% |
| Amen Thompson AST over 5.5 (6+) | MIL @ HOU | draftkings | 7.60 | 6.38 | 3.76 | 26.6% | 12.3% | 15.7% | +19.1% | +102.3% | 0.7% |
| Kevin Durant PTS over 34.5 (35+) | MIL @ HOU | draftkings | 13.60 | 11.76 | 7.27 | 13.8% | 6.9% | 8.5% | +15.5% | +87.0% | 0.3% |
| Kevin Durant AST over 7.5 (8+) | MIL @ HOU | draftkings | 11.60 | 10.25 | 6.56 | 15.3% | 8.1% | 9.8% | +13.2% | +77.0% | 0.3% |
| Marcus Smart STL over 2.5 (3+) | MIL @ HOU | draftkings | 13.00 | 11.72 | 7.78 | 12.8% | 7.2% | 8.5% | +10.8% | +67.1% | 0.2% |
| Brayden Burries AST over 5.5 (6+) | MIL @ HOU | draftkings | 10.90 | 10.02 | 6.88 | 14.5% | 8.6% | 10.0% | +8.8% | +58.3% | 0.2% |
| Jabari Smith Jr. PR over 34.5 (35+) | MIL @ HOU | draftkings | 18.60 | 17.15 | 11.85 | 8.4% | 5.0% | 5.8% | +8.5% | +57.0% | 0.1% |
| Jabari Smith Jr. PR over 29.5 (30+) | MIL @ HOU | draftkings | 8.20 | 7.56 | 5.23 | 19.1% | 11.4% | 13.2% | +8.4% | +56.6% | 0.3% |
| Tyler Herro AST over 7.5 (8+) | MIL @ HOU | draftkings | 8.30 | 7.66 | 5.30 | 18.9% | 11.3% | 13.1% | +8.3% | +56.5% | 0.3% |
| Tari Eason PR over 24.5 (25+) | MIL @ HOU | draftkings | 9.60 | 8.88 | 6.17 | 16.2% | 9.7% | 11.3% | +8.1% | +55.5% | 0.2% |
| Saddiq Bey REB over 5.5 (6+) | NYK @ NOP | draftkings | 6.48 | 6.00 | 4.18 | 23.9% | 14.4% | 16.7% | +8.0% | +55.0% | 0.4% |
| Saddiq Bey PRA over 24.5 (25+) | NYK @ NOP | draftkings | 9.50 | 8.81 | 6.15 | 16.2% | 9.8% | 11.3% | +7.8% | +54.4% | 0.2% |
| Jabari Smith Jr. AST over 3.5 (4+) | MIL @ HOU | draftkings | 9.80 | 9.11 | 6.39 | 15.7% | 9.5% | 11.0% | +7.6% | +53.4% | 0.2% |
| Luka Doncic PA over 59.5 (60+) | LAL @ MIN | draftkings | 18.80 | 17.57 | 12.46 | 8.0% | 5.0% | 5.7% | +7.0% | +50.9% | 0.1% |
| Tari Eason REB over 9.5 (10+) | MIL @ HOU | draftkings | 10.40 | 9.73 | 6.91 | 14.5% | 9.0% | 10.3% | +6.9% | +50.4% | 0.2% |
| Jusuf Nurkic PTS over 14.5 (15+) | UTA @ CHI | draftkings | 9.70 | 9.09 | 6.48 | 15.4% | 9.6% | 11.0% | +6.7% | +49.7% | 0.2% |
| SAC to win | SAC @ OKC | playup | 7.25 | 6.80 | 5.02 | 19.9% | 14.7% | 14.7% | +6.6% | +44.5% | 0.3% |
| Kevin Durant AST over 9.5 (10+) | MIL @ HOU | draftkings | 30.00 | 28.17 | 20.26 | 4.9% | 3.1% | 3.5% | +6.3% | +48.1% | 0.1% |
| Kevin Durant PTS over 29.5 (30+) | MIL @ HOU | draftkings | 5.71 | 5.37 | 3.86 | 25.9% | 16.4% | 18.6% | +6.3% | +48.0% | 0.3% |
| Marcus Smart STL over 1.5 (2+) | MIL @ HOU | draftkings | 4.45 | 4.19 | 3.03 | 33.1% | 21.0% | 23.8% | +6.1% | +47.1% | 0.4% |
| Amen Thompson STL over 2.5 (3+) | MIL @ HOU | draftkings | 7.40 | 6.99 | 5.06 | 19.8% | 12.6% | 14.3% | +5.9% | +46.1% | 0.2% |
| Shai Gilgeous-Alexander AST over 9.5 (10+) | SAC @ OKC | draftkings | 10.70 | 10.14 | 7.40 | 13.5% | 8.7% | 9.9% | +5.5% | +44.6% | 0.1% |
| Saddiq Bey REB over 7.5 (8+) | NYK @ NOP | draftkings | 19.20 | 18.25 | 13.42 | 7.4% | 4.9% | 5.5% | +5.2% | +43.0% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Saddiq Bey REB over 4.5 (5+) | NYK @ NOP | draftkings | 3.72 | 3.54 | 2.61 | 38.4% | 25.1% | 28.2% | +5.1% | +42.7% | 0.5% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kel'el Ware AST over 1.5 (2+) | MIL @ HOU | draftkings | 2.64 | 2.44 | 1.69 | 59.1% | 35.4% | 41.0% | +8.2% | +56.1% | 1.3% |
| Amen Thompson AST over 3.5 (4+) | MIL @ HOU | draftkings | 2.40 | 2.28 | 1.67 | 59.8% | 38.9% | 43.9% | +5.3% | +43.5% | 0.9% |
| Saddiq Bey PTS over 8.5 (9+) | NYK @ NOP | ladbrokes_au | 1.88 | 1.78 | 1.44 | 69.5% | 51.9% | 56.0% | +5.2% | +30.4% | 1.5% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| UTA @ CHI | Thu 17 Dec 12:00 | 115.9–122.3 | UTA 32% | 3.09 / 1.48 | CHI -6.5 | 237.5 | CHI +1.5 covers 70%; o236.5 53% |
| MIA @ MEM | Thu 17 Dec 12:00 | 116.6–116.8 | MIA 49% | 2.04 / 1.96 | MEM +0.5 | 233.5 | MEM +1.5 covers 54%; o228.5 60% |
| NYK @ NOP | Thu 17 Dec 12:00 | 116.6–108.1 | NYK 73% | 1.38 / 3.66 | NOP +8.5 | 224.5 | NOP +6.5 covers 44%; o226.5 46% |
| SAC @ OKC | Thu 17 Dec 12:00 | 106.6–118.6 | SAC 20% | 5.02 / 1.25 | OKC -11.5 | 225.5 | OKC -15.5 covers 40%; o224.5 52% |
| MIL @ HOU | Thu 17 Dec 12:30 | 105.4–121.3 | MIL 13% | 7.77 / 1.15 | HOU -15.5 | 226.5 | HOU -16.5 covers 49%; o231.5 40% |
| LAL @ MIN | Thu 17 Dec 13:30 | 112.4–112.3 | LAL 50% | 1.99 / 2.01 | MIN +0.5 | 224.5 | MIN -1.5 covers 46%; o225.5 48% |

### UTA @ CHI
Out: Tobe Awaka (CHI), Jaylin Sellers (CHI), Caleb Wilson (CHI), Josh Green (UTA), Darryn Peterson (UTA)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tre Jones PTS under 12.5 | UTA @ CHI | draftkings | 1.92 | 1.86 | 1.63 | 61.5% | 51.5% | 53.8% | +3.2% | +17.9% | 0.9% |
| Jusuf Nurkic PTS over 7.5 (8+) | UTA @ CHI | pointsbetau | 2.00 | 1.98 | 1.62 | 61.6% | 47.1% | 50.5% | +1.1% | +23.3% | 0.3% |
| Jusuf Nurkic PR over 16.5 (17+) | UTA @ CHI | draftkings | 1.96 | 1.95 | 1.60 | 62.5% | 47.8% | 51.2% | +0.5% | +22.5% | 0.1% |
| Lauri Markkanen PTS under 19.5 | UTA @ CHI | sportsbet | 1.96 | 1.96 | 1.83 | 54.7% | 49.9% | 51.0% | +0.1% | +7.2% | 0.0% |

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 100% | 35.1<br><sub>40,36,36,32,38</sub> | 20.4<br><sub>19,22,26,12,25</sub> | 19.5 · 19.5<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>3,5,4,2,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.8<br><sub>3,7,13,8,8</sub> | 7.5<br><sub>o 42% · u 58%</sub> | 2.3<br><sub>1,1,4,0,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 2.9 | 31.1 |
| Lauri Markkanen | 100% | 31.7<br><sub>-,-,29,23,35</sub> | 19.7<br><sub>-,-,24,9,19</sub> | 19.5 · 19.5<br><sub>o 49% · u 51%</sub> | 6.4<br><sub>-,-,5,4,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>-,-,0,2,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>-,-,3,0,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.5 | 1.6 | 27.9 |
| Ace Bailey | 100% | 30.6<br><sub>38,32,36,18,33</sub> | 13.6<br><sub>13,23,14,8,17</sub> | 13.5 · 13.5<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>8,5,2,3,3</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>4,2,1,0,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>1,2,2,0,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.8 | 1.4 | 20.5 |
| Svi Mykhailiuk | 100% | 25.8<br><sub>-,-,-,18,25</sub> | 9.2<br><sub>-,-,-,9,6</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>-,-,-,0,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>-,-,-,1,2</sub> |  | 1.6<br><sub>-,-,-,3,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.1 | 1.1 | 14.2 |
| Jusuf Nurkic | 100% | 23.9<br><sub>22,19,22,25,21</sub> | 9.5<br><sub>5,6,8,15,2</sub> | 7.5 · 7.5<br><sub>o 51% · u 49%</sub> | 9.9<br><sub>4,8,11,11,9</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 5.3<br><sub>2,7,6,6,6</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 0.5<br><sub>0,0,0,1,0</sub> |  | 1.1 | 0.6 | 2.3 | 24.8 |
| Brice Sensabaugh | 99% | 22.5<br><sub>28,34,24,30,22</sub> | 12.1<br><sub>12,19,13,35,6</sub> | 10.5 · 10.5<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>0,4,3,9,6</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>3,0,3,0,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>2,3,3,6,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.2 | 1.5 | 17.3 |
| Jaren Jackson Jr. | 98% | 20.8<br><sub>-,-,-,-,17</sub> | 12.9<br><sub>-,-,-,-,13</sub> | 12.5 · 12.5<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>-,-,-,-,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>-,-,-,-,1</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 0.9 | 0.9 | 1.8 | 18.6 |
| Jaxson Hayes | 96% | 20.4<br><sub>25,26,26,19,21</sub> | 7.9<br><sub>16,18,19,5,16</sub> | 8.5 · 9.5<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>10,9,2,9,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>3,2,4,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.9 | 1.0 | 14.8 |
| Cam Thomas | 96% | 13.2<br><sub>19,14,18,9,12</sub> | 7.0<br><sub>17,4,8,7,10</sub> |  | 1.5<br><sub>0,2,4,1,2</sub> |  | 1.7<br><sub>2,3,3,1,2</sub> |  | 0.7<br><sub>2,1,0,1,2</sub> |  | 0.4 | 0.1 | 0.9 | 10.2 |
| Isaiah Collier | 52% | 11.1<br><sub>-,18,-,10,-</sub> | 4.5<br><sub>-,11,-,3,-</sub> |  | 1.6<br><sub>-,4,-,1,-</sub> |  | 3.1<br><sub>-,5,-,5,-</sub> |  | 0.2<br><sub>-,2,-,1,-</sub> |  | 0.5 | 0.1 | 1.0 | 9.1 |
| Josh Okogie | 99% | 11.0<br><sub>17,13,6,14,6</sub> | 3.0<br><sub>5,2,0,0,0</sub> |  | 1.6<br><sub>3,0,0,2,1</sub> |  | 0.7<br><sub>1,3,0,3,2</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.2 | 0.5 | 5.4 |
| Kyle Filipowski | 71% | 9.4<br><sub>13,16,8,5,-</sub> | 4.8<br><sub>0,10,2,7,-</sub> |  | 3.1<br><sub>4,7,2,1,-</sub> |  | 1.1<br><sub>0,0,0,1,-</sub> |  | 0.3<br><sub>0,1,0,1,-</sub> |  | 0.4 | 0.2 | 0.7 | 9.0 |
| Mo Bamba | 52% | 8.7<br><sub>-,3,-,5,-</sub> | 2.8<br><sub>-,0,-,2,-</sub> |  | 3.1<br><sub>-,0,-,1,-</sub> |  | 0.5<br><sub>-,0,-,1,-</sub> |  | 0.1<br><sub>-,0,-,0,-</sub> |  | 0.2 | 0.7 | 0.4 | 6.3 |

</details>

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell | 100% | 28.2<br><sub>-,-,26,-,34</sub> | 20.4<br><sub>-,-,14,-,34</sub> | 23.5 · 23.5<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>-,-,1,-,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>-,-,2,-,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>-,-,1,-,5</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.2 | 1.8 | 25.8 |
| Matas Buzelis | 100% | 26.5<br><sub>30,21,26,37,22</sub> | 16.0<br><sub>16,8,10,18,12</sub> | 15.5 · 15.5<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>4,4,2,8,5</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>3,3,5,2,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>1,2,2,3,0</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.7 | 1.2 | 1.7 | 23.2 |
| Josh Giddey | 100% | 26.5<br><sub>26,-,32,26,30</sub> | 12.3<br><sub>12,-,18,9,14</sub> | 12.5 · 12.5<br><sub>o 48% · u 52%</sub> | 6.5<br><sub>7,-,8,3,8</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 8.3<br><sub>5,-,4,11,7</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>2,-,3,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.6 | 2.4 | 27.2 |
| Isaac Okoro | 100% | 24.7<br><sub>18,19,34,28,27</sub> | 8.9<br><sub>5,1,9,18,12</sub> | 8.5 · 8.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>0,4,3,7,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.9<br><sub>3,2,2,2,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.0<br><sub>1,0,1,3,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.5 | 0.8 | 14.0 |
| Jalen Smith | 100% | 24.4<br><sub>26,18,24,24,29</sub> | 12.4<br><sub>13,2,14,4,4</sub> | 11.5 · 11.5<br><sub>o 50% · u 50%</sub> | 7.6<br><sub>10,5,9,10,7</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>4,1,1,4,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.8<br><sub>2,0,3,0,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.9 | 1.1 | 22.1 |
| Nic Claxton | 99% | 19.1<br><sub>17,18,24,24,25</sub> | 7.9<br><sub>4,11,5,15,6</sub> | 7.5 · 6.5<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>5,3,6,5,6</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>0,0,2,0,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 0.8 | 14.6 |
| Tre Jones | 99% | 19.0<br><sub>19,24,20,25,18</sub> | 11.6<br><sub>13,10,17,11,13</sub> | 12.5 · 12.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>4,5,3,0,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 4.1<br><sub>1,6,1,5,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.9 | 0.2 | 1.1 | 18.2 |
| Patrick Williams | 98% | 16.7<br><sub>14,18,18,16,22</sub> | 6.2<br><sub>6,5,0,3,10</sub> | 5.5 · 5.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>1,1,1,0,5</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>0,2,3,2,0</sub> |  | 0.8<br><sub>2,1,0,1,2</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.4 | 0.8 | 10.1 |
| Buddy Hield | 97% | 15.7<br><sub>30,16,22,18,13</sub> | 8.8<br><sub>17,11,10,14,6</sub> |  | 2.5<br><sub>8,1,5,3,2</sub> |  | 1.4<br><sub>1,0,1,1,1</sub> |  | 1.6<br><sub>5,3,1,4,2</sub> |  | 0.7 | 0.2 | 0.7 | 12.7 |
| Noa Essengue | 98% | 12.6<br><sub>25,19,13,15,20</sub> | 6.0<br><sub>9,6,9,4,9</sub> |  | 2.8<br><sub>4,3,2,3,2</sub> |  | 0.7<br><sub>0,1,0,1,2</sub> |  | 0.6<br><sub>1,2,1,0,1</sub> |  | 0.6 | 0.2 | 0.7 | 9.6 |
| Jordan Hawkins | 91% | 12.5<br><sub>21,12,-,28,-</sub> | 6.5<br><sub>0,3,-,19,-</sub> |  | 1.5<br><sub>1,1,-,1,-</sub> |  | 1.0<br><sub>2,3,-,0,-</sub> |  | 0.8<br><sub>0,0,-,3,-</sub> |  | 0.4 | 0.2 | 0.5 | 9.0 |
| Zach Collins | 48% | 8.0<br><sub>3,12,-,-,-</sub> | 3.5<br><sub>5,7,-,-,-</sub> |  | 2.3<br><sub>1,1,-,-,-</sub> |  | 0.9<br><sub>1,0,-,-,-</sub> |  | 0.2<br><sub>1,1,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 6.8 |
| Leonard Miller | 52% | 8.0<br><sub>9,12,-,-,-</sub> | 4.0<br><sub>4,2,-,-,-</sub> |  | 2.2<br><sub>4,2,-,-,-</sub> |  | 0.6<br><sub>2,1,-,-,-</sub> |  | 0.3<br><sub>1,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 6.8 |
| Dailyn Swain | 52% | 6.4<br><sub>3,24,-,-,-</sub> | 2.9<br><sub>0,12,-,-,-</sub> |  | 0.9<br><sub>0,2,-,-,-</sub> |  | 0.9<br><sub>1,3,-,-,-</sub> |  | 0.2<br><sub>0,2,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.7 |
| Orlando Robinson | 25% | 6.1<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.3 |
| Drew Peterson | 47% | 5.0<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 2.8 |

</details>


### MIA @ MEM
Out: Cameron Boozer (MEM), GG Jackson (MEM), Ty Jerome (MEM)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaylen Wells PTS over 9.5 (10+) | MIA @ MEM | sportsbet | 2.00 | 1.96 | 1.75 | 57.3% | 49.0% | 50.9% | +1.9% | +14.5% | 0.5% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 116.6–116.8 | MIA 49% | 2.04 / 1.96 | MEM +0.5 | 233.5 | MEM +1.5 covers 54%; o228.5 60% |
| Expected (weighted by chance each plays) | 116.5–116.7 | MIA 49% | 2.06 / 1.95 | MEM +0.5 | 232.5 | MEM +1.5 covers 54%; o228.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Lawson Lovering (MEM) | Day-To-Day | 70% | 6.1 | 2.0 | 1.6 | 0.3 | 0.0 | 0.2 | 0.2 | 0.4 | 3.9 | small |

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell | 100% | 35.1<br><sub>37,34,24,38,35</sub> | 14.1<br><sub>16,11,7,15,10</sub> | 13.5 · 13.5<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>2,2,3,1,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 8.2<br><sub>12,8,5,7,14</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>2,1,1,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.1 | 0.4 | 2.5 | 24.9 |
| Bam Adebayo | 100% | 34.2<br><sub>35,34,23,31,35</sub> | 19.0<br><sub>23,20,20,11,30</sub> | 18.5 · 18.5<br><sub>o 51% · u 49%</sub> | 9.4<br><sub>13,1,11,14,7</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 3.7<br><sub>9,1,6,2,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>2,1,3,0,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.3 | 0.8 | 1.6 | 32.1 |
| Giannis Antetokounmpo | 100% | 33.3<br><sub>34,-,27,33,33</sub> | 26.6<br><sub>29,-,21,23,28</sub> | 28.5 · 27.5<br><sub>o 49% · u 51%</sub> | 12.5<br><sub>13,-,4,16,13</sub> | 12.5<br><sub>o 46% · u 54%</sub> | 5.5<br><sub>3,-,7,7,10</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 0.5<br><sub>1,-,0,1,0</sub> | 0.5<br><sub>o 40% · u 60%</sub> | 1.1 | 1.2 | 3.4 | 44.6 |
| Pelle Larsson | 100% | 26.8<br><sub>17,29,23,-,28</sub> | 10.6<br><sub>0,14,10,-,7</sub> | 9.5 · 9.5<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>1,6,1,-,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.9<br><sub>2,2,1,-,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0<br><sub>0,0,0,-,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.9 | 0.3 | 1.6 | 16.6 |
| Klay Thompson | 100% | 25.2<br><sub>29,19,23,22,28</sub> | 12.9<br><sub>18,6,12,15,14</sub> | 13.5 · 13.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>4,1,4,1,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.0<br><sub>1,4,5,0,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 2.5<br><sub>3,0,4,3,4</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.7 | 1.0 | 16.9 |
| Andrew Wiggins | 99% | 20.0<br><sub>18,21,22,19,18</sub> | 7.7<br><sub>8,10,12,5,6</sub> | 7.5 · 7.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>1,5,3,0,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>0,2,3,0,0</sub> |  | 0.9<br><sub>1,2,2,1,0</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.6 | 0.7 | 0.9 | 11.7 |
| Ryan Conwell | 98% | 19.6<br><sub>27,20,19,28,20</sub> | 7.9<br><sub>13,8,19,17,9</sub> | 7.5 · 7.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>2,3,0,4,0</sub> |  | 1.3<br><sub>3,1,1,0,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>3,2,5,4,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.7 | 0.1 | 0.9 | 11.2 |
| Bobby Portis | 99% | 14.8<br><sub>14,17,21,15,15</sub> | 6.2<br><sub>8,11,10,12,3</sub> | 6.5 · 6.5<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>8,6,5,7,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>1,0,0,0,0</sub> |  | 0.8<br><sub>2,1,2,4,1</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 0.4 | 0.3 | 0.6 | 11.3 |
| Nikola Jovic | 82% | 13.2<br><sub>13,27,13,17,16</sub> | 5.0<br><sub>0,12,8,6,15</sub> |  | 2.4<br><sub>1,5,2,4,2</sub> |  | 1.6<br><sub>3,9,3,1,0</sub> |  | 0.6<br><sub>0,2,2,2,4</sub> |  | 0.4 | 0.3 | 0.7 | 9.0 |
| Dru Smith | 63% | 11.1<br><sub>-,3,23,10,13</sub> | 3.7<br><sub>-,0,6,0,3</sub> |  | 1.6<br><sub>-,0,4,1,2</sub> |  | 1.5<br><sub>-,0,6,0,0</sub> |  | 0.3<br><sub>-,0,0,0,1</sub> |  | 0.7 | 0.2 | 0.6 | 6.8 |
| Myron Gardner | 72% | 8.7<br><sub>15,15,3,27,-</sub> | 2.7<br><sub>10,6,0,0,-</sub> |  | 2.0<br><sub>0,4,0,7,-</sub> |  | 0.6<br><sub>0,0,0,3,-</sub> |  | 0.2<br><sub>2,0,0,0,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.3 |
| Tim Hardaway Jr. | 30% | 8.3<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.8 |
| Simone Fontecchio | 48% | 7.8<br><sub>-,17,8,-,-</sub> | 3.6<br><sub>-,10,6,-,-</sub> |  | 1.4<br><sub>-,3,0,-,-</sub> |  | 0.6<br><sub>-,1,1,-,-</sub> |  | 0.4<br><sub>-,2,2,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.5 |
| Keshad Johnson | 52% | 5.9<br><sub>-,-,6,-,-</sub> | 2.5<br><sub>-,-,0,-,-</sub> |  | 1.4<br><sub>-,-,2,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.2 |
| Nick Richards | 43% | 5.7<br><sub>-,4,7,-,-</sub> | 2.4<br><sub>-,2,8,-,-</sub> |  | 2.1<br><sub>-,2,3,-,-</sub> |  | 0.3<br><sub>-,0,1,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 4.8 |
| Vladislav Goldin | 38% | 5.3<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.4 | 0.4 | 4.1 |
| Tre Donaldson | 38% | 5.2<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.8 | 2.7 |

</details>

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 100% | 31.4<br><sub>32,28,34,30,36</sub> | 19.9<br><sub>12,9,17,25,44</sub> | 20.5 · 20.5<br><sub>o 49% · u 51%</sub> | 8.1<br><sub>10,8,8,11,6</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>3,2,4,7,6</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.5<br><sub>2,1,3,6,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.5 | 2.5 | 32.1 |
| Cam Spencer | 100% | 31.1<br><sub>28,32,37,29,35</sub> | 16.9<br><sub>10,24,15,25,12</sub> | 17.5 · 16.5<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>7,5,6,3,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 7.4<br><sub>5,7,6,8,6</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>2,5,1,5,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.2 | 1.9 | 27.8 |
| Jaylen Wells | 100% | 25.5<br><sub>23,26,26,20,23</sub> | 11.3<br><sub>10,9,7,8,6</sub> | 9.5 · 9.5<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>3,6,4,4,0</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>2,1,1,3,2</sub> |  | 1.7<br><sub>2,2,1,2,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.7 | 0.2 | 0.8 | 16.2 |
| Kris Murray | 100% | 24.7<br><sub>30,27,23,28,26</sub> | 6.3<br><sub>3,9,5,8,4</sub> | 6.5 · 6.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>7,7,1,9,5</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>0,4,1,3,4</sub> |  | 0.6<br><sub>0,1,1,1,0</sub> |  | 1.0 | 0.5 | 0.8 | 12.5 |
| Zach Edey | 100% | 22.5<br><sub>22,22,19,23,26</sub> | 10.4<br><sub>8,9,5,19,10</sub> | 9.5 · 9.5<br><sub>o 52% · u 48%</sub> | 8.4<br><sub>5,7,11,8,6</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.1<br><sub>0,1,1,2,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 1.4 | 19.9 |
| Jerami Grant | 99% | 21.8<br><sub>-,-,-,17,25</sub> | 11.7<br><sub>-,-,-,7,18</sub> | 11.5 · 11.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>-,-,-,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.5<br><sub>-,-,-,2,2</sub> |  | 1.6<br><sub>-,-,-,1,4</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.5 | 0.5 | 1.2 | 15.4 |
| Taylor Hendricks | 98% | 18.9<br><sub>22,18,28,21,14</sub> | 8.6<br><sub>12,8,10,6,6</sub> |  | 3.8<br><sub>4,5,7,2,2</sub> |  | 1.0<br><sub>0,0,2,0,0</sub> |  | 0.9<br><sub>2,1,0,0,1</sub> |  | 0.7 | 0.4 | 1.0 | 13.3 |
| Isaiah Stewart | 99% | 18.5<br><sub>18,21,20,19,20</sub> | 9.3<br><sub>6,13,8,10,15</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>5,7,6,4,8</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>0,2,0,0,1</sub> |  | 0.6<br><sub>0,0,0,1,2</sub> |  | 0.3 | 1.0 | 1.1 | 14.6 |
| Javon Small | 99% | 17.5<br><sub>16,8,11,19,14</sub> | 9.1<br><sub>4,6,5,17,13</sub> |  | 2.7<br><sub>3,3,3,5,1</sub> |  | 3.8<br><sub>1,1,3,9,7</sub> |  | 1.1<br><sub>1,0,1,3,1</sub> |  | 0.6 | 0.2 | 1.2 | 15.7 |
| Scotty Pippen Jr. | 98% | 15.4<br><sub>-,-,19,14,10</sub> | 8.0<br><sub>-,-,11,6,6</sub> |  | 2.1<br><sub>-,-,1,3,0</sub> |  | 2.6<br><sub>-,-,1,3,1</sub> |  | 0.8<br><sub>-,-,2,0,2</sub> |  | 0.8 | 0.2 | 1.4 | 12.8 |
| Jahmai Mashack | 88% | 13.2<br><sub>16,23,11,11,11</sub> | 3.1<br><sub>5,0,0,0,1</sub> |  | 1.7<br><sub>4,4,2,2,2</sub> |  | 1.4<br><sub>3,0,2,1,0</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.3 | 0.8 | 6.3 |
| Olivier-Maxence Prosper | 67% | 9.6<br><sub>-,6,12,4,-</sub> | 4.7<br><sub>-,0,8,3,-</sub> |  | 1.9<br><sub>-,2,1,0,-</sub> |  | 0.5<br><sub>-,0,0,0,-</sub> |  | 0.4<br><sub>-,0,1,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 7.0 |

</details>


### NYK @ NOP
Out: Bennedict Mathurin (NOP), Karlo Matkovic (NOP), Jaron Pierre Jr. (NOP), Jordan Clarkson (NYK), Mohamed Diawara (NYK), Miles McBride (NYK)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Yves Missi PTS over 4.5 (5+) | NYK @ NOP | draftkings | 2.19 | 2.13 | 2.07 | 48.2% | 46.5% | 46.9% | +2.6% | +5.7% | 0.6% |
| Saddiq Bey PTS over 9.5 (10+) | NYK @ NOP | draftkings | 1.98 | 1.97 | 1.61 | 61.9% | 47.2% | 50.7% | +0.4% | +22.7% | 0.1% |
| Saddiq Bey PA over 11.5 (12+) | NYK @ NOP | draftkings | 1.99 | 1.98 | 1.62 | 61.6% | 47.0% | 50.4% | +0.3% | +22.5% | 0.1% |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 100% | 35.3<br><sub>38,38,37,37,36</sub> | 28.3<br><sub>13,37,22,24,17</sub> | 27.5 · 27.5<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>3,3,1,3,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 6.2<br><sub>9,7,5,6,3</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>1,3,1,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.2 | 2.6 | 37.5 |
| Mikal Bridges | 100% | 33.8<br><sub>35,31,33,38,41</sub> | 14.4<br><sub>16,11,20,16,30</sub> | 13.5 · 13.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>3,2,4,7,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>2,8,2,4,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>4,1,1,4,6</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.7 | 1.3 | 21.7 |
| OG Anunoby | 100% | 33.7<br><sub>37,-,-,26,31</sub> | 17.5<br><sub>20,-,-,21,17</sub> | 16.5 · 17.5<br><sub>o 51% · u 49%</sub> | 5.7<br><sub>12,-,-,8,5</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>7,-,-,1,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.4<br><sub>3,-,-,7,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.5 | 1.1 | 1.5 | 25.4 |
| Karl-Anthony Towns | 100% | 32.5<br><sub>-,33,38,31,28</sub> | 21.0<br><sub>-,20,33,15,17</sub> | 21.5 · 21.5<br><sub>o 48% · u 52%</sub> | 12.8<br><sub>-,13,10,15,13</sub> | 12.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>-,2,6,1,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>-,1,3,0,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 1.0 | 2.6 | 37.8 |
| Josh Hart | 100% | 31.4<br><sub>35,34,27,32,27</sub> | 10.0<br><sub>17,15,11,2,4</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 6.8<br><sub>5,8,2,5,7</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>3,4,5,1,9</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>5,3,1,0,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.3 | 1.4 | 21.5 |
| Landry Shamet | 99% | 30.5<br><sub>28,34,35,26,34</sub> | 11.3<br><sub>11,15,15,3,19</sub> | 10.5 · 10.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>3,2,7,2,5</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>3,2,1,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>2,3,4,1,5</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.8 | 0.2 | 0.9 | 15.9 |
| Tyler Kolek | 67% | 13.2<br><sub>-,-,-,17,12</sub> | 4.5<br><sub>-,-,-,11,3</sub> |  | 1.7<br><sub>-,-,-,1,2</sub> |  | 3.5<br><sub>-,-,-,4,4</sub> |  | 0.4<br><sub>-,-,-,1,0</sub> |  | 0.5 | 0.1 | 0.8 | 9.7 |
| James Wiseman | 76% | 11.7<br><sub>19,2,-,6,17</sub> | 4.3<br><sub>6,0,-,1,6</sub> |  | 3.9<br><sub>3,1,-,3,6</sub> |  | 0.5<br><sub>1,0,-,0,2</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.8 | 0.7 | 8.7 |
| Andre Drummond | 76% | 11.4<br><sub>-,13,10,12,-</sub> | 3.5<br><sub>-,6,0,2,-</sub> |  | 5.3<br><sub>-,5,1,5,-</sub> |  | 0.7<br><sub>-,1,0,0,-</sub> |  | 0.1<br><sub>-,0,0,0,-</sub> |  | 0.4 | 0.6 | 0.6 | 9.4 |
| Jose Alvarado | 72% | 11.3<br><sub>10,9,11,6,-</sub> | 4.2<br><sub>0,0,5,0,-</sub> |  | 1.3<br><sub>1,0,0,0,-</sub> |  | 1.8<br><sub>2,0,2,0,-</sub> |  | 0.5<br><sub>0,0,1,0,-</sub> |  | 0.6 | 0.1 | 0.7 | 7.3 |
| Pacome Dadiet | 58% | 7.6<br><sub>-,-,4,-,2</sub> | 2.8<br><sub>-,-,0,-,0</sub> |  | 1.1<br><sub>-,-,0,-,0</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.5 |
| Jaden Akins | 30% | 6.9<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.4 | 0.9 |
| Dalton Knecht | 52% | 6.5<br><sub>-,-,3,-,4</sub> | 2.4<br><sub>-,-,0,-,0</sub> |  | 1.1<br><sub>-,-,0,-,0</sub> |  | 0.4<br><sub>-,-,0,-,1</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.1 | 0.2 | 3.9 |
| Tyler Nickel | 63% | 5.8<br><sub>-,6,-,-,-</sub> | 2.3<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.9 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. | 100% | 34.7<br><sub>-,-,42,34,33</sub> | 18.3<br><sub>-,-,21,28,13</sub> | 18.5 · 18.5<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>-,-,13,7,2</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>-,-,2,1,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 2.8<br><sub>-,-,3,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.4 | 1.9 | 26.8 |
| Zion Williamson | 100% | 33.4<br><sub>35,32,39,35,34</sub> | 20.9<br><sub>18,29,31,23,24</sub> | 20.5 · 20.5<br><sub>o 47% · u 53%</sub> | 6.0<br><sub>5,9,5,3,5</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>5,3,6,3,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 0.6<br><sub>0,2,1,0,2</sub> | 0.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.9 | 2.2 | 30.2 |
| Jeremiah Fears | 100% | 29.7<br><sub>34,25,24,23,30</sub> | 14.7<br><sub>20,14,4,12,14</sub> | 13.5 · 13.5<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>7,4,2,5,1</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>10,3,2,4,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>0,2,0,2,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.1 | 0.5 | 2.4 | 23.3 |
| Jalen Green | 100% | 28.6<br><sub>-,28,31,26,30</sub> | 14.1<br><sub>-,19,12,4,21</sub> | 13.5 · 14.5<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>-,2,4,3,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>-,1,4,2,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>-,3,2,0,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.3 | 1.9 | 20.6 |
| Saddiq Bey | 99% | 27.2<br><sub>32,27,32,16,23</sub> | 11.8<br><sub>20,7,11,7,5</sub> | 9.5 · 8.5<br><sub>o 56% · u 44%</sub> | 4.1<br><sub>4,3,5,3,3</sub> | 2.5<br><sub>o 62% · u 38%</sub> | 2.1<br><sub>3,4,2,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>3,2,3,1,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.7 | 0.2 | 0.8 | 18.0 |
| Derik Queen | 99% | 22.1<br><sub>20,15,24,28,24</sub> | 10.7<br><sub>12,7,14,14,14</sub> | 10.5 · 10.5<br><sub>o 48% · u 52%</sub> | 6.6<br><sub>10,4,5,10,7</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>1,2,1,5,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.4<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 35% · u 65%</sub> | 0.9 | 1.1 | 1.9 | 19.6 |
| Herbert Jones | 99% | 21.7<br><sub>-,15,29,24,18</sub> | 5.6<br><sub>-,3,3,8,0</sub> | 5.5 · –<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>-,3,3,3,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>-,1,1,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.7<br><sub>-,1,1,1,0</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.3 | 0.9 | 9.7 |
| Yves Missi | 100% | 18.8<br><sub>17,13,20,19,17</sub> | 4.9<br><sub>2,2,7,8,6</sub> | 4.5 · –<br><sub>o 47% · u 53%</sub> | 6.2<br><sub>9,5,5,10,8</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.0<br><sub>1,0,0,2,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.1 | 0.8 | 12.1 |
| Bryce McGowens | 76% | 15.6<br><sub>31,15,-,23,17</sub> | 5.5<br><sub>22,10,-,13,2</sub> |  | 1.7<br><sub>6,1,-,2,1</sub> |  | 0.9<br><sub>3,0,-,3,0</sub> |  | 0.6<br><sub>3,2,-,2,0</sub> |  | 0.6 | 0.2 | 0.5 | 8.1 |
| Trendon Watford | 96% | 14.2<br><sub>18,18,14,11,16</sub> | 4.4<br><sub>2,3,4,5,4</sub> |  | 2.8<br><sub>4,5,0,3,4</sub> |  | 1.2<br><sub>1,2,0,1,2</sub> |  | 0.1<br><sub>0,0,0,1,0</sub> |  | 0.4 | 0.4 | 0.8 | 8.3 |
| DeAndre Jordan | 23% | 9.2<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 3.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 6.1 |
| Terance Mann | 38% | 7.5<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.3 |

</details>


### SAC @ OKC
Out: Isaiah Hartenstein (OKC), Chet Holmgren (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Jonathan Mogbo (SAC), Ben Simmons (SAC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zach LaVine PTS under 17.5 | SAC @ OKC | betright | 1.85 | 1.84 | 1.56 | 64.1% | 51.4% | 54.4% | +0.6% | +18.5% | 0.2% |
| Ajay Mitchell PTS under 18.5 | SAC @ OKC | pointsbetau | 1.87 | 1.87 | 1.58 | 63.5% | 50.5% | 53.6% | +0.2% | +18.7% | 0.1% |

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 100% | 34.5<br><sub>40,34,37,41,38</sub> | 20.4<br><sub>32,23,22,29,36</sub> | 23.5 · 23.5<br><sub>o 44% · u 56%</sub> | 3.5<br><sub>2,3,3,8,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 5.8<br><sub>7,4,5,7,5</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>2,4,2,4,7</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.3 | 3.0 | 29.6 |
| De'Andre Hunter | 100% | 30.8<br><sub>36,35,37,37,34</sub> | 13.2<br><sub>7,9,26,25,14</sub> | 14.5 · 13.5<br><sub>o 46% · u 54%</sub> | 4.3<br><sub>1,2,10,4,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>3,2,4,1,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.7<br><sub>0,1,3,3,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.2 | 1.6 | 19.4 |
| Zach LaVine | 100% | 29.0<br><sub>-,-,-,-,32</sub> | 15.8<br><sub>-,-,-,-,20</sub> | 17.5 · 17.5<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>-,-,-,-,8</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.3<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.7 | 0.3 | 2.1 | 21.3 |
| Keegan Murray | 100% | 28.8<br><sub>34,30,36,38,-</sub> | 10.5<br><sub>14,6,17,15,-</sub> | 11.5 · 11.5<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>7,5,6,9,-</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>1,3,2,2,-</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>1,0,5,2,-</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.7 | 1.0 | 16.9 |
| Domantas Sabonis | 100% | 26.7<br><sub>16,33,30,29,19</sub> | 12.2<br><sub>6,21,8,5,6</sub> | 11.5 · 11.5<br><sub>o 48% · u 52%</sub> | 10.9<br><sub>7,11,13,13,7</sub> | 11.5<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>2,6,4,1,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.3 | 2.4 | 27.1 |
| Maxime Raynaud | 98% | 19.6<br><sub>-,11,15,19,24</sub> | 9.5<br><sub>-,6,4,11,16</sub> |  | 5.2<br><sub>-,2,2,3,6</sub> |  | 1.4<br><sub>-,2,5,2,5</sub> |  | 0.3<br><sub>-,0,0,0,2</sub> |  | 0.4 | 0.3 | 1.2 | 16.1 |
| Precious Achiuwa | 99% | 19.4<br><sub>35,7,30,20,25</sub> | 8.2<br><sub>14,2,9,9,8</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>8,2,5,7,6</sub> |  | 1.1<br><sub>4,0,2,1,0</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.5 | 0.9 | 14.4 |
| Leaky Black | 98% | 14.7<br><sub>9,22,16,15,19</sub> | 3.6<br><sub>2,9,4,2,1</sub> |  | 2.7<br><sub>2,4,1,2,4</sub> |  | 1.1<br><sub>1,2,0,0,4</sub> |  | 0.4<br><sub>0,1,0,0,0</sub> |  | 0.8 | 0.4 | 0.5 | 7.3 |
| Emanuel Sharp | 99% | 13.8<br><sub>12,29,9,11,19</sub> | 4.3<br><sub>6,17,0,9,2</sub> |  | 1.3<br><sub>0,4,1,1,1</sub> |  | 0.7<br><sub>0,1,0,0,1</sub> |  | 0.5<br><sub>2,3,0,1,0</sub> |  | 0.6 | 0.1 | 0.7 | 6.4 |
| Malik Monk | 67% | 12.7<br><sub>-,-,-,12,8</sub> | 6.3<br><sub>-,-,-,4,0</sub> |  | 1.2<br><sub>-,-,-,1,0</sub> |  | 2.1<br><sub>-,-,-,1,0</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.2 | 1.0 | 9.6 |
| Gabe Vincent | 91% | 12.5<br><sub>14,14,15,17,15</sub> | 4.5<br><sub>12,6,9,0,0</sub> |  | 1.0<br><sub>1,0,0,0,4</sub> |  | 1.2<br><sub>0,1,5,3,1</sub> |  | 0.6<br><sub>3,2,1,0,0</sub> |  | 0.4 | 0.1 | 0.7 | 6.7 |
| Dylan Cardwell | 84% | 8.6<br><sub>30,6,3,-,5</sub> | 2.3<br><sub>10,0,0,-,2</sub> |  | 2.9<br><sub>10,1,1,-,0</sub> |  | 0.5<br><sub>0,0,0,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.5 | 0.4 | 5.7 |
| Daeqwon Plowden | 64% | 7.8<br><sub>14,19,13,-,2</sub> | 3.1<br><sub>2,2,3,-,5</sub> |  | 0.9<br><sub>1,3,1,-,1</sub> |  | 0.4<br><sub>1,1,0,-,0</sub> |  | 0.3<br><sub>0,0,1,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.4 |
| Alex Karaban | 38% | 6.7<br><sub>-,-,-,-,-</sub> | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 2.6 |

</details>

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 100% | 32.8<br><sub>36,36,38,33,36</sub> | 30.6<br><sub>31,33,23,25,32</sub> | 32.5 · 31.5<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>6,7,5,9,1</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 6.3<br><sub>6,8,13,2,4</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>2,2,1,3,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.8 | 2.2 | 41.2 |
| Ajay Mitchell | 100% | 30.5<br><sub>35,31,36,32,35</sub> | 16.9<br><sub>16,13,17,25,14</sub> | 18.5 · 18.5<br><sub>o 46% · u 54%</sub> | 3.8<br><sub>6,2,2,3,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.5<br><sub>7,4,6,4,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.1<br><sub>1,1,1,1,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.3 | 0.4 | 1.6 | 25.2 |
| Jared McCain | 100% | 28.9<br><sub>25,27,33,34,30</sub> | 16.0<br><sub>20,12,21,20,17</sub> | 15.5 · 15.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>3,0,3,1,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>1,1,3,1,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>2,2,4,2,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.2 | 1.1 | 20.9 |
| Aday Mara | 100% | 28.2<br><sub>-,21,26,25,33</sub> | 13.4<br><sub>-,12,14,10,17</sub> | 13.5 · 12.5<br><sub>o 52% · u 48%</sub> | 10.4<br><sub>-,8,14,12,12</sub> | 10.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>-,2,1,2,4</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.6 | 2.1 | 1.6 | 26.2 |
| Alex Caruso | 100% | 27.6<br><sub>25,27,30,28,30</sub> | 11.3<br><sub>16,19,9,5,11</sub> | 10.5 · 9.5<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>3,4,2,4,7</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 3.4<br><sub>0,4,5,2,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>3,2,1,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.6 | 0.7 | 1.3 | 18.8 |
| Kenrich Williams | 99% | 22.6<br><sub>21,23,27,24,25</sub> | 8.8<br><sub>9,10,9,8,6</sub> | 8.5 · 8.5<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>6,1,6,5,6</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>0,1,1,1,2</sub> |  | 1.3<br><sub>1,3,3,2,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.8 | 0.2 | 0.7 | 15.1 |
| Bennett Stirtz | 99% | 19.9<br><sub>27,20,10,23,24</sub> | 8.7<br><sub>9,6,12,20,11</sub> |  | 2.1<br><sub>2,2,1,3,3</sub> |  | 1.5<br><sub>3,1,0,1,1</sub> |  | 1.5<br><sub>3,0,4,3,3</sub> |  | 0.8 | 0.2 | 0.6 | 12.2 |
| Jaylin Williams | 83% | 16.1<br><sub>-,-,-,-,15</sub> | 4.9<br><sub>-,-,-,-,4</sub> |  | 4.0<br><sub>-,-,-,-,5</sub> |  | 1.7<br><sub>-,-,-,-,1</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.5 | 0.6 | 10.6 |
| Josh Dix | 58% | 11.4<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 5.4 |
| Micah Peavy | 98% | 9.6<br><sub>15,17,10,1,-</sub> | 2.5<br><sub>0,0,0,0,-</sub> |  | 1.9<br><sub>1,5,2,0,-</sub> |  | 0.5<br><sub>1,1,1,0,-</sub> |  | 0.1<br><sub>0,0,0,0,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.8 |
| Nique Clifford | 80% | 9.5<br><sub>17,11,-,8,3</sub> | 3.1<br><sub>2,2,-,0,0</sub> |  | 1.6<br><sub>6,5,-,1,0</sub> |  | 0.7<br><sub>0,1,-,0,0</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 5.4 |
| Nikola Topic | 80% | 7.2<br><sub>-,-,-,1,9</sub> | 2.4<br><sub>-,-,-,0,4</sub> |  | 0.9<br><sub>-,-,-,0,1</sub> |  | 1.4<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.6 | 4.7 |
| Brooks Barnhizer | 52% | 6.4<br><sub>6,1,-,1,-</sub> | 2.0<br><sub>0,2,-,0,-</sub> |  | 1.6<br><sub>2,0,-,1,-</sub> |  | 0.5<br><sub>0,0,-,0,-</sub> |  | 0.1<br><sub>0,0,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.0 |

</details>


### MIL @ HOU
Out: Nate Ament (MIL), Kasparas Jakucionis (MIL), Jaime Jaquez Jr. (MIL), Kam Jones (MIL), Kyle Kuzma (MIL), Myles Turner (MIL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jabari Smith Jr. PTS over 13.5 (14+) | MIL @ HOU | draftkings | 1.98 | 1.86 | 1.63 | 61.2% | 51.3% | 53.6% | +6.2% | +21.2% | 1.6% |
| Amen Thompson PTS over 15.5 (16+) | MIL @ HOU | draftkings | 2.00 | 1.91 | 1.59 | 63.0% | 49.2% | 52.4% | +4.9% | +26.1% | 1.2% |
| Tari Eason PTS over 9.5 (10+) | MIL @ HOU | draftkings | 2.02 | 1.98 | 1.69 | 59.0% | 47.9% | 50.5% | +2.1% | +19.2% | 0.5% |
| Ryan Rollins PTS over 14.5 (15+) | MIL @ HOU | draftkings | 1.97 | 1.95 | 1.78 | 56.1% | 49.9% | 51.4% | +1.2% | +10.6% | 0.3% |
| Fred VanVleet PTS over 10.5 (11+) | MIL @ HOU | sportsbet | 1.88 | 1.86 | 1.63 | 61.4% | 51.3% | 53.7% | +0.8% | +15.2% | 0.2% |
| Tari Eason PTS over 8.5 (9+) | MIL @ HOU | pointsbetau | 1.80 | 1.80 | 1.50 | 66.7% | 52.3% | 55.7% | +0.2% | +20.1% | 0.1% |
| Tyler Herro AST over 4.5 (5+) | MIL @ HOU | draftkings | 2.08 | 2.08 | 1.71 | 58.4% | 45.0% | 48.2% | +0.2% | +21.5% | 0.1% |
| Jabari Smith Jr. PR over 19.5 (20+) | MIL @ HOU | draftkings | 1.87 | 1.87 | 1.55 | 64.6% | 50.1% | 53.5% | +0.1% | +20.8% | 0.0% |

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 99% | 34.6<br><sub>35,30,38,32,27</sub> | 22.9<br><sub>19,20,25,17,8</sub> | 21.5 · 21.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>5,4,5,1,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 5.3<br><sub>7,3,7,4,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>3,4,5,3,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.2 | 3.2 | 32.2 |
| Kel'el Ware | 99% | 31.0<br><sub>30,32,28,27,32</sub> | 14.6<br><sub>18,8,9,13,12</sub> | 13.5 · 13.5<br><sub>o 51% · u 49%</sub> | 9.8<br><sub>13,9,10,9,8</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>2,1,1,0,3</sub> |  | 1.3<br><sub>0,0,3,1,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.0 | 1.2 | 1.7 | 26.5 |
| Ryan Rollins | 99% | 30.8<br><sub>33,29,17,20,32</sub> | 16.6<br><sub>13,12,4,5,24</sub> | 14.5 · 14.5<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>0,5,1,2,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 5.2<br><sub>6,5,2,2,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>3,2,0,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.4 | 2.7 | 25.9 |
| Pete Nance | 98% | 28.3<br><sub>18,13,22,29,26</sub> | 8.4<br><sub>8,5,10,12,3</sub> |  | 4.2<br><sub>5,2,3,3,1</sub> |  | 2.1<br><sub>2,0,1,3,2</sub> |  | 1.3<br><sub>2,1,2,4,1</sub> |  | 0.7 | 0.5 | 0.9 | 14.8 |
| Brayden Burries | 99% | 27.5<br><sub>19,22,26,25,25</sub> | 14.0<br><sub>10,7,13,14,21</sub> | 14.5 · 13.5<br><sub>o 50% · u 50%</sub> | 5.5<br><sub>9,3,8,1,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>1,5,2,4,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>1,1,1,2,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.2 | 1.6 | 22.8 |
| Ousmane Dieng | 88% | 24.1<br><sub>23,26,11,17,16</sub> | 9.3<br><sub>7,9,4,2,4</sub> | 8.5 · 8.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>3,6,1,1,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>4,6,1,5,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>1,1,1,0,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.7 | 0.3 | 1.5 | 16.8 |
| AJ Green | 91% | 22.9<br><sub>20,17,15,15,22</sub> | 8.3<br><sub>12,13,5,6,10</sub> |  | 2.2<br><sub>4,2,1,1,2</sub> |  | 1.6<br><sub>2,1,1,2,1</sub> |  | 1.7<br><sub>4,4,1,2,2</sub> |  | 0.4 | 0.1 | 0.8 | 12.1 |
| Caris LeVert | 67% | 20.6<br><sub>-,4,-,5,25</sub> | 6.5<br><sub>-,0,-,0,3</sub> |  | 2.4<br><sub>-,0,-,0,3</sub> |  | 2.0<br><sub>-,0,-,1,2</sub> |  | 0.7<br><sub>-,0,-,0,1</sub> |  | 0.8 | 0.5 | 0.9 | 10.9 |
| Cormac Ryan | 52% | 18.6<br><sub>-,-,-,5,-</sub> | 7.9<br><sub>-,-,-,6,-</sub> |  | 2.2<br><sub>-,-,-,2,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 1.2<br><sub>-,-,-,2,-</sub> |  | 0.7 | 0.2 | 1.1 | 11.6 |
| Gary Trent Jr. | 38% | 17.2<br><sub>-,-,-,-,-</sub> | 7.0<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.1 | 0.6 | 9.1 |
| Jericho Sims | 58% | 15.4<br><sub>-,7,-,12,3</sub> | 3.0<br><sub>-,1,-,2,0</sub> |  | 3.7<br><sub>-,1,-,6,0</sub> |  | 1.2<br><sub>-,0,-,1,0</sub> |  | 0.0<br><sub>-,0,-,0,0</sub> |  | 0.3 | 0.2 | 0.8 | 7.9 |

</details>

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 99% | 35.2<br><sub>39,30,34,38,37</sub> | 24.1<br><sub>23,15,33,26,27</sub> | 21.5 · 21.5<br><sub>o 52% · u 48%</sub> | 5.5<br><sub>6,1,3,3,9</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 5.0<br><sub>9,3,8,6,3</sub> | 3.5<br><sub>o 61% · u 39%</sub> | 2.1<br><sub>3,0,5,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.9 | 2.4 | 34.7 |
| Amen Thompson | 96% | 35.1<br><sub>36,31,27,38,42</sub> | 18.8<br><sub>18,11,12,31,26</sub> | 15.5 · 15.5<br><sub>o 52% · u 48%</sub> | 7.8<br><sub>2,7,8,7,17</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 4.3<br><sub>1,4,1,1,6</sub> | 2.5<br><sub>o 64% · u 36%</sub> | 0.6<br><sub>1,0,0,2,2</sub> |  | 1.5 | 0.8 | 1.7 | 30.8 |
| Alperen Sengun | 76% | 33.8<br><sub>39,37,33,33,-</sub> | 22.5<br><sub>19,35,21,18,-</sub> | 21.5 · 21.5<br><sub>o 50% · u 50%</sub> | 9.6<br><sub>10,12,10,8,-</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 8.1<br><sub>8,8,11,11,-</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 0.7<br><sub>0,1,0,0,-</sub> |  | 1.3 | 0.9 | 2.7 | 40.2 |
| Jabari Smith Jr. | 99% | 33.8<br><sub>24,36,30,34,38</sub> | 16.2<br><sub>14,20,17,9,17</sub> | 13.5 · 13.5<br><sub>o 54% · u 46%</sub> | 6.9<br><sub>4,6,5,9,8</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>0,3,1,1,4</sub> |  | 2.3<br><sub>2,1,5,0,1</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.7 | 0.9 | 1.1 | 25.1 |
| Fred VanVleet | 67% | 30.5<br><sub>-,24,29,34,-</sub> | 12.9<br><sub>-,9,8,3,-</sub> | 11.5 · 10.5<br><sub>o 54% · u 46%</sub> | 3.0<br><sub>-,2,3,1,-</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 6.1<br><sub>-,8,6,7,-</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>-,1,2,1,-</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.4 | 1.2 | 22.0 |
| Tari Eason | 99% | 25.9<br><sub>26,19,23,23,37</sub> | 11.4<br><sub>13,8,11,10,16</sub> | 9.5 · 8.5<br><sub>o 51% · u 49%</sub> | 6.3<br><sub>11,6,6,4,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>3,0,0,1,3</sub> |  | 1.3<br><sub>0,1,3,0,2</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 1.2 | 0.8 | 1.1 | 19.6 |
| Marcus Smart | 91% | 24.5<br><sub>28,25,19,23,33</sub> | 8.6<br><sub>11,2,3,10,9</sub> | 7.5 · 7.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>2,4,3,3,5</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 3.4<br><sub>4,2,3,3,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>0,0,0,1,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.2 | 0.5 | 1.6 | 14.7 |
| Reed Sheppard | 98% | 18.4<br><sub>21,24,18,13,19</sub> | 8.7<br><sub>12,18,14,0,0</sub> |  | 1.8<br><sub>1,2,2,0,1</sub> |  | 2.4<br><sub>1,3,1,2,0</sub> |  | 1.6<br><sub>2,4,4,0,0</sub> |  | 1.0 | 0.4 | 0.8 | 12.8 |
| Steven Adams | 64% | 15.0<br><sub>16,9,15,-,18</sub> | 4.4<br><sub>1,3,6,-,6</sub> |  | 5.9<br><sub>3,2,6,-,13</sub> |  | 1.1<br><sub>1,0,0,-,2</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.5 | 0.5 | 0.6 | 11.3 |
| Bogdan Bogdanovic | 64% | 11.3<br><sub>12,-,10,-,10</sub> | 4.4<br><sub>8,-,2,-,6</sub> |  | 1.3<br><sub>1,-,2,-,0</sub> |  | 1.2<br><sub>0,-,2,-,0</sub> |  | 0.6<br><sub>2,-,0,-,2</sub> |  | 0.4 | 0.1 | 0.5 | 6.9 |
| Clint Capela | 52% | 8.4<br><sub>-,-,1,4,-</sub> | 2.6<br><sub>-,-,0,0,-</sub> |  | 3.0<br><sub>-,-,0,0,-</sub> |  | 0.7<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.5 | 0.3 | 6.3 |
| Oscar Tshiebwe | 58% | 7.9<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 3.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 7.2 |
| Isaiah Crawford | 58% | 6.8<br><sub>-,2,1,-,6</sub> | 2.5<br><sub>-,0,0,-,0</sub> |  | 1.4<br><sub>-,0,0,-,0</sub> |  | 0.4<br><sub>-,0,0,-,1</sub> |  | 0.2<br><sub>-,0,0,-,0</sub> |  | 0.2 | 0.2 | 0.2 | 4.3 |
| Jae'Sean Tate | 48% | 6.4<br><sub>-,2,1,-,-</sub> | 2.2<br><sub>-,0,0,-,-</sub> |  | 1.5<br><sub>-,0,0,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 4.2 |
| Bruce Thornton | 52% | 5.9<br><sub>-,2,1,-,-</sub> | 2.7<br><sub>-,0,0,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.3 |

</details>


### LAL @ MIN
Out: Joan Beringer (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Terrence Shannon Jr. (MIN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Quentin Grimes PRA over 13.5 (14+) | LAL @ MIN | draftkings | 1.81 | 1.80 | 1.50 | 66.8% | 52.1% | 55.6% | +0.4% | +20.6% | 0.1% |
| Walker Kessler PTS under 11.5 | LAL @ MIN | draftkings | 1.94 | 1.94 | 1.60 | 62.7% | 48.1% | 51.5% | +0.1% | +21.8% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.4–112.3 | LAL 50% | 1.99 / 2.01 | MIN +0.5 | 224.5 | MIN -1.5 covers 46%; o225.5 48% |
| Expected (weighted by chance each plays) | 112.5–112.7 | LAL 49% | 2.03 / 1.98 | MIN +0.5 | 225.5 | MIN -1.5 covers 47%; o225.5 49% |
| if Bones Hyland plays | 112.5–113.2 | LAL 48% | 2.10 / 1.91 | MIN -1.5 | 225.5 | MIN -1.5 covers 49%; o225.5 50% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bones Hyland (MIN) | Questionable | 55% | 25.7 | 16.5 | 3.1 | 4.3 | 3.0 | 1.0 | 0.3 | 2.0 | 23.9 | full tables below |

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 99% | 36.4<br><sub>37,38,37,-,-</sub> | 32.5<br><sub>26,45,27,-,-</sub> | 32.5 · –<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>1,12,10,-,-</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 6.9<br><sub>9,11,8,-,-</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 4.1<br><sub>2,7,3,-,-</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.8 | 0.6 | 4.4 | 46.4 |
| Austin Reaves | 99% | 35.9<br><sub>40,38,39,35,36</sub> | 22.2<br><sub>18,19,26,34,31</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>0,4,5,3,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>4,4,6,7,10</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>3,2,2,0,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.4 | 3.1 | 31.0 |
| Walker Kessler | 99% | 31.0<br><sub>32,32,33,35,34</sub> | 10.4<br><sub>10,11,6,12,10</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 10.7<br><sub>12,10,11,12,10</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>1,0,6,4,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.1 | 1.5 | 23.0 |
| Quentin Grimes | 99% | 28.9<br><sub>22,32,21,39,40</sub> | 11.2<br><sub>6,14,14,24,19</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>1,2,1,2,8</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>4,4,2,3,5</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.4<br><sub>1,2,2,2,5</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.4 | 1.6 | 16.8 |
| Jake LaRavia | 99% | 24.0<br><sub>25,19,21,24,29</sub> | 6.2<br><sub>5,2,11,2,15</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>7,4,2,4,8</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>2,2,1,3,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.6<br><sub>1,0,2,0,2</sub> |  | 1.2 | 0.5 | 1.0 | 11.7 |
| Matisse Thybulle | 99% | 21.6<br><sub>22,11,25,26,27</sub> | 5.5<br><sub>14,2,3,10,9</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>4,1,3,5,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9<br><sub>0,0,2,3,0</sub> |  | 0.8<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 2.0 | 0.7 | 0.8 | 8.9 |
| Ziaire Williams | 99% | 17.7<br><sub>17,25,26,21,17</sub> | 6.2<br><sub>7,20,17,5,4</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>5,4,3,2,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9<br><sub>0,1,2,0,3</sub> |  | 0.8<br><sub>1,5,5,1,0</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 0.9 | 0.2 | 0.7 | 9.2 |
| Sandro Mamukelashvili | 99% | 17.4<br><sub>28,17,14,17,22</sub> | 6.6<br><sub>17,7,6,10,9</sub> |  | 3.5<br><sub>6,2,6,1,3</sub> |  | 1.0<br><sub>2,1,0,0,1</sub> |  | 0.7<br><sub>5,1,1,2,0</sub> |  | 0.6 | 0.5 | 0.7 | 11.1 |
| Collin Sexton | 99% | 15.8<br><sub>10,12,11,20,18</sub> | 8.7<br><sub>2,9,7,16,9</sub> |  | 1.7<br><sub>2,3,1,3,1</sub> |  | 1.6<br><sub>0,2,0,2,4</sub> |  | 0.8<br><sub>0,0,1,1,3</sub> |  | 0.6 | 0.2 | 1.3 | 12.0 |
| Arthur Kaluma | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Carson Cooper | 38% | 7.0<br><sub>-,-,-,13,-</sub> | 2.1<br><sub>-,-,-,4,-</sub> |  | 2.0<br><sub>-,-,-,4,-</sub> |  | 0.9<br><sub>-,-,-,4,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.1 |
| Jarred Vanderbilt | 80% | 7.0<br><sub>8,9,9,-,4</sub> | 1.5<br><sub>0,0,0,-,2</sub> |  | 1.9<br><sub>3,3,0,-,3</sub> |  | 0.4<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.8 |
| Adou Thiero | 67% | 6.9<br><sub>-,6,4,9,11</sub> | 1.9<br><sub>-,0,0,2,3</sub> |  | 1.5<br><sub>-,0,1,2,1</sub> |  | 0.5<br><sub>-,0,0,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 3.9 |
| Kevon Looney | 16% | 6.5<br><sub>-,-,-,-,-</sub> | 1.3<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 3.9 |
| Jaden Hardy | 16% | 6.1<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.0 | 0.4 | 4.6 |
| Chris Manon | 52% | 5.3<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.7 |

</details>

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 37.0<br><sub>29,34,35,36,36</sub> | 20.5<br><sub>10,10,21,23,18</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>2,2,5,2,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 5.0<br><sub>2,3,2,8,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>0,2,1,4,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.3 | 2.4 | 29.6 |
| Jaden McDaniels | 88% | 36.7<br><sub>37,-,39,30,39</sub> | 18.7<br><sub>11,-,7,11,21</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 6.5<br><sub>12,-,5,4,13</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.0<br><sub>7,-,7,4,7</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>1,-,0,1,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.5 | 0.9 | 2.6 | 29.3 |
| Jonathan Kuminga | 97% | 34.6<br><sub>34,38,28,35,29</sub> | 16.7<br><sub>16,21,9,25,7</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>9,5,4,6,3</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>4,3,2,2,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>2,1,1,5,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.6 | 2.3 | 25.2 |
| Rudy Gobert | 91% | 34.5<br><sub>-,32,36,35,36</sub> | 11.5<br><sub>-,9,11,12,9</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 11.9<br><sub>-,7,13,9,12</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>-,2,1,6,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.0<br><sub>-,0,0,0,0</sub> |  | 1.0 | 1.2 | 1.5 | 25.7 |
| LaMelo Ball | 99% | 33.8<br><sub>-,-,-,-,30</sub> | 22.4<br><sub>-,-,-,-,29</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>-,-,-,-,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 7.4<br><sub>-,-,-,-,7</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>-,-,-,-,7</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.5 | 0.3 | 3.9 | 34.8 |
| Trey Lyles | 99% | 26.3<br><sub>20,36,23,29,18</sub> | 9.0<br><sub>5,17,10,2,11</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 5.9<br><sub>3,10,7,6,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>0,0,1,0,0</sub> |  | 1.3<br><sub>1,3,2,0,2</sub> |  | 0.8 | 0.4 | 0.9 | 16.2 |
| Zyon Pullin | 88% | 18.1<br><sub>16,9,17,25,15</sub> | 7.7<br><sub>8,3,12,25,4</sub> |  | 2.0<br><sub>2,1,3,1,1</sub> |  | 2.5<br><sub>3,0,1,4,3</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.7 | 0.1 | 1.1 | 12.1 |
| Jaylen Clark | 72% | 14.0<br><sub>-,-,-,-,-</sub> | 4.6<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.1 | 0.5 | 7.2 |
| Johni Broome | 58% | 9.8<br><sub>-,-,12,13,4</sub> | 3.3<br><sub>-,-,2,5,0</sub> |  | 2.5<br><sub>-,-,5,3,0</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.2 | 0.6 | 6.1 |
| Cody Williams | 52% | 8.1<br><sub>9,10,-,2,-</sub> | 0.8<br><sub>0,2,-,0,-</sub> |  | 1.1<br><sub>2,0,-,0,-</sub> |  | 0.3<br><sub>0,1,-,0,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.3 | 0.2 | 0.4 | 2.1 |
| Rocco Zikarsky | 35% | 7.3<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.7 | 0.4 | 5.0 |
| Isaiah Evans | 38% | 6.6<br><sub>-,-,-,2,-</sub> | 5.6<br><sub>-,-,-,0,-</sub> |  | 1.2<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 7.2 |

</details>

<details><summary>if Bones Hyland plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic (LAL) | 99% | 36.3<br><sub>37,38,37,-,-</sub> | 32.3<br><sub>26,45,27,-,-</sub> | 32.5 · –<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>1,12,10,-,-</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 6.9<br><sub>9,11,8,-,-</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 4.1<br><sub>2,7,3,-,-</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.8 | 0.5 | 4.4 | 46.2 |
| Austin Reaves (LAL) | 99% | 35.9<br><sub>40,38,39,35,36</sub> | 22.3<br><sub>18,19,26,34,31</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>0,4,5,3,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>4,4,6,7,10</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>3,2,2,0,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.5 | 3.1 | 31.2 |
| Walker Kessler (LAL) | 99% | 31.0<br><sub>32,32,33,35,34</sub> | 10.5<br><sub>10,11,6,12,10</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 10.7<br><sub>12,10,11,12,10</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>1,0,6,4,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.2 | 1.5 | 23.1 |
| Quentin Grimes (LAL) | 99% | 29.0<br><sub>22,32,21,39,40</sub> | 11.2<br><sub>6,14,14,24,19</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>1,2,1,2,8</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>4,4,2,3,5</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.4<br><sub>1,2,2,2,5</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.4 | 1.6 | 16.8 |
| Jake LaRavia (LAL) | 99% | 24.0<br><sub>25,19,21,24,29</sub> | 6.3<br><sub>5,2,11,2,15</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>7,4,2,4,8</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>2,2,1,3,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.6<br><sub>1,0,2,0,2</sub> |  | 1.2 | 0.5 | 0.9 | 11.8 |
| Matisse Thybulle (LAL) | 99% | 21.7<br><sub>22,11,25,26,27</sub> | 5.6<br><sub>14,2,3,10,9</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>4,1,3,5,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9<br><sub>0,0,2,3,0</sub> |  | 0.8<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 2.0 | 0.7 | 0.8 | 8.9 |
| Ziaire Williams (LAL) | 99% | 17.7<br><sub>17,25,26,21,17</sub> | 6.2<br><sub>7,20,17,5,4</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>5,4,3,2,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9<br><sub>0,1,2,0,3</sub> |  | 0.8<br><sub>1,5,5,1,0</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 0.9 | 0.2 | 0.7 | 9.2 |
| Sandro Mamukelashvili (LAL) | 99% | 17.4<br><sub>28,17,14,17,22</sub> | 6.6<br><sub>17,7,6,10,9</sub> |  | 3.5<br><sub>6,2,6,1,3</sub> |  | 1.0<br><sub>2,1,0,0,1</sub> |  | 0.7<br><sub>5,1,1,2,0</sub> |  | 0.6 | 0.5 | 0.7 | 11.1 |
| Collin Sexton (LAL) | 99% | 15.7<br><sub>10,12,11,20,18</sub> | 8.7<br><sub>2,9,7,16,9</sub> |  | 1.7<br><sub>2,3,1,3,1</sub> |  | 1.6<br><sub>0,2,0,2,4</sub> |  | 0.8<br><sub>0,0,1,1,3</sub> |  | 0.6 | 0.2 | 1.3 | 11.9 |
| AK Okereke (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma (LAL) | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Jarred Vanderbilt (LAL) | 80% | 7.0<br><sub>8,9,9,-,4</sub> | 1.5<br><sub>0,0,0,-,2</sub> |  | 1.9<br><sub>3,3,0,-,3</sub> |  | 0.4<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 3.8 |
| Carson Cooper (LAL) | 38% | 6.9<br><sub>-,-,-,13,-</sub> | 2.1<br><sub>-,-,-,4,-</sub> |  | 2.0<br><sub>-,-,-,4,-</sub> |  | 0.9<br><sub>-,-,-,4,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.0 |
| Adou Thiero (LAL) | 67% | 6.9<br><sub>-,6,4,9,11</sub> | 1.9<br><sub>-,0,0,2,3</sub> |  | 1.5<br><sub>-,0,1,2,1</sub> |  | 0.5<br><sub>-,0,0,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 3.9 |
| Kevon Looney (LAL) | 16% | 6.6<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.0 |
| Jaden Hardy (LAL) | 16% | 6.0<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.0 | 0.4 | 4.3 |
| Chris Manon (LAL) | 52% | 5.3<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 2.7 |
| Ayo Dosunmu (MIN) | 99% | 35.5<br><sub>29,34,35,36,36</sub> | 18.4<br><sub>10,10,21,23,18</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>2,2,5,2,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>2,3,2,8,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>0,2,1,4,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.3 | 0.3 | 2.2 | 26.5 |
| Jaden McDaniels (MIN) | 88% | 35.2<br><sub>37,-,39,30,39</sub> | 16.8<br><sub>11,-,7,11,21</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>12,-,5,4,13</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>7,-,7,4,7</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>1,-,0,1,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.4 | 0.8 | 2.2 | 26.7 |
| Jonathan Kuminga (MIN) | 97% | 33.2<br><sub>34,38,28,35,29</sub> | 14.5<br><sub>16,21,9,25,7</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 5.6<br><sub>9,5,4,6,3</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>4,3,2,2,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>2,1,1,5,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.5 | 2.1 | 22.5 |
| Rudy Gobert (MIN) | 91% | 32.9<br><sub>-,32,36,35,36</sub> | 10.7<br><sub>-,9,11,12,9</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 11.1<br><sub>-,7,13,9,12</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>-,2,1,6,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.4 | 23.9 |
| LaMelo Ball (MIN) | 99% | 31.4<br><sub>-,-,-,-,30</sub> | 19.4<br><sub>-,-,-,-,29</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>-,-,-,-,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>-,-,-,-,7</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>-,-,-,-,7</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.2 | 3.4 | 30.7 |
| Bones Hyland (MIN) | 100% | 25.7<br><sub>25,28,25,34,25</sub> | 16.5<br><sub>32,17,21,28,20</sub> |  | 3.1<br><sub>2,5,3,5,8</sub> |  | 4.3<br><sub>3,4,1,6,5</sub> |  | 3.0<br><sub>8,3,6,7,4</sub> |  | 1.0 | 0.3 | 2.0 | 23.9 |
| Trey Lyles (MIN) | 99% | 23.0<br><sub>20,36,23,29,18</sub> | 7.7<br><sub>5,17,10,2,11</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>3,10,7,6,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.1<br><sub>0,0,1,0,0</sub> |  | 1.1<br><sub>1,3,2,0,2</sub> |  | 0.7 | 0.3 | 0.8 | 14.0 |
| Zyon Pullin (MIN) | 88% | 15.7<br><sub>16,9,17,25,15</sub> | 6.6<br><sub>8,3,12,25,4</sub> |  | 1.7<br><sub>2,1,3,1,1</sub> |  | 2.0<br><sub>3,0,1,4,3</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.1 | 0.9 | 10.3 |
| Jaylen Clark (MIN) | 72% | 11.3<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.1 | 0.4 | 5.8 |
| Johni Broome (MIN) | 58% | 8.2<br><sub>-,-,12,13,4</sub> | 2.8<br><sub>-,-,2,5,0</sub> |  | 2.1<br><sub>-,-,5,3,0</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.2 | 0.5 | 5.2 |
| Cody Williams (MIN) | 52% | 6.4<br><sub>9,10,-,2,-</sub> | 0.6<br><sub>0,2,-,0,-</sub> |  | 0.8<br><sub>2,0,-,0,-</sub> |  | 0.2<br><sub>0,1,-,0,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 1.7 |
| Rocco Zikarsky (MIN) | 35% | 6.1<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.5 | 0.4 | 4.2 |
| Isaiah Evans (MIN) | 38% | 5.5<br><sub>-,-,-,2,-</sub> | 4.7<br><sub>-,-,-,0,-</sub> |  | 1.1<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 6.1 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-16/`._
