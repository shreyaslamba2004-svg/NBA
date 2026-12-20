# NBA model · Sun 20 Dec 2026 (US date)

Updated **Sun 20 Dec, 10:29 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-20/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

2 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| WAS @ BKN | player points | Kyshawn George projected 20.6 pts vs DraftKings line 15.5 | minutes 36 vs 34 this season; scoring 0.57/min vs 0.51 this season, 0.51 last season; teammates out: Champagnie, Vukcevic, Watkins (~53 min a game) |
| WAS @ BKN | player points | Trae Young projected 21.9 pts vs DraftKings line 16.5 | minutes 36 vs 34 this season; scoring 0.60/min vs 0.51 this season, 0.68 last season; teammates out: Champagnie, Vukcevic, Watkins (~53 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ryan Rollins STL over 1.5 (2+) | GSW @ MIL | draftkings | 2.50 | 2.33 | 2.48 | 40.4% | 43.7% | 42.9% | +7.3% | +0.9% | 1.2% |
| Kyle Kuzma AST over 3.5 (4+) | GSW @ MIL | draftkings | 3.90 | 3.68 | 2.66 | 37.7% | 24.0% | 27.2% | +6.1% | +46.9% | 0.5% |
| Shai Gilgeous-Alexander AST over 7.5 (8+) | OKC @ ATL | draftkings | 3.84 | 3.65 | 2.68 | 37.3% | 24.3% | 27.4% | +5.2% | +43.4% | 0.5% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zuby Ejiofor REB over 9.5 (10+) | OKC @ ATL | draftkings | 21.00 | 15.27 | 7.50 | 13.3% | 4.5% | 6.6% | +37.5% | +180.1% | 0.5% |
| Stephon Castle PTS over 34.5 (35+) | SAS @ NOP | draftkings | 27.00 | 21.98 | 12.36 | 8.1% | 3.5% | 4.5% | +22.9% | +118.4% | 0.2% |
| Trae Young AST over 13.5 (14+) | WAS @ BKN | draftkings | 13.60 | 11.14 | 6.33 | 15.8% | 6.9% | 9.0% | +22.1% | +115.0% | 0.4% |
| Stephon Castle PTS over 29.5 (30+) | SAS @ NOP | draftkings | 12.80 | 10.48 | 5.95 | 16.8% | 7.3% | 9.5% | +22.1% | +115.0% | 0.5% |
| Trae Young AST over 15.5 (16+) | WAS @ BKN | draftkings | 28.00 | 23.26 | 13.45 | 7.4% | 3.3% | 4.3% | +20.5% | +108.1% | 0.2% |
| Donovan Mitchell PA over 49.5 (50+) | UTA @ CLE | draftkings | 22.00 | 18.76 | 11.32 | 8.8% | 4.2% | 5.3% | +17.3% | +94.4% | 0.2% |
| Donovan Mitchell PA over 44.5 (45+) | UTA @ CLE | draftkings | 12.00 | 10.36 | 6.37 | 15.7% | 7.8% | 9.7% | +15.8% | +88.3% | 0.4% |
| Aday Mara REB over 15.5 (16+) | OKC @ ATL | draftkings | 22.00 | 19.08 | 11.80 | 8.5% | 4.2% | 5.2% | +15.4% | +86.4% | 0.2% |
| Jusuf Nurkic REB over 13.5 (14+) | UTA @ CLE | draftkings | 11.40 | 9.88 | 6.12 | 16.3% | 8.2% | 10.1% | +15.4% | +86.3% | 0.4% |
| Donovan Mitchell PRA over 54.5 (55+) | UTA @ CLE | draftkings | 21.00 | 18.21 | 11.31 | 8.8% | 4.5% | 5.5% | +15.2% | +85.7% | 0.2% |
| James Harden PA over 39.5 (40+) | UTA @ CLE | draftkings | 15.00 | 13.07 | 8.16 | 12.2% | 6.2% | 7.6% | +14.8% | +83.8% | 0.3% |
| Shai Gilgeous-Alexander AST over 9.5 (10+) | OKC @ ATL | draftkings | 10.30 | 9.00 | 5.65 | 17.7% | 9.1% | 11.1% | +14.5% | +82.4% | 0.4% |
| Donovan Mitchell PRA over 49.5 (50+) | UTA @ CLE | draftkings | 11.60 | 10.18 | 6.43 | 15.6% | 8.1% | 9.8% | +14.0% | +80.4% | 0.3% |
| Pascal Siakam AST over 7.5 (8+) | IND @ LAC | draftkings | 22.00 | 19.31 | 12.20 | 8.2% | 4.2% | 5.2% | +14.0% | +80.3% | 0.2% |
| James Harden PRA over 44.5 (45+) | UTA @ CLE | draftkings | 14.00 | 12.38 | 7.92 | 12.6% | 6.7% | 8.1% | +13.1% | +76.9% | 0.2% |
| Shai Gilgeous-Alexander AST over 11.5 (12+) | OKC @ ATL | draftkings | 25.00 | 22.22 | 14.32 | 7.0% | 3.7% | 4.5% | +12.6% | +74.6% | 0.1% |
| Victor Wembanyama AST over 5.5 (6+) | SAS @ NOP | draftkings | 10.00 | 8.89 | 5.75 | 17.4% | 9.3% | 11.2% | +12.5% | +74.1% | 0.4% |
| Jusuf Nurkic REB over 15.5 (16+) | UTA @ CLE | draftkings | 21.00 | 18.69 | 12.07 | 8.3% | 4.5% | 5.3% | +12.4% | +73.9% | 0.2% |
| Stephon Castle PTS over 24.5 (25+) | SAS @ NOP | draftkings | 5.39 | 4.81 | 3.12 | 32.0% | 17.3% | 20.8% | +12.2% | +72.7% | 0.7% |
| James Harden PTS over 34.5 (35+) | UTA @ CLE | draftkings | 24.00 | 21.46 | 13.97 | 7.2% | 3.9% | 4.7% | +11.9% | +71.8% | 0.1% |
| Trae Young AST over 11.5 (12+) | WAS @ BKN | draftkings | 5.76 | 5.15 | 3.36 | 29.7% | 16.2% | 19.4% | +11.8% | +71.2% | 0.6% |
| Davion Mitchell AST over 13.5 (14+) | SAC @ MIA | draftkings | 15.60 | 13.99 | 9.17 | 10.9% | 6.0% | 7.1% | +11.6% | +70.2% | 0.2% |
| Domantas Sabonis REB over 19.5 (20+) | SAC @ MIA | draftkings | 16.00 | 14.41 | 9.51 | 10.5% | 5.8% | 6.9% | +11.1% | +68.2% | 0.2% |
| Jusuf Nurkic REB over 11.5 (12+) | UTA @ CLE | draftkings | 5.79 | 5.21 | 3.44 | 29.1% | 16.1% | 19.2% | +11.1% | +68.2% | 0.6% |
| Donovan Mitchell PR over 49.5 (50+) | UTA @ CLE | draftkings | 22.00 | 19.88 | 13.24 | 7.5% | 4.2% | 5.0% | +10.6% | +66.1% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trae Young AST over 10.5 (11+) | WAS @ BKN | draftkings | 3.88 | 3.62 | 2.56 | 39.0% | 24.1% | 27.6% | +7.1% | +51.4% | 0.6% |

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Anthony Davis AST over 3.5 (4+) | WAS @ BKN | draftkings | 3.49 | Anthony Davis | void | 44.7% | +6.4% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zuby Ejiofor REB over 5.5 (6+) | OKC @ ATL | draftkings | 3.26 | 2.88 | 1.84 | 54.3% | 28.7% | 34.7% | +13.2% | +77.0% | 1.5% |
| Kel'el Ware BLK over 1.5 (2+) | GSW @ MIL | draftkings | 2.36 | 2.17 | 3.00 | 33.3% | 50.0% | 46.0% | +8.6% | -21.4% | 1.6% |
| Zuby Ejiofor REB over 4.5 (5+) | OKC @ ATL | draftkings | 2.22 | 2.08 | 1.48 | 67.4% | 42.2% | 48.1% | +6.9% | +49.7% | 1.4% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| WAS @ BKN | Mon 21 Dec 07:00 | 108.2–113.6 | WAS 35% | 2.82 / 1.55 | BKN -5.5 | 221.5 | BKN -3.5 covers 56%; o223.5 46% |
| HOU @ TOR | Mon 21 Dec 07:30 | 116.3–105.7 | HOU 77% | 1.30 / 4.39 | TOR +10.5 | 222.5 | TOR +7.5 covers 41%; o223.5 47% |
| PHX @ MEM | Mon 21 Dec 08:00 | 110.1–114.7 | PHX 37% | 2.69 / 1.59 | MEM -4.5 | 224.5 | MEM -4.5 covers 51%; o221.5 57% |
| UTA @ CLE | Mon 21 Dec 10:00 | 115.2–122.7 | UTA 30% | 3.36 / 1.42 | CLE -7.5 | 237.5 | CLE -7.5 covers 50%; o237.5 51% |
| SAC @ MIA | Mon 21 Dec 10:00 | 109.1–123.3 | SAC 16% | 6.38 / 1.19 | MIA -14.5 | 232.5 | MIA -13.5 covers 52%; o233.5 48% |
| OKC @ ATL | Mon 21 Dec 11:00 | 113.1–110.9 | OKC 56% | 1.78 / 2.29 | ATL +2.5 | 223.5 | ATL +1.5 covers 47%; o225.5 47% |
| SAS @ NOP | Mon 21 Dec 11:00 | 118.5–108.9 | SAS 75% | 1.34 / 3.95 | NOP +9.5 | 227.5 | NOP +10.5 covers 52%; o226.5 52% |
| DET @ BOS | Mon 21 Dec 12:00 | 107.1–112.6 | DET 35% | 2.87 / 1.53 | BOS -5.5 | 219.5 | BOS -7.5 covers 45%; o213.5 63% |
| GSW @ MIL | Mon 21 Dec 12:00 | 116.7–113.1 | GSW 60% | 1.67 / 2.50 | MIL +3.5 | 229.5 | MIL +5.5 covers 55%; o232.5 43% |
| IND @ LAC | Mon 21 Dec 14:00 | 115.2–105.9 | IND 74% | 1.34 / 3.90 | LAC +9.5 | 220.5 | LAC +4.5 covers 36%; o223.5 44% |

### WAS @ BKN
Out: Chaney Johnson (BKN), Drake Powell (BKN), Ben Saraf (BKN), Nolan Traore (BKN), Justin Champagnie (WAS), Tristan Vukcevic (WAS), Jamir Watkins (WAS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trae Young AST over 8.5 (9+) | WAS @ BKN | draftkings | 2.07 | 2.05 | 1.66 | 60.2% | 45.4% | 48.9% | +1.1% | +24.5% | 0.3% |
| Egor Demin 3PM under 1.5 | WAS @ BKN | draftkings | 2.09 | 2.08 | 1.69 | 59.3% | 44.7% | 48.1% | +0.6% | +23.9% | 0.1% |
| Trae Young RA over 10.5 (11+) | WAS @ BKN | draftkings | 1.83 | 1.83 | 1.51 | 66.1% | 51.1% | 54.6% | +0.2% | +21.2% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.2–113.6 | WAS 35% | 2.82 / 1.55 | BKN -5.5 | 221.5 | BKN -3.5 covers 56%; o223.5 46% |
| Expected (weighted by chance each plays) | 109.6–114.0 | WAS 37% | 2.68 / 1.60 | BKN -4.5 | 223.5 | BKN -3.5 covers 54%; o223.5 50% |
| if Anthony Davis plays | 110.2–113.6 | WAS 40% | 2.47 / 1.68 | BKN -3.5 | 223.5 | BKN -3.5 covers 50%; o223.5 50% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Anthony Davis (WAS) | Questionable | 55% | 37.1 | 24.9 | 12.1 | 3.4 | 0.6 | 1.3 | 1.9 | 2.4 | 40.4 | full tables below |
| Tre Johnson (WAS) | Questionable | 55% | 18.9 | 8.2 | 1.8 | 1.0 | 1.3 | 0.5 | 0.1 | 0.8 | 11.0 | small |

<details><summary>WAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Dybantsa | 99% | 37.9<br><sub>35,35,34,32,36</sub> | 21.1<br><sub>16,12,15,19,18</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 7.8<br><sub>10,10,4,5,6</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 3.6<br><sub>2,1,4,4,2</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.5<br><sub>0,0,3,1,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.5 | 2.7 | 32.5 |
| Kyshawn George | 99% | 36.3<br><sub>36,33,31,29,34</sub> | 20.6<br><sub>17,12,5,9,18</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>8,7,9,2,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 5.0<br><sub>2,5,4,1,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>3,2,0,0,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4 | 1.2 | 2.9 | 31.0 |
| Trae Young | 99% | 36.3<br><sub>33,34,31,36,33</sub> | 21.9<br><sub>26,16,17,17,13</sub> | 16.5 · –<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>5,1,3,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 10.2<br><sub>12,4,6,12,10</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>5,2,2,0,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.2 | 3.4 | 35.0 |
| Alex Sarr | 99% | 28.9<br><sub>29,27,31,18,29</sub> | 13.4<br><sub>6,13,17,5,18</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 6.6<br><sub>5,4,4,8,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>2,4,2,1,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2<br><sub>0,1,3,0,3</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.9 | 1.6 | 1.4 | 21.9 |
| Will Riley | 98% | 27.0<br><sub>15,20,18,28,28</sub> | 11.2<br><sub>5,6,5,15,10</sub> |  | 3.0<br><sub>2,1,1,1,2</sub> |  | 1.9<br><sub>1,0,2,0,1</sub> |  | 1.3<br><sub>1,2,1,1,2</sub> |  | 1.0 | 0.2 | 1.3 | 16.2 |
| Bilal Coulibaly | 99% | 27.0<br><sub>23,22,12,24,20</sub> | 8.8<br><sub>5,7,0,6,6</sub> |  | 4.1<br><sub>2,2,1,3,4</sub> |  | 1.7<br><sub>1,0,1,1,0</sub> |  | 1.0<br><sub>1,1,0,0,0</sub> |  | 1.2 | 0.8 | 1.2 | 14.6 |
| Khris Middleton | 96% | 22.0<br><sub>16,21,5,13,16</sub> | 7.2<br><sub>5,2,1,3,5</sub> |  | 3.1<br><sub>3,6,0,0,0</sub> |  | 2.1<br><sub>2,3,0,1,2</sub> |  | 0.8<br><sub>0,0,0,1,1</sub> |  | 0.8 | 0.2 | 1.4 | 12.4 |
| Bub Carrington | 64% | 17.5<br><sub>-,-,17,14,6</sub> | 6.1<br><sub>-,-,5,9,3</sub> |  | 2.1<br><sub>-,-,0,4,1</sub> |  | 2.2<br><sub>-,-,0,1,1</sub> |  | 0.9<br><sub>-,-,1,3,1</sub> |  | 0.5 | 0.1 | 1.0 | 10.5 |
| Deandre Ayton | 58% | 16.8<br><sub>-,-,-,-,20</sub> | 5.2<br><sub>-,-,-,-,8</sub> |  | 5.2<br><sub>-,-,-,-,11</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.5 | 0.7 | 11.0 |
| Anthony Gill | 23% | 12.4<br><sub>-,-,-,-,-</sub> | 4.4<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.6 | 7.3 |
| Tre Mann | 43% | 10.8<br><sub>-,-,3,-,-</sub> | 3.9<br><sub>-,-,0,-,-</sub> |  | 1.5<br><sub>-,-,1,-,-</sub> |  | 1.1<br><sub>-,-,1,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.6 | 0.1 | 0.5 | 6.4 |

</details>

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 33.2<br><sub>42,32,35,35,37</sub> | 23.0<br><sub>32,26,25,28,24</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 6.5<br><sub>6,8,11,5,9</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>4,4,1,3,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>1,2,3,2,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.2 | 3.2 | 34.1 |
| Trey Murphy III | 99% | 32.2<br><sub>34,34,-,33,35</sub> | 16.7<br><sub>22,12,-,19,13</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>5,4,-,5,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>2,3,-,3,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.7<br><sub>5,2,-,4,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.3 | 0.5 | 1.7 | 24.7 |
| Mikel Brown Jr. | 99% | 27.7<br><sub>34,30,31,31,32</sub> | 14.9<br><sub>29,18,22,21,20</sub> | 18.5 · –<br><sub>o 42% · u 58%</sub> | 2.7<br><sub>1,5,2,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>5,4,8,1,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>5,4,3,5,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.2 | 1.9 | 22.1 |
| Day'Ron Sharpe | 99% | 26.1<br><sub>34,27,27,34,27</sub> | 10.5<br><sub>2,13,5,9,9</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 9.4<br><sub>13,9,8,11,13</sub> | 8.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>3,1,4,6,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 0.2<br><sub>0,1,0,0,0</sub> |  | 1.4 | 1.2 | 1.6 | 24.2 |
| Noah Clowney | 99% | 24.0<br><sub>31,28,38,19,27</sub> | 9.2<br><sub>9,9,21,3,6</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>3,3,4,3,7</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.5<br><sub>1,2,1,0,3</sub> |  | 1.3<br><sub>2,2,2,1,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.6 | 0.6 | 1.1 | 14.8 |
| Danny Wolf | 98% | 22.2<br><sub>33,32,15,32,20</sub> | 8.7<br><sub>21,8,0,10,5</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>12,6,3,4,7</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>5,4,0,2,2</sub> |  | 1.3<br><sub>6,2,0,2,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.5 | 0.5 | 1.3 | 16.4 |
| Jordan Poole | 98% | 20.2<br><sub>17,8,23,16,20</sub> | 11.4<br><sub>8,3,10,8,8</sub> |  | 1.9<br><sub>3,1,1,2,2</sub> |  | 2.6<br><sub>3,2,2,0,0</sub> |  | 1.7<br><sub>1,1,2,2,2</sub> |  | 0.7 | 0.2 | 1.4 | 15.9 |
| Egor Demin | 99% | 19.8<br><sub>17,17,27,21,-</sub> | 9.1<br><sub>5,10,19,16,-</sub> | 10.5 · –<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>0,0,4,0,-</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 3.0<br><sub>2,4,3,2,-</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>0,2,2,4,-</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.7 | 0.2 | 1.5 | 14.4 |
| Keon Ellis | 98% | 17.7<br><sub>16,10,23,4,21</sub> | 4.7<br><sub>0,0,0,2,6</sub> |  | 1.9<br><sub>4,1,2,0,2</sub> |  | 1.5<br><sub>1,0,2,0,4</sub> |  | 0.6<br><sub>0,0,0,0,2</sub> |  | 0.9 | 0.4 | 0.5 | 8.1 |
| Grant Nelson | 98% | 14.4<br><sub>16,-,21,14,15</sub> | 3.3<br><sub>2,-,6,2,4</sub> |  | 3.3<br><sub>3,-,2,6,3</sub> |  | 2.1<br><sub>5,-,0,4,3</sub> |  | 0.1<br><sub>0,-,0,0,1</sub> |  | 0.5 | 0.9 | 0.6 | 8.7 |
| Moritz Wagner | 98% | 10.9<br><sub>-,-,-,-,6</sub> | 6.1<br><sub>-,-,-,-,2</sub> |  | 2.6<br><sub>-,-,-,-,1</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 9.6 |
| Josh Minott | 38% | 7.1<br><sub>-,8,-,-,-</sub> | 3.3<br><sub>-,3,-,-,-</sub> |  | 1.3<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,1,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.1 |
| Tyler Bilodeau | 48% | 5.5<br><sub>1,5,-,-,-</sub> | 2.6<br><sub>0,0,-,-,-</sub> |  | 1.3<br><sub>0,2,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.3 |

</details>

<details><summary>if Anthony Davis plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle (BKN) | 99% | 33.2<br><sub>42,32,35,35,37</sub> | 23.0<br><sub>32,26,25,28,24</sub> | 23.5 · –<br><sub>o 47% · u 53%</sub> | 6.5<br><sub>6,8,11,5,9</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>4,4,1,3,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>1,2,3,2,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.2 | 3.2 | 34.1 |
| Trey Murphy III (BKN) | 99% | 32.3<br><sub>34,34,-,33,35</sub> | 16.9<br><sub>22,12,-,19,13</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>5,4,-,5,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>2,3,-,3,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 2.7<br><sub>5,2,-,4,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.3 | 0.5 | 1.7 | 24.9 |
| Mikel Brown Jr. (BKN) | 99% | 27.7<br><sub>34,30,31,31,32</sub> | 15.0<br><sub>29,18,22,21,20</sub> | 18.5 · –<br><sub>o 42% · u 58%</sub> | 2.6<br><sub>1,5,2,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>5,4,8,1,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>5,4,3,5,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.2 | 1.9 | 22.2 |
| Day'Ron Sharpe (BKN) | 99% | 26.1<br><sub>34,27,27,34,27</sub> | 10.6<br><sub>2,13,5,9,9</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 9.4<br><sub>13,9,8,11,13</sub> | 8.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>3,1,4,6,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 0.2<br><sub>0,1,0,0,0</sub> |  | 1.4 | 1.2 | 1.6 | 24.3 |
| Noah Clowney (BKN) | 99% | 23.9<br><sub>31,28,38,19,27</sub> | 9.1<br><sub>9,9,21,3,6</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>3,3,4,3,7</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.5<br><sub>1,2,1,0,3</sub> |  | 1.3<br><sub>2,2,2,1,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.6 | 0.6 | 1.0 | 14.7 |
| Danny Wolf (BKN) | 98% | 22.4<br><sub>33,32,15,32,20</sub> | 8.7<br><sub>21,8,0,10,5</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 5.6<br><sub>12,6,3,4,7</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>5,4,0,2,2</sub> |  | 1.3<br><sub>6,2,0,2,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.5 | 0.5 | 1.3 | 16.5 |
| Jordan Poole (BKN) | 98% | 20.2<br><sub>17,8,23,16,20</sub> | 11.3<br><sub>8,3,10,8,8</sub> |  | 1.9<br><sub>3,1,1,2,2</sub> |  | 2.6<br><sub>3,2,2,0,0</sub> |  | 1.7<br><sub>1,1,2,2,2</sub> |  | 0.7 | 0.2 | 1.3 | 15.8 |
| Egor Demin (BKN) | 99% | 19.8<br><sub>17,17,27,21,-</sub> | 9.1<br><sub>5,10,19,16,-</sub> | 10.5 · –<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>0,0,4,0,-</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 3.0<br><sub>2,4,3,2,-</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>0,2,2,4,-</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.7 | 0.2 | 1.5 | 14.4 |
| Keon Ellis (BKN) | 98% | 17.7<br><sub>16,10,23,4,21</sub> | 4.7<br><sub>0,0,0,2,6</sub> |  | 1.9<br><sub>4,1,2,0,2</sub> |  | 1.5<br><sub>1,0,2,0,4</sub> |  | 0.6<br><sub>0,0,0,0,2</sub> |  | 0.9 | 0.4 | 0.5 | 8.1 |
| Grant Nelson (BKN) | 98% | 14.3<br><sub>16,-,21,14,15</sub> | 3.3<br><sub>2,-,6,2,4</sub> |  | 3.3<br><sub>3,-,2,6,3</sub> |  | 2.1<br><sub>5,-,0,4,3</sub> |  | 0.1<br><sub>0,-,0,0,1</sub> |  | 0.5 | 0.9 | 0.7 | 8.7 |
| Moritz Wagner (BKN) | 98% | 10.9<br><sub>-,-,-,-,6</sub> | 6.1<br><sub>-,-,-,-,2</sub> |  | 2.6<br><sub>-,-,-,-,1</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 9.6 |
| Josh Minott (BKN) | 38% | 7.1<br><sub>-,8,-,-,-</sub> | 3.3<br><sub>-,3,-,-,-</sub> |  | 1.3<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,1,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.0 |
| Tyler Bilodeau (BKN) | 48% | 5.5<br><sub>1,5,-,-,-</sub> | 2.6<br><sub>0,0,-,-,-</sub> |  | 1.3<br><sub>0,2,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.3 |
| Anthony Davis (WAS) | 100% | 37.1<br><sub>33,32,33,38,-</sub> | 24.9<br><sub>15,12,25,31,-</sub> | 22.5 · – | 12.1<br><sub>14,11,13,19,-</sub> | 10.5 | 3.4<br><sub>7,2,1,3,-</sub> | 2.5 | 0.6<br><sub>0,0,0,1,-</sub> |  | 1.3 | 1.9 | 2.4 | 40.4 |
| AJ Dybantsa (WAS) | 99% | 36.7<br><sub>35,35,34,32,36</sub> | 18.3<br><sub>16,12,15,19,18</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 7.5<br><sub>10,10,4,5,6</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 3.3<br><sub>2,1,4,4,2</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>0,0,3,1,3</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.5 | 2.4 | 29.1 |
| Trae Young (WAS) | 99% | 35.6<br><sub>33,34,31,36,33</sub> | 19.1<br><sub>26,16,17,17,13</sub> | 16.5 · –<br><sub>o 54% · u 46%</sub> | 2.8<br><sub>5,1,3,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 9.9<br><sub>12,4,6,12,10</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>5,2,2,0,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.2 | 3.0 | 31.7 |
| Kyshawn George (WAS) | 99% | 35.1<br><sub>36,33,31,29,34</sub> | 17.2<br><sub>17,12,5,9,18</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>8,7,9,2,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 4.6<br><sub>2,5,4,1,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>3,2,0,0,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4 | 1.3 | 2.5 | 26.8 |
| Alex Sarr (WAS) | 99% | 27.1<br><sub>29,27,31,18,29</sub> | 11.0<br><sub>6,13,17,5,18</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 6.0<br><sub>5,4,4,8,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>2,4,2,1,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>0,1,3,0,3</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.8 | 1.7 | 1.2 | 18.8 |
| Bilal Coulibaly (WAS) | 99% | 23.0<br><sub>23,22,12,24,20</sub> | 6.7<br><sub>5,7,0,6,6</sub> |  | 3.4<br><sub>2,2,1,3,4</sub> |  | 1.4<br><sub>1,0,1,1,0</sub> |  | 0.7<br><sub>1,1,0,0,0</sub> |  | 1.0 | 0.7 | 0.9 | 11.5 |
| Will Riley (WAS) | 98% | 21.5<br><sub>15,20,18,28,28</sub> | 8.0<br><sub>5,6,5,15,10</sub> |  | 2.4<br><sub>2,1,1,1,2</sub> |  | 1.4<br><sub>1,0,2,0,1</sub> |  | 0.9<br><sub>1,2,1,1,2</sub> |  | 0.7 | 0.2 | 1.0 | 11.8 |
| Khris Middleton (WAS) | 96% | 15.2<br><sub>16,21,5,13,16</sub> | 4.4<br><sub>5,2,1,3,5</sub> |  | 2.1<br><sub>3,6,0,0,0</sub> |  | 1.5<br><sub>2,3,0,1,2</sub> |  | 0.4<br><sub>0,0,0,1,1</sub> |  | 0.6 | 0.1 | 0.9 | 8.0 |
| Deandre Ayton (WAS) | 58% | 14.0<br><sub>-,-,-,-,20</sub> | 4.2<br><sub>-,-,-,-,8</sub> |  | 4.3<br><sub>-,-,-,-,11</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.5 | 0.6 | 9.1 |
| Bub Carrington (WAS) | 64% | 13.2<br><sub>-,-,17,14,6</sub> | 4.2<br><sub>-,-,5,9,3</sub> |  | 1.5<br><sub>-,-,0,4,1</sub> |  | 1.7<br><sub>-,-,0,1,1</sub> |  | 0.6<br><sub>-,-,1,3,1</sub> |  | 0.4 | 0.1 | 0.7 | 7.5 |
| Anthony Gill (WAS) | 23% | 7.5<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.3 |
| Tre Mann (WAS) | 43% | 6.4<br><sub>-,-,3,-,-</sub> | 2.5<br><sub>-,-,0,-,-</sub> |  | 0.9<br><sub>-,-,1,-,-</sub> |  | 0.7<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.2 |

</details>


### HOU @ TOR
Out: Scottie Barnes (TOR), Trayce Jackson-Davis (TOR), Kawhi Leonard (TOR), Steven Adams (HOU)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 116.3–105.7 | HOU 77% | 1.30 / 4.39 | TOR +10.5 | 222.5 | TOR +7.5 covers 41%; o223.5 47% |
| Expected (weighted by chance each plays) | 114.9–107.3 | HOU 70% | 1.43 / 3.33 | TOR +7.5 | 222.5 | TOR +7.5 covers 49%; o223.5 48% |
| if Jamison Battle plays | 115.5–106.4 | HOU 74% | 1.36 / 3.80 | TOR +9.5 | 221.5 | TOR +7.5 covers 46%; o223.5 47% |
| if Jakob Poeltl plays | 114.9–106.5 | HOU 72% | 1.39 / 3.60 | TOR +8.5 | 221.5 | TOR +7.5 covers 48%; o223.5 45% |
| if Jamal Shead plays | 115.6–106.5 | HOU 74% | 1.35 / 3.82 | TOR +9.5 | 222.5 | TOR +7.5 covers 45%; o223.5 47% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin McCullar Jr. (TOR) | Day-To-Day | 70% | 14.8 | 4.5 | 2.5 | 1.4 | 0.4 | 0.7 | 0.2 | 0.7 | 8.4 | small |
| Jamison Battle (TOR) | Questionable | 55% | 26.9 | 12.1 | 4.3 | 1.0 | 2.1 | 0.6 | 0.1 | 1.0 | 17.4 | full tables below |
| Jakob Poeltl (TOR) | Questionable | 55% | 28.3 | 12.2 | 7.9 | 2.2 | 0.0 | 1.1 | 0.9 | 1.7 | 22.3 | full tables below |
| Jamal Shead (TOR) | Questionable | 55% | 28.8 | 11.1 | 2.1 | 6.8 | 1.2 | 1.1 | 0.3 | 2.0 | 20.0 | full tables below |

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 99% | 36.1<br><sub>34,38,37,30,29</sub> | 22.4<br><sub>33,26,27,21,16</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>3,3,9,1,1</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 4.2<br><sub>8,6,3,3,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>5,1,2,0,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.8 | 3.0 | 31.5 |
| Amen Thompson | 98% | 34.9<br><sub>27,38,42,21,32</sub> | 16.7<br><sub>12,31,26,10,16</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 7.0<br><sub>8,7,17,4,5</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>1,1,6,5,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.5<br><sub>0,2,2,1,1</sub> | 0.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.7 | 2.1 | 27.2 |
| Alperen Sengun | 88% | 34.7<br><sub>33,33,-,26,34</sub> | 20.9<br><sub>21,18,-,15,25</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 8.7<br><sub>10,8,-,6,5</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 6.8<br><sub>11,11,-,5,7</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 0.7<br><sub>0,0,-,0,1</sub> |  | 1.1 | 1.0 | 3.0 | 36.4 |
| Jabari Smith Jr. | 99% | 33.9<br><sub>30,34,38,24,29</sub> | 14.8<br><sub>17,9,17,14,13</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>5,9,8,10,6</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>1,1,4,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>5,0,1,0,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.6 | 0.9 | 1.4 | 23.1 |
| Fred VanVleet | 80% | 30.9<br><sub>29,34,-,24,27</sub> | 11.8<br><sub>8,3,-,11,9</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>3,1,-,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 5.0<br><sub>6,7,-,5,7</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>2,1,-,3,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.4 | 1.4 | 19.5 |
| Tari Eason | 99% | 24.9<br><sub>23,23,37,20,26</sub> | 10.1<br><sub>11,10,16,15,15</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>6,4,7,5,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>0,1,3,3,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.1<br><sub>3,0,2,1,3</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.1 | 0.9 | 1.3 | 17.2 |
| Marcus Smart | 96% | 23.0<br><sub>19,23,33,19,23</sub> | 8.1<br><sub>3,10,9,7,22</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>3,3,5,1,0</sub> |  | 2.6<br><sub>3,3,4,5,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0<br><sub>0,1,1,2,4</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.9 | 0.4 | 1.8 | 13.0 |
| Reed Sheppard | 98% | 19.4<br><sub>18,13,19,21,21</sub> | 8.5<br><sub>14,0,0,13,12</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>2,0,1,3,1</sub> |  | 1.9<br><sub>1,2,0,4,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>4,0,0,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.4 | 1.0 | 12.1 |
| Clint Capela | 64% | 12.8<br><sub>1,4,-,14,14</sub> | 3.4<br><sub>0,0,-,4,2</sub> |  | 4.4<br><sub>0,0,-,6,5</sub> |  | 0.8<br><sub>0,0,-,0,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.8 | 0.5 | 8.5 |
| Bogdan Bogdanovic | 58% | 9.2<br><sub>10,-,10,10,-</sub> | 3.4<br><sub>2,-,6,0,-</sub> |  | 1.0<br><sub>2,-,0,0,-</sub> |  | 0.7<br><sub>2,-,0,0,-</sub> |  | 0.4<br><sub>0,-,2,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.2 |
| Oscar Tshiebwe | 52% | 8.0<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 3.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.7 |
| Isaiah Crawford | 67% | 7.2<br><sub>1,-,6,9,3</sub> | 2.2<br><sub>0,-,0,0,0</sub> |  | 1.4<br><sub>0,-,0,1,2</sub> |  | 0.3<br><sub>0,-,1,0,0</sub> |  | 0.1<br><sub>0,-,0,0,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.0 |
| Jae'Sean Tate | 58% | 6.0<br><sub>1,-,-,6,3</sub> | 2.0<br><sub>0,-,-,0,1</sub> |  | 1.3<br><sub>0,-,-,1,2</sub> |  | 0.3<br><sub>0,-,-,0,1</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.7 |

</details>

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RJ Barrett | 99% | 37.0<br><sub>23,29,-,33,39</sub> | 25.1<br><sub>17,16,-,17,19</sub> | 21.5 · –<br><sub>o 51% · u 49%</sub> | 6.3<br><sub>3,2,-,4,8</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 5.5<br><sub>3,5,-,2,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>2,2,-,2,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.5 | 3.4 | 36.9 |
| Immanuel Quickley | 98% | 36.4<br><sub>35,33,32,28,38</sub> | 22.4<br><sub>16,12,17,9,30</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>7,5,5,5,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 8.9<br><sub>11,11,2,6,6</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>3,1,0,1,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.1 | 2.6 | 35.4 |
| Ja'Kobe Walter | 99% | 36.0<br><sub>33,36,30,32,34</sub> | 15.8<br><sub>5,21,2,12,16</sub> |  | 4.1<br><sub>3,6,3,2,8</sub> |  | 2.8<br><sub>3,1,2,4,3</sub> |  | 2.5<br><sub>1,3,0,3,3</sub> |  | 1.5 | 0.2 | 1.5 | 22.6 |
| Allen Graves | 99% | 30.9<br><sub>16,13,15,32,27</sub> | 10.4<br><sub>2,0,7,4,12</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 5.9<br><sub>3,3,2,7,9</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>1,0,0,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.3<br><sub>0,0,1,0,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.4 | 1.1 | 17.6 |
| Collin Murray-Boyles | 80% | 30.2<br><sub>25,-,-,-,28</sub> | 14.4<br><sub>15,-,-,-,17</sub> |  | 6.4<br><sub>5,-,-,-,7</sub> |  | 2.8<br><sub>1,-,-,-,6</sub> |  | 0.6<br><sub>1,-,-,-,1</sub> |  | 1.7 | 1.2 | 2.1 | 23.6 |
| Alijah Martin | 91% | 25.4<br><sub>5,17,16,16,17</sub> | 9.8<br><sub>5,5,3,3,9</sub> |  | 3.5<br><sub>1,4,3,4,3</sub> |  | 1.7<br><sub>0,1,1,0,1</sub> |  | 1.1<br><sub>1,1,1,0,1</sub> |  | 0.9 | 0.3 | 1.4 | 15.0 |
| Malachi Smith | 72% | 19.2<br><sub>-,-,15,13,8</sub> | 6.7<br><sub>-,-,8,6,0</sub> |  | 2.6<br><sub>-,-,2,1,1</sub> |  | 2.1<br><sub>-,-,1,0,0</sub> |  | 0.7<br><sub>-,-,2,1,0</sub> |  | 0.7 | 0.2 | 0.7 | 11.4 |
| Kyle Anderson | 58% | 18.7<br><sub>-,-,5,2,3</sub> | 5.5<br><sub>-,-,2,0,0</sub> |  | 3.4<br><sub>-,-,1,1,0</sub> |  | 3.2<br><sub>-,-,1,0,0</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.8 | 0.5 | 0.9 | 12.1 |
| Nate Bittle | 58% | 15.8<br><sub>-,7,11,7,-</sub> | 6.2<br><sub>-,2,3,0,-</sub> |  | 2.7<br><sub>-,1,0,3,-</sub> |  | 0.9<br><sub>-,0,1,1,-</sub> |  | 0.7<br><sub>-,0,1,0,-</sub> |  | 0.5 | 0.5 | 0.8 | 9.7 |

</details>

<details><summary>if Jakob Poeltl plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant (HOU) | 99% | 36.1<br><sub>34,38,37,30,29</sub> | 22.3<br><sub>33,26,27,21,16</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>3,3,9,1,1</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 4.2<br><sub>8,6,3,3,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>5,1,2,0,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.8 | 3.0 | 31.4 |
| Amen Thompson (HOU) | 98% | 34.9<br><sub>27,38,42,21,32</sub> | 16.7<br><sub>12,31,26,10,16</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 7.0<br><sub>8,7,17,4,5</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>1,1,6,5,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.5<br><sub>0,2,2,1,1</sub> | 0.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.7 | 2.2 | 27.2 |
| Alperen Sengun (HOU) | 88% | 34.7<br><sub>33,33,-,26,34</sub> | 20.7<br><sub>21,18,-,15,25</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 8.8<br><sub>10,8,-,6,5</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 6.8<br><sub>11,11,-,5,7</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 0.7<br><sub>0,0,-,0,1</sub> |  | 1.1 | 1.0 | 3.0 | 36.3 |
| Jabari Smith Jr. (HOU) | 99% | 33.9<br><sub>30,34,38,24,29</sub> | 14.7<br><sub>17,9,17,14,13</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>5,9,8,10,6</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>1,1,4,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>5,0,1,0,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.6 | 0.9 | 1.4 | 22.9 |
| Fred VanVleet (HOU) | 80% | 30.9<br><sub>29,34,-,24,27</sub> | 11.7<br><sub>8,3,-,11,9</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>3,1,-,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 5.1<br><sub>6,7,-,5,7</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>2,1,-,3,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.4 | 1.4 | 19.5 |
| Tari Eason (HOU) | 99% | 24.8<br><sub>23,23,37,20,26</sub> | 10.0<br><sub>11,10,16,15,15</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>6,4,7,5,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>0,1,3,3,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0<br><sub>3,0,2,1,3</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.1 | 0.9 | 1.3 | 17.1 |
| Marcus Smart (HOU) | 96% | 23.0<br><sub>19,23,33,19,23</sub> | 8.1<br><sub>3,10,9,7,22</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>3,3,5,1,0</sub> |  | 2.6<br><sub>3,3,4,5,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0<br><sub>0,1,1,2,4</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.9 | 0.4 | 1.8 | 13.0 |
| Reed Sheppard (HOU) | 98% | 19.4<br><sub>18,13,19,21,21</sub> | 8.4<br><sub>14,0,0,13,12</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>2,0,1,3,1</sub> |  | 1.9<br><sub>1,2,0,4,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>4,0,0,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.4 | 1.0 | 12.1 |
| Clint Capela (HOU) | 64% | 12.8<br><sub>1,4,-,14,14</sub> | 3.3<br><sub>0,0,-,4,2</sub> |  | 4.3<br><sub>0,0,-,6,5</sub> |  | 0.8<br><sub>0,0,-,0,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.8 | 0.5 | 8.4 |
| Bogdan Bogdanovic (HOU) | 58% | 9.3<br><sub>10,-,10,10,-</sub> | 3.5<br><sub>2,-,6,0,-</sub> |  | 1.0<br><sub>2,-,0,0,-</sub> |  | 0.7<br><sub>2,-,0,0,-</sub> |  | 0.4<br><sub>0,-,2,0,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.2 |
| Oscar Tshiebwe (HOU) | 52% | 8.0<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 3.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.8 |
| Isaiah Crawford (HOU) | 67% | 7.2<br><sub>1,-,6,9,3</sub> | 2.2<br><sub>0,-,0,0,0</sub> |  | 1.4<br><sub>0,-,0,1,2</sub> |  | 0.3<br><sub>0,-,1,0,0</sub> |  | 0.1<br><sub>0,-,0,0,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.0 |
| Jae'Sean Tate (HOU) | 58% | 6.0<br><sub>1,-,-,6,3</sub> | 2.0<br><sub>0,-,-,0,1</sub> |  | 1.3<br><sub>0,-,-,1,2</sub> |  | 0.3<br><sub>0,-,-,0,1</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |
| RJ Barrett (TOR) | 99% | 36.6<br><sub>23,29,-,33,39</sub> | 24.2<br><sub>17,16,-,17,19</sub> | 21.5 · –<br><sub>o 51% · u 49%</sub> | 6.1<br><sub>3,2,-,4,8</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 5.3<br><sub>3,5,-,2,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>2,2,-,2,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.4 | 3.1 | 35.6 |
| Immanuel Quickley (TOR) | 98% | 36.2<br><sub>35,33,32,28,38</sub> | 21.4<br><sub>16,12,17,9,30</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>7,5,5,5,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 8.7<br><sub>11,11,2,6,6</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>3,1,0,1,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.1 | 2.2 | 34.0 |
| Ja'Kobe Walter (TOR) | 99% | 35.3<br><sub>33,36,30,32,34</sub> | 14.4<br><sub>5,21,2,12,16</sub> |  | 4.0<br><sub>3,6,3,2,8</sub> |  | 2.5<br><sub>3,1,2,4,3</sub> |  | 2.3<br><sub>1,3,0,3,3</sub> |  | 1.5 | 0.2 | 1.3 | 20.9 |
| Collin Murray-Boyles (TOR) | 80% | 29.2<br><sub>25,-,-,-,28</sub> | 13.0<br><sub>15,-,-,-,17</sub> |  | 6.0<br><sub>5,-,-,-,7</sub> |  | 2.6<br><sub>1,-,-,-,6</sub> |  | 0.5<br><sub>1,-,-,-,1</sub> |  | 1.6 | 1.2 | 1.9 | 21.7 |
| Allen Graves (TOR) | 99% | 28.8<br><sub>16,13,15,32,27</sub> | 9.0<br><sub>2,0,7,4,12</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 5.4<br><sub>3,3,2,7,9</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.2<br><sub>1,0,0,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.1<br><sub>0,0,1,0,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.4 | 0.9 | 15.7 |
| Jakob Poeltl (TOR) | 100% | 28.3<br><sub>23,33,29,30,15</sub> | 12.2<br><sub>10,14,10,24,8</sub> | 12.5 · – | 7.9<br><sub>9,13,1,4,5</sub> | 7.5 | 2.2<br><sub>0,1,0,1,0</sub> | 1.5 | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 0.9 | 1.7 | 22.3 |
| Alijah Martin (TOR) | 91% | 21.1<br><sub>5,17,16,16,17</sub> | 7.9<br><sub>5,5,3,3,9</sub> |  | 2.9<br><sub>1,4,3,4,3</sub> |  | 1.4<br><sub>0,1,1,0,1</sub> |  | 0.8<br><sub>1,1,1,0,1</sub> |  | 0.8 | 0.2 | 1.1 | 12.2 |
| Malachi Smith (TOR) | 72% | 16.0<br><sub>-,-,15,13,8</sub> | 5.2<br><sub>-,-,8,6,0</sub> |  | 2.2<br><sub>-,-,2,1,1</sub> |  | 1.8<br><sub>-,-,1,0,0</sub> |  | 0.6<br><sub>-,-,2,1,0</sub> |  | 0.6 | 0.2 | 0.6 | 9.1 |
| Kyle Anderson (TOR) | 58% | 14.7<br><sub>-,-,5,2,3</sub> | 4.2<br><sub>-,-,2,0,0</sub> |  | 2.6<br><sub>-,-,1,1,0</sub> |  | 2.4<br><sub>-,-,1,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.4 | 0.7 | 9.3 |
| Nate Bittle (TOR) | 58% | 11.9<br><sub>-,7,11,7,-</sub> | 4.5<br><sub>-,2,3,0,-</sub> |  | 2.1<br><sub>-,1,0,3,-</sub> |  | 0.7<br><sub>-,0,1,1,-</sub> |  | 0.5<br><sub>-,0,1,0,-</sub> |  | 0.4 | 0.4 | 0.5 | 7.2 |

</details>

<details><summary>if Jamal Shead plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant (HOU) | 99% | 36.0<br><sub>34,38,37,30,29</sub> | 22.5<br><sub>33,26,27,21,16</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>3,3,9,1,1</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 4.2<br><sub>8,6,3,3,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>5,1,2,0,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.8 | 3.0 | 31.6 |
| Amen Thompson (HOU) | 98% | 34.9<br><sub>27,38,42,21,32</sub> | 16.8<br><sub>12,31,26,10,16</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 7.0<br><sub>8,7,17,4,5</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>1,1,6,5,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.5<br><sub>0,2,2,1,1</sub> | 0.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.7 | 2.2 | 27.4 |
| Alperen Sengun (HOU) | 88% | 34.8<br><sub>33,33,-,26,34</sub> | 20.9<br><sub>21,18,-,15,25</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 8.8<br><sub>10,8,-,6,5</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 6.7<br><sub>11,11,-,5,7</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 0.7<br><sub>0,0,-,0,1</sub> |  | 1.1 | 0.9 | 3.0 | 36.3 |
| Jabari Smith Jr. (HOU) | 99% | 33.9<br><sub>30,34,38,24,29</sub> | 14.8<br><sub>17,9,17,14,13</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>5,9,8,10,6</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>1,1,4,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>5,0,1,0,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.6 | 0.9 | 1.4 | 23.0 |
| Fred VanVleet (HOU) | 80% | 30.9<br><sub>29,34,-,24,27</sub> | 11.8<br><sub>8,3,-,11,9</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>3,1,-,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 5.0<br><sub>6,7,-,5,7</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>2,1,-,3,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.5 | 1.4 | 19.5 |
| Tari Eason (HOU) | 99% | 24.8<br><sub>23,23,37,20,26</sub> | 10.0<br><sub>11,10,16,15,15</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>6,4,7,5,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>0,1,3,3,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.0<br><sub>3,0,2,1,3</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.1 | 0.9 | 1.3 | 17.1 |
| Marcus Smart (HOU) | 96% | 23.1<br><sub>19,23,33,19,23</sub> | 8.1<br><sub>3,10,9,7,22</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>3,3,5,1,0</sub> |  | 2.6<br><sub>3,3,4,5,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0<br><sub>0,1,1,2,4</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.9 | 0.4 | 1.8 | 13.0 |
| Reed Sheppard (HOU) | 98% | 19.4<br><sub>18,13,19,21,21</sub> | 8.5<br><sub>14,0,0,13,12</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>2,0,1,3,1</sub> |  | 1.9<br><sub>1,2,0,4,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>4,0,0,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.4 | 1.0 | 12.1 |
| Clint Capela (HOU) | 64% | 12.8<br><sub>1,4,-,14,14</sub> | 3.4<br><sub>0,0,-,4,2</sub> |  | 4.3<br><sub>0,0,-,6,5</sub> |  | 0.8<br><sub>0,0,-,0,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.8 | 0.6 | 8.4 |
| Bogdan Bogdanovic (HOU) | 58% | 9.3<br><sub>10,-,10,10,-</sub> | 3.4<br><sub>2,-,6,0,-</sub> |  | 1.0<br><sub>2,-,0,0,-</sub> |  | 0.7<br><sub>2,-,0,0,-</sub> |  | 0.4<br><sub>0,-,2,0,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.2 |
| Oscar Tshiebwe (HOU) | 52% | 8.0<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 3.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.7 |
| Isaiah Crawford (HOU) | 67% | 7.2<br><sub>1,-,6,9,3</sub> | 2.2<br><sub>0,-,0,0,0</sub> |  | 1.4<br><sub>0,-,0,1,2</sub> |  | 0.3<br><sub>0,-,1,0,0</sub> |  | 0.1<br><sub>0,-,0,0,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.0 |
| Jae'Sean Tate (HOU) | 58% | 6.0<br><sub>1,-,-,6,3</sub> | 2.0<br><sub>0,-,-,0,1</sub> |  | 1.3<br><sub>0,-,-,1,2</sub> |  | 0.3<br><sub>0,-,-,0,1</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.7 |
| RJ Barrett (TOR) | 99% | 36.9<br><sub>23,29,-,33,39</sub> | 24.3<br><sub>17,16,-,17,19</sub> | 21.5 · –<br><sub>o 51% · u 49%</sub> | 6.1<br><sub>3,2,-,4,8</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 4.9<br><sub>3,5,-,2,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>2,2,-,2,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.4 | 3.0 | 35.3 |
| Immanuel Quickley (TOR) | 98% | 35.6<br><sub>35,33,32,28,38</sub> | 21.1<br><sub>16,12,17,9,30</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>7,5,5,5,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 7.8<br><sub>11,11,2,6,6</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>3,1,0,1,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.1 | 2.1 | 32.8 |
| Ja'Kobe Walter (TOR) | 99% | 34.5<br><sub>33,36,30,32,34</sub> | 14.5<br><sub>5,21,2,12,16</sub> |  | 3.9<br><sub>3,6,3,2,8</sub> |  | 2.3<br><sub>3,1,2,4,3</sub> |  | 2.3<br><sub>1,3,0,3,3</sub> |  | 1.4 | 0.2 | 1.2 | 20.7 |
| Allen Graves (TOR) | 99% | 29.0<br><sub>16,13,15,32,27</sub> | 9.4<br><sub>2,0,7,4,12</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 5.6<br><sub>3,3,2,7,9</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>1,0,0,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.1<br><sub>0,0,1,0,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.3 | 1.0 | 16.1 |
| Collin Murray-Boyles (TOR) | 80% | 29.0<br><sub>25,-,-,-,28</sub> | 13.0<br><sub>15,-,-,-,17</sub> |  | 6.1<br><sub>5,-,-,-,7</sub> |  | 2.4<br><sub>1,-,-,-,6</sub> |  | 0.6<br><sub>1,-,-,-,1</sub> |  | 1.6 | 1.2 | 1.9 | 21.5 |
| Jamal Shead (TOR) | 100% | 28.8<br><sub>21,20,18,20,31</sub> | 11.1<br><sub>10,9,3,3,4</sub> | 8.5 · – | 2.1<br><sub>2,1,0,3,1</sub> |  | 6.8<br><sub>4,3,0,8,8</sub> | 6.5 | 1.2<br><sub>1,1,1,0,0</sub> | 1.5 | 1.1 | 0.3 | 2.0 | 20.0 |
| Alijah Martin (TOR) | 91% | 19.7<br><sub>5,17,16,16,17</sub> | 7.5<br><sub>5,5,3,3,9</sub> |  | 2.8<br><sub>1,4,3,4,3</sub> |  | 1.2<br><sub>0,1,1,0,1</sub> |  | 0.8<br><sub>1,1,1,0,1</sub> |  | 0.7 | 0.2 | 1.0 | 11.4 |
| Malachi Smith (TOR) | 72% | 16.3<br><sub>-,-,15,13,8</sub> | 5.3<br><sub>-,-,8,6,0</sub> |  | 2.3<br><sub>-,-,2,1,1</sub> |  | 1.7<br><sub>-,-,1,0,0</sub> |  | 0.5<br><sub>-,-,2,1,0</sub> |  | 0.6 | 0.2 | 0.6 | 9.4 |
| Kyle Anderson (TOR) | 58% | 14.6<br><sub>-,-,5,2,3</sub> | 4.2<br><sub>-,-,2,0,0</sub> |  | 2.6<br><sub>-,-,1,1,0</sub> |  | 2.3<br><sub>-,-,1,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.4 | 0.7 | 9.2 |
| Nate Bittle (TOR) | 58% | 12.7<br><sub>-,7,11,7,-</sub> | 4.8<br><sub>-,2,3,0,-</sub> |  | 2.2<br><sub>-,1,0,3,-</sub> |  | 0.6<br><sub>-,0,1,1,-</sub> |  | 0.5<br><sub>-,0,1,0,-</sub> |  | 0.4 | 0.5 | 0.5 | 7.6 |

</details>

<details><summary>if Jamison Battle plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant (HOU) | 99% | 36.1<br><sub>34,38,37,30,29</sub> | 22.5<br><sub>33,26,27,21,16</sub> | 22.5 · –<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>3,3,9,1,1</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 4.2<br><sub>8,6,3,3,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>5,1,2,0,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.8 | 3.0 | 31.6 |
| Amen Thompson (HOU) | 98% | 34.9<br><sub>27,38,42,21,32</sub> | 16.7<br><sub>12,31,26,10,16</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 7.0<br><sub>8,7,17,4,5</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>1,1,6,5,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.5<br><sub>0,2,2,1,1</sub> | 0.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.7 | 2.2 | 27.2 |
| Alperen Sengun (HOU) | 88% | 34.7<br><sub>33,33,-,26,34</sub> | 20.9<br><sub>21,18,-,15,25</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 8.7<br><sub>10,8,-,6,5</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 6.8<br><sub>11,11,-,5,7</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 0.7<br><sub>0,0,-,0,1</sub> |  | 1.1 | 1.0 | 3.0 | 36.3 |
| Jabari Smith Jr. (HOU) | 99% | 33.9<br><sub>30,34,38,24,29</sub> | 14.7<br><sub>17,9,17,14,13</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>5,9,8,10,6</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>1,1,4,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>5,0,1,0,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.6 | 0.9 | 1.4 | 22.9 |
| Fred VanVleet (HOU) | 80% | 31.0<br><sub>29,34,-,24,27</sub> | 11.8<br><sub>8,3,-,11,9</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>3,1,-,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 5.1<br><sub>6,7,-,5,7</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>2,1,-,3,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.4 | 1.4 | 19.6 |
| Tari Eason (HOU) | 99% | 24.8<br><sub>23,23,37,20,26</sub> | 10.1<br><sub>11,10,16,15,15</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>6,4,7,5,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>0,1,3,3,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.1<br><sub>3,0,2,1,3</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.1 | 0.9 | 1.3 | 17.2 |
| Marcus Smart (HOU) | 96% | 23.0<br><sub>19,23,33,19,23</sub> | 8.2<br><sub>3,10,9,7,22</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>3,3,5,1,0</sub> |  | 2.6<br><sub>3,3,4,5,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0<br><sub>0,1,1,2,4</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.9 | 0.4 | 1.8 | 13.0 |
| Reed Sheppard (HOU) | 98% | 19.3<br><sub>18,13,19,21,21</sub> | 8.4<br><sub>14,0,0,13,12</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>2,0,1,3,1</sub> |  | 1.9<br><sub>1,2,0,4,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>4,0,0,2,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.4 | 1.0 | 12.0 |
| Clint Capela (HOU) | 64% | 12.8<br><sub>1,4,-,14,14</sub> | 3.4<br><sub>0,0,-,4,2</sub> |  | 4.4<br><sub>0,0,-,6,5</sub> |  | 0.8<br><sub>0,0,-,0,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.8 | 0.6 | 8.5 |
| Bogdan Bogdanovic (HOU) | 58% | 9.3<br><sub>10,-,10,10,-</sub> | 3.5<br><sub>2,-,6,0,-</sub> |  | 1.0<br><sub>2,-,0,0,-</sub> |  | 0.7<br><sub>2,-,0,0,-</sub> |  | 0.4<br><sub>0,-,2,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.2 |
| Oscar Tshiebwe (HOU) | 52% | 8.0<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 3.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.8 |
| Isaiah Crawford (HOU) | 67% | 7.2<br><sub>1,-,6,9,3</sub> | 2.2<br><sub>0,-,0,0,0</sub> |  | 1.4<br><sub>0,-,0,1,2</sub> |  | 0.3<br><sub>0,-,1,0,0</sub> |  | 0.1<br><sub>0,-,0,0,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.0 |
| Jae'Sean Tate (HOU) | 58% | 6.0<br><sub>1,-,-,6,3</sub> | 2.0<br><sub>0,-,-,0,1</sub> |  | 1.3<br><sub>0,-,-,1,2</sub> |  | 0.3<br><sub>0,-,-,0,1</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.7 |
| RJ Barrett (TOR) | 99% | 37.0<br><sub>23,29,-,33,39</sub> | 24.1<br><sub>17,16,-,17,19</sub> | 21.5 · –<br><sub>o 51% · u 49%</sub> | 6.2<br><sub>3,2,-,4,8</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 5.5<br><sub>3,5,-,2,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>2,2,-,2,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.4 | 3.2 | 35.8 |
| Immanuel Quickley (TOR) | 98% | 35.9<br><sub>35,33,32,28,38</sub> | 21.2<br><sub>16,12,17,9,30</sub> | 19.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>7,5,5,5,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 8.8<br><sub>11,11,2,6,6</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>3,1,0,1,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.1 | 2.4 | 33.9 |
| Ja'Kobe Walter (TOR) | 99% | 35.1<br><sub>33,36,30,32,34</sub> | 14.5<br><sub>5,21,2,12,16</sub> |  | 3.9<br><sub>3,6,3,2,8</sub> |  | 2.5<br><sub>3,1,2,4,3</sub> |  | 2.3<br><sub>1,3,0,3,3</sub> |  | 1.4 | 0.2 | 1.4 | 20.9 |
| Collin Murray-Boyles (TOR) | 80% | 29.2<br><sub>25,-,-,-,28</sub> | 13.1<br><sub>15,-,-,-,17</sub> |  | 6.1<br><sub>5,-,-,-,7</sub> |  | 2.6<br><sub>1,-,-,-,6</sub> |  | 0.6<br><sub>1,-,-,-,1</sub> |  | 1.6 | 1.1 | 2.0 | 21.8 |
| Allen Graves (TOR) | 99% | 28.7<br><sub>16,13,15,32,27</sub> | 9.2<br><sub>2,0,7,4,12</sub> | 9.5 · –<br><sub>o 45% · u 55%</sub> | 5.6<br><sub>3,3,2,7,9</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.2<br><sub>1,0,0,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.1<br><sub>0,0,1,0,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.3 | 0.9 | 16.0 |
| Jamison Battle (TOR) | 100% | 26.9<br><sub>22,17,30,-,-</sub> | 12.1<br><sub>23,7,15,-,-</sub> |  | 4.3<br><sub>2,4,11,-,-</sub> |  | 1.0<br><sub>0,1,2,-,-</sub> |  | 2.1<br><sub>7,1,2,-,-</sub> |  | 0.6 | 0.1 | 1.0 | 17.4 |
| Alijah Martin (TOR) | 91% | 21.4<br><sub>5,17,16,16,17</sub> | 7.9<br><sub>5,5,3,3,9</sub> |  | 3.0<br><sub>1,4,3,4,3</sub> |  | 1.4<br><sub>0,1,1,0,1</sub> |  | 0.8<br><sub>1,1,1,0,1</sub> |  | 0.8 | 0.2 | 1.1 | 12.3 |
| Malachi Smith (TOR) | 72% | 15.8<br><sub>-,-,15,13,8</sub> | 5.1<br><sub>-,-,8,6,0</sub> |  | 2.2<br><sub>-,-,2,1,1</sub> |  | 1.7<br><sub>-,-,1,0,0</sub> |  | 0.5<br><sub>-,-,2,1,0</sub> |  | 0.6 | 0.2 | 0.6 | 9.0 |
| Kyle Anderson (TOR) | 58% | 13.8<br><sub>-,-,5,2,3</sub> | 3.9<br><sub>-,-,2,0,0</sub> |  | 2.5<br><sub>-,-,1,1,0</sub> |  | 2.3<br><sub>-,-,1,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.4 | 0.7 | 8.7 |
| Nate Bittle (TOR) | 58% | 12.6<br><sub>-,7,11,7,-</sub> | 4.7<br><sub>-,2,3,0,-</sub> |  | 2.2<br><sub>-,1,0,3,-</sub> |  | 0.7<br><sub>-,0,1,1,-</sub> |  | 0.5<br><sub>-,0,1,0,-</sub> |  | 0.4 | 0.5 | 0.5 | 7.6 |

</details>


### PHX @ MEM
Out: GG Jackson (MEM), Ty Jerome (MEM), Collin Gillespie (PHX), Mark Williams (PHX)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kris Murray RA under 5.5 | PHX @ MEM | draftkings | 2.08 | 2.08 | 1.72 | 58.3% | 45.0% | 48.2% | +0.2% | +21.3% | 0.0% |
| Cedric Coward PA under 24.5 | PHX @ MEM | draftkings | 1.89 | 1.89 | 1.55 | 64.3% | 49.4% | 52.9% | +0.1% | +21.8% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.1–114.7 | PHX 37% | 2.69 / 1.59 | MEM -4.5 | 224.5 | MEM -4.5 covers 51%; o221.5 57% |
| Expected (weighted by chance each plays) | 110.4–115.0 | PHX 37% | 2.70 / 1.59 | MEM -4.5 | 224.5 | MEM -4.5 covers 51%; o221.5 58% |
| if Cameron Boozer plays | 110.1–114.7 | PHX 37% | 2.69 / 1.59 | MEM -4.5 | 224.5 | MEM -4.5 covers 51%; o221.5 57% |
| if Dillon Brooks plays | 110.7–115.0 | PHX 38% | 2.64 / 1.61 | MEM -4.5 | 225.5 | MEM -4.5 covers 50%; o221.5 59% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luke Kennard (PHX) | Questionable | 55% | 20.0 | 7.5 | 2.3 | 1.7 | 1.1 | 0.7 | 0.1 | 0.7 | 11.4 | small |
| Cameron Boozer (MEM) | Doubtful | 20% | 23.5 | 11.9 | 6.5 | 3.9 | 1.2 | 0.7 | 0.5 | 2.4 | 22.3 | full tables below |
| Lawson Lovering (MEM) | Day-To-Day | 70% | 6.2 | 1.8 | 1.6 | 0.3 | 0.0 | 0.2 | 0.2 | 0.4 | 3.7 | small |
| Dillon Brooks (PHX) | Doubtful | 20% | 30.7 | 18.0 | 3.6 | 2.2 | 1.9 | 0.8 | 0.2 | 1.7 | 23.7 | full tables below |

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 37.6<br><sub>39,36,33,36,36</sub> | 28.8<br><sub>19,22,33,40,34</sub> | 28.5 · –<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>3,0,1,4,7</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 5.9<br><sub>7,3,2,4,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.6<br><sub>1,1,4,2,6</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.4 | 3.3 | 38.1 |
| Miles Bridges | 99% | 33.2<br><sub>25,29,33,25,34</sub> | 18.0<br><sub>11,26,19,12,26</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 6.8<br><sub>3,6,8,5,5</sub> | 5.5<br><sub>o 58% · u 42%</sub> | 3.2<br><sub>2,2,2,3,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>1,2,2,3,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.6 | 1.6 | 27.9 |
| Dejounte Murray | 98% | 29.6<br><sub>18,20,18,25,27</sub> | 15.8<br><sub>12,8,11,7,9</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>2,6,2,4,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>2,4,1,1,3</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>1,0,1,1,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.3 | 0.3 | 2.6 | 25.4 |
| Khaman Maluach | 99% | 29.2<br><sub>28,19,24,21,31</sub> | 11.1<br><sub>4,0,12,15,14</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 9.4<br><sub>9,5,10,7,12</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>0,0,3,0,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.4 | 1.7 | 21.6 |
| Jordan Goodwin | 99% | 29.0<br><sub>24,22,17,30,24</sub> | 10.7<br><sub>14,10,0,6,6</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>8,2,3,8,3</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>0,2,3,7,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.7<br><sub>2,2,0,2,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.5 | 0.3 | 1.2 | 19.9 |
| Oso Ighodaro | 99% | 27.2<br><sub>19,14,21,25,16</sub> | 6.8<br><sub>3,2,4,4,2</sub> | 4.5 · –<br><sub>o 55% · u 45%</sub> | 5.9<br><sub>4,2,7,4,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>2,1,2,5,0</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.0 | 1.5 | 15.8 |
| Ryan Dunn | 99% | 26.2<br><sub>20,19,24,16,24</sub> | 6.0<br><sub>5,0,4,2,5</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>6,2,3,4,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>1,2,0,2,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7<br><sub>1,0,0,0,1</sub> |  | 1.0 | 0.7 | 0.8 | 13.4 |
| Jamaree Bouyea | 80% | 20.4<br><sub>1,3,3,23,21</sub> | 7.8<br><sub>0,7,0,6,10</sub> |  | 2.5<br><sub>0,0,1,5,1</sub> |  | 3.5<br><sub>0,1,2,4,5</sub> |  | 0.6<br><sub>0,0,0,0,1</sub> |  | 0.9 | 0.5 | 1.1 | 13.8 |
| Rasheer Fleming | 80% | 16.7<br><sub>1,3,3,2,18</sub> | 5.5<br><sub>0,2,0,0,7</sub> |  | 2.8<br><sub>0,0,0,0,4</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.7<br><sub>0,0,0,0,1</sub> |  | 0.6 | 0.5 | 0.7 | 8.9 |
| Pat Spencer | 58% | 11.1<br><sub>1,3,-,2,-</sub> | 3.8<br><sub>0,0,-,0,-</sub> |  | 1.4<br><sub>0,0,-,1,-</sub> |  | 1.7<br><sub>0,1,-,0,-</sub> |  | 0.3<br><sub>0,0,-,0,-</sub> |  | 0.5 | 0.1 | 0.7 | 6.9 |
| Drew Timme | 80% | 10.3<br><sub>-,-,3,-,-</sub> | 3.5<br><sub>-,-,0,-,-</sub> |  | 1.9<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.2 |
| Duop Reath | 52% | 9.3<br><sub>-,-,-,2,-</sub> | 3.4<br><sub>-,-,-,0,-</sub> |  | 2.0<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.3 | 0.3 | 5.9 |

</details>

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 99% | 31.2<br><sub>34,30,36,33,24</sub> | 18.8<br><sub>17,25,44,27,11</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>8,11,6,10,5</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>4,7,6,4,0</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>3,6,4,2,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.5 | 2.5 | 29.9 |
| Cam Spencer | 99% | 30.0<br><sub>37,29,35,32,27</sub> | 16.9<br><sub>15,25,12,20,25</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>6,3,1,4,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 6.9<br><sub>6,8,6,11,3</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>1,5,3,3,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.2 | 2.0 | 27.4 |
| Jaylen Wells | 99% | 25.0<br><sub>26,20,23,24,24</sub> | 10.3<br><sub>7,8,6,11,0</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>4,4,0,5,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>1,3,2,2,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>1,2,1,2,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.1 | 0.8 | 14.9 |
| Kris Murray | 98% | 23.9<br><sub>23,28,26,31,23</sub> | 5.3<br><sub>5,8,4,7,0</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>1,9,5,6,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>1,3,4,2,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.5<br><sub>1,1,0,1,0</sub> | 0.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.4 | 0.8 | 10.5 |
| Jerami Grant | 99% | 22.2<br><sub>-,17,25,21,21</sub> | 11.2<br><sub>-,7,18,11,12</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>-,1,3,0,1</sub> |  | 1.6<br><sub>-,2,2,3,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>-,1,4,1,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.6 | 0.5 | 1.2 | 14.8 |
| Zach Edey | 98% | 21.4<br><sub>19,23,26,26,19</sub> | 10.4<br><sub>5,19,10,6,9</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 7.7<br><sub>11,8,6,6,6</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.0<br><sub>1,2,2,0,0</sub> |  | 0.1<br><sub>0,0,0,0,1</sub> |  | 0.5 | 1.0 | 1.4 | 19.0 |
| Javon Small | 99% | 19.0<br><sub>11,19,14,17,21</sub> | 9.7<br><sub>5,17,13,11,10</sub> |  | 2.9<br><sub>3,5,1,1,3</sub> |  | 4.2<br><sub>3,9,7,6,5</sub> |  | 1.2<br><sub>1,3,1,3,2</sub> |  | 0.7 | 0.2 | 1.3 | 16.8 |
| Taylor Hendricks | 98% | 18.8<br><sub>28,21,14,12,22</sub> | 8.2<br><sub>10,6,6,2,13</sub> |  | 3.5<br><sub>7,2,2,2,3</sub> |  | 0.9<br><sub>2,0,0,0,1</sub> |  | 0.8<br><sub>0,0,1,0,2</sub> |  | 0.7 | 0.5 | 0.9 | 12.6 |
| Isaiah Stewart | 99% | 18.7<br><sub>20,19,20,20,21</sub> | 9.6<br><sub>8,10,15,11,3</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>6,4,8,5,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 0.8<br><sub>0,0,1,0,0</sub> |  | 0.7<br><sub>0,1,2,2,0</sub> |  | 0.3 | 0.9 | 1.1 | 15.1 |
| Scotty Pippen Jr. | 98% | 17.1<br><sub>19,14,10,12,18</sub> | 8.8<br><sub>11,6,6,3,12</sub> |  | 2.4<br><sub>1,3,0,4,1</sub> |  | 2.8<br><sub>1,3,1,2,2</sub> |  | 0.9<br><sub>2,0,2,1,1</sub> |  | 1.0 | 0.2 | 1.4 | 14.0 |
| Jahmai Mashack | 91% | 14.3<br><sub>11,11,11,12,16</sub> | 3.3<br><sub>0,0,1,4,3</sub> |  | 1.9<br><sub>2,2,2,2,2</sub> |  | 1.5<br><sub>2,1,0,1,1</sub> |  | 0.2<br><sub>0,0,0,0,1</sub> |  | 0.7 | 0.3 | 0.8 | 6.7 |
| Olivier-Maxence Prosper | 64% | 10.0<br><sub>12,4,-,-,5</sub> | 5.1<br><sub>8,3,-,-,6</sub> |  | 1.8<br><sub>1,0,-,-,0</sub> |  | 0.6<br><sub>0,0,-,-,0</sub> |  | 0.4<br><sub>1,0,-,-,1</sub> |  | 0.3 | 0.1 | 0.5 | 7.4 |

</details>

<details><summary>if Dillon Brooks plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward (MEM) | 99% | 31.2<br><sub>34,30,36,33,24</sub> | 18.9<br><sub>17,25,44,27,11</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>8,11,6,10,5</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>4,7,6,4,0</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>3,6,4,2,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.5 | 2.5 | 30.1 |
| Cam Spencer (MEM) | 99% | 30.0<br><sub>37,29,35,32,27</sub> | 16.9<br><sub>15,25,12,20,25</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>6,3,1,4,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 6.9<br><sub>6,8,6,11,3</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>1,5,3,3,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.2 | 2.0 | 27.4 |
| Jaylen Wells (MEM) | 99% | 25.1<br><sub>26,20,23,24,24</sub> | 10.4<br><sub>7,8,6,11,0</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>4,4,0,5,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>1,3,2,2,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>1,2,1,2,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.1 | 0.8 | 14.9 |
| Kris Murray (MEM) | 98% | 23.9<br><sub>23,28,26,31,23</sub> | 5.3<br><sub>5,8,4,7,0</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>1,9,5,6,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>1,3,4,2,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.5<br><sub>1,1,0,1,0</sub> | 0.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.4 | 0.8 | 10.6 |
| Jerami Grant (MEM) | 99% | 22.4<br><sub>-,17,25,21,21</sub> | 11.3<br><sub>-,7,18,11,12</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>-,1,3,0,1</sub> |  | 1.6<br><sub>-,2,2,3,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>-,1,4,1,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.6 | 0.5 | 1.2 | 14.9 |
| Zach Edey (MEM) | 98% | 21.4<br><sub>19,23,26,26,19</sub> | 10.3<br><sub>5,19,10,6,9</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 7.7<br><sub>11,8,6,6,6</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.0<br><sub>1,2,2,0,0</sub> |  | 0.1<br><sub>0,0,0,0,1</sub> |  | 0.5 | 1.0 | 1.4 | 19.0 |
| Javon Small (MEM) | 99% | 18.9<br><sub>11,19,14,17,21</sub> | 9.7<br><sub>5,17,13,11,10</sub> |  | 2.9<br><sub>3,5,1,1,3</sub> |  | 4.2<br><sub>3,9,7,6,5</sub> |  | 1.2<br><sub>1,3,1,3,2</sub> |  | 0.7 | 0.2 | 1.3 | 16.8 |
| Taylor Hendricks (MEM) | 98% | 18.7<br><sub>28,21,14,12,22</sub> | 8.1<br><sub>10,6,6,2,13</sub> |  | 3.4<br><sub>7,2,2,2,3</sub> |  | 0.9<br><sub>2,0,0,0,1</sub> |  | 0.8<br><sub>0,0,1,0,2</sub> |  | 0.7 | 0.5 | 0.9 | 12.4 |
| Isaiah Stewart (MEM) | 99% | 18.7<br><sub>20,19,20,20,21</sub> | 9.7<br><sub>8,10,15,11,3</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>6,4,8,5,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 0.8<br><sub>0,0,1,0,0</sub> |  | 0.7<br><sub>0,1,2,2,0</sub> |  | 0.3 | 0.9 | 1.1 | 15.0 |
| Scotty Pippen Jr. (MEM) | 98% | 17.0<br><sub>19,14,10,12,18</sub> | 8.8<br><sub>11,6,6,3,12</sub> |  | 2.4<br><sub>1,3,0,4,1</sub> |  | 2.8<br><sub>1,3,1,2,2</sub> |  | 0.9<br><sub>2,0,2,1,1</sub> |  | 1.0 | 0.2 | 1.4 | 14.0 |
| Jahmai Mashack (MEM) | 91% | 14.3<br><sub>11,11,11,12,16</sub> | 3.3<br><sub>0,0,1,4,3</sub> |  | 1.9<br><sub>2,2,2,2,2</sub> |  | 1.5<br><sub>2,1,0,1,1</sub> |  | 0.2<br><sub>0,0,0,0,1</sub> |  | 0.7 | 0.3 | 0.8 | 6.7 |
| Olivier-Maxence Prosper (MEM) | 64% | 10.1<br><sub>12,4,-,-,5</sub> | 5.1<br><sub>8,3,-,-,6</sub> |  | 1.8<br><sub>1,0,-,-,0</sub> |  | 0.6<br><sub>0,0,-,-,0</sub> |  | 0.4<br><sub>1,0,-,-,1</sub> |  | 0.4 | 0.1 | 0.5 | 7.5 |
| Devin Booker (PHX) | 99% | 37.6<br><sub>39,36,33,36,36</sub> | 27.7<br><sub>19,22,33,40,34</sub> | 28.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>3,0,1,4,7</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 5.9<br><sub>7,3,2,4,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.6<br><sub>1,1,4,2,6</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.3 | 3.1 | 37.1 |
| Miles Bridges (PHX) | 99% | 32.0<br><sub>25,29,33,25,34</sub> | 15.9<br><sub>11,26,19,12,26</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 6.6<br><sub>3,6,8,5,5</sub> | 5.5<br><sub>o 58% · u 42%</sub> | 3.0<br><sub>2,2,2,3,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>1,2,2,3,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.5 | 1.4 | 25.5 |
| Dillon Brooks (PHX) | 100% | 30.7<br><sub>36,31,31,33,8</sub> | 18.0<br><sub>33,28,16,28,6</sub> |  | 3.6<br><sub>3,4,2,3,0</sub> |  | 2.2<br><sub>2,1,4,1,2</sub> |  | 1.9<br><sub>5,3,1,2,0</sub> |  | 0.8 | 0.2 | 1.7 | 23.7 |
| Dejounte Murray (PHX) | 98% | 27.9<br><sub>18,20,18,25,27</sub> | 13.4<br><sub>12,8,11,7,9</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>2,6,2,4,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>2,4,1,1,3</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>1,0,1,1,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.3 | 0.3 | 2.4 | 22.5 |
| Khaman Maluach (PHX) | 99% | 26.0<br><sub>28,19,24,21,31</sub> | 9.5<br><sub>4,0,12,15,14</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 8.5<br><sub>9,5,10,7,12</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 1.0<br><sub>0,0,3,0,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.3 | 1.4 | 19.0 |
| Jordan Goodwin (PHX) | 99% | 25.3<br><sub>24,22,17,30,24</sub> | 8.6<br><sub>14,10,0,6,6</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>8,2,3,8,3</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>0,2,3,7,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>2,2,0,2,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.4 | 0.3 | 1.0 | 16.7 |
| Oso Ighodaro (PHX) | 99% | 22.8<br><sub>19,14,21,25,16</sub> | 5.7<br><sub>3,2,4,4,2</sub> | 4.5 · –<br><sub>o 55% · u 45%</sub> | 5.0<br><sub>4,2,7,4,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>2,1,2,5,0</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.9 | 1.2 | 13.2 |
| Ryan Dunn (PHX) | 99% | 20.8<br><sub>20,19,24,16,24</sub> | 4.9<br><sub>5,0,4,2,5</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>6,2,3,4,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.3<br><sub>1,2,0,2,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.5<br><sub>1,0,0,0,1</sub> |  | 0.8 | 0.5 | 0.6 | 11.0 |
| Jamaree Bouyea (PHX) | 80% | 17.1<br><sub>1,3,3,23,21</sub> | 6.3<br><sub>0,7,0,6,10</sub> |  | 2.1<br><sub>0,0,1,5,1</sub> |  | 3.0<br><sub>0,1,2,4,5</sub> |  | 0.4<br><sub>0,0,0,0,1</sub> |  | 0.8 | 0.5 | 1.0 | 11.4 |
| Rasheer Fleming (PHX) | 80% | 12.1<br><sub>1,3,3,2,18</sub> | 3.9<br><sub>0,2,0,0,7</sub> |  | 2.1<br><sub>0,0,0,0,4</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>0,0,0,0,1</sub> |  | 0.4 | 0.4 | 0.5 | 6.5 |
| Pat Spencer (PHX) | 58% | 7.9<br><sub>1,3,-,2,-</sub> | 2.8<br><sub>0,0,-,0,-</sub> |  | 1.0<br><sub>0,0,-,1,-</sub> |  | 1.2<br><sub>0,1,-,0,-</sub> |  | 0.2<br><sub>0,0,-,0,-</sub> |  | 0.4 | 0.1 | 0.5 | 5.0 |
| Duop Reath (PHX) | 52% | 7.1<br><sub>-,-,-,2,-</sub> | 2.8<br><sub>-,-,-,0,-</sub> |  | 1.5<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.3 | 4.7 |
| Drew Timme (PHX) | 80% | 7.1<br><sub>-,-,3,-,-</sub> | 2.5<br><sub>-,-,0,-,-</sub> |  | 1.3<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.4 |

</details>

<details><summary>if Cameron Boozer plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward (MEM) | 99% | 31.2<br><sub>34,30,36,33,24</sub> | 17.9<br><sub>17,25,44,27,11</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>8,11,6,10,5</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>4,7,6,4,0</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>3,6,4,2,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.5 | 2.5 | 29.1 |
| Cam Spencer (MEM) | 99% | 30.0<br><sub>37,29,35,32,27</sub> | 16.0<br><sub>15,25,12,20,25</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>6,3,1,4,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 6.9<br><sub>6,8,6,11,3</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>1,5,3,3,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.2 | 2.0 | 26.5 |
| Jaylen Wells (MEM) | 99% | 25.0<br><sub>26,20,23,24,24</sub> | 9.8<br><sub>7,8,6,11,0</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>4,4,0,5,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>1,3,2,2,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>1,2,1,2,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.1 | 0.8 | 14.3 |
| Kris Murray (MEM) | 98% | 23.9<br><sub>23,28,26,31,23</sub> | 5.0<br><sub>5,8,4,7,0</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>1,9,5,6,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>1,3,4,2,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.5<br><sub>1,1,0,1,0</sub> | 0.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.4 | 0.8 | 10.2 |
| Cameron Boozer (MEM) | 100% | 23.5<br><sub>-,-,-,-,-</sub> | 11.9<br><sub>-,-,-,-,-</sub> |  | 6.5<br><sub>-,-,-,-,-</sub> |  | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.5 | 2.4 | 22.3 |
| Jerami Grant (MEM) | 99% | 22.2<br><sub>-,17,25,21,21</sub> | 10.6<br><sub>-,7,18,11,12</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>-,1,3,0,1</sub> |  | 1.6<br><sub>-,2,2,3,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>-,1,4,1,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.6 | 0.5 | 1.2 | 14.2 |
| Zach Edey (MEM) | 98% | 21.4<br><sub>19,23,26,26,19</sub> | 9.8<br><sub>5,19,10,6,9</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 7.7<br><sub>11,8,6,6,6</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.0<br><sub>1,2,2,0,0</sub> |  | 0.1<br><sub>0,0,0,0,1</sub> |  | 0.5 | 1.0 | 1.4 | 18.4 |
| Javon Small (MEM) | 99% | 19.0<br><sub>11,19,14,17,21</sub> | 9.3<br><sub>5,17,13,11,10</sub> |  | 2.9<br><sub>3,5,1,1,3</sub> |  | 4.2<br><sub>3,9,7,6,5</sub> |  | 1.2<br><sub>1,3,1,3,2</sub> |  | 0.7 | 0.2 | 1.4 | 16.4 |
| Taylor Hendricks (MEM) | 98% | 18.7<br><sub>28,21,14,12,22</sub> | 7.7<br><sub>10,6,6,2,13</sub> |  | 3.5<br><sub>7,2,2,2,3</sub> |  | 0.9<br><sub>2,0,0,0,1</sub> |  | 0.8<br><sub>0,0,1,0,2</sub> |  | 0.7 | 0.5 | 0.9 | 12.1 |
| Isaiah Stewart (MEM) | 99% | 18.6<br><sub>20,19,20,20,21</sub> | 9.1<br><sub>8,10,15,11,3</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>6,4,8,5,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 0.8<br><sub>0,0,1,0,0</sub> |  | 0.7<br><sub>0,1,2,2,0</sub> |  | 0.3 | 0.9 | 1.1 | 14.4 |
| Scotty Pippen Jr. (MEM) | 98% | 17.0<br><sub>19,14,10,12,18</sub> | 8.3<br><sub>11,6,6,3,12</sub> |  | 2.4<br><sub>1,3,0,4,1</sub> |  | 2.8<br><sub>1,3,1,2,2</sub> |  | 0.8<br><sub>2,0,2,1,1</sub> |  | 1.0 | 0.2 | 1.4 | 13.5 |
| Jahmai Mashack (MEM) | 91% | 14.4<br><sub>11,11,11,12,16</sub> | 3.2<br><sub>0,0,1,4,3</sub> |  | 1.9<br><sub>2,2,2,2,2</sub> |  | 1.5<br><sub>2,1,0,1,1</sub> |  | 0.2<br><sub>0,0,0,0,1</sub> |  | 0.7 | 0.3 | 0.8 | 6.6 |
| Olivier-Maxence Prosper (MEM) | 64% | 10.0<br><sub>12,4,-,-,5</sub> | 4.8<br><sub>8,3,-,-,6</sub> |  | 1.8<br><sub>1,0,-,-,0</sub> |  | 0.6<br><sub>0,0,-,-,0</sub> |  | 0.4<br><sub>1,0,-,-,1</sub> |  | 0.3 | 0.1 | 0.5 | 7.2 |
| Devin Booker (PHX) | 99% | 37.6<br><sub>39,36,33,36,36</sub> | 28.8<br><sub>19,22,33,40,34</sub> | 28.5 · –<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>3,0,1,4,7</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 5.8<br><sub>7,3,2,4,6</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.6<br><sub>1,1,4,2,6</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.4 | 3.3 | 38.1 |
| Miles Bridges (PHX) | 99% | 33.3<br><sub>25,29,33,25,34</sub> | 18.0<br><sub>11,26,19,12,26</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 6.8<br><sub>3,6,8,5,5</sub> | 5.5<br><sub>o 58% · u 42%</sub> | 3.2<br><sub>2,2,2,3,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>1,2,2,3,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.6 | 1.7 | 28.0 |
| Dejounte Murray (PHX) | 98% | 29.7<br><sub>18,20,18,25,27</sub> | 15.9<br><sub>12,8,11,7,9</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>2,6,2,4,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>2,4,1,1,3</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>1,0,1,1,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.4 | 0.3 | 2.6 | 25.5 |
| Khaman Maluach (PHX) | 99% | 29.3<br><sub>28,19,24,21,31</sub> | 11.2<br><sub>4,0,12,15,14</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 9.5<br><sub>9,5,10,7,12</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>0,0,3,0,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.4 | 1.7 | 21.8 |
| Jordan Goodwin (PHX) | 99% | 29.0<br><sub>24,22,17,30,24</sub> | 10.7<br><sub>14,10,0,6,6</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>8,2,3,8,3</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>0,2,3,7,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.7<br><sub>2,2,0,2,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.5 | 0.3 | 1.2 | 19.9 |
| Oso Ighodaro (PHX) | 99% | 27.3<br><sub>19,14,21,25,16</sub> | 6.8<br><sub>3,2,4,4,2</sub> | 4.5 · –<br><sub>o 55% · u 45%</sub> | 5.9<br><sub>4,2,7,4,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>2,1,2,5,0</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.0 | 1.6 | 15.9 |
| Ryan Dunn (PHX) | 99% | 26.3<br><sub>20,19,24,16,24</sub> | 6.0<br><sub>5,0,4,2,5</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>6,2,3,4,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>1,2,0,2,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7<br><sub>1,0,0,0,1</sub> |  | 1.0 | 0.7 | 0.8 | 13.4 |
| Jamaree Bouyea (PHX) | 80% | 20.4<br><sub>1,3,3,23,21</sub> | 7.8<br><sub>0,7,0,6,10</sub> |  | 2.5<br><sub>0,0,1,5,1</sub> |  | 3.5<br><sub>0,1,2,4,5</sub> |  | 0.6<br><sub>0,0,0,0,1</sub> |  | 0.9 | 0.5 | 1.1 | 13.8 |
| Rasheer Fleming (PHX) | 80% | 16.7<br><sub>1,3,3,2,18</sub> | 5.4<br><sub>0,2,0,0,7</sub> |  | 2.8<br><sub>0,0,0,0,4</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.7<br><sub>0,0,0,0,1</sub> |  | 0.6 | 0.5 | 0.7 | 8.8 |
| Pat Spencer (PHX) | 58% | 11.1<br><sub>1,3,-,2,-</sub> | 3.8<br><sub>0,0,-,0,-</sub> |  | 1.4<br><sub>0,0,-,1,-</sub> |  | 1.8<br><sub>0,1,-,0,-</sub> |  | 0.3<br><sub>0,0,-,0,-</sub> |  | 0.6 | 0.1 | 0.7 | 7.0 |
| Drew Timme (PHX) | 80% | 10.3<br><sub>-,-,3,-,-</sub> | 3.5<br><sub>-,-,0,-,-</sub> |  | 1.9<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.1 |
| Duop Reath (PHX) | 52% | 9.3<br><sub>-,-,-,2,-</sub> | 3.4<br><sub>-,-,-,0,-</sub> |  | 2.0<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.3 | 0.4 | 5.9 |

</details>


### UTA @ CLE
Out: Nae'Qwan Tomlin (CLE), Josh Green (UTA), Darryn Peterson (UTA)

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 33.7<br><sub>36,32,38,28,27</sub> | 19.4<br><sub>26,12,25,17,9</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>4,2,2,2,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 6.2<br><sub>13,8,8,2,5</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>4,0,3,4,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.2 | 2.9 | 29.1 |
| Lauri Markkanen | 98% | 30.3<br><sub>29,23,35,26,27</sub> | 18.4<br><sub>24,9,19,11,13</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>5,4,5,6,4</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>0,2,0,2,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>3,0,4,3,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.4 | 1.5 | 26.0 |
| Ace Bailey | 99% | 30.1<br><sub>36,18,33,30,30</sub> | 13.6<br><sub>14,8,17,14,18</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>2,3,3,1,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>1,0,2,1,5</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>2,0,3,1,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.7 | 1.4 | 20.1 |
| Jusuf Nurkic | 97% | 23.2<br><sub>22,25,21,22,26</sub> | 9.1<br><sub>8,15,2,6,9</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 9.4<br><sub>11,11,9,5,12</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 5.0<br><sub>6,6,6,2,8</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 0.5<br><sub>0,1,0,0,1</sub> | 0.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.5 | 1.9 | 23.5 |
| Brice Sensabaugh | 99% | 22.6<br><sub>24,30,22,25,21</sub> | 12.5<br><sub>13,35,6,13,20</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>3,9,6,13,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>3,0,0,0,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.9<br><sub>3,6,1,1,3</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.2 | 1.5 | 17.8 |
| Jaxson Hayes | 98% | 19.6<br><sub>26,19,21,16,18</sub> | 7.5<br><sub>19,5,16,2,1</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>2,9,3,2,5</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>4,1,2,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.7 | 0.9 | 13.6 |
| Jaren Jackson Jr. | 98% | 19.5<br><sub>-,-,17,16,17</sub> | 12.4<br><sub>-,-,13,12,17</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>-,-,4,1,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>-,-,2,1,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0<br><sub>-,-,1,1,1</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.8 | 0.8 | 1.6 | 17.5 |
| Svi Mykhailiuk | 86% | 19.3<br><sub>-,18,25,21,18</sub> | 6.8<br><sub>-,9,6,3,6</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>-,0,1,1,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.5<br><sub>-,1,2,2,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>-,3,0,1,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.5 | 0.1 | 0.7 | 10.3 |
| Cam Thomas | 97% | 16.8<br><sub>18,9,12,16,23</sub> | 9.2<br><sub>8,7,10,7,19</sub> |  | 1.7<br><sub>4,1,2,2,4</sub> |  | 2.7<br><sub>3,1,2,7,5</sub> |  | 0.9<br><sub>0,1,2,0,3</sub> |  | 0.4 | 0.1 | 1.0 | 13.6 |
| Isaiah Collier | 63% | 15.3<br><sub>-,10,-,16,21</sub> | 6.3<br><sub>-,3,-,5,8</sub> |  | 2.0<br><sub>-,1,-,1,2</sub> |  | 3.8<br><sub>-,5,-,4,1</sub> |  | 0.4<br><sub>-,1,-,0,2</sub> |  | 0.6 | 0.1 | 1.3 | 12.1 |
| Josh Okogie | 99% | 12.4<br><sub>6,14,6,11,13</sub> | 3.6<br><sub>0,0,0,5,9</sub> |  | 1.7<br><sub>0,2,1,2,4</sub> |  | 0.8<br><sub>0,3,2,0,0</sub> |  | 0.3<br><sub>0,0,0,1,1</sub> |  | 0.7 | 0.2 | 0.5 | 6.1 |
| Kyle Filipowski | 63% | 9.3<br><sub>8,5,-,7,-</sub> | 4.7<br><sub>2,7,-,1,-</sub> |  | 2.9<br><sub>2,1,-,0,-</sub> |  | 1.0<br><sub>0,1,-,0,-</sub> |  | 0.3<br><sub>0,1,-,0,-</sub> |  | 0.3 | 0.2 | 0.6 | 8.6 |
| Mo Bamba | 52% | 9.1<br><sub>-,5,-,6,-</sub> | 2.9<br><sub>-,2,-,0,-</sub> |  | 2.9<br><sub>-,1,-,0,-</sub> |  | 0.5<br><sub>-,1,-,0,-</sub> |  | 0.1<br><sub>-,0,-,0,-</sub> |  | 0.2 | 0.5 | 0.4 | 6.3 |

</details>

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell | 99% | 34.3<br><sub>29,37,36,34,35</sub> | 27.8<br><sub>20,38,23,18,26</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>5,4,6,3,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.4<br><sub>3,4,7,7,3</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>2,6,2,3,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.6 | 0.4 | 2.6 | 37.5 |
| James Harden | 99% | 34.0<br><sub>26,37,36,33,36</sub> | 21.1<br><sub>20,16,24,26,13</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>5,3,5,4,7</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 7.3<br><sub>4,9,9,7,7</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 3.0<br><sub>2,3,3,4,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.6 | 3.0 | 32.9 |
| Evan Mobley | 99% | 31.9<br><sub>25,36,35,35,29</sub> | 16.5<br><sub>2,25,12,24,12</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 8.4<br><sub>6,10,8,12,6</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>1,4,4,2,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>0,1,2,3,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 1.4 | 1.7 | 28.6 |
| Jarrett Allen | 98% | 28.0<br><sub>24,24,32,28,28</sub> | 12.8<br><sub>7,4,15,14,12</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 8.4<br><sub>4,3,12,7,7</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,0,2,3,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.3 | 1.2 | 23.1 |
| Sam Merrill | 99% | 25.4<br><sub>18,28,30,30,32</sub> | 9.6<br><sub>4,6,12,12,6</sub> | 9.5 · –<br><sub>o 46% · u 53%</sub> | 2.6<br><sub>1,4,2,3,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>1,2,2,2,5</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.8<br><sub>0,0,4,4,2</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.2 | 0.6 | 14.5 |
| Peyton Watson | 98% | 25.1<br><sub>22,31,21,18,30</sub> | 12.1<br><sub>2,7,10,7,17</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>4,4,2,4,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>1,4,0,1,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>0,0,0,1,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 1.2 | 1.2 | 17.8 |
| Meleek Thomas | 98% | 19.4<br><sub>-,21,17,18,23</sub> | 10.0<br><sub>-,6,13,8,16</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>-,3,2,2,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.6<br><sub>-,2,1,0,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>-,0,2,2,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.2 | 0.9 | 13.9 |
| Thomas Bryant | 66% | 13.6<br><sub>-,-,-,15,13</sub> | 6.5<br><sub>-,-,-,5,5</sub> |  | 3.9<br><sub>-,-,-,2,2</sub> |  | 0.7<br><sub>-,-,-,2,0</sub> |  | 0.7<br><sub>-,-,-,1,0</sub> |  | 0.4 | 0.4 | 0.5 | 11.1 |
| Jaylon Tyson | 67% | 12.6<br><sub>29,-,13,3,-</sub> | 4.9<br><sub>10,-,0,0,-</sub> |  | 2.1<br><sub>3,-,0,0,-</sub> |  | 1.1<br><sub>2,-,0,0,-</sub> |  | 0.6<br><sub>2,-,0,0,-</sub> |  | 0.4 | 0.2 | 0.6 | 8.1 |
| Craig Porter Jr. | 64% | 11.5<br><sub>-,-,-,17,14</sub> | 3.3<br><sub>-,-,-,11,2</sub> |  | 2.3<br><sub>-,-,-,3,2</sub> |  | 2.2<br><sub>-,-,-,3,2</sub> |  | 0.1<br><sub>-,-,-,1,0</sub> |  | 0.6 | 0.4 | 0.6 | 7.8 |
| Mario Hezonja | 52% | 8.2<br><sub>15,-,-,3,-</sub> | 3.8<br><sub>4,-,-,3,-</sub> |  | 2.3<br><sub>5,-,-,0,-</sub> |  | 0.8<br><sub>1,-,-,0,-</sub> |  | 0.3<br><sub>0,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.9 |
| Tyrese Proctor | 76% | 8.1<br><sub>27,6,5,3,-</sub> | 3.5<br><sub>6,0,0,0,-</sub> |  | 1.1<br><sub>4,0,1,2,-</sub> |  | 0.9<br><sub>1,0,0,0,-</sub> |  | 0.3<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.5 |
| Norchad Omier | 66% | 7.9<br><sub>17,15,15,3,-</sub> | 2.6<br><sub>8,2,4,2,-</sub> |  | 2.8<br><sub>9,5,5,0,-</sub> |  | 0.8<br><sub>1,2,0,1,-</sub> |  | 0.1<br><sub>1,0,0,0,-</sub> |  | 0.3 | 0.2 | 0.3 | 6.2 |

</details>


### SAC @ MIA
Out: Keshad Johnson (MIA), Jonathan Mogbo (SAC), Keegan Murray (SAC), Ben Simmons (SAC)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.1–123.3 | SAC 16% | 6.38 / 1.19 | MIA -14.5 | 232.5 | MIA -13.5 covers 52%; o233.5 48% |
| Expected (weighted by chance each plays) | 108.8–123.9 | SAC 14% | 7.01 / 1.17 | MIA -15.5 | 232.5 | MIA -13.5 covers 55%; o233.5 48% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Wiggins (MIA) | Questionable | 55% | 19.3 | 8.0 | 2.5 | 1.4 | 1.0 | 0.7 | 0.6 | 0.8 | 11.9 | small |

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.7<br><sub>37,41,38,34,37</sub> | 25.0<br><sub>22,29,36,10,20</sub> | 24.5 · –<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>3,8,5,3,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>5,7,5,7,11</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 3.0<br><sub>2,4,7,0,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.3 | 3.2 | 36.1 |
| De'Andre Hunter | 98% | 35.6<br><sub>37,37,34,33,36</sub> | 15.7<br><sub>26,25,14,14,12</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>10,4,2,7,6</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>4,1,1,1,3</sub> |  | 2.2<br><sub>3,3,3,4,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.8 | 0.3 | 1.9 | 23.5 |
| Zach LaVine | 91% | 32.5<br><sub>-,-,32,29,27</sub> | 18.9<br><sub>-,-,20,14,24</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>-,-,8,3,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.6<br><sub>-,-,3,2,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.7<br><sub>-,-,3,4,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.3 | 2.0 | 25.1 |
| Domantas Sabonis | 99% | 31.1<br><sub>30,29,19,21,37</sub> | 14.0<br><sub>8,5,6,12,22</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 13.3<br><sub>13,13,7,10,19</sub> | 11.5<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>4,1,1,2,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.4 | 2.8 | 31.8 |
| Precious Achiuwa | 99% | 28.0<br><sub>30,20,25,17,37</sub> | 11.8<br><sub>9,9,8,12,21</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 7.9<br><sub>5,7,6,8,11</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>2,1,0,1,2</sub> |  | 0.4<br><sub>0,0,0,0,1</sub> |  | 1.0 | 0.8 | 1.4 | 21.3 |
| Maxime Raynaud | 98% | 19.6<br><sub>15,19,24,23,11</sub> | 8.5<br><sub>4,11,16,10,6</sub> |  | 5.7<br><sub>2,3,6,9,4</sub> |  | 1.4<br><sub>5,2,5,0,2</sub> |  | 0.3<br><sub>0,0,2,0,0</sub> |  | 0.4 | 0.4 | 1.1 | 15.5 |
| Leaky Black | 98% | 17.6<br><sub>16,15,19,3,20</sub> | 3.7<br><sub>4,2,1,0,8</sub> |  | 3.1<br><sub>1,2,4,1,4</sub> |  | 1.4<br><sub>0,0,4,1,1</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.5 | 0.5 | 8.1 |
| Emanuel Sharp | 99% | 15.8<br><sub>9,11,19,19,13</sub> | 4.8<br><sub>0,9,2,7,3</sub> |  | 1.4<br><sub>1,1,1,1,4</sub> |  | 0.8<br><sub>0,0,1,1,0</sub> |  | 0.7<br><sub>0,1,0,1,1</sub> |  | 0.7 | 0.2 | 0.6 | 7.1 |
| Malik Monk | 80% | 15.4<br><sub>-,12,8,19,11</sub> | 7.7<br><sub>-,4,0,12,7</sub> |  | 1.4<br><sub>-,1,0,2,2</sub> |  | 2.6<br><sub>-,1,0,2,3</sub> |  | 1.0<br><sub>-,0,0,1,1</sub> |  | 0.5 | 0.2 | 1.1 | 11.7 |
| Gabe Vincent | 93% | 13.9<br><sub>15,17,15,16,11</sub> | 4.7<br><sub>9,0,0,8,0</sub> |  | 1.1<br><sub>0,0,4,0,0</sub> |  | 1.4<br><sub>5,3,1,2,2</sub> |  | 0.6<br><sub>1,0,0,1,0</sub> |  | 0.5 | 0.1 | 0.6 | 7.2 |
| Dylan Cardwell | 67% | 11.3<br><sub>3,-,5,4,-</sub> | 2.8<br><sub>0,-,2,0,-</sub> |  | 4.1<br><sub>1,-,0,1,-</sub> |  | 0.6<br><sub>0,-,0,0,-</sub> |  | 0.0<br><sub>0,-,0,0,-</sub> |  | 0.3 | 0.8 | 0.6 | 7.6 |
| Daeqwon Plowden | 58% | 10.9<br><sub>13,-,2,7,-</sub> | 3.8<br><sub>3,-,5,3,-</sub> |  | 1.3<br><sub>1,-,1,0,-</sub> |  | 0.6<br><sub>0,-,0,1,-</sub> |  | 0.5<br><sub>1,-,0,1,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.7 |

</details>

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell | 70% | 35.7<br><sub>24,38,35,37,-</sub> | 14.8<br><sub>7,15,10,16,-</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>3,1,4,6,-</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 9.2<br><sub>5,7,14,10,-</sub> | 7.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>1,1,2,1,-</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.3 | 2.5 | 27.2 |
| Bam Adebayo | 99% | 35.4<br><sub>23,31,35,38,36</sub> | 21.6<br><sub>20,11,30,30,18</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 9.9<br><sub>11,14,7,5,10</sub> | 8.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>6,2,1,1,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>3,0,2,2,2</sub> | 0.5<br><sub>o 68% · u 32%</sub> | 1.5 | 0.8 | 1.6 | 35.5 |
| Giannis Antetokounmpo | 91% | 33.7<br><sub>27,33,33,34,32</sub> | 28.4<br><sub>21,23,28,12,30</sub> | 27.5 · –<br><sub>o 50% · u 50%</sub> | 12.8<br><sub>4,16,13,20,14</sub> | 12.5<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>7,7,10,3,6</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 0.4<br><sub>0,1,0,0,0</sub> |  | 1.1 | 1.2 | 3.0 | 47.1 |
| Pelle Larsson | 97% | 28.4<br><sub>23,-,28,30,26</sub> | 11.8<br><sub>10,-,7,8,18</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>1,-,2,4,3</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 3.4<br><sub>1,-,3,5,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>0,-,0,2,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.9 | 0.2 | 1.6 | 18.6 |
| Klay Thompson | 98% | 26.8<br><sub>23,22,28,22,27</sub> | 15.2<br><sub>12,15,14,11,14</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>4,1,3,2,4</sub> |  | 2.0<br><sub>5,0,3,2,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 3.0<br><sub>4,3,4,3,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.5 | 0.7 | 1.0 | 19.8 |
| Ryan Conwell | 98% | 23.5<br><sub>19,28,20,27,20</sub> | 10.5<br><sub>19,17,9,14,9</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>0,4,0,0,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.6<br><sub>1,0,2,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>5,4,2,4,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.8 | 0.2 | 1.0 | 14.3 |
| Nikola Jovic | 88% | 18.4<br><sub>13,17,16,9,23</sub> | 7.0<br><sub>8,6,15,6,5</sub> |  | 3.3<br><sub>2,4,2,0,5</sub> |  | 2.4<br><sub>3,1,0,1,4</sub> |  | 1.0<br><sub>2,2,4,2,1</sub> |  | 0.6 | 0.4 | 0.9 | 12.7 |
| Bobby Portis | 99% | 18.0<br><sub>21,15,15,16,14</sub> | 8.3<br><sub>10,12,3,6,2</sub> | 8.5 · –<br><sub>o 44% · u 56%</sub> | 5.0<br><sub>5,7,4,4,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.0<br><sub>0,0,0,1,2</sub> |  | 1.2<br><sub>2,4,1,2,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.3 | 0.6 | 14.2 |
| Dru Smith | 72% | 15.5<br><sub>23,10,13,10,26</sub> | 4.2<br><sub>6,0,3,0,4</sub> |  | 2.2<br><sub>4,1,2,1,2</sub> |  | 2.3<br><sub>6,0,0,4,4</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 1.2 | 0.3 | 0.7 | 8.6 |
| Myron Gardner | 67% | 14.6<br><sub>3,27,-,-,13</sub> | 4.4<br><sub>0,0,-,-,3</sub> |  | 3.2<br><sub>0,7,-,-,2</sub> |  | 1.1<br><sub>0,3,-,-,1</sub> |  | 0.5<br><sub>0,0,-,-,1</sub> |  | 0.5 | 0.4 | 0.6 | 8.7 |
| Tim Hardaway Jr. | 43% | 13.9<br><sub>-,-,-,-,19</sub> | 5.8<br><sub>-,-,-,-,14</sub> |  | 1.6<br><sub>-,-,-,-,5</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> |  | 0.3 | 0.1 | 0.4 | 8.0 |
| Simone Fontecchio | 52% | 12.3<br><sub>8,-,-,-,2</sub> | 5.7<br><sub>6,-,-,-,0</sub> |  | 2.1<br><sub>0,-,-,-,0</sub> |  | 0.9<br><sub>1,-,-,-,0</sub> |  | 0.8<br><sub>2,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.5 | 8.7 |
| Nick Richards | 52% | 6.9<br><sub>7,-,-,-,1</sub> | 2.9<br><sub>8,-,-,-,0</sub> |  | 2.5<br><sub>3,-,-,-,0</sub> |  | 0.3<br><sub>1,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.1 | 0.3 | 0.5 | 5.7 |
| Tre Donaldson | 48% | 5.8<br><sub>-,-,-,-,2</sub> | 2.7<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 3.4 |

</details>


### OKC @ ATL
Out: Mouhamed Gueye (ATL), Jalen Johnson (ATL), CJ McCollum (ATL), Asa Newell (ATL), Aaron Wiggins (ATL), Alex Caruso (OKC), Chet Holmgren (OKC), Ajay Mitchell (OKC), Cason Wallace (OKC), Jalen Williams (OKC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Onyeka Okongwu PR over 22.5 (23+) | OKC @ ATL | draftkings | 1.85 | 1.84 | 1.53 | 65.5% | 50.8% | 54.2% | +0.2% | +21.0% | 0.1% |
| Corey Kispert REB over 3.5 (4+) | OKC @ ATL | draftkings | 1.89 | 1.89 | 1.56 | 64.1% | 49.4% | 52.8% | +0.0% | +21.3% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 113.1–110.9 | OKC 56% | 1.78 / 2.29 | ATL +2.5 | 223.5 | ATL +1.5 covers 47%; o225.5 47% |
| Expected (weighted by chance each plays) | 113.6–111.3 | OKC 57% | 1.77 / 2.31 | ATL +2.5 | 224.5 | ATL +1.5 covers 46%; o225.5 49% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaylin Williams (OKC) | Questionable | 55% | 18.4 | 5.2 | 4.5 | 1.6 | 0.8 | 0.5 | 0.4 | 0.8 | 11.3 | small |

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 36.9<br><sub>38,33,36,30,35</sub> | 33.0<br><sub>23,25,32,27,20</sub> | 31.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>5,9,1,5,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 6.9<br><sub>13,2,4,5,4</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>1,3,0,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.8 | 3.2 | 44.3 |
| Jared McCain | 99% | 33.1<br><sub>33,34,30,29,31</sub> | 18.1<br><sub>21,20,17,16,23</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>3,1,2,1,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 2.1<br><sub>3,1,3,1,5</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 2.7<br><sub>4,2,4,2,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.2 | 1.6 | 23.2 |
| Isaiah Hartenstein | 67% | 30.4<br><sub>30,29,-,-,30</sub> | 9.9<br><sub>8,10,-,-,11</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 12.2<br><sub>13,12,-,-,5</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>0,2,-,-,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.1<br><sub>0,0,-,-,1</sub> |  | 1.1 | 0.8 | 2.2 | 26.3 |
| Kenrich Williams | 99% | 30.3<br><sub>27,24,25,29,30</sub> | 11.7<br><sub>9,8,6,6,12</sub> | 10.5 · –<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>6,5,6,3,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>1,1,2,3,3</sub> |  | 1.7<br><sub>3,2,1,0,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.3 | 1.2 | 19.4 |
| Aday Mara | 80% | 29.9<br><sub>26,25,33,31,26</sub> | 13.5<br><sub>14,10,17,21,6</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 10.3<br><sub>14,12,12,8,4</sub> | 7.5<br><sub>o 59% · u 41%</sub> | 2.9<br><sub>1,2,4,2,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.9 | 2.2 | 26.7 |
| Bennett Stirtz | 99% | 27.6<br><sub>10,23,24,24,26</sub> | 11.3<br><sub>12,20,11,6,7</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>1,3,3,3,3</sub> |  | 2.0<br><sub>0,1,1,4,0</sub> |  | 2.0<br><sub>4,3,3,2,1</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.2 | 0.9 | 16.0 |
| Nikola Topic | 88% | 20.1<br><sub>-,1,9,14,22</sub> | 7.3<br><sub>-,0,4,6,15</sub> |  | 2.3<br><sub>-,0,1,3,2</sub> |  | 3.2<br><sub>-,1,0,2,1</sub> |  | 0.5<br><sub>-,0,0,0,1</sub> |  | 0.7 | 0.1 | 1.8 | 12.8 |
| Nique Clifford | 88% | 17.9<br><sub>-,8,3,23,8</sub> | 5.8<br><sub>-,0,0,11,0</sub> |  | 2.9<br><sub>-,1,0,7,2</sub> |  | 1.3<br><sub>-,0,0,1,0</sub> |  | 0.5<br><sub>-,0,0,1,0</sub> |  | 0.7 | 0.2 | 0.8 | 9.9 |
| Micah Peavy | 98% | 17.4<br><sub>10,1,-,-,-</sub> | 4.6<br><sub>0,0,-,-,-</sub> |  | 3.4<br><sub>2,0,-,-,-</sub> |  | 0.7<br><sub>1,0,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.7 | 0.3 | 0.5 | 8.7 |
| Josh Dix | 63% | 16.2<br><sub>-,-,-,3,-</sub> | 4.5<br><sub>-,-,-,0,-</sub> |  | 1.8<br><sub>-,-,-,0,-</sub> |  | 1.1<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.2 | 0.4 | 7.4 |
| Brooks Barnhizer | 64% | 11.0<br><sub>-,1,-,3,1</sub> | 3.2<br><sub>-,0,-,0,0</sub> |  | 2.5<br><sub>-,1,-,1,0</sub> |  | 0.6<br><sub>-,0,-,0,0</sub> |  | 0.1<br><sub>-,0,-,0,0</sub> |  | 0.5 | 0.2 | 0.4 | 6.3 |

</details>

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nickeil Alexander-Walker | 99% | 35.8<br><sub>31,36,34,31,33</sub> | 24.1<br><sub>21,20,24,15,32</sub> | 22.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>3,6,3,1,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>2,4,2,3,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>3,1,3,3,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.5 | 2.8 | 31.4 |
| Dyson Daniels | 99% | 35.8<br><sub>38,36,27,30,35</sub> | 13.3<br><sub>17,11,2,7,12</sub> | 10.5 · –<br><sub>o 55% · u 45%</sub> | 8.9<br><sub>10,10,4,15,11</sub> | 8.5<br><sub>o 53% · u 47%</sub> | 6.6<br><sub>3,4,3,11,8</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 0.6<br><sub>1,0,0,0,0</sub> |  | 2.3 | 0.5 | 2.1 | 28.8 |
| Onyeka Okongwu | 99% | 34.0<br><sub>28,37,25,28,29</sub> | 17.5<br><sub>10,19,22,18,17</sub> | 14.5 · –<br><sub>o 54% · u 46%</sub> | 9.0<br><sub>4,14,5,5,8</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>2,8,3,2,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>0,5,2,4,3</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.9 | 1.1 | 1.9 | 29.7 |
| Kingston Flemings | 91% | 33.8<br><sub>31,25,39,34,35</sub> | 12.5<br><sub>4,5,16,18,19</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>6,0,4,2,6</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 6.4<br><sub>9,3,17,6,3</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 0.9<br><sub>0,1,0,0,2</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.9 | 0.3 | 3.0 | 23.1 |
| Luguentz Dort | 99% | 30.8<br><sub>4,-,-,29,33</sub> | 12.2<br><sub>3,-,-,5,11</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>0,-,-,3,5</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>0,-,-,1,4</sub> |  | 1.9<br><sub>1,-,-,1,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.3 | 1.4 | 17.9 |
| Corey Kispert | 96% | 27.2<br><sub>19,24,20,19,25</sub> | 14.8<br><sub>7,11,10,7,16</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>6,8,8,2,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>1,0,1,1,2</sub> |  | 2.4<br><sub>1,1,2,1,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.4 | 0.2 | 1.3 | 21.4 |
| Zuby Ejiofor | 96% | 25.0<br><sub>20,11,27,19,20</sub> | 8.9<br><sub>2,1,13,7,9</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 6.1<br><sub>4,1,8,4,8</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>3,0,0,0,1</sub> |  | 0.9<br><sub>0,0,2,0,2</sub> |  | 0.5 | 0.5 | 1.2 | 16.9 |
| Jock Landale | 64% | 19.3<br><sub>4,-,23,11,19</sub> | 9.0<br><sub>2,-,19,7,4</sub> |  | 5.3<br><sub>0,-,8,3,5</sub> |  | 1.6<br><sub>0,-,2,0,1</sub> |  | 0.8<br><sub>0,-,5,1,0</sub> |  | 0.4 | 0.5 | 1.0 | 16.0 |
| Jalen Wilson | 38% | 12.7<br><sub>-,-,-,3,-</sub> | 5.2<br><sub>-,-,-,0,-</sub> |  | 2.2<br><sub>-,-,-,0,-</sub> |  | 0.9<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.7 | 8.3 |
| RayJ Dennis | 38% | 12.5<br><sub>-,-,-,4,-</sub> | 5.2<br><sub>-,-,-,4,-</sub> |  | 2.0<br><sub>-,-,-,1,-</sub> |  | 2.1<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.2 | 0.9 | 9.3 |
| Dorian Finney-Smith | 38% | 11.8<br><sub>-,-,-,4,-</sub> | 3.0<br><sub>-,-,-,0,-</sub> |  | 1.9<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.2 | 0.5 | 5.7 |
| Rafael Castro | 2% | 8.5 | 3.6 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.5 | 6.0 |

</details>


### SAS @ NOP
Out: Bennedict Mathurin (NOP), Karlo Matkovic (NOP), Jaron Pierre Jr. (NOP), De'Aaron Fox (SAS), Tobias Harris (SAS), Keldon Johnson (SAS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle PR over 22.5 (23+) | SAS @ NOP | draftkings | 1.82 | 1.82 | 1.51 | 66.1% | 51.6% | 55.0% | +0.2% | +20.2% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 118.5–108.9 | SAS 75% | 1.34 / 3.95 | NOP +9.5 | 227.5 | NOP +10.5 covers 52%; o226.5 52% |
| Expected (weighted by chance each plays) | 118.3–109.0 | SAS 75% | 1.34 / 3.93 | NOP +9.5 | 227.5 | NOP +10.5 covers 53%; o226.5 51% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trendon Watford (NOP) | Questionable | 55% | 14.3 | 4.9 | 2.8 | 1.2 | 0.2 | 0.4 | 0.3 | 0.8 | 8.9 | small |

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle | 99% | 34.4<br><sub>36,40,36,28,36</sub> | 21.6<br><sub>15,17,23,21,15</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 5.7<br><sub>5,6,6,2,4</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 8.1<br><sub>5,6,14,8,10</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>3,1,3,0,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.2 | 0.5 | 3.4 | 35.3 |
| Victor Wembanyama | 99% | 33.9<br><sub>39,39,31,27,34</sub> | 33.7<br><sub>30,46,39,26,28</sub> | 30.5 · –<br><sub>o 52% · u 48%</sub> | 13.9<br><sub>14,15,12,16,13</sub> | 12.5<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>1,8,1,3,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.3<br><sub>2,2,2,2,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.3 | 4.1 | 2.7 | 51.2 |
| Devin Vassell | 99% | 33.4<br><sub>32,38,36,27,35</sub> | 13.8<br><sub>13,12,16,13,8</sub> | 11.5 · –<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>6,5,2,2,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 3.3<br><sub>3,1,0,3,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 2.1<br><sub>3,2,2,2,0</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.3 | 0.6 | 1.1 | 21.4 |
| Julian Champagnie | 99% | 31.3<br><sub>30,30,32,31,31</sub> | 11.0<br><sub>5,2,6,6,14</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>5,4,4,7,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>3,0,2,2,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.1<br><sub>1,0,1,2,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.7 | 0.9 | 18.8 |
| Dylan Harper | 99% | 31.3<br><sub>32,-,-,32,32</sub> | 19.7<br><sub>11,-,-,17,25</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>4,-,-,4,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 4.9<br><sub>7,-,-,7,4</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>0,-,-,1,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.3 | 2.2 | 29.7 |
| Carter Bryant | 99% | 23.4<br><sub>22,31,26,28,20</sub> | 6.7<br><sub>7,6,5,10,3</sub> | 5.5 · –<br><sub>o 54% · u 46%</sub> | 4.0<br><sub>3,6,3,2,0</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>0,2,3,0,2</sub> |  | 1.0<br><sub>1,1,1,2,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.6 | 0.6 | 0.8 | 12.3 |
| Harrison Barnes | 71% | 15.0<br><sub>14,19,13,14,-</sub> | 4.8<br><sub>0,4,4,0,-</sub> |  | 1.8<br><sub>2,2,2,0,-</sub> |  | 1.0<br><sub>0,1,1,0,-</sub> |  | 0.6<br><sub>0,0,1,0,-</sub> |  | 0.4 | 0.2 | 0.4 | 7.7 |
| Luke Kornet | 99% | 14.6<br><sub>-,11,-,-,12</sub> | 3.6<br><sub>-,0,-,-,4</sub> |  | 4.2<br><sub>-,0,-,-,4</sub> |  | 1.2<br><sub>-,1,-,-,0</sub> |  | 0.0<br><sub>-,0,-,-,0</sub> |  | 0.3 | 0.7 | 0.4 | 9.1 |
| Jordan McLaughlin | 88% | 14.3<br><sub>6,15,15,17,12</sub> | 3.6<br><sub>0,1,5,4,0</sub> |  | 2.1<br><sub>1,2,1,6,2</sub> |  | 2.1<br><sub>0,3,4,2,0</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 7.8 |
| Tarris Reed Jr. | 86% | 10.1<br><sub>9,3,18,20,2</sub> | 2.8<br><sub>0,0,8,6,0</sub> |  | 3.9<br><sub>2,1,4,8,0</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.5 | 0.6 | 7.0 |
| Ja'Kobi Gillespie | 76% | 9.1<br><sub>-,24,11,11,3</sub> | 2.9<br><sub>-,17,0,3,0</sub> |  | 0.9<br><sub>-,1,1,0,0</sub> |  | 0.9<br><sub>-,2,2,0,0</sub> |  | 0.4<br><sub>-,5,0,1,0</sub> |  | 0.4 | 0.1 | 0.3 | 4.7 |
| David Jones Garcia | 52% | 7.1<br><sub>-,-,-,2,-</sub> | 2.7<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 1.1<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.2 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 96% | 35.5<br><sub>39,35,34,36,36</sub> | 23.3<br><sub>31,23,24,28,20</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 6.4<br><sub>5,3,5,5,6</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>6,3,3,2,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 0.5<br><sub>1,0,2,0,0</sub> | 0.5<br><sub>o 33% · u 67%</sub> | 1.2 | 0.8 | 2.5 | 33.3 |
| Michael Porter Jr. | 98% | 35.2<br><sub>42,34,33,31,31</sub> | 18.3<br><sub>21,28,13,15,24</sub> | 17.5 · –<br><sub>o 48% · u 52%</sub> | 6.7<br><sub>13,7,2,5,6</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>2,1,1,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.7<br><sub>3,3,3,3,4</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.4 | 1.7 | 27.2 |
| Jeremiah Fears | 99% | 31.9<br><sub>24,23,30,29,34</sub> | 15.3<br><sub>4,12,14,12,8</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>2,5,1,5,7</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 5.3<br><sub>2,4,5,5,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.2<br><sub>0,2,2,1,0</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.2 | 0.5 | 2.4 | 25.3 |
| Jalen Green | 99% | 30.5<br><sub>31,26,30,29,34</sub> | 15.4<br><sub>12,4,21,18,23</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>4,3,6,2,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 3.3<br><sub>4,2,4,6,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>2,0,0,3,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.3 | 1.9 | 23.0 |
| Saddiq Bey | 99% | 27.8<br><sub>32,16,23,24,23</sub> | 12.6<br><sub>11,7,5,15,16</sub> |  | 4.4<br><sub>5,3,3,5,3</sub> |  | 2.2<br><sub>2,2,1,1,2</sub> |  | 1.7<br><sub>3,1,1,2,2</sub> |  | 0.8 | 0.2 | 0.8 | 19.2 |
| Herbert Jones | 99% | 23.8<br><sub>29,24,18,29,22</sub> | 6.4<br><sub>3,8,0,9,3</sub> | 4.5 · –<br><sub>o 57% · u 43%</sub> | 2.8<br><sub>3,3,1,3,0</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>1,1,1,0,0</sub> |  | 0.8<br><sub>1,1,0,1,1</sub> |  | 1.2 | 0.3 | 1.0 | 11.1 |
| Derik Queen | 99% | 21.6<br><sub>24,28,24,18,16</sub> | 10.6<br><sub>14,14,14,6,4</sub> | 10.5 · –<br><sub>o 45% · u 55%</sub> | 6.7<br><sub>5,10,7,5,5</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>1,5,3,1,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.8 | 1.8 | 19.6 |
| Yves Missi | 99% | 19.1<br><sub>20,19,17,20,19</sub> | 5.8<br><sub>7,8,6,4,9</sub> | 4.5 · –<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>5,10,8,1,4</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 1.2<br><sub>0,2,1,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.0 | 0.7 | 13.3 |
| Bryce McGowens | 78% | 14.0<br><sub>-,23,17,7,-</sub> | 5.0<br><sub>-,13,2,0,-</sub> |  | 1.6<br><sub>-,2,1,1,-</sub> |  | 1.0<br><sub>-,3,0,2,-</sub> |  | 0.5<br><sub>-,2,0,0,-</sub> |  | 0.5 | 0.2 | 0.4 | 7.6 |
| DeAndre Jordan | 38% | 12.5<br><sub>-,-,-,-,7</sub> | 3.2<br><sub>-,-,-,-,1</sub> |  | 4.4<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,1</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.4 | 0.6 | 8.4 |
| Terance Mann | 48% | 8.8<br><sub>-,-,-,-,6</sub> | 2.1<br><sub>-,-,-,-,0</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.0 |

</details>


### DET @ BOS
Out: Devin Carter (BOS), Cade Cunningham (DET), Taurean Prince (DET)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins AST under 4.5 | DET @ BOS | draftkings | 2.01 | 2.00 | 1.64 | 61.2% | 46.5% | 50.0% | +0.4% | +22.9% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 107.1–112.6 | DET 35% | 2.87 / 1.53 | BOS -5.5 | 219.5 | BOS -7.5 covers 45%; o213.5 63% |
| Expected (weighted by chance each plays) | 106.8–112.4 | DET 35% | 2.90 / 1.53 | BOS -5.5 | 219.5 | BOS -7.5 covers 45%; o213.5 62% |
| if Neemias Queta plays | 105.9–113.0 | DET 31% | 3.25 / 1.44 | BOS -7.5 | 218.5 | BOS -7.5 covers 49%; o213.5 61% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Duren (DET) | Questionable | 55% | 19.5 | 10.3 | 6.2 | 1.4 | 0.1 | 0.4 | 0.6 | 1.4 | 17.9 | small |
| Paul Reed (DET) | Questionable | 55% | 18.9 | 8.9 | 5.3 | 1.4 | 0.2 | 0.9 | 0.7 | 1.1 | 15.5 | small |
| Javonte Green (DET) | Questionable | 55% | 12.2 | 4.6 | 2.0 | 0.4 | 0.5 | 0.6 | 0.2 | 0.3 | 6.9 | small |
| Neemias Queta (BOS) | Questionable | 55% | 22.1 | 9.9 | 7.0 | 1.9 | 0.2 | 0.6 | 1.0 | 1.4 | 18.8 | full tables below |

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 33.8<br><sub>28,33,35,31,36</sub> | 16.1<br><sub>20,23,21,14,15</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>1,2,2,5,1</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>6,4,3,5,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>4,5,5,2,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.9 | 0.2 | 2.1 | 24.0 |
| Ausar Thompson | 99% | 31.4<br><sub>29,30,32,28,31</sub> | 11.9<br><sub>12,9,12,12,18</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 8.6<br><sub>11,8,9,11,13</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 4.8<br><sub>7,2,6,5,4</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.5 | 1.0 | 2.0 | 25.2 |
| Duncan Robinson | 99% | 30.8<br><sub>30,32,32,30,29</sub> | 14.0<br><sub>15,18,10,17,11</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>2,3,3,3,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>2,2,2,4,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.5<br><sub>3,3,1,3,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.2 | 1.1 | 18.8 |
| Isaiah Joe | 98% | 30.3<br><sub>31,32,35,-,31</sub> | 14.6<br><sub>12,5,15,-,13</sub> | 14.5 · –<br><sub>o 44% · u 56%</sub> | 3.0<br><sub>5,3,4,-,0</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>8,4,7,-,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>2,1,3,-,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.2 | 1.2 | 20.2 |
| Kevin Huerter | 99% | 28.6<br><sub>31,25,19,22,34</sub> | 11.6<br><sub>9,10,8,10,17</sub> |  | 3.5<br><sub>7,1,1,3,2</sub> |  | 2.9<br><sub>3,2,3,3,6</sub> |  | 1.5<br><sub>1,2,0,1,3</sub> |  | 0.9 | 0.5 | 1.5 | 18.0 |
| John Collins | 99% | 28.0<br><sub>24,33,18,30,30</sub> | 13.8<br><sub>18,19,8,15,13</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 6.2<br><sub>4,9,1,5,13</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>1,2,2,2,3</sub> |  | 1.5<br><sub>4,2,0,3,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.7 | 0.7 | 1.7 | 21.1 |
| Ronald Holland II | 99% | 18.1<br><sub>19,19,16,21,16</sub> | 7.5<br><sub>8,5,9,11,11</sub> |  | 3.6<br><sub>1,5,3,3,2</sub> |  | 1.4<br><sub>2,2,0,2,3</sub> |  | 0.6<br><sub>0,0,0,1,1</sub> |  | 0.7 | 0.3 | 1.0 | 12.5 |
| Tolu Smith | 86% | 16.7<br><sub>24,21,25,16,18</sub> | 5.5<br><sub>11,6,4,0,9</sub> |  | 5.3<br><sub>10,8,9,6,5</sub> |  | 0.9<br><sub>0,4,3,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 0.8 | 11.8 |
| Ebuka Okorie | 80% | 13.1<br><sub>20,15,15,19,12</sub> | 6.0<br><sub>5,13,10,4,8</sub> |  | 1.1<br><sub>1,1,0,0,1</sub> |  | 1.1<br><sub>2,1,0,2,2</sub> |  | 0.4<br><sub>0,0,0,0,1</sub> |  | 0.5 | 0.1 | 0.8 | 8.1 |
| Elijah Harkless | 52% | 11.0<br><sub>-,-,-,2,-</sub> | 3.8<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,0,-</sub> |  | 2.2<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 0.8 | 7.4 |
| Chaz Lanier | 72% | 11.0<br><sub>4,-,10,23,3</sub> | 3.6<br><sub>0,-,5,14,3</sub> |  | 0.8<br><sub>1,-,0,1,0</sub> |  | 0.5<br><sub>0,-,0,3,0</sub> |  | 0.5<br><sub>0,-,1,4,1</sub> |  | 0.2 | 0.1 | 0.2 | 5.0 |
| Isaac Jones | 21% | 6.4<br><sub>-,-,5,-,-</sub> | 2.2<br><sub>-,-,4,-,-</sub> |  | 1.7<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.4 | 0.3 | 4.2 |

</details>

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 37.0<br><sub>41,38,-,40,30</sub> | 27.6<br><sub>14,36,-,36,35</sub> | 26.5 · –<br><sub>o 50% · u 50%</sub> | 9.0<br><sub>18,6,-,7,6</sub> | 7.5<br><sub>o 57% · u 43%</sub> | 6.6<br><sub>7,11,-,6,11</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 3.0<br><sub>0,5,-,4,7</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.6 | 3.4 | 43.1 |
| Derrick White | 97% | 32.7<br><sub>36,36,31,-,27</sub> | 15.2<br><sub>19,22,23,-,11</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>4,0,4,-,6</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>2,4,9,-,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>4,3,3,-,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.9 | 1.4 | 23.6 |
| Paul George | 76% | 31.4<br><sub>37,-,25,-,22</sub> | 18.0<br><sub>22,-,10,-,23</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>6,-,3,-,1</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>5,-,6,-,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>4,-,2,-,5</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.6 | 0.4 | 2.3 | 26.2 |
| Payton Pritchard | 84% | 30.5<br><sub>27,-,-,-,31</sub> | 14.8<br><sub>7,-,-,-,16</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>1,-,-,-,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 4.1<br><sub>2,-,-,-,6</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>1,-,-,-,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.7 | 0.2 | 1.4 | 22.1 |
| Sam Hauser | 99% | 24.4<br><sub>13,30,22,34,24</sub> | 8.6<br><sub>2,16,14,13,14</sub> |  | 3.4<br><sub>3,3,1,4,3</sub> |  | 1.2<br><sub>0,3,4,1,1</sub> |  | 1.6<br><sub>0,4,4,3,3</sub> |  | 0.6 | 0.2 | 0.4 | 13.2 |
| Baylor Scheierman | 76% | 23.6<br><sub>28,30,26,30,-</sub> | 8.4<br><sub>14,12,25,14,-</sub> |  | 5.0<br><sub>10,5,14,7,-</sub> |  | 1.8<br><sub>2,3,5,2,-</sub> |  | 1.3<br><sub>4,4,5,2,-</sub> |  | 0.9 | 0.1 | 1.0 | 15.2 |
| Mitchell Robinson | 99% | 21.0<br><sub>26,28,-,20,18</sub> | 5.6<br><sub>6,7,-,9,4</sub> |  | 7.1<br><sub>6,7,-,5,7</sub> |  | 0.7<br><sub>0,0,-,2,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.8 | 1.1 | 0.8 | 13.4 |
| Hugo Gonzalez | 91% | 19.5<br><sub>-,17,28,11,29</sub> | 5.6<br><sub>-,3,6,0,15</sub> |  | 3.7<br><sub>-,6,8,2,3</sub> |  | 0.9<br><sub>-,0,2,0,2</sub> |  | 0.6<br><sub>-,0,0,0,2</sub> |  | 0.7 | 0.5 | 0.7 | 10.2 |
| Luka Garza | 67% | 16.1<br><sub>-,17,21,-,18</sub> | 7.1<br><sub>-,2,20,-,10</sub> |  | 3.3<br><sub>-,3,1,-,5</sub> |  | 1.3<br><sub>-,1,3,-,5</sub> |  | 0.7<br><sub>-,0,3,-,2</sub> |  | 0.4 | 0.5 | 0.7 | 11.7 |
| Jordan Walsh | 91% | 15.6<br><sub>9,13,18,25,17</sub> | 5.1<br><sub>3,5,11,12,8</sub> |  | 2.8<br><sub>0,3,5,4,1</sub> |  | 0.6<br><sub>1,1,0,0,1</sub> |  | 0.6<br><sub>1,1,3,2,2</sub> |  | 0.6 | 0.3 | 0.4 | 8.5 |
| Mike Conley | 58% | 13.6<br><sub>-,15,10,28,-</sub> | 4.3<br><sub>-,6,0,12,-</sub> |  | 1.5<br><sub>-,1,1,4,-</sub> |  | 2.4<br><sub>-,5,5,8,-</sub> |  | 0.6<br><sub>-,2,0,0,-</sub> |  | 0.7 | 0.1 | 0.6 | 8.2 |
| Ron Harper Jr. | 76% | 11.3<br><sub>-,13,20,17,12</sub> | 3.7<br><sub>-,6,6,5,6</sub> |  | 1.3<br><sub>-,1,2,1,1</sub> |  | 0.6<br><sub>-,0,1,2,0</sub> |  | 0.5<br><sub>-,2,2,1,2</sub> |  | 0.5 | 0.2 | 0.3 | 5.5 |
| Chris Cenac Jr. | 26% | 7.8<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.1 |
| Amari Williams | 21% | 5.5<br><sub>-,3,-,-,-</sub> | 1.4<br><sub>-,0,-,-,-</sub> |  | 1.5<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 3.2 |

</details>

<details><summary>if Neemias Queta plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 99% | 36.0<br><sub>41,38,-,40,30</sub> | 26.7<br><sub>14,36,-,36,35</sub> | 26.5 · –<br><sub>o 50% · u 50%</sub> | 8.7<br><sub>18,6,-,7,6</sub> | 7.5<br><sub>o 57% · u 43%</sub> | 6.3<br><sub>7,11,-,6,11</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>0,5,-,4,7</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.6 | 3.2 | 41.7 |
| Derrick White (BOS) | 97% | 31.5<br><sub>36,36,31,-,27</sub> | 14.5<br><sub>19,22,23,-,11</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>4,0,4,-,6</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>2,4,9,-,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>4,3,3,-,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.8 | 1.4 | 22.6 |
| Paul George (BOS) | 76% | 29.7<br><sub>37,-,25,-,22</sub> | 16.9<br><sub>22,-,10,-,23</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>6,-,3,-,1</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>5,-,6,-,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>4,-,2,-,5</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.6 | 0.4 | 2.2 | 24.8 |
| Payton Pritchard (BOS) | 84% | 28.7<br><sub>27,-,-,-,31</sub> | 13.8<br><sub>7,-,-,-,16</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>1,-,-,-,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 4.1<br><sub>2,-,-,-,6</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>1,-,-,-,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.7 | 0.1 | 1.3 | 20.9 |
| Sam Hauser (BOS) | 99% | 22.1<br><sub>13,30,22,34,24</sub> | 7.8<br><sub>2,16,14,13,14</sub> |  | 3.1<br><sub>3,3,1,4,3</sub> |  | 1.1<br><sub>0,3,4,1,1</sub> |  | 1.5<br><sub>0,4,4,3,3</sub> |  | 0.5 | 0.2 | 0.4 | 12.1 |
| Neemias Queta (BOS) | 100% | 22.1<br><sub>22,-,27,28,12</sub> | 9.9<br><sub>7,-,17,18,2</sub> | 9.5 · – | 7.0<br><sub>5,-,7,11,5</sub> | 7.5 | 1.9<br><sub>3,-,4,6,3</sub> |  | 0.2<br><sub>1,-,1,0,0</sub> |  | 0.6 | 1.0 | 1.4 | 18.8 |
| Baylor Scheierman (BOS) | 76% | 21.5<br><sub>28,30,26,30,-</sub> | 7.7<br><sub>14,12,25,14,-</sub> |  | 4.6<br><sub>10,5,14,7,-</sub> |  | 1.7<br><sub>2,3,5,2,-</sub> |  | 1.2<br><sub>4,4,5,2,-</sub> |  | 0.8 | 0.1 | 1.0 | 13.9 |
| Mitchell Robinson (BOS) | 99% | 18.5<br><sub>26,28,-,20,18</sub> | 4.9<br><sub>6,7,-,9,4</sub> |  | 6.2<br><sub>6,7,-,5,7</sub> |  | 0.6<br><sub>0,0,-,2,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.7 | 1.0 | 0.8 | 11.8 |
| Hugo Gonzalez (BOS) | 91% | 17.1<br><sub>-,17,28,11,29</sub> | 4.9<br><sub>-,3,6,0,15</sub> |  | 3.4<br><sub>-,6,8,2,3</sub> |  | 0.8<br><sub>-,0,2,0,2</sub> |  | 0.5<br><sub>-,0,0,0,2</sub> |  | 0.6 | 0.4 | 0.7 | 9.1 |
| Jordan Walsh (BOS) | 91% | 14.1<br><sub>9,13,18,25,17</sub> | 4.8<br><sub>3,5,11,12,8</sub> |  | 2.6<br><sub>0,3,5,4,1</sub> |  | 0.5<br><sub>1,1,0,0,1</sub> |  | 0.6<br><sub>1,1,3,2,2</sub> |  | 0.5 | 0.3 | 0.4 | 7.9 |
| Luka Garza (BOS) | 67% | 13.6<br><sub>-,17,21,-,18</sub> | 6.2<br><sub>-,2,20,-,10</sub> |  | 2.8<br><sub>-,3,1,-,5</sub> |  | 1.1<br><sub>-,1,3,-,5</sub> |  | 0.6<br><sub>-,0,3,-,2</sub> |  | 0.4 | 0.4 | 0.6 | 10.1 |
| Ron Harper Jr. (BOS) | 76% | 9.9<br><sub>-,13,20,17,12</sub> | 3.5<br><sub>-,6,6,5,6</sub> |  | 1.2<br><sub>-,1,2,1,1</sub> |  | 0.5<br><sub>-,0,1,2,0</sub> |  | 0.4<br><sub>-,2,2,1,2</sub> |  | 0.4 | 0.2 | 0.3 | 5.2 |
| Mike Conley (BOS) | 58% | 9.8<br><sub>-,15,10,28,-</sub> | 3.2<br><sub>-,6,0,12,-</sub> |  | 1.1<br><sub>-,1,1,4,-</sub> |  | 1.8<br><sub>-,5,5,8,-</sub> |  | 0.3<br><sub>-,2,0,0,-</sub> |  | 0.5 | 0.1 | 0.4 | 6.2 |
| Chris Cenac Jr. (BOS) | 26% | 6.5<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 4.5 |
| Amari Williams (BOS) | 21% | 5.3<br><sub>-,3,-,-,-</sub> | 1.3<br><sub>-,0,-,-,-</sub> |  | 1.5<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 3.1 |
| Daniss Jenkins (DET) | 99% | 33.7<br><sub>28,33,35,31,36</sub> | 15.9<br><sub>20,23,21,14,15</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>1,2,2,5,1</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 4.3<br><sub>6,4,3,5,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>4,5,5,2,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.2 | 2.1 | 23.9 |
| Ausar Thompson (DET) | 99% | 31.4<br><sub>29,30,32,28,31</sub> | 11.8<br><sub>12,9,12,12,18</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 8.6<br><sub>11,8,9,11,13</sub> | 8.5<br><sub>o 44% · u 56%</sub> | 4.8<br><sub>7,2,6,5,4</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.5 | 1.1 | 2.0 | 25.2 |
| Duncan Robinson (DET) | 99% | 30.8<br><sub>30,32,32,30,29</sub> | 13.9<br><sub>15,18,10,17,11</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>2,3,3,3,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>2,2,2,4,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.5<br><sub>3,3,1,3,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.2 | 1.2 | 18.7 |
| Isaiah Joe (DET) | 98% | 30.1<br><sub>31,32,35,-,31</sub> | 14.5<br><sub>12,5,15,-,13</sub> | 14.5 · –<br><sub>o 44% · u 56%</sub> | 3.0<br><sub>5,3,4,-,0</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>8,4,7,-,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>2,1,3,-,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.2 | 1.2 | 20.1 |
| Kevin Huerter (DET) | 99% | 28.6<br><sub>31,25,19,22,34</sub> | 11.6<br><sub>9,10,8,10,17</sub> |  | 3.5<br><sub>7,1,1,3,2</sub> |  | 2.9<br><sub>3,2,3,3,6</sub> |  | 1.5<br><sub>1,2,0,1,3</sub> |  | 0.9 | 0.5 | 1.5 | 18.0 |
| John Collins (DET) | 99% | 28.0<br><sub>24,33,18,30,30</sub> | 13.8<br><sub>18,19,8,15,13</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 6.2<br><sub>4,9,1,5,13</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>1,2,2,2,3</sub> |  | 1.5<br><sub>4,2,0,3,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.7 | 0.7 | 1.7 | 21.2 |
| Ronald Holland II (DET) | 99% | 18.1<br><sub>19,19,16,21,16</sub> | 7.5<br><sub>8,5,9,11,11</sub> |  | 3.6<br><sub>1,5,3,3,2</sub> |  | 1.4<br><sub>2,2,0,2,3</sub> |  | 0.6<br><sub>0,0,0,1,1</sub> |  | 0.7 | 0.3 | 1.0 | 12.4 |
| Tolu Smith (DET) | 86% | 16.6<br><sub>24,21,25,16,18</sub> | 5.5<br><sub>11,6,4,0,9</sub> |  | 5.3<br><sub>10,8,9,6,5</sub> |  | 0.9<br><sub>0,4,3,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 0.8 | 11.7 |
| Ebuka Okorie (DET) | 80% | 13.1<br><sub>20,15,15,19,12</sub> | 6.0<br><sub>5,13,10,4,8</sub> |  | 1.1<br><sub>1,1,0,0,1</sub> |  | 1.1<br><sub>2,1,0,2,2</sub> |  | 0.4<br><sub>0,0,0,0,1</sub> |  | 0.5 | 0.1 | 0.8 | 8.1 |
| Elijah Harkless (DET) | 52% | 11.0<br><sub>-,-,-,2,-</sub> | 3.8<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,0,-</sub> |  | 2.2<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.1 | 0.8 | 7.3 |
| Chaz Lanier (DET) | 72% | 10.9<br><sub>4,-,10,23,3</sub> | 3.6<br><sub>0,-,5,14,3</sub> |  | 0.8<br><sub>1,-,0,1,0</sub> |  | 0.5<br><sub>0,-,0,3,0</sub> |  | 0.5<br><sub>0,-,1,4,1</sub> |  | 0.2 | 0.1 | 0.2 | 5.0 |
| Isaac Jones (DET) | 21% | 6.5<br><sub>-,-,5,-,-</sub> | 2.3<br><sub>-,-,4,-,-</sub> |  | 1.7<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.4 | 0.3 | 4.2 |

</details>


### GSW @ MIL
Out: Jaime Jaquez Jr. (MIL), Kam Jones (MIL), Myles Turner (MIL), Jimmy Butler III (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ryan Rollins STL over 1.5 (2+) | GSW @ MIL | draftkings | 2.50 | 2.33 | 2.48 | 40.4% | 43.7% | 42.9% | +7.3% | +0.9% | 1.2% |
| Kyle Kuzma AST over 2.5 (3+) | GSW @ MIL | draftkings | 2.15 | 2.11 | 1.70 | 58.7% | 43.8% | 47.3% | +1.7% | +26.3% | 0.4% |
| Kel'el Ware AST over 1.5 (2+) | GSW @ MIL | draftkings | 2.25 | 2.24 | 1.83 | 54.7% | 41.6% | 44.7% | +0.6% | +23.0% | 0.1% |
| Kyle Kuzma PTS over 12.5 (13+) | GSW @ MIL | draftkings | 1.85 | 1.85 | 1.54 | 64.8% | 50.9% | 54.2% | +0.1% | +19.8% | 0.0% |
| Kyle Kuzma RA over 7.5 (8+) | GSW @ MIL | draftkings | 2.13 | 2.13 | 1.76 | 56.7% | 44.0% | 47.0% | +0.1% | +20.9% | 0.0% |
| Kyle Kuzma PR over 17.5 (18+) | GSW @ MIL | draftkings | 1.86 | 1.86 | 1.55 | 64.5% | 50.4% | 53.7% | +0.0% | +20.2% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 116.7–113.1 | GSW 60% | 1.67 / 2.50 | MIL +3.5 | 229.5 | MIL +5.5 covers 55%; o232.5 43% |
| Expected (weighted by chance each plays) | 119.1–113.5 | GSW 65% | 1.54 / 2.86 | MIL +5.5 | 231.5 | MIL +5.5 covers 51%; o232.5 49% |
| if Gui Santos plays | 117.1–112.6 | GSW 63% | 1.60 / 2.68 | MIL +4.5 | 229.5 | MIL +5.5 covers 53%; o232.5 43% |
| if Stephen Curry plays | 119.1–112.8 | GSW 67% | 1.49 / 3.06 | MIL +6.5 | 231.5 | MIL +5.5 covers 47%; o232.5 48% |
| if Draymond Green plays | 117.3–113.1 | GSW 62% | 1.62 / 2.61 | MIL +4.5 | 230.5 | MIL +5.5 covers 53%; o232.5 45% |
| if De'Anthony Melton plays | 117.7–113.1 | GSW 63% | 1.59 / 2.69 | MIL +4.5 | 230.5 | MIL +5.5 covers 52%; o232.5 46% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Gui Santos (GSW) | Questionable | 55% | 27.3 | 13.0 | 4.9 | 3.4 | 1.4 | 1.0 | 0.4 | 1.7 | 21.3 | full tables below |
| Stephen Curry (GSW) | Questionable | 55% | 32.9 | 30.7 | 4.0 | 5.7 | 5.2 | 1.0 | 0.5 | 2.7 | 40.4 | full tables below |
| Draymond Green (GSW) | Questionable | 55% | 28.2 | 7.1 | 5.6 | 6.3 | 0.9 | 1.1 | 0.7 | 2.6 | 19.0 | full tables below |
| De'Anthony Melton (GSW) | Questionable | 55% | 25.9 | 12.7 | 3.9 | 3.7 | 2.2 | 1.7 | 0.5 | 2.1 | 20.3 | full tables below |

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 99% | 35.1<br><sub>33,37,30,31,37</sub> | 21.0<br><sub>23,24,4,26,14</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 5.9<br><sub>7,6,6,4,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 5.6<br><sub>7,6,5,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>3,4,1,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.3 | 2.5 | 32.4 |
| Yaxel Lendeborg | 99% | 34.2<br><sub>33,36,33,29,29</sub> | 21.7<br><sub>25,27,12,15,6</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 7.7<br><sub>9,7,8,5,2</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>8,9,3,4,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>0,3,2,1,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.8 | 3.5 | 35.5 |
| Georges Niang | 99% | 26.7<br><sub>24,18,16,14,14</sub> | 11.5<br><sub>9,6,7,2,2</sub> |  | 3.8<br><sub>3,2,1,3,1</sub> |  | 2.2<br><sub>4,0,2,0,3</sub> |  | 1.9<br><sub>1,2,1,0,0</sub> |  | 0.6 | 0.2 | 1.4 | 17.5 |
| Gary Payton II | 98% | 25.8<br><sub>14,10,14,17,24</sub> | 11.4<br><sub>0,0,4,4,18</sub> |  | 4.5<br><sub>3,4,1,4,3</sub> |  | 2.6<br><sub>1,2,3,1,3</sub> |  | 0.9<br><sub>0,0,0,0,2</sub> |  | 1.3 | 0.5 | 1.2 | 18.6 |
| Will Richard | 72% | 25.4<br><sub>18,-,-,21,13</sub> | 8.2<br><sub>2,-,-,6,12</sub> |  | 3.2<br><sub>4,-,-,3,1</sub> |  | 1.9<br><sub>0,-,-,0,1</sub> |  | 1.1<br><sub>0,-,-,0,4</sub> |  | 1.3 | 0.3 | 0.9 | 13.4 |
| Brandon Williams | 98% | 24.9<br><sub>18,13,15,17,18</sub> | 17.4<br><sub>12,2,22,11,12</sub> |  | 3.1<br><sub>3,0,1,3,0</sub> |  | 4.1<br><sub>2,0,0,1,2</sub> |  | 1.1<br><sub>1,0,3,1,0</sub> |  | 0.9 | 0.5 | 1.9 | 24.6 |
| Charles Bassey | 99% | 24.3<br><sub>21,24,15,19,24</sub> | 12.3<br><sub>14,12,5,4,8</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 8.9<br><sub>9,7,2,6,4</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>0,3,1,2,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.1 | 1.6 | 23.0 |
| Al Horford | 99% | 23.1<br><sub>22,21,5,15,22</sub> | 8.2<br><sub>12,5,0,5,9</sub> |  | 5.3<br><sub>4,4,0,0,6</sub> |  | 3.1<br><sub>4,2,0,1,4</sub> |  | 1.2<br><sub>4,1,0,1,3</sub> |  | 0.6 | 1.0 | 0.8 | 16.6 |
| LJ Cryer | 52% | 18.9<br><sub>3,-,-,15,-</sub> | 9.1<br><sub>6,-,-,10,-</sub> |  | 1.6<br><sub>0,-,-,4,-</sub> |  | 1.9<br><sub>0,-,-,0,-</sub> |  | 1.7<br><sub>2,-,-,2,-</sub> |  | 0.5 | 0.1 | 0.8 | 12.6 |
| Graham Ike | 67% | 17.0<br><sub>-,2,-,6,-</sub> | 7.0<br><sub>-,0,-,1,-</sub> |  | 3.7<br><sub>-,0,-,1,-</sub> |  | 2.1<br><sub>-,0,-,2,-</sub> |  | 0.6<br><sub>-,0,-,0,-</sub> |  | 0.6 | 0.7 | 0.9 | 12.8 |
| Malevy Leons | 48% | 15.3<br><sub>3,-,-,7,-</sub> | 4.8<br><sub>0,-,-,6,-</sub> |  | 3.0<br><sub>2,-,-,0,-</sub> |  | 1.1<br><sub>2,-,-,1,-</sub> |  | 0.3<br><sub>0,-,-,1,-</sub> |  | 0.7 | 0.5 | 0.7 | 8.9 |

</details>

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Herro | 76% | 33.0<br><sub>38,32,27,28,-</sub> | 19.6<br><sub>25,17,8,15,-</sub> | 22.5 · –<br><sub>o 44% · u 56%</sub> | 4.2<br><sub>5,1,2,2,-</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.0<br><sub>7,4,5,1,-</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>5,3,2,3,-</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.3 | 2.9 | 28.9 |
| Kyle Kuzma | 99% | 30.8<br><sub>26,-,-,-,34</sub> | 15.9<br><sub>10,-,-,-,17</sub> | 12.5 · –<br><sub>o 54% · u 46%</sub> | 5.2<br><sub>2,-,-,-,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>2,-,-,-,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>1,-,-,-,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.5 | 2.0 | 24.3 |
| Kel'el Ware | 99% | 30.7<br><sub>28,27,32,28,36</sub> | 14.1<br><sub>9,13,12,7,27</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 9.9<br><sub>10,9,8,9,8</sub> | 9.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>1,0,3,3,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>3,1,2,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 1.2 | 1.7 | 26.0 |
| Brayden Burries | 99% | 30.6<br><sub>26,25,25,27,38</sub> | 14.8<br><sub>13,14,21,18,16</sub> |  | 6.6<br><sub>8,1,6,3,8</sub> |  | 4.2<br><sub>2,4,4,6,4</sub> |  | 1.5<br><sub>1,2,3,1,1</sub> |  | 1.3 | 0.2 | 1.8 | 25.7 |
| Ryan Rollins | 99% | 30.1<br><sub>17,20,32,23,33</sub> | 15.4<br><sub>4,5,24,16,19</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>1,2,3,3,5</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 5.3<br><sub>2,2,4,4,7</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>0,1,1,1,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.4 | 0.4 | 2.9 | 25.1 |
| Pete Nance | 98% | 23.4<br><sub>22,29,26,30,16</sub> | 6.8<br><sub>10,12,3,7,2</sub> |  | 3.6<br><sub>3,3,1,5,2</sub> |  | 1.8<br><sub>1,3,2,0,1</sub> |  | 1.1<br><sub>2,4,1,2,0</sub> |  | 0.6 | 0.3 | 0.8 | 12.3 |
| Ousmane Dieng | 91% | 20.9<br><sub>11,17,16,27,18</sub> | 7.7<br><sub>4,2,4,12,2</sub> |  | 3.3<br><sub>1,1,2,5,1</sub> |  | 3.4<br><sub>1,5,4,4,2</sub> |  | 1.0<br><sub>1,0,0,2,0</sub> |  | 0.6 | 0.3 | 1.4 | 14.4 |
| AJ Green | 96% | 19.7<br><sub>15,15,22,16,21</sub> | 7.4<br><sub>5,6,10,8,6</sub> |  | 1.9<br><sub>1,1,2,5,1</sub> |  | 1.5<br><sub>1,2,1,1,3</sub> |  | 1.5<br><sub>1,2,2,2,2</sub> |  | 0.4 | 0.1 | 0.7 | 10.9 |
| Nate Ament | 54% | 19.6<br><sub>25,23,32,-,-</sub> | 7.1<br><sub>19,4,19,-,-</sub> |  | 3.3<br><sub>5,4,4,-,-</sub> |  | 0.9<br><sub>2,0,0,-,-</sub> |  | 0.7<br><sub>1,0,3,-,-</sub> |  | 0.6 | 0.2 | 1.1 | 11.3 |
| Gary Trent Jr. | 52% | 18.5<br><sub>-,-,-,12,25</sub> | 7.9<br><sub>-,-,-,12,16</sub> |  | 1.3<br><sub>-,-,-,0,1</sub> |  | 1.0<br><sub>-,-,-,2,2</sub> |  | 1.4<br><sub>-,-,-,3,3</sub> |  | 0.7 | 0.1 | 0.7 | 10.2 |
| Kasparas Jakucionis | 80% | 16.9<br><sub>-,-,-,-,19</sub> | 7.3<br><sub>-,-,-,-,8</sub> |  | 2.4<br><sub>-,-,-,-,3</sub> |  | 3.0<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.1 | 1.3 | 12.8 |
| Caris LeVert | 39% | 15.0<br><sub>-,5,25,21,-</sub> | 4.6<br><sub>-,0,3,5,-</sub> |  | 1.9<br><sub>-,0,3,3,-</sub> |  | 1.5<br><sub>-,1,2,1,-</sub> |  | 0.4<br><sub>-,0,1,0,-</sub> |  | 0.7 | 0.4 | 0.7 | 8.0 |
| Jericho Sims | 52% | 13.9<br><sub>-,12,3,21,-</sub> | 3.0<br><sub>-,2,0,4,-</sub> |  | 3.7<br><sub>-,6,0,7,-</sub> |  | 1.1<br><sub>-,1,0,3,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.2 | 0.8 | 7.8 |
| Cormac Ryan | 58% | 11.5<br><sub>-,5,-,7,-</sub> | 5.4<br><sub>-,6,-,7,-</sub> |  | 1.4<br><sub>-,2,-,0,-</sub> |  | 0.9<br><sub>-,1,-,0,-</sub> |  | 0.7<br><sub>-,2,-,2,-</sub> |  | 0.5 | 0.1 | 0.8 | 7.7 |

</details>

<details><summary>if De'Anthony Melton plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 35.4<br><sub>33,37,30,31,37</sub> | 20.3<br><sub>23,24,4,26,14</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 5.5<br><sub>7,6,6,4,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 5.0<br><sub>7,6,5,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>3,4,1,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.3 | 0.3 | 2.2 | 30.9 |
| Yaxel Lendeborg (GSW) | 99% | 33.7<br><sub>33,36,33,29,29</sub> | 20.9<br><sub>25,27,12,15,6</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>9,7,8,5,2</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>8,9,3,4,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>0,3,2,1,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.8 | 3.3 | 33.9 |
| De'Anthony Melton (GSW) | 100% | 25.9<br><sub>-,24,25,-,-</sub> | 12.7<br><sub>-,10,19,-,-</sub> |  | 3.9<br><sub>-,3,2,-,-</sub> |  | 3.7<br><sub>-,3,2,-,-</sub> |  | 2.2<br><sub>-,2,5,-,-</sub> |  | 1.7 | 0.5 | 2.1 | 20.3 |
| Gary Payton II (GSW) | 98% | 22.7<br><sub>14,10,14,17,24</sub> | 9.3<br><sub>0,0,4,4,18</sub> |  | 3.9<br><sub>3,4,1,4,3</sub> |  | 2.1<br><sub>1,2,3,1,3</sub> |  | 0.8<br><sub>0,0,0,0,2</sub> |  | 1.2 | 0.4 | 1.0 | 15.4 |
| Charles Bassey (GSW) | 99% | 22.5<br><sub>21,24,15,19,24</sub> | 10.8<br><sub>14,12,5,4,8</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 8.2<br><sub>9,7,2,6,4</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>0,3,1,2,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.1 | 1.3 | 20.5 |
| Georges Niang (GSW) | 99% | 22.3<br><sub>24,18,16,14,14</sub> | 9.2<br><sub>9,6,7,2,2</sub> |  | 3.1<br><sub>3,2,1,3,1</sub> |  | 1.6<br><sub>4,0,2,0,3</sub> |  | 1.5<br><sub>1,2,1,0,0</sub> |  | 0.5 | 0.2 | 1.0 | 14.0 |
| Brandon Williams (GSW) | 98% | 21.7<br><sub>18,13,15,17,18</sub> | 15.0<br><sub>12,2,22,11,12</sub> |  | 2.6<br><sub>3,0,1,3,0</sub> |  | 3.4<br><sub>2,0,0,1,2</sub> |  | 0.9<br><sub>1,0,3,1,0</sub> |  | 0.8 | 0.4 | 1.6 | 21.1 |
| Will Richard (GSW) | 72% | 21.2<br><sub>18,-,-,21,13</sub> | 6.6<br><sub>2,-,-,6,12</sub> |  | 2.7<br><sub>4,-,-,3,1</sub> |  | 1.5<br><sub>0,-,-,0,1</sub> |  | 0.9<br><sub>0,-,-,0,4</sub> |  | 1.1 | 0.2 | 0.7 | 10.8 |
| Al Horford (GSW) | 99% | 19.6<br><sub>22,21,5,15,22</sub> | 6.5<br><sub>12,5,0,5,9</sub> |  | 4.5<br><sub>4,4,0,0,6</sub> |  | 2.3<br><sub>4,2,0,1,4</sub> |  | 0.9<br><sub>4,1,0,1,3</sub> |  | 0.5 | 0.8 | 0.5 | 13.4 |
| LJ Cryer (GSW) | 52% | 15.1<br><sub>3,-,-,15,-</sub> | 7.3<br><sub>6,-,-,10,-</sub> |  | 1.3<br><sub>0,-,-,4,-</sub> |  | 1.5<br><sub>0,-,-,0,-</sub> |  | 1.2<br><sub>2,-,-,2,-</sub> |  | 0.5 | 0.1 | 0.6 | 10.1 |
| Graham Ike (GSW) | 67% | 13.5<br><sub>-,2,-,6,-</sub> | 5.5<br><sub>-,0,-,1,-</sub> |  | 3.1<br><sub>-,0,-,1,-</sub> |  | 1.6<br><sub>-,0,-,2,-</sub> |  | 0.4<br><sub>-,0,-,0,-</sub> |  | 0.5 | 0.6 | 0.7 | 10.1 |
| Malevy Leons (GSW) | 48% | 12.4<br><sub>3,-,-,7,-</sub> | 3.8<br><sub>0,-,-,6,-</sub> |  | 2.4<br><sub>2,-,-,0,-</sub> |  | 0.9<br><sub>2,-,-,1,-</sub> |  | 0.2<br><sub>0,-,-,1,-</sub> |  | 0.6 | 0.4 | 0.6 | 7.1 |
| Tyler Herro (MIL) | 76% | 33.0<br><sub>38,32,27,28,-</sub> | 19.6<br><sub>25,17,8,15,-</sub> | 22.5 · –<br><sub>o 44% · u 56%</sub> | 4.2<br><sub>5,1,2,2,-</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.0<br><sub>7,4,5,1,-</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>5,3,2,3,-</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.2 | 2.9 | 28.8 |
| Kyle Kuzma (MIL) | 99% | 30.7<br><sub>26,-,-,-,34</sub> | 15.8<br><sub>10,-,-,-,17</sub> | 12.5 · –<br><sub>o 54% · u 46%</sub> | 5.2<br><sub>2,-,-,-,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>2,-,-,-,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>1,-,-,-,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.5 | 2.0 | 24.2 |
| Kel'el Ware (MIL) | 99% | 30.7<br><sub>28,27,32,28,36</sub> | 14.1<br><sub>9,13,12,7,27</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 9.9<br><sub>10,9,8,9,8</sub> | 9.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>1,0,3,3,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>3,1,2,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 1.2 | 1.7 | 25.9 |
| Brayden Burries (MIL) | 99% | 30.6<br><sub>26,25,25,27,38</sub> | 14.9<br><sub>13,14,21,18,16</sub> |  | 6.6<br><sub>8,1,6,3,8</sub> |  | 4.2<br><sub>2,4,4,6,4</sub> |  | 1.5<br><sub>1,2,3,1,1</sub> |  | 1.3 | 0.2 | 1.8 | 25.7 |
| Ryan Rollins (MIL) | 99% | 30.2<br><sub>17,20,32,23,33</sub> | 15.3<br><sub>4,5,24,16,19</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>1,2,3,3,5</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 5.3<br><sub>2,2,4,4,7</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>0,1,1,1,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.4 | 0.4 | 2.9 | 25.0 |
| Pete Nance (MIL) | 98% | 23.4<br><sub>22,29,26,30,16</sub> | 6.8<br><sub>10,12,3,7,2</sub> |  | 3.6<br><sub>3,3,1,5,2</sub> |  | 1.8<br><sub>1,3,2,0,1</sub> |  | 1.1<br><sub>2,4,1,2,0</sub> |  | 0.6 | 0.4 | 0.8 | 12.3 |
| Ousmane Dieng (MIL) | 91% | 20.9<br><sub>11,17,16,27,18</sub> | 7.6<br><sub>4,2,4,12,2</sub> |  | 3.3<br><sub>1,1,2,5,1</sub> |  | 3.4<br><sub>1,5,4,4,2</sub> |  | 1.0<br><sub>1,0,0,2,0</sub> |  | 0.6 | 0.3 | 1.3 | 14.3 |
| Nate Ament (MIL) | 54% | 19.7<br><sub>25,23,32,-,-</sub> | 7.1<br><sub>19,4,19,-,-</sub> |  | 3.3<br><sub>5,4,4,-,-</sub> |  | 0.9<br><sub>2,0,0,-,-</sub> |  | 0.7<br><sub>1,0,3,-,-</sub> |  | 0.6 | 0.3 | 1.1 | 11.3 |
| AJ Green (MIL) | 96% | 19.7<br><sub>15,15,22,16,21</sub> | 7.4<br><sub>5,6,10,8,6</sub> |  | 2.0<br><sub>1,1,2,5,1</sub> |  | 1.5<br><sub>1,2,1,1,3</sub> |  | 1.5<br><sub>1,2,2,2,2</sub> |  | 0.4 | 0.1 | 0.7 | 10.9 |
| Gary Trent Jr. (MIL) | 52% | 18.4<br><sub>-,-,-,12,25</sub> | 7.9<br><sub>-,-,-,12,16</sub> |  | 1.3<br><sub>-,-,-,0,1</sub> |  | 1.0<br><sub>-,-,-,2,2</sub> |  | 1.4<br><sub>-,-,-,3,3</sub> |  | 0.7 | 0.1 | 0.7 | 10.2 |
| Kasparas Jakucionis (MIL) | 80% | 16.8<br><sub>-,-,-,-,19</sub> | 7.3<br><sub>-,-,-,-,8</sub> |  | 2.4<br><sub>-,-,-,-,3</sub> |  | 3.0<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.1 | 1.3 | 12.7 |
| Caris LeVert (MIL) | 39% | 14.9<br><sub>-,5,25,21,-</sub> | 4.5<br><sub>-,0,3,5,-</sub> |  | 1.8<br><sub>-,0,3,3,-</sub> |  | 1.5<br><sub>-,1,2,1,-</sub> |  | 0.4<br><sub>-,0,1,0,-</sub> |  | 0.7 | 0.4 | 0.7 | 7.8 |
| Jericho Sims (MIL) | 52% | 14.0<br><sub>-,12,3,21,-</sub> | 3.0<br><sub>-,2,0,4,-</sub> |  | 3.7<br><sub>-,6,0,7,-</sub> |  | 1.1<br><sub>-,1,0,3,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.2 | 0.8 | 7.8 |
| Cormac Ryan (MIL) | 58% | 11.6<br><sub>-,5,-,7,-</sub> | 5.4<br><sub>-,6,-,7,-</sub> |  | 1.5<br><sub>-,2,-,0,-</sub> |  | 0.9<br><sub>-,1,-,0,-</sub> |  | 0.7<br><sub>-,2,-,2,-</sub> |  | 0.5 | 0.1 | 0.8 | 7.8 |

</details>

<details><summary>if Gui Santos plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 35.1<br><sub>33,37,30,31,37</sub> | 20.3<br><sub>23,24,4,26,14</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>7,6,6,4,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 5.3<br><sub>7,6,5,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>3,4,1,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.3 | 0.3 | 2.2 | 31.3 |
| Yaxel Lendeborg (GSW) | 99% | 33.6<br><sub>33,36,33,29,29</sub> | 20.5<br><sub>25,27,12,15,6</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>9,7,8,5,2</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>8,9,3,4,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>0,3,2,1,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.8 | 3.3 | 33.5 |
| Gui Santos (GSW) | 100% | 27.3<br><sub>24,25,22,25,27</sub> | 13.0<br><sub>16,6,6,16,12</sub> |  | 4.9<br><sub>1,1,2,2,4</sub> |  | 3.4<br><sub>6,4,3,2,2</sub> |  | 1.4<br><sub>4,0,0,2,0</sub> |  | 1.0 | 0.4 | 1.7 | 21.3 |
| Gary Payton II (GSW) | 98% | 23.7<br><sub>14,10,14,17,24</sub> | 9.7<br><sub>0,0,4,4,18</sub> |  | 4.0<br><sub>3,4,1,4,3</sub> |  | 2.2<br><sub>1,2,3,1,3</sub> |  | 0.8<br><sub>0,0,0,0,2</sub> |  | 1.3 | 0.4 | 1.0 | 16.0 |
| Charles Bassey (GSW) | 99% | 22.9<br><sub>21,24,15,19,24</sub> | 11.1<br><sub>14,12,5,4,8</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 8.3<br><sub>9,7,2,6,4</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>0,3,1,2,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.1 | 1.4 | 20.9 |
| Will Richard (GSW) | 72% | 22.3<br><sub>18,-,-,21,13</sub> | 7.0<br><sub>2,-,-,6,12</sub> |  | 2.8<br><sub>4,-,-,3,1</sub> |  | 1.7<br><sub>0,-,-,0,1</sub> |  | 0.9<br><sub>0,-,-,0,4</sub> |  | 1.1 | 0.2 | 0.7 | 11.4 |
| Brandon Williams (GSW) | 98% | 22.2<br><sub>18,13,15,17,18</sub> | 15.3<br><sub>12,2,22,11,12</sub> |  | 2.8<br><sub>3,0,1,3,0</sub> |  | 3.6<br><sub>2,0,0,1,2</sub> |  | 0.9<br><sub>1,0,3,1,0</sub> |  | 0.8 | 0.4 | 1.6 | 21.7 |
| Georges Niang (GSW) | 99% | 21.5<br><sub>24,18,16,14,14</sub> | 9.0<br><sub>9,6,7,2,2</sub> |  | 3.1<br><sub>3,2,1,3,1</sub> |  | 1.6<br><sub>4,0,2,0,3</sub> |  | 1.4<br><sub>1,2,1,0,0</sub> |  | 0.5 | 0.2 | 1.0 | 13.7 |
| Al Horford (GSW) | 99% | 20.0<br><sub>22,21,5,15,22</sub> | 6.6<br><sub>12,5,0,5,9</sub> |  | 4.5<br><sub>4,4,0,0,6</sub> |  | 2.4<br><sub>4,2,0,1,4</sub> |  | 1.0<br><sub>4,1,0,1,3</sub> |  | 0.5 | 0.9 | 0.6 | 13.6 |
| LJ Cryer (GSW) | 52% | 15.8<br><sub>3,-,-,15,-</sub> | 7.6<br><sub>6,-,-,10,-</sub> |  | 1.3<br><sub>0,-,-,4,-</sub> |  | 1.6<br><sub>0,-,-,0,-</sub> |  | 1.3<br><sub>2,-,-,2,-</sub> |  | 0.5 | 0.1 | 0.7 | 10.6 |
| Graham Ike (GSW) | 67% | 12.4<br><sub>-,2,-,6,-</sub> | 5.0<br><sub>-,0,-,1,-</sub> |  | 2.8<br><sub>-,0,-,1,-</sub> |  | 1.5<br><sub>-,0,-,2,-</sub> |  | 0.3<br><sub>-,0,-,0,-</sub> |  | 0.4 | 0.6 | 0.6 | 9.2 |
| Malevy Leons (GSW) | 48% | 11.4<br><sub>3,-,-,7,-</sub> | 3.4<br><sub>0,-,-,6,-</sub> |  | 2.2<br><sub>2,-,-,0,-</sub> |  | 0.8<br><sub>2,-,-,1,-</sub> |  | 0.1<br><sub>0,-,-,1,-</sub> |  | 0.5 | 0.4 | 0.5 | 6.4 |
| Tyler Herro (MIL) | 76% | 33.0<br><sub>38,32,27,28,-</sub> | 19.7<br><sub>25,17,8,15,-</sub> | 22.5 · –<br><sub>o 44% · u 56%</sub> | 4.2<br><sub>5,1,2,2,-</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.1<br><sub>7,4,5,1,-</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>5,3,2,3,-</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.3 | 2.9 | 28.9 |
| Kyle Kuzma (MIL) | 99% | 30.8<br><sub>26,-,-,-,34</sub> | 15.8<br><sub>10,-,-,-,17</sub> | 12.5 · –<br><sub>o 54% · u 46%</sub> | 5.2<br><sub>2,-,-,-,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>2,-,-,-,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>1,-,-,-,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.5 | 2.0 | 24.1 |
| Kel'el Ware (MIL) | 99% | 30.7<br><sub>28,27,32,28,36</sub> | 14.1<br><sub>9,13,12,7,27</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 9.9<br><sub>10,9,8,9,8</sub> | 9.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>1,0,3,3,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>3,1,2,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 1.2 | 1.7 | 25.9 |
| Brayden Burries (MIL) | 99% | 30.6<br><sub>26,25,25,27,38</sub> | 14.8<br><sub>13,14,21,18,16</sub> |  | 6.6<br><sub>8,1,6,3,8</sub> |  | 4.2<br><sub>2,4,4,6,4</sub> |  | 1.5<br><sub>1,2,3,1,1</sub> |  | 1.3 | 0.2 | 1.8 | 25.7 |
| Ryan Rollins (MIL) | 99% | 30.2<br><sub>17,20,32,23,33</sub> | 15.3<br><sub>4,5,24,16,19</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>1,2,3,3,5</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 5.2<br><sub>2,2,4,4,7</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>0,1,1,1,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.4 | 0.4 | 2.9 | 25.0 |
| Pete Nance (MIL) | 98% | 23.5<br><sub>22,29,26,30,16</sub> | 6.8<br><sub>10,12,3,7,2</sub> |  | 3.6<br><sub>3,3,1,5,2</sub> |  | 1.8<br><sub>1,3,2,0,1</sub> |  | 1.1<br><sub>2,4,1,2,0</sub> |  | 0.6 | 0.4 | 0.8 | 12.2 |
| Ousmane Dieng (MIL) | 91% | 20.9<br><sub>11,17,16,27,18</sub> | 7.6<br><sub>4,2,4,12,2</sub> |  | 3.3<br><sub>1,1,2,5,1</sub> |  | 3.5<br><sub>1,5,4,4,2</sub> |  | 0.9<br><sub>1,0,0,2,0</sub> |  | 0.6 | 0.3 | 1.3 | 14.4 |
| AJ Green (MIL) | 96% | 19.7<br><sub>15,15,22,16,21</sub> | 7.4<br><sub>5,6,10,8,6</sub> |  | 1.9<br><sub>1,1,2,5,1</sub> |  | 1.5<br><sub>1,2,1,1,3</sub> |  | 1.5<br><sub>1,2,2,2,2</sub> |  | 0.4 | 0.1 | 0.7 | 10.8 |
| Nate Ament (MIL) | 54% | 19.6<br><sub>25,23,32,-,-</sub> | 7.1<br><sub>19,4,19,-,-</sub> |  | 3.3<br><sub>5,4,4,-,-</sub> |  | 0.9<br><sub>2,0,0,-,-</sub> |  | 0.7<br><sub>1,0,3,-,-</sub> |  | 0.6 | 0.2 | 1.1 | 11.2 |
| Gary Trent Jr. (MIL) | 52% | 18.6<br><sub>-,-,-,12,25</sub> | 7.9<br><sub>-,-,-,12,16</sub> |  | 1.3<br><sub>-,-,-,0,1</sub> |  | 1.0<br><sub>-,-,-,2,2</sub> |  | 1.4<br><sub>-,-,-,3,3</sub> |  | 0.7 | 0.1 | 0.7 | 10.2 |
| Kasparas Jakucionis (MIL) | 80% | 16.8<br><sub>-,-,-,-,19</sub> | 7.4<br><sub>-,-,-,-,8</sub> |  | 2.4<br><sub>-,-,-,-,3</sub> |  | 3.0<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.1 | 1.3 | 12.8 |
| Caris LeVert (MIL) | 39% | 14.9<br><sub>-,5,25,21,-</sub> | 4.5<br><sub>-,0,3,5,-</sub> |  | 1.8<br><sub>-,0,3,3,-</sub> |  | 1.5<br><sub>-,1,2,1,-</sub> |  | 0.4<br><sub>-,0,1,0,-</sub> |  | 0.7 | 0.4 | 0.7 | 7.8 |
| Jericho Sims (MIL) | 52% | 14.1<br><sub>-,12,3,21,-</sub> | 3.0<br><sub>-,2,0,4,-</sub> |  | 3.7<br><sub>-,6,0,7,-</sub> |  | 1.1<br><sub>-,1,0,3,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.2 | 0.8 | 7.8 |
| Cormac Ryan (MIL) | 58% | 11.5<br><sub>-,5,-,7,-</sub> | 5.3<br><sub>-,6,-,7,-</sub> |  | 1.4<br><sub>-,2,-,0,-</sub> |  | 0.9<br><sub>-,1,-,0,-</sub> |  | 0.7<br><sub>-,2,-,2,-</sub> |  | 0.5 | 0.1 | 0.8 | 7.7 |

</details>

<details><summary>if Stephen Curry plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 35.8<br><sub>33,37,30,31,37</sub> | 18.2<br><sub>23,24,4,26,14</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>7,6,6,4,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 5.0<br><sub>7,6,5,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>3,4,1,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.3 | 0.3 | 2.0 | 28.8 |
| Yaxel Lendeborg (GSW) | 99% | 33.8<br><sub>33,36,33,29,29</sub> | 18.8<br><sub>25,27,12,15,6</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 7.6<br><sub>9,7,8,5,2</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>8,9,3,4,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>0,3,2,1,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.8 | 3.1 | 31.9 |
| Stephen Curry (GSW) | 100% | 32.9<br><sub>27,30,33,-,34</sub> | 30.7<br><sub>23,24,40,-,19</sub> | 26.5 · – | 4.0<br><sub>1,4,4,-,7</sub> | 3.5 | 5.7<br><sub>6,2,3,-,7</sub> | 4.5 | 5.2<br><sub>6,3,8,-,2</sub> | 4.5 | 1.0 | 0.5 | 2.7 | 40.4 |
| Charles Bassey (GSW) | 99% | 22.3<br><sub>21,24,15,19,24</sub> | 10.2<br><sub>14,12,5,4,8</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 8.1<br><sub>9,7,2,6,4</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>0,3,1,2,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.1 | 1.3 | 19.9 |
| Gary Payton II (GSW) | 98% | 20.9<br><sub>14,10,14,17,24</sub> | 8.1<br><sub>0,0,4,4,18</sub> |  | 3.8<br><sub>3,4,1,4,3</sub> |  | 1.9<br><sub>1,2,3,1,3</sub> |  | 0.7<br><sub>0,0,0,0,2</sub> |  | 1.1 | 0.4 | 0.9 | 13.7 |
| Georges Niang (GSW) | 99% | 20.7<br><sub>24,18,16,14,14</sub> | 8.0<br><sub>9,6,7,2,2</sub> |  | 3.0<br><sub>3,2,1,3,1</sub> |  | 1.5<br><sub>4,0,2,0,3</sub> |  | 1.3<br><sub>1,2,1,0,0</sub> |  | 0.4 | 0.2 | 0.9 | 12.5 |
| Will Richard (GSW) | 72% | 20.6<br><sub>18,-,-,21,13</sub> | 5.9<br><sub>2,-,-,6,12</sub> |  | 2.7<br><sub>4,-,-,3,1</sub> |  | 1.5<br><sub>0,-,-,0,1</sub> |  | 0.8<br><sub>0,-,-,0,4</sub> |  | 1.1 | 0.2 | 0.6 | 10.1 |
| Brandon Williams (GSW) | 98% | 19.9<br><sub>18,13,15,17,18</sub> | 12.5<br><sub>12,2,22,11,12</sub> |  | 2.4<br><sub>3,0,1,3,0</sub> |  | 3.2<br><sub>2,0,0,1,2</sub> |  | 0.8<br><sub>1,0,3,1,0</sub> |  | 0.7 | 0.4 | 1.4 | 18.1 |
| Al Horford (GSW) | 99% | 18.8<br><sub>22,21,5,15,22</sub> | 5.8<br><sub>12,5,0,5,9</sub> |  | 4.4<br><sub>4,4,0,0,6</sub> |  | 2.3<br><sub>4,2,0,1,4</sub> |  | 0.8<br><sub>4,1,0,1,3</sub> |  | 0.5 | 0.8 | 0.5 | 12.5 |
| LJ Cryer (GSW) | 52% | 13.9<br><sub>3,-,-,15,-</sub> | 6.5<br><sub>6,-,-,10,-</sub> |  | 1.2<br><sub>0,-,-,4,-</sub> |  | 1.4<br><sub>0,-,-,0,-</sub> |  | 1.1<br><sub>2,-,-,2,-</sub> |  | 0.4 | 0.1 | 0.5 | 9.1 |
| Graham Ike (GSW) | 67% | 12.8<br><sub>-,2,-,6,-</sub> | 4.9<br><sub>-,0,-,1,-</sub> |  | 3.0<br><sub>-,0,-,1,-</sub> |  | 1.6<br><sub>-,0,-,2,-</sub> |  | 0.3<br><sub>-,0,-,0,-</sub> |  | 0.4 | 0.6 | 0.7 | 9.4 |
| Malevy Leons (GSW) | 48% | 11.6<br><sub>3,-,-,7,-</sub> | 3.4<br><sub>0,-,-,6,-</sub> |  | 2.2<br><sub>2,-,-,0,-</sub> |  | 0.8<br><sub>2,-,-,1,-</sub> |  | 0.2<br><sub>0,-,-,1,-</sub> |  | 0.6 | 0.4 | 0.5 | 6.5 |
| Tyler Herro (MIL) | 76% | 33.0<br><sub>38,32,27,28,-</sub> | 19.6<br><sub>25,17,8,15,-</sub> | 22.5 · –<br><sub>o 44% · u 56%</sub> | 4.2<br><sub>5,1,2,2,-</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.1<br><sub>7,4,5,1,-</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>5,3,2,3,-</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.2 | 2.9 | 28.9 |
| Kyle Kuzma (MIL) | 99% | 30.8<br><sub>26,-,-,-,34</sub> | 15.8<br><sub>10,-,-,-,17</sub> | 12.5 · –<br><sub>o 54% · u 46%</sub> | 5.2<br><sub>2,-,-,-,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>2,-,-,-,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>1,-,-,-,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.5 | 2.0 | 24.1 |
| Kel'el Ware (MIL) | 99% | 30.7<br><sub>28,27,32,28,36</sub> | 14.2<br><sub>9,13,12,7,27</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 10.0<br><sub>10,9,8,9,8</sub> | 9.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>1,0,3,3,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>3,1,2,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 1.2 | 1.7 | 26.1 |
| Brayden Burries (MIL) | 99% | 30.5<br><sub>26,25,25,27,38</sub> | 14.8<br><sub>13,14,21,18,16</sub> |  | 6.6<br><sub>8,1,6,3,8</sub> |  | 4.2<br><sub>2,4,4,6,4</sub> |  | 1.5<br><sub>1,2,3,1,1</sub> |  | 1.3 | 0.2 | 1.8 | 25.6 |
| Ryan Rollins (MIL) | 99% | 30.1<br><sub>17,20,32,23,33</sub> | 15.3<br><sub>4,5,24,16,19</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>1,2,3,3,5</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 5.2<br><sub>2,2,4,4,7</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>0,1,1,1,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.4 | 0.4 | 2.9 | 25.0 |
| Pete Nance (MIL) | 98% | 23.6<br><sub>22,29,26,30,16</sub> | 6.8<br><sub>10,12,3,7,2</sub> |  | 3.6<br><sub>3,3,1,5,2</sub> |  | 1.8<br><sub>1,3,2,0,1</sub> |  | 1.1<br><sub>2,4,1,2,0</sub> |  | 0.6 | 0.3 | 0.8 | 12.3 |
| Ousmane Dieng (MIL) | 91% | 20.9<br><sub>11,17,16,27,18</sub> | 7.6<br><sub>4,2,4,12,2</sub> |  | 3.3<br><sub>1,1,2,5,1</sub> |  | 3.4<br><sub>1,5,4,4,2</sub> |  | 1.0<br><sub>1,0,0,2,0</sub> |  | 0.6 | 0.3 | 1.4 | 14.4 |
| Nate Ament (MIL) | 54% | 19.8<br><sub>25,23,32,-,-</sub> | 7.1<br><sub>19,4,19,-,-</sub> |  | 3.3<br><sub>5,4,4,-,-</sub> |  | 0.9<br><sub>2,0,0,-,-</sub> |  | 0.7<br><sub>1,0,3,-,-</sub> |  | 0.6 | 0.2 | 1.1 | 11.3 |
| AJ Green (MIL) | 96% | 19.7<br><sub>15,15,22,16,21</sub> | 7.4<br><sub>5,6,10,8,6</sub> |  | 2.0<br><sub>1,1,2,5,1</sub> |  | 1.5<br><sub>1,2,1,1,3</sub> |  | 1.5<br><sub>1,2,2,2,2</sub> |  | 0.4 | 0.1 | 0.7 | 10.9 |
| Gary Trent Jr. (MIL) | 52% | 18.4<br><sub>-,-,-,12,25</sub> | 7.9<br><sub>-,-,-,12,16</sub> |  | 1.3<br><sub>-,-,-,0,1</sub> |  | 1.0<br><sub>-,-,-,2,2</sub> |  | 1.4<br><sub>-,-,-,3,3</sub> |  | 0.7 | 0.1 | 0.7 | 10.2 |
| Kasparas Jakucionis (MIL) | 80% | 16.8<br><sub>-,-,-,-,19</sub> | 7.3<br><sub>-,-,-,-,8</sub> |  | 2.4<br><sub>-,-,-,-,3</sub> |  | 3.0<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.1 | 1.3 | 12.7 |
| Caris LeVert (MIL) | 39% | 14.9<br><sub>-,5,25,21,-</sub> | 4.5<br><sub>-,0,3,5,-</sub> |  | 1.8<br><sub>-,0,3,3,-</sub> |  | 1.5<br><sub>-,1,2,1,-</sub> |  | 0.4<br><sub>-,0,1,0,-</sub> |  | 0.6 | 0.4 | 0.7 | 7.8 |
| Jericho Sims (MIL) | 52% | 14.0<br><sub>-,12,3,21,-</sub> | 3.0<br><sub>-,2,0,4,-</sub> |  | 3.7<br><sub>-,6,0,7,-</sub> |  | 1.1<br><sub>-,1,0,3,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.2 | 0.8 | 7.8 |
| Cormac Ryan (MIL) | 58% | 11.5<br><sub>-,5,-,7,-</sub> | 5.4<br><sub>-,6,-,7,-</sub> |  | 1.4<br><sub>-,2,-,0,-</sub> |  | 0.9<br><sub>-,1,-,0,-</sub> |  | 0.7<br><sub>-,2,-,2,-</sub> |  | 0.5 | 0.1 | 0.8 | 7.8 |

</details>

<details><summary>if Draymond Green plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 35.1<br><sub>33,37,30,31,37</sub> | 21.1<br><sub>23,24,4,26,14</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>7,6,6,4,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 5.2<br><sub>7,6,5,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>3,4,1,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2 | 0.3 | 2.3 | 32.1 |
| Yaxel Lendeborg (GSW) | 99% | 33.5<br><sub>33,36,33,29,29</sub> | 21.1<br><sub>25,27,12,15,6</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>9,7,8,5,2</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>8,9,3,4,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>0,3,2,1,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.8 | 3.4 | 33.9 |
| Draymond Green (GSW) | 100% | 28.2<br><sub>-,-,32,25,-</sub> | 7.1<br><sub>-,-,10,0,-</sub> |  | 5.6<br><sub>-,-,4,2,-</sub> |  | 6.3<br><sub>-,-,7,5,-</sub> |  | 0.9<br><sub>-,-,1,0,-</sub> |  | 1.1 | 0.7 | 2.6 | 19.0 |
| Gary Payton II (GSW) | 98% | 22.8<br><sub>14,10,14,17,24</sub> | 10.0<br><sub>0,0,4,4,18</sub> |  | 3.9<br><sub>3,4,1,4,3</sub> |  | 2.1<br><sub>1,2,3,1,3</sub> |  | 0.8<br><sub>0,0,0,0,2</sub> |  | 1.2 | 0.4 | 1.0 | 16.0 |
| Charles Bassey (GSW) | 99% | 22.5<br><sub>21,24,15,19,24</sub> | 11.5<br><sub>14,12,5,4,8</sub> | 9.5 · –<br><sub>o 51% · u 49%</sub> | 8.3<br><sub>9,7,2,6,4</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>0,3,1,2,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.1 | 1.4 | 21.3 |
| Will Richard (GSW) | 72% | 22.0<br><sub>18,-,-,21,13</sub> | 7.3<br><sub>2,-,-,6,12</sub> |  | 2.8<br><sub>4,-,-,3,1</sub> |  | 1.6<br><sub>0,-,-,0,1</sub> |  | 0.9<br><sub>0,-,-,0,4</sub> |  | 1.1 | 0.2 | 0.7 | 11.7 |
| Brandon Williams (GSW) | 98% | 21.8<br><sub>18,13,15,17,18</sub> | 15.6<br><sub>12,2,22,11,12</sub> |  | 2.7<br><sub>3,0,1,3,0</sub> |  | 3.4<br><sub>2,0,0,1,2</sub> |  | 0.9<br><sub>1,0,3,1,0</sub> |  | 0.8 | 0.4 | 1.6 | 21.7 |
| Georges Niang (GSW) | 99% | 20.7<br><sub>24,18,16,14,14</sub> | 9.2<br><sub>9,6,7,2,2</sub> |  | 3.0<br><sub>3,2,1,3,1</sub> |  | 1.5<br><sub>4,0,2,0,3</sub> |  | 1.4<br><sub>1,2,1,0,0</sub> |  | 0.4 | 0.2 | 1.0 | 13.7 |
| Al Horford (GSW) | 99% | 19.6<br><sub>22,21,5,15,22</sub> | 6.8<br><sub>12,5,0,5,9</sub> |  | 4.5<br><sub>4,4,0,0,6</sub> |  | 2.3<br><sub>4,2,0,1,4</sub> |  | 1.0<br><sub>4,1,0,1,3</sub> |  | 0.5 | 0.8 | 0.6 | 13.7 |
| LJ Cryer (GSW) | 52% | 15.9<br><sub>3,-,-,15,-</sub> | 8.1<br><sub>6,-,-,10,-</sub> |  | 1.4<br><sub>0,-,-,4,-</sub> |  | 1.6<br><sub>0,-,-,0,-</sub> |  | 1.4<br><sub>2,-,-,2,-</sub> |  | 0.5 | 0.1 | 0.7 | 11.0 |
| Graham Ike (GSW) | 67% | 12.3<br><sub>-,2,-,6,-</sub> | 5.2<br><sub>-,0,-,1,-</sub> |  | 2.8<br><sub>-,0,-,1,-</sub> |  | 1.4<br><sub>-,0,-,2,-</sub> |  | 0.3<br><sub>-,0,-,0,-</sub> |  | 0.4 | 0.5 | 0.7 | 9.4 |
| Malevy Leons (GSW) | 48% | 11.0<br><sub>3,-,-,7,-</sub> | 3.5<br><sub>0,-,-,6,-</sub> |  | 2.1<br><sub>2,-,-,0,-</sub> |  | 0.8<br><sub>2,-,-,1,-</sub> |  | 0.1<br><sub>0,-,-,1,-</sub> |  | 0.5 | 0.4 | 0.5 | 6.5 |
| Tyler Herro (MIL) | 76% | 33.0<br><sub>38,32,27,28,-</sub> | 19.6<br><sub>25,17,8,15,-</sub> | 22.5 · –<br><sub>o 44% · u 56%</sub> | 4.2<br><sub>5,1,2,2,-</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.0<br><sub>7,4,5,1,-</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>5,3,2,3,-</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.3 | 3.0 | 28.8 |
| Kyle Kuzma (MIL) | 99% | 30.8<br><sub>26,-,-,-,34</sub> | 15.9<br><sub>10,-,-,-,17</sub> | 12.5 · –<br><sub>o 54% · u 46%</sub> | 5.2<br><sub>2,-,-,-,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>2,-,-,-,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>1,-,-,-,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.5 | 2.0 | 24.2 |
| Kel'el Ware (MIL) | 99% | 30.7<br><sub>28,27,32,28,36</sub> | 14.2<br><sub>9,13,12,7,27</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 9.9<br><sub>10,9,8,9,8</sub> | 9.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>1,0,3,3,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>3,1,2,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 1.2 | 1.7 | 26.0 |
| Brayden Burries (MIL) | 99% | 30.6<br><sub>26,25,25,27,38</sub> | 14.9<br><sub>13,14,21,18,16</sub> |  | 6.6<br><sub>8,1,6,3,8</sub> |  | 4.2<br><sub>2,4,4,6,4</sub> |  | 1.5<br><sub>1,2,3,1,1</sub> |  | 1.3 | 0.2 | 1.8 | 25.7 |
| Ryan Rollins (MIL) | 99% | 30.2<br><sub>17,20,32,23,33</sub> | 15.3<br><sub>4,5,24,16,19</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>1,2,3,3,5</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 5.3<br><sub>2,2,4,4,7</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>0,1,1,1,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.4 | 0.4 | 2.9 | 25.0 |
| Pete Nance (MIL) | 98% | 23.5<br><sub>22,29,26,30,16</sub> | 6.8<br><sub>10,12,3,7,2</sub> |  | 3.6<br><sub>3,3,1,5,2</sub> |  | 1.8<br><sub>1,3,2,0,1</sub> |  | 1.1<br><sub>2,4,1,2,0</sub> |  | 0.6 | 0.4 | 0.8 | 12.3 |
| Ousmane Dieng (MIL) | 91% | 20.9<br><sub>11,17,16,27,18</sub> | 7.6<br><sub>4,2,4,12,2</sub> |  | 3.3<br><sub>1,1,2,5,1</sub> |  | 3.5<br><sub>1,5,4,4,2</sub> |  | 0.9<br><sub>1,0,0,2,0</sub> |  | 0.6 | 0.3 | 1.4 | 14.3 |
| Nate Ament (MIL) | 54% | 19.6<br><sub>25,23,32,-,-</sub> | 7.1<br><sub>19,4,19,-,-</sub> |  | 3.3<br><sub>5,4,4,-,-</sub> |  | 0.9<br><sub>2,0,0,-,-</sub> |  | 0.7<br><sub>1,0,3,-,-</sub> |  | 0.6 | 0.2 | 1.1 | 11.3 |
| AJ Green (MIL) | 96% | 19.6<br><sub>15,15,22,16,21</sub> | 7.4<br><sub>5,6,10,8,6</sub> |  | 2.0<br><sub>1,1,2,5,1</sub> |  | 1.5<br><sub>1,2,1,1,3</sub> |  | 1.5<br><sub>1,2,2,2,2</sub> |  | 0.4 | 0.1 | 0.7 | 10.9 |
| Gary Trent Jr. (MIL) | 52% | 18.4<br><sub>-,-,-,12,25</sub> | 7.9<br><sub>-,-,-,12,16</sub> |  | 1.3<br><sub>-,-,-,0,1</sub> |  | 1.0<br><sub>-,-,-,2,2</sub> |  | 1.4<br><sub>-,-,-,3,3</sub> |  | 0.7 | 0.1 | 0.7 | 10.2 |
| Kasparas Jakucionis (MIL) | 80% | 16.9<br><sub>-,-,-,-,19</sub> | 7.3<br><sub>-,-,-,-,8</sub> |  | 2.4<br><sub>-,-,-,-,3</sub> |  | 3.0<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.1 | 1.3 | 12.7 |
| Caris LeVert (MIL) | 39% | 14.8<br><sub>-,5,25,21,-</sub> | 4.5<br><sub>-,0,3,5,-</sub> |  | 1.8<br><sub>-,0,3,3,-</sub> |  | 1.5<br><sub>-,1,2,1,-</sub> |  | 0.4<br><sub>-,0,1,0,-</sub> |  | 0.7 | 0.4 | 0.7 | 7.8 |
| Jericho Sims (MIL) | 52% | 14.0<br><sub>-,12,3,21,-</sub> | 3.0<br><sub>-,2,0,4,-</sub> |  | 3.7<br><sub>-,6,0,7,-</sub> |  | 1.1<br><sub>-,1,0,3,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.3 | 0.2 | 0.8 | 7.8 |
| Cormac Ryan (MIL) | 58% | 11.6<br><sub>-,5,-,7,-</sub> | 5.4<br><sub>-,6,-,7,-</sub> |  | 1.4<br><sub>-,2,-,0,-</sub> |  | 0.9<br><sub>-,1,-,0,-</sub> |  | 0.7<br><sub>-,2,-,2,-</sub> |  | 0.5 | 0.1 | 0.8 | 7.8 |

</details>


### IND @ LAC
Out: Bradley Beal (LAC), Aaron Gordon (LAC), Tyrese Haliburton (IND), Quenton Jackson (IND), Ben Sheppard (IND)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 115.2–105.9 | IND 74% | 1.34 / 3.90 | LAC +9.5 | 220.5 | LAC +4.5 covers 36%; o223.5 44% |
| Expected (weighted by chance each plays) | 114.1–107.7 | IND 67% | 1.50 / 3.01 | LAC +6.5 | 222.5 | LAC +4.5 covers 45%; o223.5 47% |
| if Brandon Ingram plays | 113.6–108.2 | IND 65% | 1.54 / 2.84 | LAC +5.5 | 221.5 | LAC +4.5 covers 47%; o223.5 46% |
| if Isaiah Jackson plays | 114.8–106.2 | IND 73% | 1.38 / 3.65 | LAC +8.5 | 220.5 | LAC +4.5 covers 38%; o223.5 44% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Johnny Furphy (IND) | Questionable | 55% | 11.0 | 2.8 | 2.7 | 1.0 | 0.2 | 0.4 | 0.1 | 0.6 | 6.5 | small |
| Brandon Ingram (LAC) | Questionable | 55% | 32.2 | 19.6 | 5.5 | 4.0 | 1.5 | 0.8 | 0.7 | 2.8 | 29.2 | full tables below |
| Braden Smith (IND) | Questionable | 55% | 12.5 | 3.5 | 1.4 | 2.5 | 0.3 | 0.7 | 0.1 | 0.9 | 7.4 | small |
| Isaiah Jackson (LAC) | Questionable | 55% | 23.2 | 10.2 | 6.9 | 1.9 | 0.2 | 1.2 | 1.3 | 1.2 | 19.0 | full tables below |

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 98% | 34.6<br><sub>27,28,38,29,37</sub> | 14.7<br><sub>5,4,11,8,10</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>2,3,3,2,5</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 8.4<br><sub>6,4,10,6,9</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>1,0,3,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.1 | 2.8 | 26.2 |
| Pascal Siakam | 98% | 33.2<br><sub>25,28,30,23,36</sub> | 23.0<br><sub>22,20,19,14,18</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>1,6,5,2,1</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.3<br><sub>4,3,3,2,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>3,4,2,1,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.4 | 2.0 | 33.2 |
| Aaron Nesmith | 96% | 32.7<br><sub>30,33,34,23,33</sub> | 15.0<br><sub>17,10,32,13,22</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>2,6,6,1,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.6<br><sub>4,4,3,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>2,2,6,3,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.9 | 0.4 | 1.8 | 21.9 |
| Kelly Oubre Jr. | 98% | 29.6<br><sub>32,33,31,30,24</sub> | 13.9<br><sub>16,14,8,33,9</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>5,7,4,2,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>1,0,2,1,0</sub> |  | 1.7<br><sub>4,2,2,8,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.5 | 1.3 | 19.8 |
| Ivica Zubac | 98% | 29.1<br><sub>24,32,36,24,28</sub> | 13.9<br><sub>16,14,28,7,16</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 11.7<br><sub>12,13,16,8,10</sub> | 11.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>4,1,3,2,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 1.8 | 27.9 |
| Obi Toppin | 98% | 21.3<br><sub>24,20,18,24,21</sub> | 10.9<br><sub>13,9,9,15,9</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>6,5,4,4,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>1,0,3,2,2</sub> |  | 1.4<br><sub>2,1,1,3,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.2 | 1.1 | 17.2 |
| Jalen Slawson | 98% | 19.3<br><sub>4,9,14,21,27</sub> | 5.9<br><sub>3,3,5,5,8</sub> |  | 4.5<br><sub>1,0,2,7,9</sub> |  | 2.4<br><sub>0,2,0,4,4</sub> |  | 0.5<br><sub>0,1,1,1,1</sub> |  | 1.1 | 0.8 | 0.9 | 12.8 |
| T.J. McConnell | 91% | 17.8<br><sub>17,15,18,16,16</sub> | 8.8<br><sub>5,4,8,8,6</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>1,1,3,3,1</sub> |  | 5.2<br><sub>6,4,2,7,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 0.2<br><sub>1,0,0,0,0</sub> |  | 1.2 | 0.2 | 1.5 | 16.4 |
| Jay Huff | 88% | 13.0<br><sub>3,16,2,10,10</sub> | 5.7<br><sub>0,13,0,5,0</sub> |  | 2.6<br><sub>2,5,0,3,1</sub> |  | 0.9<br><sub>1,1,0,0,1</sub> |  | 0.6<br><sub>0,3,0,0,0</sub> |  | 0.3 | 0.7 | 0.6 | 9.2 |
| Jarace Walker | 64% | 13.0<br><sub>8,-,-,10,1</sub> | 5.2<br><sub>1,-,-,6,0</sub> |  | 3.1<br><sub>3,-,-,2,0</sub> |  | 1.5<br><sub>0,-,-,2,0</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.5 | 0.2 | 0.8 | 9.8 |
| Kobe Brown | 72% | 11.7<br><sub>-,-,-,-,1</sub> | 3.9<br><sub>-,-,-,-,2</sub> |  | 2.1<br><sub>-,-,-,-,1</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 7.1 |
| Larry Nance Jr. | 67% | 11.2<br><sub>19,-,10,10,-</sub> | 3.6<br><sub>7,-,0,2,-</sub> |  | 2.4<br><sub>4,-,0,1,-</sub> |  | 0.8<br><sub>1,-,2,1,-</sub> |  | 0.4<br><sub>1,-,0,0,-</sub> |  | 0.5 | 0.2 | 0.5 | 6.8 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland | 99% | 33.4<br><sub>32,34,38,23,27</sub> | 23.2<br><sub>16,22,28,10,16</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>2,1,4,1,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 7.6<br><sub>7,7,7,6,7</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 2.8<br><sub>1,3,1,2,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.2 | 3.9 | 33.9 |
| Keaton Wagler | 99% | 29.9<br><sub>17,16,17,26,24</sub> | 17.5<br><sub>9,10,7,14,20</sub> |  | 4.4<br><sub>1,8,2,3,4</sub> |  | 3.6<br><sub>1,1,3,2,1</sub> |  | 1.8<br><sub>0,1,1,1,3</sub> |  | 0.9 | 0.2 | 2.2 | 25.5 |
| Max Strus | 99% | 29.5<br><sub>24,21,24,20,26</sub> | 10.8<br><sub>10,5,3,3,8</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 5.4<br><sub>4,4,9,3,2</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 3.2<br><sub>5,1,1,0,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>1,1,1,1,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.8 | 0.2 | 1.6 | 19.4 |
| Kobe Sanders | 91% | 28.8<br><sub>7,14,14,24,26</sub> | 11.7<br><sub>2,6,6,9,6</sub> | 11.5 · –<br><sub>o 44% · u 56%</sub> | 3.6<br><sub>1,1,3,3,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>0,0,1,2,0</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>0,2,2,3,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.2 | 1.4 | 17.7 |
| Brook Lopez | 99% | 26.8<br><sub>26,23,27,22,18</sub> | 13.3<br><sub>1,7,0,7,9</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>7,2,2,3,2</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>1,1,2,0,2</sub> |  | 1.7<br><sub>0,0,0,1,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.7 | 1.2 | 1.3 | 20.9 |
| Baba Miller | 67% | 25.8<br><sub>-,14,-,16,31</sub> | 11.9<br><sub>-,16,-,4,7</sub> |  | 4.3<br><sub>-,2,-,2,5</sub> |  | 2.6<br><sub>-,0,-,1,3</sub> |  | 0.7<br><sub>-,0,-,0,1</sub> |  | 0.9 | 0.8 | 1.3 | 18.9 |
| Yanic Konan Niederhauser | 49% | 24.6<br><sub>-,-,-,-,20</sub> | 8.5<br><sub>-,-,-,-,9</sub> |  | 6.0<br><sub>-,-,-,-,7</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.8 | 1.5 | 1.5 | 15.5 |
| Gradey Dick | 58% | 23.0<br><sub>-,-,-,9,18</sub> | 10.5<br><sub>-,-,-,9,5</sub> |  | 3.6<br><sub>-,-,-,2,0</sub> |  | 1.2<br><sub>-,-,-,0,0</sub> |  | 0.9<br><sub>-,-,-,1,1</sub> |  | 0.9 | 0.2 | 1.1 | 15.3 |
| Zeke Nnaji | 52% | 20.4<br><sub>-,4,3,-,-</sub> | 6.5<br><sub>-,3,2,-,-</sub> |  | 4.4<br><sub>-,0,0,-,-</sub> |  | 1.1<br><sub>-,0,0,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 0.8 | 0.9 | 0.9 | 12.1 |
| Cam Christie | 58% | 19.8<br><sub>-,-,-,-,15</sub> | 7.1<br><sub>-,-,-,-,7</sub> |  | 2.9<br><sub>-,-,-,-,1</sub> |  | 1.4<br><sub>-,-,-,-,2</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.8 | 0.2 | 1.0 | 11.4 |
| Nick Martinelli | 63% | 18.7<br><sub>-,-,-,3,11</sub> | 6.9<br><sub>-,-,-,0,4</sub> |  | 5.1<br><sub>-,-,-,1,5</sub> |  | 1.9<br><sub>-,-,-,0,3</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.7 | 0.3 | 0.9 | 13.8 |
| Jalen Pickett | 38% | 17.8<br><sub>-,-,-,-,12</sub> | 7.4<br><sub>-,-,-,-,8</sub> |  | 2.3<br><sub>-,-,-,-,1</sub> |  | 2.9<br><sub>-,-,-,-,3</sub> |  | 0.9<br><sub>-,-,-,-,2</sub> |  | 0.5 | 0.2 | 0.9 | 12.6 |
| Blake Wesley | 52% | 14.8<br><sub>-,-,-,-,-</sub> | 5.6<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.2 | 1.1 | 9.4 |

</details>

<details><summary>if Brandon Ingram plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard (IND) | 98% | 34.6<br><sub>27,28,38,29,37</sub> | 14.5<br><sub>5,4,11,8,10</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>2,3,3,2,5</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 8.4<br><sub>6,4,10,6,9</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>1,0,3,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.1 | 2.8 | 26.0 |
| Pascal Siakam (IND) | 98% | 33.1<br><sub>25,28,30,23,36</sub> | 22.8<br><sub>22,20,19,14,18</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>1,6,5,2,1</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>4,3,3,2,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>3,4,2,1,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.4 | 2.0 | 33.0 |
| Aaron Nesmith (IND) | 96% | 32.7<br><sub>30,33,34,23,33</sub> | 15.1<br><sub>17,10,32,13,22</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>2,6,6,1,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.6<br><sub>4,4,3,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>2,2,6,3,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.9 | 0.4 | 1.8 | 22.0 |
| Kelly Oubre Jr. (IND) | 98% | 29.6<br><sub>32,33,31,30,24</sub> | 13.9<br><sub>16,14,8,33,9</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>5,7,4,2,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>1,0,2,1,0</sub> |  | 1.7<br><sub>4,2,2,8,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.5 | 1.4 | 19.7 |
| Ivica Zubac (IND) | 98% | 29.1<br><sub>24,32,36,24,28</sub> | 13.9<br><sub>16,14,28,7,16</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 11.6<br><sub>12,13,16,8,10</sub> | 11.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>4,1,3,2,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 1.8 | 27.9 |
| Obi Toppin (IND) | 98% | 21.3<br><sub>24,20,18,24,21</sub> | 10.9<br><sub>13,9,9,15,9</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>6,5,4,4,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>1,0,3,2,2</sub> |  | 1.4<br><sub>2,1,1,3,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.2 | 1.1 | 17.2 |
| Jalen Slawson (IND) | 98% | 19.3<br><sub>4,9,14,21,27</sub> | 5.9<br><sub>3,3,5,5,8</sub> |  | 4.5<br><sub>1,0,2,7,9</sub> |  | 2.4<br><sub>0,2,0,4,4</sub> |  | 0.5<br><sub>0,1,1,1,1</sub> |  | 1.1 | 0.8 | 0.9 | 12.8 |
| T.J. McConnell (IND) | 91% | 17.9<br><sub>17,15,18,16,16</sub> | 8.8<br><sub>5,4,8,8,6</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>1,1,3,3,1</sub> |  | 5.2<br><sub>6,4,2,7,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 0.2<br><sub>1,0,0,0,0</sub> |  | 1.2 | 0.2 | 1.5 | 16.4 |
| Jarace Walker (IND) | 64% | 13.0<br><sub>8,-,-,10,1</sub> | 5.2<br><sub>1,-,-,6,0</sub> |  | 3.1<br><sub>3,-,-,2,0</sub> |  | 1.6<br><sub>0,-,-,2,0</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.5 | 0.2 | 0.8 | 9.9 |
| Jay Huff (IND) | 88% | 12.9<br><sub>3,16,2,10,10</sub> | 5.6<br><sub>0,13,0,5,0</sub> |  | 2.5<br><sub>2,5,0,3,1</sub> |  | 0.9<br><sub>1,1,0,0,1</sub> |  | 0.6<br><sub>0,3,0,0,0</sub> |  | 0.3 | 0.7 | 0.6 | 9.0 |
| Kobe Brown (IND) | 72% | 11.7<br><sub>-,-,-,-,1</sub> | 3.9<br><sub>-,-,-,-,2</sub> |  | 2.2<br><sub>-,-,-,-,1</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 7.1 |
| Larry Nance Jr. (IND) | 67% | 11.3<br><sub>19,-,10,10,-</sub> | 3.7<br><sub>7,-,0,2,-</sub> |  | 2.5<br><sub>4,-,0,1,-</sub> |  | 0.8<br><sub>1,-,2,1,-</sub> |  | 0.3<br><sub>1,-,0,0,-</sub> |  | 0.5 | 0.2 | 0.5 | 7.0 |
| Darius Garland (LAC) | 99% | 33.6<br><sub>32,34,38,23,27</sub> | 21.5<br><sub>16,22,28,10,16</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>2,1,4,1,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 7.0<br><sub>7,7,7,6,7</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>1,3,1,2,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.2 | 3.5 | 31.2 |
| Brandon Ingram (LAC) | 100% | 32.2<br><sub>37,35,41,26,9</sub> | 19.6<br><sub>35,18,22,12,5</sub> | 19.5 · – | 5.5<br><sub>4,4,6,4,4</sub> | 5.5 | 4.0<br><sub>4,8,6,1,3</sub> | 3.5 | 1.5<br><sub>2,2,1,1,0</sub> | 1.5 | 0.8 | 0.7 | 2.8 | 29.2 |
| Max Strus (LAC) | 99% | 29.0<br><sub>24,21,24,20,26</sub> | 9.7<br><sub>10,5,3,3,8</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>4,4,9,3,2</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>5,1,1,0,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.8<br><sub>1,1,1,1,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.8 | 0.2 | 1.2 | 17.4 |
| Keaton Wagler (LAC) | 99% | 28.4<br><sub>17,16,17,26,24</sub> | 14.7<br><sub>9,10,7,14,20</sub> |  | 4.2<br><sub>1,8,2,3,4</sub> |  | 3.1<br><sub>1,1,3,2,1</sub> |  | 1.7<br><sub>0,1,1,1,3</sub> |  | 0.8 | 0.2 | 1.9 | 22.0 |
| Brook Lopez (LAC) | 99% | 26.7<br><sub>26,23,27,22,18</sub> | 11.9<br><sub>1,7,0,7,9</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 5.5<br><sub>7,2,2,3,2</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>1,1,2,0,2</sub> |  | 1.6<br><sub>0,0,0,1,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.7 | 1.1 | 1.1 | 19.1 |
| Kobe Sanders (LAC) | 91% | 26.4<br><sub>7,14,14,24,26</sub> | 9.4<br><sub>2,6,6,9,6</sub> | 11.5 · –<br><sub>o 44% · u 56%</sub> | 3.3<br><sub>1,1,3,3,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>0,0,1,2,0</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>0,2,2,3,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.2 | 1.1 | 14.7 |
| Baba Miller (LAC) | 67% | 24.1<br><sub>-,14,-,16,31</sub> | 9.6<br><sub>-,16,-,4,7</sub> |  | 4.0<br><sub>-,2,-,2,5</sub> |  | 2.3<br><sub>-,0,-,1,3</sub> |  | 0.6<br><sub>-,0,-,0,1</sub> |  | 0.9 | 0.7 | 1.2 | 15.9 |
| Yanic Konan Niederhauser (LAC) | 49% | 21.2<br><sub>-,-,-,-,20</sub> | 6.9<br><sub>-,-,-,-,9</sub> |  | 5.3<br><sub>-,-,-,-,7</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.7 | 1.2 | 1.2 | 13.0 |
| Gradey Dick (LAC) | 58% | 20.9<br><sub>-,-,-,9,18</sub> | 8.4<br><sub>-,-,-,9,5</sub> |  | 3.3<br><sub>-,-,-,2,0</sub> |  | 1.1<br><sub>-,-,-,0,0</sub> |  | 0.8<br><sub>-,-,-,1,1</sub> |  | 0.8 | 0.2 | 0.8 | 12.8 |
| Zeke Nnaji (LAC) | 52% | 17.9<br><sub>-,4,3,-,-</sub> | 5.6<br><sub>-,3,2,-,-</sub> |  | 4.0<br><sub>-,0,0,-,-</sub> |  | 0.9<br><sub>-,0,0,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.7 | 0.8 | 0.8 | 10.5 |
| Cam Christie (LAC) | 58% | 16.8<br><sub>-,-,-,-,15</sub> | 5.6<br><sub>-,-,-,-,7</sub> |  | 2.5<br><sub>-,-,-,-,1</sub> |  | 1.2<br><sub>-,-,-,-,2</sub> |  | 0.5<br><sub>-,-,-,-,1</sub> |  | 0.7 | 0.2 | 0.7 | 9.3 |
| Nick Martinelli (LAC) | 63% | 16.0<br><sub>-,-,-,3,11</sub> | 5.5<br><sub>-,-,-,0,4</sub> |  | 4.4<br><sub>-,-,-,1,5</sub> |  | 1.6<br><sub>-,-,-,0,3</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.7 | 0.3 | 0.7 | 11.4 |
| Jalen Pickett (LAC) | 38% | 15.2<br><sub>-,-,-,-,12</sub> | 5.5<br><sub>-,-,-,-,8</sub> |  | 2.0<br><sub>-,-,-,-,1</sub> |  | 2.3<br><sub>-,-,-,-,3</sub> |  | 0.7<br><sub>-,-,-,-,2</sub> |  | 0.4 | 0.1 | 0.7 | 9.9 |
| Blake Wesley (LAC) | 52% | 12.7<br><sub>-,-,-,-,-</sub> | 4.4<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.9 | 7.7 |

</details>

<details><summary>if Isaiah Jackson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard (IND) | 98% | 34.6<br><sub>27,28,38,29,37</sub> | 14.7<br><sub>5,4,11,8,10</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>2,3,3,2,5</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 8.4<br><sub>6,4,10,6,9</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>1,0,3,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.1 | 2.8 | 26.1 |
| Pascal Siakam (IND) | 98% | 33.2<br><sub>25,28,30,23,36</sub> | 22.9<br><sub>22,20,19,14,18</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>1,6,5,2,1</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>4,3,3,2,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>3,4,2,1,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.4 | 2.0 | 33.1 |
| Aaron Nesmith (IND) | 96% | 32.8<br><sub>30,33,34,23,33</sub> | 15.2<br><sub>17,10,32,13,22</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>2,6,6,1,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.6<br><sub>4,4,3,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>2,2,6,3,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.9 | 0.4 | 1.8 | 22.1 |
| Kelly Oubre Jr. (IND) | 98% | 29.5<br><sub>32,33,31,30,24</sub> | 13.9<br><sub>16,14,8,33,9</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>5,7,4,2,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>1,0,2,1,0</sub> |  | 1.7<br><sub>4,2,2,8,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.6 | 1.3 | 19.7 |
| Ivica Zubac (IND) | 98% | 29.1<br><sub>24,32,36,24,28</sub> | 13.9<br><sub>16,14,28,7,16</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 11.7<br><sub>12,13,16,8,10</sub> | 11.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>4,1,3,2,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 1.8 | 27.9 |
| Obi Toppin (IND) | 98% | 21.3<br><sub>24,20,18,24,21</sub> | 10.9<br><sub>13,9,9,15,9</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>6,5,4,4,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>1,0,3,2,2</sub> |  | 1.4<br><sub>2,1,1,3,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.2 | 1.1 | 17.2 |
| Jalen Slawson (IND) | 98% | 19.2<br><sub>4,9,14,21,27</sub> | 5.9<br><sub>3,3,5,5,8</sub> |  | 4.5<br><sub>1,0,2,7,9</sub> |  | 2.4<br><sub>0,2,0,4,4</sub> |  | 0.5<br><sub>0,1,1,1,1</sub> |  | 1.1 | 0.8 | 0.9 | 12.8 |
| T.J. McConnell (IND) | 91% | 17.8<br><sub>17,15,18,16,16</sub> | 8.8<br><sub>5,4,8,8,6</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>1,1,3,3,1</sub> |  | 5.2<br><sub>6,4,2,7,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 0.2<br><sub>1,0,0,0,0</sub> |  | 1.2 | 0.2 | 1.5 | 16.4 |
| Jay Huff (IND) | 88% | 13.0<br><sub>3,16,2,10,10</sub> | 5.7<br><sub>0,13,0,5,0</sub> |  | 2.6<br><sub>2,5,0,3,1</sub> |  | 0.9<br><sub>1,1,0,0,1</sub> |  | 0.6<br><sub>0,3,0,0,0</sub> |  | 0.3 | 0.7 | 0.6 | 9.2 |
| Jarace Walker (IND) | 64% | 13.0<br><sub>8,-,-,10,1</sub> | 5.2<br><sub>1,-,-,6,0</sub> |  | 3.1<br><sub>3,-,-,2,0</sub> |  | 1.6<br><sub>0,-,-,2,0</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.5 | 0.2 | 0.8 | 9.9 |
| Kobe Brown (IND) | 72% | 11.8<br><sub>-,-,-,-,1</sub> | 4.0<br><sub>-,-,-,-,2</sub> |  | 2.2<br><sub>-,-,-,-,1</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 7.2 |
| Larry Nance Jr. (IND) | 67% | 11.2<br><sub>19,-,10,10,-</sub> | 3.7<br><sub>7,-,0,2,-</sub> |  | 2.5<br><sub>4,-,0,1,-</sub> |  | 0.8<br><sub>1,-,2,1,-</sub> |  | 0.3<br><sub>1,-,0,0,-</sub> |  | 0.5 | 0.2 | 0.5 | 6.9 |
| Darius Garland (LAC) | 99% | 33.1<br><sub>32,34,38,23,27</sub> | 22.4<br><sub>16,22,28,10,16</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>2,1,4,1,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 7.0<br><sub>7,7,7,6,7</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 2.7<br><sub>1,3,1,2,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.2 | 3.8 | 32.4 |
| Max Strus (LAC) | 99% | 29.1<br><sub>24,21,24,20,26</sub> | 9.9<br><sub>10,5,3,3,8</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>4,4,9,3,2</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>5,1,1,0,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>1,1,1,1,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.8 | 0.2 | 1.4 | 17.9 |
| Keaton Wagler (LAC) | 99% | 29.0<br><sub>17,16,17,26,24</sub> | 16.6<br><sub>9,10,7,14,20</sub> |  | 4.3<br><sub>1,8,2,3,4</sub> |  | 3.4<br><sub>1,1,3,2,1</sub> |  | 1.8<br><sub>0,1,1,1,3</sub> |  | 0.9 | 0.2 | 2.1 | 24.3 |
| Kobe Sanders (LAC) | 91% | 28.7<br><sub>7,14,14,24,26</sub> | 10.9<br><sub>2,6,6,9,6</sub> | 11.5 · –<br><sub>o 44% · u 56%</sub> | 3.5<br><sub>1,1,3,3,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>0,0,1,2,0</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>0,2,2,3,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.2 | 1.4 | 16.7 |
| Brook Lopez (LAC) | 99% | 26.6<br><sub>26,23,27,22,18</sub> | 12.5<br><sub>1,7,0,7,9</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 5.6<br><sub>7,2,2,3,2</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>1,1,2,0,2</sub> |  | 1.6<br><sub>0,0,0,1,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.7 | 1.2 | 1.2 | 19.8 |
| Baba Miller (LAC) | 67% | 24.7<br><sub>-,14,-,16,31</sub> | 10.7<br><sub>-,16,-,4,7</sub> |  | 4.1<br><sub>-,2,-,2,5</sub> |  | 2.4<br><sub>-,0,-,1,3</sub> |  | 0.7<br><sub>-,0,-,0,1</sub> |  | 0.9 | 0.8 | 1.3 | 17.3 |
| Yanic Konan Niederhauser (LAC) | 49% | 23.8<br><sub>-,-,-,-,20</sub> | 8.2<br><sub>-,-,-,-,9</sub> |  | 6.0<br><sub>-,-,-,-,7</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.8 | 1.4 | 1.4 | 15.0 |
| Isaiah Jackson (LAC) | 100% | 23.2<br><sub>22,11,25,17,3</sub> | 10.2<br><sub>10,7,6,4,2</sub> |  | 6.9<br><sub>4,3,6,7,0</sub> |  | 1.9<br><sub>1,0,2,3,0</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 1.2 | 1.3 | 1.2 | 19.0 |
| Gradey Dick (LAC) | 58% | 21.5<br><sub>-,-,-,9,18</sub> | 9.5<br><sub>-,-,-,9,5</sub> |  | 3.4<br><sub>-,-,-,2,0</sub> |  | 1.1<br><sub>-,-,-,0,0</sub> |  | 0.9<br><sub>-,-,-,1,1</sub> |  | 0.8 | 0.2 | 1.0 | 14.0 |
| Zeke Nnaji (LAC) | 52% | 18.9<br><sub>-,4,3,-,-</sub> | 5.9<br><sub>-,3,2,-,-</sub> |  | 4.1<br><sub>-,0,0,-,-</sub> |  | 1.1<br><sub>-,0,0,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.8 | 0.9 | 0.8 | 11.1 |
| Cam Christie (LAC) | 58% | 18.3<br><sub>-,-,-,-,15</sub> | 6.3<br><sub>-,-,-,-,7</sub> |  | 2.7<br><sub>-,-,-,-,1</sub> |  | 1.3<br><sub>-,-,-,-,2</sub> |  | 0.6<br><sub>-,-,-,-,1</sub> |  | 0.7 | 0.2 | 0.8 | 10.4 |
| Nick Martinelli (LAC) | 63% | 16.9<br><sub>-,-,-,3,11</sub> | 5.9<br><sub>-,-,-,0,4</sub> |  | 4.5<br><sub>-,-,-,1,5</sub> |  | 1.7<br><sub>-,-,-,0,3</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.7 | 0.3 | 0.8 | 12.1 |
| Jalen Pickett (LAC) | 38% | 16.5<br><sub>-,-,-,-,12</sub> | 6.6<br><sub>-,-,-,-,8</sub> |  | 2.2<br><sub>-,-,-,-,1</sub> |  | 2.6<br><sub>-,-,-,-,3</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> |  | 0.5 | 0.2 | 0.8 | 11.4 |
| Blake Wesley (LAC) | 52% | 12.9<br><sub>-,-,-,-,-</sub> | 4.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.9 | 8.0 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-20/`._
