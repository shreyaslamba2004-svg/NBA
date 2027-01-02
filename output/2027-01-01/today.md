# NBA model · Fri 01 Jan 2027 (US date)

Updated **Sat 02 Jan, 12:38 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2027-01-01/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| DAL @ HOU | player minutes | Walter Clayton Jr. projected 29 min; most in his last 10 games is 21 | minutes 29 vs 16 this season; teammates out: Flagg, Gafford, Irving, II (~162 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Morez Johnson Jr. PR over 24.5 (25+) | DAL @ HOU | draftkings | 3.63 | 3.40 | 2.51 | 39.9% | 25.8% | 29.4% | +6.6% | +44.8% | 0.6% |
| Fred VanVleet PTS over 10.5 (11+) | DAL @ HOU | pointsbetau | 2.00 | 1.90 | 1.67 | 59.9% | 50.0% | 52.5% | +5.1% | +19.7% | 1.3% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Morez Johnson Jr. PA over 24.5 (25+) | DAL @ HOU | draftkings | 12.20 | 9.26 | 5.02 | 19.9% | 7.7% | 10.8% | +31.8% | +143.1% | 0.7% |
| Max Christie PTS over 19.5 (20+) | DAL @ HOU | draftkings | 10.70 | 8.23 | 4.53 | 22.1% | 8.7% | 12.2% | +30.0% | +136.2% | 0.8% |
| Max Christie PRA over 29.5 (30+) | DAL @ HOU | draftkings | 19.80 | 15.31 | 8.49 | 11.8% | 4.7% | 6.5% | +29.2% | +133.2% | 0.4% |
| Max Christie PTS over 24.5 (25+) | DAL @ HOU | draftkings | 26.00 | 20.33 | 11.39 | 8.8% | 3.6% | 4.9% | +28.0% | +128.3% | 0.3% |
| Santi Aldama AST over 5.5 (6+) | DAL @ HOU | draftkings | 15.40 | 12.11 | 6.84 | 14.6% | 6.1% | 8.3% | +27.2% | +125.3% | 0.5% |
| Santi Aldama REB over 9.5 (10+) | DAL @ HOU | draftkings | 12.80 | 10.24 | 5.91 | 16.9% | 7.3% | 9.8% | +25.0% | +116.7% | 0.5% |
| Morez Johnson Jr. PA over 29.5 (30+) | DAL @ HOU | draftkings | 27.00 | 21.79 | 12.70 | 7.9% | 3.5% | 4.6% | +23.9% | +112.6% | 0.2% |
| Kevin Durant PA over 39.5 (40+) | DAL @ HOU | draftkings | 19.20 | 15.75 | 9.38 | 10.7% | 4.9% | 6.3% | +21.9% | +104.7% | 0.3% |
| Morez Johnson Jr. AST over 5.5 (6+) | DAL @ HOU | draftkings | 13.60 | 11.21 | 6.73 | 14.8% | 6.9% | 8.9% | +21.2% | +102.0% | 0.4% |
| Kevin Durant PTS over 34.5 (35+) | DAL @ HOU | draftkings | 18.80 | 15.70 | 9.60 | 10.4% | 5.0% | 6.4% | +19.7% | +95.8% | 0.3% |
| Kevin Durant PR over 39.5 (40+) | DAL @ HOU | draftkings | 17.00 | 14.45 | 9.05 | 11.1% | 5.5% | 6.9% | +17.6% | +87.8% | 0.3% |
| Jaren Jackson Jr. PTS over 24.5 (25+) | BOS @ UTA | draftkings | 18.60 | 16.08 | 10.30 | 9.7% | 5.0% | 6.2% | +15.8% | +80.6% | 0.2% |
| Kevin Durant PA over 34.5 (35+) | DAL @ HOU | draftkings | 8.90 | 7.69 | 4.94 | 20.2% | 10.5% | 13.0% | +15.7% | +80.3% | 0.5% |
| Santi Aldama REB over 11.5 (12+) | DAL @ HOU | draftkings | 28.00 | 24.21 | 15.58 | 6.4% | 3.3% | 4.1% | +15.6% | +79.7% | 0.1% |
| Jaren Jackson Jr. PRA over 29.5 (30+) | BOS @ UTA | draftkings | 10.10 | 8.81 | 5.73 | 17.4% | 9.2% | 11.3% | +14.7% | +76.3% | 0.4% |
| Zaccharie Risacher REB over 7.5 (8+) | DAL @ HOU | draftkings | 7.60 | 6.68 | 4.40 | 22.7% | 12.3% | 15.0% | +13.7% | +72.6% | 0.5% |
| Jaren Jackson Jr. PRA over 34.5 (35+) | BOS @ UTA | draftkings | 20.40 | 18.02 | 11.97 | 8.4% | 4.6% | 5.5% | +13.2% | +70.5% | 0.2% |
| Jaren Jackson Jr. PA over 24.5 (25+) | BOS @ UTA | draftkings | 11.60 | 10.26 | 6.82 | 14.7% | 8.1% | 9.8% | +13.1% | +70.2% | 0.3% |
| Morez Johnson Jr. PR over 29.5 (30+) | DAL @ HOU | draftkings | 8.70 | 7.70 | 5.12 | 19.5% | 10.7% | 13.0% | +13.0% | +69.8% | 0.4% |
| Morez Johnson Jr. PR over 34.5 (35+) | DAL @ HOU | draftkings | 20.20 | 17.92 | 11.95 | 8.4% | 4.6% | 5.6% | +12.8% | +69.0% | 0.2% |
| Zaccharie Risacher PTS over 24.5 (25+) | DAL @ HOU | draftkings | 18.60 | 16.56 | 11.11 | 9.0% | 5.0% | 6.0% | +12.4% | +67.5% | 0.2% |
| Zaccharie Risacher REB over 9.5 (10+) | DAL @ HOU | draftkings | 20.80 | 18.52 | 12.46 | 8.0% | 4.5% | 5.4% | +12.3% | +67.0% | 0.1% |
| Kevin Durant AST over 7.5 (8+) | DAL @ HOU | draftkings | 17.20 | 15.34 | 10.32 | 9.7% | 5.4% | 6.5% | +12.2% | +66.7% | 0.2% |
| Max Christie AST over 3.5 (4+) | DAL @ HOU | draftkings | 10.10 | 9.09 | 6.22 | 16.1% | 9.2% | 11.0% | +11.1% | +62.5% | 0.3% |
| Amen Thompson 3PM over 1.5 (2+) | DAL @ HOU | draftkings | 9.10 | 8.20 | 5.62 | 17.8% | 10.3% | 12.2% | +11.0% | +62.0% | 0.3% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Max Christie PTS over 11.5 (12+) | DAL @ HOU | draftkings | 2.42 | 1.97 | 1.53 | 65.2% | 45.7% | 50.7% | +22.7% | +57.8% | 2.0% |
| Max Christie PRA over 19.5 (20+) | DAL @ HOU | draftkings | 3.89 | 3.30 | 2.06 | 48.6% | 24.0% | 30.3% | +18.0% | +89.2% | 1.6% |
| Max Christie PTS over 14.5 (15+) | DAL @ HOU | draftkings | 3.97 | 3.41 | 2.17 | 46.2% | 23.5% | 29.3% | +16.4% | +83.2% | 1.4% |
| Morez Johnson Jr. AST over 3.5 (4+) | DAL @ HOU | draftkings | 3.58 | 3.25 | 2.25 | 44.4% | 26.1% | 30.8% | +10.2% | +59.0% | 1.0% |
| Max Christie PRA over 14.5 (15+) | DAL @ HOU | draftkings | 1.93 | 1.81 | 1.32 | 76.0% | 48.3% | 55.4% | +7.2% | +47.1% | 1.9% |
| Santi Aldama RA over 7.5 (8+) | DAL @ HOU | draftkings | 1.97 | 1.84 | 1.35 | 74.3% | 47.5% | 54.3% | +7.1% | +46.4% | 1.8% |
| Max Christie PA over 11.5 (12+) | DAL @ HOU | draftkings | 1.92 | 1.79 | 1.31 | 76.4% | 48.7% | 55.8% | +7.0% | +46.5% | 1.9% |
| Santi Aldama PRA over 20.5 (21+) | DAL @ HOU | draftkings | 1.81 | 1.71 | 1.28 | 78.3% | 51.6% | 58.5% | +6.0% | +42.0% | 1.8% |
| Santi Aldama AST over 2.5 (3+) | DAL @ HOU | draftkings | 2.23 | 2.11 | 1.58 | 63.4% | 42.0% | 47.5% | +5.9% | +41.4% | 1.2% |
| Max Christie PR over 12.5 (13+) | DAL @ HOU | draftkings | 1.83 | 1.73 | 1.29 | 77.4% | 51.0% | 57.8% | +5.9% | +41.9% | 1.8% |
| Santi Aldama REB over 5.5 (6+) | DAL @ HOU | draftkings | 2.25 | 2.13 | 1.59 | 63.0% | 41.5% | 47.0% | +5.8% | +41.8% | 1.2% |
| Max Christie PTS over 9.5 (10+) | DAL @ HOU | draftkings | 1.82 | 1.72 | 1.28 | 77.9% | 51.4% | 58.2% | +5.8% | +41.8% | 1.8% |
| Zaccharie Risacher REB over 5.5 (6+) | DAL @ HOU | draftkings | 2.89 | 2.74 | 2.06 | 48.5% | 32.3% | 36.5% | +5.4% | +40.2% | 0.7% |
| Santi Aldama PR over 18.5 (19+) | DAL @ HOU | draftkings | 1.89 | 1.80 | 1.35 | 74.0% | 49.4% | 55.7% | +5.4% | +40.1% | 1.5% |
| Walter Clayton Jr. PTS over 11.5 (12+) | DAL @ HOU | tab | 2.00 | 1.90 | 1.43 | 69.8% | 46.7% | 52.6% | +5.2% | +39.5% | 1.3% |
| Morez Johnson Jr. PTS over 12.5 (13+) | DAL @ HOU | draftkings | 2.03 | 1.93 | 1.58 | 63.3% | 47.8% | 51.8% | +5.1% | +28.6% | 1.2% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| DAL @ HOU | Sat 02 Jan 12:30 | 109.2–116.2 | DAL 31% | 3.24 / 1.45 | HOU -7.5 | 225.5 | HOU -13.5 covers 32%; o219.5 62% |
| BOS @ UTA | Sat 02 Jan 13:30 | 117.8–107.0 | BOS 78% | 1.28 / 4.56 | UTA +10.5 | 224.5 | UTA +8.5 covers 43%; o224.5 51% |

### DAL @ HOU
Out: Marcus Smart (HOU), Cooper Flagg (DAL), Daniel Gafford (DAL), Kyrie Irving (DAL), Dereck Lively II (DAL), Caleb Martin (DAL), P.J. Washington (DAL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Fred VanVleet PTS over 10.5 (11+) | DAL @ HOU | pointsbetau | 2.00 | 1.90 | 1.67 | 59.9% | 50.0% | 52.5% | +5.1% | +19.7% | 1.3% |
| Zaccharie Risacher PTS over 12.5 (13+) | DAL @ HOU | pointsbetau | 2.00 | 1.94 | 1.60 | 62.6% | 47.8% | 51.6% | +3.2% | +25.2% | 0.8% |
| Alperen Sengun PTS under 22.5 | DAL @ HOU | unibet | 1.92 | 1.88 | 1.78 | 56.2% | 52.0% | 53.1% | +1.8% | +7.7% | 0.5% |
| Santi Aldama PTS over 14.5 (15+) | DAL @ HOU | pointsbetau | 1.90 | 1.87 | 1.59 | 62.7% | 50.1% | 53.3% | +1.4% | +19.2% | 0.4% |
| Fred VanVleet PA over 15.5 (16+) | DAL @ HOU | draftkings | 1.96 | 1.95 | 1.61 | 62.0% | 47.8% | 51.4% | +0.9% | +21.7% | 0.2% |
| Morez Johnson Jr. 3PM over 0.5 (1+) | DAL @ HOU | draftkings | 2.53 | 2.51 | 2.10 | 47.7% | 37.2% | 39.9% | +0.8% | +20.6% | 0.1% |
| Fred VanVleet PR over 12.5 (13+) | DAL @ HOU | draftkings | 1.85 | 1.84 | 1.54 | 65.1% | 50.8% | 54.4% | +0.6% | +20.3% | 0.2% |
| Naji Marshall STL over 1.5 (2+) | DAL @ HOU | draftkings | 2.44 | 2.43 | 2.04 | 49.1% | 38.4% | 41.1% | +0.4% | +19.8% | 0.1% |
| Santi Aldama PTS over 15.5 (16+) | DAL @ HOU | tab | 2.00 | 1.99 | 1.76 | 56.8% | 47.9% | 50.1% | +0.3% | +13.6% | 0.1% |
| Fred VanVleet RA over 7.5 (8+) | DAL @ HOU | draftkings | 2.07 | 2.07 | 1.74 | 57.5% | 45.3% | 48.4% | +0.2% | +19.0% | 0.1% |
| Amen Thompson PTS over 15.5 (16+) | DAL @ HOU | pointsbetau | 1.95 | 1.95 | 1.86 | 53.7% | 50.5% | 51.3% | +0.2% | +4.9% | 0.1% |

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Morez Johnson Jr. | 99% | 34.5<br><sub>35,31,33,30,27</sub> | 15.4<br><sub>14,16,14,8,9</sub> | 12.5 · 11.5<br><sub>o 56% · u 44%</sub> | 7.9<br><sub>9,13,5,10,6</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>5,2,2,2,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.6<br><sub>0,0,0,0,1</sub> | 0.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.5 | 2.8 | 26.8 |
| Zaccharie Risacher | 99% | 33.0<br><sub>33,29,35,20,27</sub> | 15.3<br><sub>15,20,14,3,13</sub> | 12.5 · 11.5<br><sub>o 56% · u 44%</sub> | 5.6<br><sub>5,2,7,2,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>2,2,0,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>1,2,0,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.7 | 1.9 | 22.9 |
| Santi Aldama | 99% | 32.1<br><sub>25,19,24,26,32</sub> | 17.7<br><sub>7,6,2,18,24</sub> | 13.5 · 15.5<br><sub>o 53% · u 47%</sub> | 6.7<br><sub>8,3,5,3,5</sub> | 4.5<br><sub>o 61% · u 39%</sub> | 3.4<br><sub>4,3,2,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>1,0,0,3,4</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.5 | 2.4 | 27.8 |
| Naji Marshall | 88% | 30.5<br><sub>23,12,-,15,24</sub> | 17.6<br><sub>10,3,-,10,15</sub> | 15.5 · 15.5<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>5,0,-,1,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>2,1,-,1,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>0,1,-,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.7 | 0.2 | 2.6 | 25.4 |
| Walter Clayton Jr. | 99% | 29.4<br><sub>19,17,10,8,9</sub> | 15.8<br><sub>14,3,0,0,1</sub> |  | 3.2<br><sub>0,1,0,0,1</sub> |  | 4.8<br><sub>2,5,2,2,0</sub> |  | 2.0<br><sub>2,1,0,0,0</sub> |  | 1.0 | 0.2 | 2.4 | 23.7 |
| Max Christie | 99% | 29.3<br><sub>12,30,23,22,19</sub> | 14.8<br><sub>3,22,9,11,3</sub> | 9.5 · 10.5<br><sub>o 58% · u 42%</sub> | 3.3<br><sub>2,2,2,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>0,3,0,0,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>0,6,3,3,1</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 0.8 | 0.4 | 1.9 | 20.2 |
| Sergio de Larrea | 67% | 26.3<br><sub>-,-,9,9,9</sub> | 9.8<br><sub>-,-,1,2,4</sub> |  | 4.7<br><sub>-,-,3,2,1</sub> |  | 2.9<br><sub>-,-,1,2,2</sub> |  | 0.9<br><sub>-,-,0,0,0</sub> |  | 0.7 | 0.3 | 1.6 | 17.3 |
| Marcus Sasser | 52% | 22.4<br><sub>2,-,2,-,-</sub> | 9.8<br><sub>0,-,0,-,-</sub> |  | 1.9<br><sub>0,-,0,-,-</sub> |  | 2.6<br><sub>0,-,0,-,-</sub> |  | 1.5<br><sub>0,-,0,-,-</sub> |  | 0.8 | 0.1 | 1.5 | 14.3 |
| Moussa Cisse | 64% | 18.6<br><sub>10,5,4,2,-</sub> | 5.5<br><sub>3,0,0,0,-</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 6.8<br><sub>6,5,0,0,-</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 0.6<br><sub>1,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.6 | 1.1 | 1.1 | 13.0 |
| Tarik Biberovic | 30% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |

</details>

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Amen Thompson | 98% | 36.2<br><sub>31,30,32,37,38</sub> | 17.0<br><sub>4,20,11,15,15</sub> | 15.5 · 15.5<br><sub>o 51% · u 49%</sub> | 7.3<br><sub>8,4,10,8,7</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>1,3,2,8,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.8<br><sub>1,2,0,0,0</sub> | 0.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.6 | 2.0 | 28.7 |
| Kevin Durant | 99% | 36.1<br><sub>35,30,36,33,-</sub> | 22.7<br><sub>21,26,18,16,-</sub> | 20.5 · 20.5<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>1,6,4,3,-</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.5<br><sub>2,3,3,5,-</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,3,0,0,-</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.8 | 2.8 | 31.9 |
| Alperen Sengun | 93% | 35.8<br><sub>36,32,40,38,34</sub> | 22.3<br><sub>26,27,36,28,17</sub> | 21.5 · 22.5<br><sub>o 50% · u 50%</sub> | 9.6<br><sub>10,11,18,8,10</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 7.4<br><sub>7,7,4,6,9</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 0.7<br><sub>2,1,1,1,0</sub> | 0.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.8 | 3.2 | 39.2 |
| Jabari Smith Jr. | 99% | 33.6<br><sub>12,-,29,33,38</sub> | 15.1<br><sub>6,-,13,13,28</sub> | 13.5 · 13.5<br><sub>o 52% · u 48%</sub> | 6.1<br><sub>4,-,3,5,2</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>1,-,1,0,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>0,-,2,3,4</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.7 | 0.9 | 1.1 | 23.1 |
| Fred VanVleet | 91% | 32.3<br><sub>34,24,31,30,-</sub> | 12.5<br><sub>22,2,8,8,-</sub> | 10.5 · 10.5<br><sub>o 53% · u 47%</sub> | 2.8<br><sub>3,3,0,2,-</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 5.5<br><sub>3,2,5,3,-</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>6,0,2,2,-</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.5 | 0.5 | 1.5 | 20.9 |
| Reed Sheppard | 99% | 24.9<br><sub>20,17,16,23,31</sub> | 11.1<br><sub>6,3,4,23,15</sub> | 9.5 · 9.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>2,2,1,1,2</sub> |  | 2.9<br><sub>3,3,0,1,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>2,1,0,7,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.6 | 0.5 | 1.1 | 16.2 |
| Tari Eason | 64% | 24.0<br><sub>28,28,25,-,-</sub> | 10.0<br><sub>13,12,11,-,-</sub> | 9.5 · 9.5<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>3,7,7,-,-</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>2,1,1,-,-</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>3,3,0,-,-</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.2 | 0.8 | 1.3 | 16.8 |
| Bogdan Bogdanovic | 67% | 14.9<br><sub>6,13,5,-,21</sub> | 5.6<br><sub>0,3,0,-,11</sub> |  | 1.7<br><sub>0,3,0,-,2</sub> |  | 1.4<br><sub>0,3,1,-,2</sub> |  | 0.8<br><sub>0,1,0,-,1</sub> |  | 0.5 | 0.1 | 0.7 | 8.7 |
| Steven Adams | 58% | 13.1<br><sub>-,13,6,13,-</sub> | 3.3<br><sub>-,2,1,2,-</sub> |  | 4.6<br><sub>-,4,2,3,-</sub> |  | 0.8<br><sub>-,0,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.4 | 0.4 | 0.7 | 8.7 |
| Isaiah Crawford | 80% | 12.2<br><sub>-,5,1,11,21</sub> | 3.1<br><sub>-,0,0,0,3</sub> |  | 2.2<br><sub>-,2,1,0,3</sub> |  | 0.6<br><sub>-,0,0,0,1</sub> |  | 0.2<br><sub>-,0,0,0,1</sub> |  | 0.4 | 0.4 | 0.4 | 5.9 |
| Clint Capela | 64% | 12.0<br><sub>10,-,-,4,12</sub> | 3.4<br><sub>4,-,-,0,4</sub> |  | 4.5<br><sub>9,-,-,2,11</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.8 | 0.6 | 8.6 |
| Jae'Sean Tate | 88% | 8.7<br><sub>6,5,1,4,13</sub> | 2.6<br><sub>0,4,0,2,2</sub> |  | 2.2<br><sub>5,1,0,3,6</sub> |  | 0.7<br><sub>1,0,0,2,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.6 |
| Oscar Tshiebwe | 52% | 6.9<br><sub>-,-,1,-,-</sub> | 2.7<br><sub>-,-,0,-,-</sub> |  | 2.7<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Bruce Thornton | 52% | 6.7<br><sub>-,5,-,-,-</sub> | 3.3<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,1,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.2 |

</details>


### BOS @ UTA
Out: Ace Bailey (UTA), Josh Green (UTA), Jaxson Hayes (UTA), Jusuf Nurkic (UTA), Darryn Peterson (UTA), Devin Carter (BOS), Mitchell Robinson (BOS), Jayson Tatum (BOS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaren Jackson Jr. PTS over 11.5 (12+) | BOS @ UTA | draftkings | 1.88 | 1.87 | 1.55 | 64.4% | 49.8% | 53.5% | +0.9% | +21.4% | 0.2% |
| Jaren Jackson Jr. PA over 13.5 (14+) | BOS @ UTA | draftkings | 1.89 | 1.88 | 1.58 | 63.3% | 49.6% | 53.1% | +0.5% | +19.9% | 0.1% |
| Jaren Jackson Jr. PRA over 17.5 (18+) | BOS @ UTA | draftkings | 1.81 | 1.81 | 1.51 | 66.2% | 51.6% | 55.4% | +0.4% | +20.0% | 0.1% |

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Paul George | 91% | 33.3<br><sub>32,43,25,35,33</sub> | 22.0<br><sub>30,21,6,20,25</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.4<br><sub>4,3,3,8,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>2,1,2,6,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>6,3,2,4,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.2 | 0.4 | 2.6 | 31.9 |
| Derrick White | 98% | 32.6<br><sub>36,38,23,33,28</sub> | 17.9<br><sub>16,15,20,12,5</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>5,9,6,3,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.7<br><sub>7,6,2,7,2</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>3,1,2,2,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.9 | 1.5 | 28.0 |
| Payton Pritchard | 91% | 32.3<br><sub>31,30,27,34,35</sub> | 19.7<br><sub>12,11,19,28,27</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>2,4,2,3,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>4,2,6,5,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>2,1,3,7,5</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.2 | 1.7 | 28.8 |
| Neemias Queta | 99% | 26.3<br><sub>-,27,28,23,20</sub> | 13.3<br><sub>-,17,15,16,11</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 9.0<br><sub>-,16,9,7,5</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>-,2,3,1,0</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.4<br><sub>-,3,1,0,1</sub> |  | 0.7 | 1.2 | 1.5 | 25.0 |
| Sam Hauser | 99% | 24.7<br><sub>13,16,15,17,18</sub> | 9.8<br><sub>3,0,3,6,6</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>0,2,1,2,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>4,2,0,1,0</sub> |  | 2.0<br><sub>1,0,1,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.7 | 0.2 | 0.4 | 15.2 |
| Baylor Scheierman | 91% | 24.5<br><sub>18,28,16,16,26</sub> | 10.2<br><sub>2,6,13,7,5</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>9,4,4,4,8</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>1,1,1,4,0</sub> |  | 1.6<br><sub>0,2,3,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.1 | 1.1 | 18.1 |
| Jordan Walsh | 97% | 17.7<br><sub>19,15,19,18,7</sub> | 6.7<br><sub>2,7,10,8,2</sub> |  | 4.0<br><sub>4,6,7,3,4</sub> |  | 0.8<br><sub>1,2,1,1,0</sub> |  | 0.9<br><sub>0,1,2,2,0</sub> |  | 0.7 | 0.4 | 0.4 | 11.5 |
| Luka Garza | 77% | 16.2<br><sub>20,-,7,5,5</sub> | 7.5<br><sub>6,-,10,3,3</sub> |  | 3.7<br><sub>3,-,5,1,0</sub> |  | 1.5<br><sub>0,-,1,1,0</sub> |  | 0.8<br><sub>2,-,1,1,1</sub> |  | 0.4 | 0.5 | 0.6 | 12.8 |
| Hugo Gonzalez | 96% | 15.7<br><sub>9,4,12,5,9</sub> | 5.2<br><sub>0,0,3,2,5</sub> |  | 3.4<br><sub>5,0,0,1,2</sub> |  | 0.8<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>0,0,1,0,1</sub> |  | 0.6 | 0.4 | 0.7 | 9.4 |
| Mike Conley | 43% | 14.3<br><sub>-,-,7,-,-</sub> | 5.4<br><sub>-,-,0,-,-</sub> |  | 1.7<br><sub>-,-,1,-,-</sub> |  | 2.8<br><sub>-,-,2,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.7 | 0.2 | 0.7 | 9.9 |
| Ron Harper Jr. | 58% | 12.3<br><sub>-,-,7,-,1</sub> | 4.7<br><sub>-,-,0,-,0</sub> |  | 1.5<br><sub>-,-,1,-,1</sub> |  | 0.7<br><sub>-,-,1,-,0</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.5 | 0.2 | 0.3 | 6.9 |
| Chris Cenac Jr. | 52% | 10.1<br><sub>-,-,5,-,4</sub> | 3.7<br><sub>-,-,2,-,0</sub> |  | 2.9<br><sub>-,-,2,-,1</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.4 | 0.2 | 0.5 | 7.2 |
| Dillon Mitchell | 52% | 8.9<br><sub>-,-,7,-,-</sub> | 7.2<br><sub>-,-,0,-,-</sub> |  | 2.1<br><sub>-,-,3,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.2 | 0.4 | 9.8 |
| Amari Williams | 35% | 6.9<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 4.0 |

</details>

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 35.8<br><sub>36,37,35,38,37</sub> | 21.1<br><sub>21,17,17,21,19</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>6,6,3,1,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 8.3<br><sub>12,17,8,14,11</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>2,1,2,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.2 | 3.6 | 33.1 |
| Lauri Markkanen | 99% | 35.4<br><sub>35,40,37,38,35</sub> | 21.0<br><sub>20,30,19,25,24</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>9,5,8,4,8</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>2,1,2,3,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>3,7,3,6,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.4 | 1.9 | 29.9 |
| Svi Mykhailiuk | 91% | 27.0<br><sub>22,22,21,28,27</sub> | 9.8<br><sub>3,6,6,10,23</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>3,1,0,3,6</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>3,3,0,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.0<br><sub>1,2,2,2,7</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.5 | 0.2 | 1.0 | 14.8 |
| Jaren Jackson Jr. | 98% | 25.9<br><sub>21,19,22,21,20</sub> | 14.8<br><sub>10,8,15,7,8</sub> | 11.5 · –<br><sub>o 54% · u 46%</sub> | 5.0<br><sub>7,5,4,7,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>2,1,1,5,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.3<br><sub>0,0,2,1,0</sub> |  | 0.9 | 0.9 | 1.9 | 21.9 |
| Brice Sensabaugh | 99% | 25.0<br><sub>19,24,21,10,22</sub> | 12.5<br><sub>9,8,7,0,14</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>2,2,1,2,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>0,0,3,0,1</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 2.1<br><sub>1,2,1,0,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.6 | 0.2 | 1.4 | 18.2 |
| Mo Bamba | 48% | 22.8<br><sub>-,-,-,-,28</sub> | 6.9<br><sub>-,-,-,-,6</sub> |  | 7.1<br><sub>-,-,-,-,12</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.5 | 1.1 | 0.9 | 15.2 |
| Cam Thomas | 98% | 20.4<br><sub>12,13,24,24,12</sub> | 11.1<br><sub>5,16,18,18,5</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>1,4,2,2,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 3.0<br><sub>0,1,5,4,0</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>1,2,2,0,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.4 | 0.1 | 1.3 | 16.2 |
| Josh Okogie | 99% | 19.6<br><sub>14,17,15,10,16</sub> | 5.6<br><sub>0,3,3,5,0</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>4,3,5,4,0</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>0,1,1,1,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.7<br><sub>0,1,1,1,0</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 0.9 | 0.3 | 0.8 | 9.8 |
| Isaiah Collier | 67% | 17.5<br><sub>-,-,6,10,12</sub> | 7.4<br><sub>-,-,4,7,0</sub> |  | 2.4<br><sub>-,-,1,2,1</sub> |  | 4.2<br><sub>-,-,1,4,3</sub> |  | 0.5<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.2 | 1.3 | 14.0 |
| Kyle Filipowski | 48% | 14.3<br><sub>-,-,-,4,-</sub> | 6.8<br><sub>-,-,-,0,-</sub> |  | 4.6<br><sub>-,-,-,1,-</sub> |  | 1.4<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.2 | 0.8 | 12.9 |
| Chucky Hepburn | 52% | 12.6 | 0.4 |  | 1.4 |  | 1.9 |  | 0.0 |  | 0.4 | 0.2 | 0.6 | 3.7 |
| Harrison Ingram | 43% | 11.9<br><sub>-,-,-,-,-</sub> | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.5 | 1.5 |
| Jonas Aidoo | 52% | 11.2<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 6.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 7.3 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2027-01-01/`._
