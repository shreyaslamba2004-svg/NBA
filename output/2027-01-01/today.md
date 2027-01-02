# NBA model · Fri 01 Jan 2027 (US date)

Updated **Sat 02 Jan, 12:18 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2027-01-01/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

2 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| DAL @ HOU | player minutes | Walter Clayton Jr. projected 32 min; most in his last 10 games is 21 | minutes 32 vs 16 this season; teammates out: Flagg, Gafford, Irving, II (~162 min a game) |
| DAL @ HOU | player minutes | Naji Marshall projected 33 min; most in his last 10 games is 29 | minutes 33 vs 22 this season; teammates out: Flagg, Gafford, Irving, II (~162 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Max Christie PTS over 11.5 (12+) | DAL @ HOU | draftkings | 2.42 | 2.03 | 1.68 | 59.5% | 45.7% | 49.2% | +19.2% | +44.0% | 2.0% |
| Naji Marshall PTS over 19.5 (20+) | DAL @ HOU | draftkings | 3.49 | 3.31 | 2.48 | 40.3% | 26.8% | 30.2% | +5.5% | +40.5% | 0.5% |
| Morez Johnson Jr. PR over 24.5 (25+) | DAL @ HOU | draftkings | 3.50 | 3.33 | 2.52 | 39.7% | 26.7% | 30.0% | +5.1% | +39.0% | 0.5% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Santi Aldama AST over 5.5 (6+) | DAL @ HOU | draftkings | 15.60 | 12.03 | 6.65 | 15.0% | 6.0% | 8.3% | +29.6% | +134.6% | 0.5% |
| Morez Johnson Jr. PA over 24.5 (25+) | DAL @ HOU | draftkings | 11.20 | 8.98 | 5.19 | 19.3% | 8.3% | 11.1% | +24.8% | +115.7% | 0.6% |
| Morez Johnson Jr. AST over 5.5 (6+) | DAL @ HOU | draftkings | 13.60 | 10.99 | 6.43 | 15.6% | 6.9% | 9.1% | +23.7% | +111.6% | 0.5% |
| Morez Johnson Jr. PA over 29.5 (30+) | DAL @ HOU | draftkings | 27.00 | 21.98 | 12.94 | 7.7% | 3.5% | 4.5% | +23.0% | +108.7% | 0.2% |
| Naji Marshall PRA over 39.5 (40+) | DAL @ HOU | draftkings | 21.00 | 17.61 | 10.82 | 9.2% | 4.5% | 5.7% | +19.2% | +94.2% | 0.2% |
| Naji Marshall PRA over 34.5 (35+) | DAL @ HOU | draftkings | 9.90 | 8.41 | 5.26 | 19.0% | 9.4% | 11.9% | +17.7% | +88.2% | 0.5% |
| Naji Marshall PR over 34.5 (35+) | DAL @ HOU | draftkings | 20.40 | 17.36 | 10.87 | 9.2% | 4.6% | 5.8% | +17.6% | +87.7% | 0.2% |
| Max Christie PRA over 24.5 (25+) | DAL @ HOU | draftkings | 9.20 | 7.83 | 4.91 | 20.4% | 10.2% | 12.8% | +17.5% | +87.4% | 0.5% |
| Naji Marshall PTS over 29.5 (30+) | DAL @ HOU | draftkings | 20.60 | 17.57 | 11.04 | 9.1% | 4.5% | 5.7% | +17.3% | +86.5% | 0.2% |
| Naji Marshall PR over 29.5 (30+) | DAL @ HOU | draftkings | 9.20 | 7.94 | 5.09 | 19.7% | 10.2% | 12.6% | +15.8% | +80.8% | 0.5% |
| Jaren Jackson Jr. PTS over 24.5 (25+) | BOS @ UTA | draftkings | 18.60 | 16.08 | 10.30 | 9.7% | 5.0% | 6.2% | +15.8% | +80.6% | 0.2% |
| Max Christie PTS over 19.5 (20+) | DAL @ HOU | draftkings | 10.80 | 9.34 | 6.00 | 16.7% | 8.6% | 10.7% | +15.6% | +80.1% | 0.4% |
| Santi Aldama REB over 9.5 (10+) | DAL @ HOU | draftkings | 10.50 | 9.14 | 5.93 | 16.9% | 8.9% | 10.9% | +14.9% | +77.2% | 0.4% |
| Naji Marshall PTS over 24.5 (25+) | DAL @ HOU | draftkings | 8.60 | 7.50 | 4.88 | 20.5% | 10.9% | 13.3% | +14.7% | +76.4% | 0.5% |
| Jaren Jackson Jr. PRA over 29.5 (30+) | BOS @ UTA | draftkings | 10.10 | 8.81 | 5.73 | 17.4% | 9.2% | 11.3% | +14.7% | +76.3% | 0.4% |
| Kevin Durant PA over 39.5 (40+) | DAL @ HOU | draftkings | 19.00 | 16.72 | 11.05 | 9.0% | 4.9% | 6.0% | +13.6% | +72.0% | 0.2% |
| Jaren Jackson Jr. PRA over 34.5 (35+) | BOS @ UTA | draftkings | 20.40 | 18.02 | 11.97 | 8.4% | 4.6% | 5.5% | +13.2% | +70.5% | 0.2% |
| Jaren Jackson Jr. PA over 24.5 (25+) | BOS @ UTA | draftkings | 11.60 | 10.26 | 6.82 | 14.7% | 8.1% | 9.8% | +13.1% | +70.2% | 0.3% |
| Max Christie PRA over 29.5 (30+) | DAL @ HOU | draftkings | 20.00 | 17.76 | 11.91 | 8.4% | 4.7% | 5.6% | +12.5% | +68.0% | 0.2% |
| Zaccharie Risacher REB over 7.5 (8+) | DAL @ HOU | draftkings | 7.30 | 6.52 | 4.40 | 22.7% | 12.8% | 15.3% | +12.0% | +65.9% | 0.5% |
| Kevin Durant PTS over 34.5 (35+) | DAL @ HOU | draftkings | 18.40 | 16.56 | 11.33 | 8.8% | 5.1% | 6.0% | +11.1% | +62.5% | 0.2% |
| Morez Johnson Jr. PR over 29.5 (30+) | DAL @ HOU | draftkings | 8.20 | 7.39 | 5.07 | 19.7% | 11.4% | 13.5% | +10.9% | +61.7% | 0.4% |
| Zaccharie Risacher REB over 9.5 (10+) | DAL @ HOU | draftkings | 19.80 | 17.86 | 12.25 | 8.2% | 4.7% | 5.6% | +10.9% | +61.6% | 0.1% |
| Naji Marshall PRA over 29.5 (30+) | DAL @ HOU | draftkings | 4.54 | 4.10 | 2.81 | 35.5% | 20.6% | 24.4% | +10.8% | +61.3% | 0.8% |
| Santi Aldama REB over 11.5 (12+) | DAL @ HOU | draftkings | 24.00 | 21.69 | 14.94 | 6.7% | 3.9% | 4.6% | +10.7% | +60.7% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Santi Aldama AST over 3.5 (4+) | DAL @ HOU | draftkings | 3.93 | 3.45 | 2.27 | 44.0% | 23.8% | 29.0% | +13.8% | +72.9% | 1.2% |
| Max Christie PRA over 19.5 (20+) | DAL @ HOU | draftkings | 3.87 | 3.47 | 2.36 | 42.3% | 24.1% | 28.8% | +11.5% | +63.8% | 1.0% |
| Morez Johnson Jr. AST over 3.5 (4+) | DAL @ HOU | draftkings | 3.56 | 3.22 | 2.23 | 44.9% | 26.2% | 31.0% | +10.5% | +59.9% | 1.0% |
| Santi Aldama PRA over 20.5 (21+) | DAL @ HOU | draftkings | 1.83 | 1.73 | 1.29 | 77.4% | 51.2% | 57.9% | +5.7% | +41.3% | 1.7% |
| Walter Clayton Jr. PTS over 11.5 (12+) | DAL @ HOU | tab | 2.00 | 1.89 | 1.41 | 70.7% | 46.7% | 52.8% | +5.7% | +41.4% | 1.4% |
| Santi Aldama PA over 15.5 (16+) | DAL @ HOU | draftkings | 1.93 | 1.82 | 1.38 | 72.7% | 48.7% | 54.9% | +5.7% | +40.0% | 1.5% |
| Santi Aldama AST over 2.5 (3+) | DAL @ HOU | draftkings | 2.18 | 2.06 | 1.55 | 64.7% | 42.9% | 48.5% | +5.6% | +41.1% | 1.2% |
| Zaccharie Risacher REB over 5.5 (6+) | DAL @ HOU | draftkings | 2.87 | 2.72 | 2.05 | 48.7% | 32.6% | 36.7% | +5.3% | +39.8% | 0.7% |
| Santi Aldama RA over 7.5 (8+) | DAL @ HOU | draftkings | 1.84 | 1.75 | 1.33 | 75.3% | 50.9% | 57.1% | +5.2% | +38.5% | 1.5% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| DAL @ HOU | Sat 02 Jan 12:30 | 109.2–116.2 | DAL 31% | 3.24 / 1.45 | HOU -7.5 | 225.5 | HOU -13.5 covers 32%; o219.5 62% |
| BOS @ UTA | Sat 02 Jan 13:30 | 117.8–107.0 | BOS 78% | 1.28 / 4.56 | UTA +10.5 | 224.5 | UTA +8.5 covers 43%; o223.5 53% |

### DAL @ HOU
Out: Marcus Smart (HOU), Cooper Flagg (DAL), Daniel Gafford (DAL), Kyrie Irving (DAL), Dereck Lively II (DAL), Caleb Martin (DAL), P.J. Washington (DAL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Max Christie PTS over 11.5 (12+) | DAL @ HOU | draftkings | 2.42 | 2.03 | 1.68 | 59.5% | 45.7% | 49.2% | +19.2% | +44.0% | 2.0% |
| Fred VanVleet PTS over 10.5 (11+) | DAL @ HOU | pointsbetau | 2.00 | 1.92 | 1.71 | 58.5% | 50.0% | 52.2% | +4.3% | +16.9% | 1.1% |
| Morez Johnson Jr. PTS over 12.5 (13+) | DAL @ HOU | draftkings | 2.01 | 1.94 | 1.59 | 62.7% | 47.8% | 51.6% | +3.8% | +26.1% | 0.9% |
| Max Christie PTS over 10.5 (11+) | DAL @ HOU | ladbrokes_au | 1.85 | 1.80 | 1.51 | 66.4% | 51.6% | 55.4% | +2.4% | +22.7% | 0.7% |
| Naji Marshall PTS over 15.5 (16+) | DAL @ HOU | sportsbet | 1.96 | 1.92 | 1.63 | 61.3% | 48.9% | 52.1% | +2.2% | +20.2% | 0.6% |
| Zaccharie Risacher PTS over 12.5 (13+) | DAL @ HOU | pointsbetau | 2.00 | 1.96 | 1.65 | 60.5% | 47.8% | 51.1% | +2.1% | +20.9% | 0.5% |
| Alperen Sengun PTS under 22.5 | DAL @ HOU | unibet | 1.92 | 1.88 | 1.77 | 56.6% | 52.0% | 53.2% | +2.0% | +8.6% | 0.5% |
| Naji Marshall REB over 3.5 (4+) | DAL @ HOU | draftkings | 2.03 | 2.02 | 1.68 | 59.7% | 46.2% | 49.6% | +0.7% | +21.1% | 0.2% |
| Naji Marshall RA over 7.5 (8+) | DAL @ HOU | draftkings | 2.06 | 2.05 | 1.71 | 58.5% | 45.4% | 48.8% | +0.5% | +20.5% | 0.1% |
| Fred VanVleet PA over 15.5 (16+) | DAL @ HOU | draftkings | 1.95 | 1.94 | 1.64 | 60.9% | 48.2% | 51.4% | +0.4% | +18.9% | 0.1% |
| Zaccharie Risacher PTS over 11.5 (12+) | DAL @ HOU | ladbrokes_au | 1.80 | 1.79 | 1.50 | 66.7% | 52.0% | 55.8% | +0.4% | +20.0% | 0.1% |
| Naji Marshall PTS over 14.5 (15+) | DAL @ HOU | draftkings | 1.79 | 1.79 | 1.50 | 66.8% | 52.2% | 56.0% | +0.4% | +19.9% | 0.1% |
| Zaccharie Risacher PA over 13.5 (14+) | DAL @ HOU | draftkings | 1.82 | 1.81 | 1.51 | 66.1% | 51.4% | 55.1% | +0.3% | +20.3% | 0.1% |
| Max Christie RA over 4.5 (5+) | DAL @ HOU | draftkings | 2.08 | 2.07 | 1.74 | 57.4% | 45.0% | 48.2% | +0.3% | +19.5% | 0.1% |
| Santi Aldama PTS over 14.5 (15+) | DAL @ HOU | pointsbetau | 1.90 | 1.90 | 1.66 | 60.4% | 50.1% | 52.7% | +0.2% | +14.8% | 0.1% |
| Naji Marshall STL over 1.5 (2+) | DAL @ HOU | draftkings | 2.22 | 2.22 | 1.86 | 53.9% | 42.1% | 45.1% | +0.1% | +19.6% | 0.0% |
| Fred VanVleet PRA over 17.5 (18+) | DAL @ HOU | draftkings | 1.84 | 1.84 | 1.54 | 64.8% | 50.8% | 54.4% | +0.1% | +19.3% | 0.0% |

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Morez Johnson Jr. | 100% | 35.0<br><sub>35,31,33,30,27</sub> | 15.2<br><sub>14,16,14,8,9</sub> | 12.5 · 11.5<br><sub>o 56% · u 44%</sub> | 8.0<br><sub>9,13,5,10,6</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>5,2,2,2,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.7<br><sub>0,0,0,0,1</sub> | 0.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.5 | 2.8 | 26.8 |
| Zaccharie Risacher | 100% | 33.3<br><sub>33,29,35,20,27</sub> | 14.9<br><sub>15,20,14,3,13</sub> | 12.5 · 11.5<br><sub>o 56% · u 44%</sub> | 5.7<br><sub>5,2,7,2,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>2,2,0,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>1,2,0,1,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.7 | 1.9 | 22.5 |
| Naji Marshall | 100% | 33.2<br><sub>23,12,-,15,24</sub> | 18.6<br><sub>10,3,-,10,15</sub> | 14.5 · 15.5<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>5,0,-,1,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>2,1,-,1,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>0,1,-,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.9 | 0.2 | 2.9 | 27.1 |
| Santi Aldama | 99% | 32.3<br><sub>25,19,24,26,32</sub> | 17.3<br><sub>7,6,2,18,24</sub> | 12.5 · 15.5<br><sub>o 53% · u 47%</sub> | 6.8<br><sub>8,3,5,3,5</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>4,3,2,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>1,0,0,3,4</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.5 | 2.4 | 27.5 |
| Walter Clayton Jr. | 100% | 32.1<br><sub>19,17,10,8,9</sub> | 15.8<br><sub>14,3,0,0,1</sub> |  | 3.5<br><sub>0,1,0,0,1</sub> |  | 5.2<br><sub>2,5,2,2,0</sub> |  | 2.1<br><sub>2,1,0,0,0</sub> |  | 1.1 | 0.2 | 2.6 | 24.4 |
| Max Christie | 99% | 29.1<br><sub>12,30,23,22,19</sub> | 13.7<br><sub>3,22,9,11,3</sub> | 9.5 · 10.5<br><sub>o 57% · u 43%</sub> | 3.3<br><sub>2,2,2,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>0,3,0,0,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>0,6,3,3,1</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.7 | 0.4 | 1.8 | 18.9 |
| Moussa Cisse | 100% | 24.4<br><sub>10,5,4,2,-</sub> | 7.0<br><sub>3,0,0,0,-</sub> |  | 9.0<br><sub>6,5,0,0,-</sub> |  | 0.8<br><sub>1,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.8 | 1.5 | 1.5 | 16.8 |
| Sergio de Larrea | 67% | 23.9<br><sub>-,-,9,9,9</sub> | 8.6<br><sub>-,-,1,2,4</sub> |  | 4.2<br><sub>-,-,3,2,1</sub> |  | 2.6<br><sub>-,-,1,2,2</sub> |  | 0.8<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.3 | 1.5 | 15.3 |
| Marcus Sasser | 52% | 20.4<br><sub>2,-,2,-,-</sub> | 8.7<br><sub>0,-,0,-,-</sub> |  | 1.8<br><sub>0,-,0,-,-</sub> |  | 2.3<br><sub>0,-,0,-,-</sub> |  | 1.3<br><sub>0,-,0,-,-</sub> |  | 0.7 | 0.1 | 1.3 | 12.8 |
| Tarik Biberovic | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.8 |

</details>

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 100% | 35.8<br><sub>35,30,36,33,-</sub> | 21.8<br><sub>21,26,18,16,-</sub> | 20.5 · 20.5<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>1,6,4,3,-</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.4<br><sub>2,3,3,5,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>1,3,0,0,-</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.8 | 2.8 | 30.9 |
| Amen Thompson | 100% | 35.8<br><sub>31,30,32,37,38</sub> | 16.6<br><sub>4,20,11,15,15</sub> | 15.5 · 15.5<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>8,4,10,8,7</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>1,3,2,8,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 0.7<br><sub>1,2,0,0,0</sub> | 0.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.6 | 2.0 | 28.1 |
| Alperen Sengun | 100% | 35.7<br><sub>36,32,40,38,34</sub> | 22.2<br><sub>26,27,36,28,17</sub> | 21.5 · 22.5<br><sub>o 50% · u 50%</sub> | 9.5<br><sub>10,11,18,8,10</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 7.4<br><sub>7,7,4,6,9</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 0.7<br><sub>2,1,1,1,0</sub> | 0.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.8 | 3.2 | 39.1 |
| Jabari Smith Jr. | 100% | 33.2<br><sub>12,-,29,33,38</sub> | 14.9<br><sub>6,-,13,13,28</sub> | 13.5 · 13.5<br><sub>o 52% · u 48%</sub> | 6.0<br><sub>4,-,3,5,2</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>1,-,1,0,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>0,-,2,3,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.9 | 1.1 | 22.7 |
| Fred VanVleet | 100% | 32.1<br><sub>34,24,31,30,-</sub> | 12.3<br><sub>22,2,8,8,-</sub> | 10.5 · 10.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>3,3,0,2,-</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 5.6<br><sub>3,2,5,3,-</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>6,0,2,2,-</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.5 | 0.5 | 1.4 | 20.7 |
| Reed Sheppard | 99% | 24.3<br><sub>20,17,16,23,31</sub> | 10.8<br><sub>6,3,4,23,15</sub> | 10.5 · 9.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>2,2,1,1,2</sub> |  | 2.8<br><sub>3,3,0,1,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>2,1,0,7,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.6 | 0.5 | 1.1 | 15.8 |
| Tari Eason | 64% | 23.4<br><sub>28,28,25,-,-</sub> | 9.8<br><sub>13,12,11,-,-</sub> | 9.5 · 9.5<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>3,7,7,-,-</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>2,1,1,-,-</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>3,3,0,-,-</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.2 | 0.8 | 1.2 | 16.3 |
| Bogdan Bogdanovic | 67% | 14.1<br><sub>6,13,5,-,21</sub> | 5.3<br><sub>0,3,0,-,11</sub> |  | 1.6<br><sub>0,3,0,-,2</sub> |  | 1.4<br><sub>0,3,1,-,2</sub> |  | 0.7<br><sub>0,1,0,-,1</sub> |  | 0.5 | 0.1 | 0.7 | 8.4 |
| Steven Adams | 58% | 12.1<br><sub>-,13,6,13,-</sub> | 3.2<br><sub>-,2,1,2,-</sub> |  | 4.3<br><sub>-,4,2,3,-</sub> |  | 0.8<br><sub>-,0,0,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.4 | 0.7 | 8.2 |
| Clint Capela | 64% | 11.5<br><sub>10,-,-,4,12</sub> | 3.3<br><sub>4,-,-,0,4</sub> |  | 4.5<br><sub>9,-,-,2,11</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.7 | 0.5 | 8.5 |
| Isaiah Crawford | 80% | 11.3<br><sub>-,5,1,11,21</sub> | 3.1<br><sub>-,0,0,0,3</sub> |  | 2.1<br><sub>-,2,1,0,3</sub> |  | 0.6<br><sub>-,0,0,0,1</sub> |  | 0.2<br><sub>-,0,0,0,1</sub> |  | 0.3 | 0.3 | 0.3 | 5.7 |
| Jae'Sean Tate | 88% | 8.1<br><sub>6,5,1,4,13</sub> | 2.6<br><sub>0,4,0,2,2</sub> |  | 2.0<br><sub>5,1,0,3,6</sub> |  | 0.7<br><sub>1,0,0,2,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.3 |
| Oscar Tshiebwe | 52% | 6.7<br><sub>-,-,1,-,-</sub> | 2.6<br><sub>-,-,0,-,-</sub> |  | 2.6<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.6 |
| Bruce Thornton | 52% | 6.2<br><sub>-,5,-,-,-</sub> | 3.1<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,1,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.9 |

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
| Payton Pritchard | 91% | 32.3<br><sub>31,30,27,34,35</sub> | 19.7<br><sub>12,11,19,28,27</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>2,4,2,3,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>4,2,6,5,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>2,1,3,7,5</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.2 | 1.7 | 28.8 |
| Neemias Queta | 99% | 26.3<br><sub>-,27,28,23,20</sub> | 13.3<br><sub>-,17,15,16,11</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 9.0<br><sub>-,16,9,7,5</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>-,2,3,1,0</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.4<br><sub>-,3,1,0,1</sub> |  | 0.7 | 1.2 | 1.5 | 25.0 |
| Sam Hauser | 99% | 24.7<br><sub>13,16,15,17,18</sub> | 9.8<br><sub>3,0,3,6,6</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>0,2,1,2,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>4,2,0,1,0</sub> |  | 2.0<br><sub>1,0,1,2,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.7 | 0.2 | 0.4 | 15.2 |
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
