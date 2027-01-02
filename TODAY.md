# NBA model · Sat 02 Jan 2027 (US date)

Updated **Sun 03 Jan, 02:59 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2027-01-02/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| DAL @ ATL | player minutes | Walter Clayton Jr. projected 29 min; most in his last 10 games is 23 | minutes 29 vs 16 this season; teammates out: Irving, II, Washington (~78 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander PA over 59.5 (60+) | UTA @ OKC | draftkings | 24.00 | 17.83 | 9.45 | 10.6% | 3.9% | 5.6% | +34.5% | +153.9% | 0.4% |
| Shai Gilgeous-Alexander PA over 54.5 (55+) | UTA @ OKC | draftkings | 13.00 | 10.41 | 6.01 | 16.6% | 7.2% | 9.6% | +24.9% | +116.2% | 0.5% |
| Bam Adebayo PTS over 34.5 (35+) | MIA @ NOP | draftkings | 21.00 | 18.12 | 11.61 | 8.6% | 4.5% | 5.5% | +15.8% | +80.9% | 0.2% |
| Devin Booker PRA over 59.5 (60+) | SAC @ PHX | draftkings | 21.00 | 18.42 | 12.06 | 8.3% | 4.5% | 5.4% | +14.1% | +74.1% | 0.2% |
| Jeremiah Fears AST over 9.5 (10+) | MIA @ NOP | draftkings | 22.00 | 19.31 | 12.71 | 7.9% | 4.2% | 5.2% | +13.9% | +73.1% | 0.2% |
| Nikola Jokic AST over 13.5 (14+) | NYK @ DEN | draftkings | 13.60 | 12.03 | 7.99 | 12.5% | 6.9% | 8.3% | +13.1% | +70.1% | 0.3% |
| Dejounte Murray AST over 7.5 (8+) | SAC @ PHX | draftkings | 15.60 | 13.89 | 9.33 | 10.7% | 6.0% | 7.2% | +12.3% | +67.2% | 0.2% |
| Devin Booker PRA over 54.5 (55+) | SAC @ PHX | draftkings | 12.00 | 10.71 | 7.23 | 13.8% | 7.8% | 9.3% | +12.0% | +66.0% | 0.3% |
| Nikola Jokic AST over 15.5 (16+) | NYK @ DEN | draftkings | 29.00 | 25.97 | 17.65 | 5.7% | 3.2% | 3.9% | +11.6% | +64.3% | 0.1% |
| Donovan Mitchell PRA over 49.5 (50+) | CLE @ CHA | draftkings | 11.60 | 10.42 | 7.09 | 14.1% | 8.1% | 9.6% | +11.4% | +63.6% | 0.3% |
| Damian Lillard AST over 7.5 (8+) | BOS @ POR | draftkings | 18.00 | 16.18 | 11.04 | 9.1% | 5.2% | 6.2% | +11.3% | +63.1% | 0.2% |
| Donovan Mitchell PRA over 54.5 (55+) | CLE @ CHA | draftkings | 21.00 | 18.87 | 12.88 | 7.8% | 4.5% | 5.3% | +11.3% | +63.0% | 0.1% |
| LaMelo Ball PA over 44.5 (45+) | MIN @ IND | draftkings | 16.60 | 14.93 | 10.19 | 9.8% | 5.6% | 6.7% | +11.2% | +62.9% | 0.2% |
| Bam Adebayo PTS over 29.5 (30+) | MIA @ NOP | draftkings | 8.90 | 8.01 | 5.48 | 18.3% | 10.5% | 12.5% | +11.1% | +62.5% | 0.4% |
| Shai Gilgeous-Alexander PA over 49.5 (50+) | UTA @ OKC | draftkings | 6.35 | 5.74 | 3.95 | 25.3% | 14.7% | 17.4% | +10.7% | +60.8% | 0.5% |
| James Harden PA over 39.5 (40+) | CLE @ CHA | draftkings | 15.80 | 14.33 | 9.91 | 10.1% | 5.9% | 7.0% | +10.3% | +59.4% | 0.2% |
| Giannis Antetokounmpo REB over 19.5 (20+) | MIA @ NOP | draftkings | 18.00 | 16.39 | 11.47 | 8.7% | 5.2% | 6.1% | +9.7% | +57.0% | 0.1% |
| Giannis Antetokounmpo REB over 17.5 (18+) | MIA @ NOP | draftkings | 9.50 | 8.66 | 6.06 | 16.5% | 9.8% | 11.6% | +9.7% | +56.9% | 0.3% |
| Jeremiah Fears AST over 7.5 (8+) | MIA @ NOP | draftkings | 7.60 | 6.94 | 4.86 | 20.6% | 12.3% | 14.4% | +9.5% | +56.2% | 0.4% |
| LaMelo Ball PTS over 39.5 (40+) | MIN @ IND | draftkings | 26.00 | 23.75 | 16.64 | 6.0% | 3.6% | 4.2% | +9.5% | +56.2% | 0.1% |
| Kingston Flemings AST over 9.5 (10+) | DAL @ ATL | draftkings | 9.00 | 8.23 | 5.79 | 17.3% | 10.4% | 12.2% | +9.3% | +55.4% | 0.3% |
| Stephen Curry PA over 49.5 (50+) | BKN @ GSW | draftkings | 21.00 | 19.42 | 13.93 | 7.2% | 4.5% | 5.1% | +8.1% | +50.8% | 0.1% |
| James Harden PRA over 44.5 (45+) | CLE @ CHA | draftkings | 14.80 | 13.70 | 9.85 | 10.2% | 6.3% | 7.3% | +8.0% | +50.2% | 0.1% |
| LaMelo Ball PRA over 49.5 (50+) | MIN @ IND | draftkings | 14.20 | 13.16 | 9.48 | 10.5% | 6.6% | 7.6% | +7.9% | +49.8% | 0.1% |
| Donovan Mitchell PR over 44.5 (45+) | CLE @ CHA | draftkings | 12.20 | 11.34 | 8.20 | 12.2% | 7.7% | 8.8% | +7.6% | +48.8% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Ja Morant PTS over 19.5 (20+) | BOS @ POR | draftkings | 3.84 | Ja Morant | void | 38.1% | +6.3% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Myron Gardner REB under 5.5 | MIA @ NOP | draftkings | 1.84 | 1.73 | 1.27 | 78.5% | 50.8% | 57.9% | +6.5% | +44.4% | 1.9% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| CLE @ CHA | Sun 03 Jan 05:00 | 109.9–113.6 | CLE 40% | 2.52 / 1.66 | CHA -3.5 | 223.5 | CHA +1.5 covers 63%; o216.5 64% |
| NYK @ DEN | Sun 03 Jan 09:00 | 111.1–114.3 | NYK 41% | 2.44 / 1.70 | DEN -3.5 | 225.5 | DEN -3.5 covers 50%; o226.5 47% |
| MIN @ IND | Sun 03 Jan 11:00 | 113.8–116.5 | MIN 42% | 2.36 / 1.73 | IND -2.5 | 230.5 | IND +2.5 covers 64%; o227.5 56% |
| MIA @ NOP | Sun 03 Jan 11:00 | 119.6–113.3 | MIA 67% | 1.49 / 3.06 | NOP +6.5 | 232.5 | NOP +6.5 covers 50%; o231.5 52% |
| DAL @ ATL | Sun 03 Jan 11:30 | 109.0–116.9 | DAL 29% | 3.49 / 1.40 | ATL -7.5 | 225.5 | ATL -6.5 covers 54%; o224.5 53% |
| LAL @ CHI | Sun 03 Jan 12:00 | 116.4–113.4 | LAL 59% | 1.70 / 2.42 | CHI +3.5 | 229.5 | CHI +7.5 covers 63%; o231.5 46% |
| UTA @ OKC | Sun 03 Jan 12:00 | 106.7–124.6 | UTA 10% | 9.75 / 1.11 | OKC -17.5 | 231.5 | OKC -12.5 covers 65%; o227.5 58% |
| BKN @ GSW | Sun 03 Jan 12:30 | 108.8–113.4 | BKN 38% | 2.66 / 1.60 | GSW -4.5 | 221.5 | GSW -7.5 covers 41%; o225.5 42% |
| SAC @ PHX | Sun 03 Jan 13:00 | 105.0–118.8 | SAC 16% | 6.10 / 1.20 | PHX -13.5 | 223.5 | PHX -13.5 covers 51%; o225.5 46% |
| BOS @ POR | Sun 03 Jan 14:00 | 110.6–109.0 | BOS 54% | 1.84 / 2.19 | POR +1.5 | 219.5 | POR +1.5 covers 49%; o222.5 44% |

### CLE @ CHA
Out: PJ Hall (CHA), Kon Knueppel (CHA), Coby White (CHA), Norchad Omier (CLE), Nae'Qwan Tomlin (CLE)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dennis Schroder RA under 8.5 | CLE @ CHA | draftkings | 1.78 | 1.77 | 1.48 | 67.6% | 52.7% | 56.5% | +0.4% | +20.0% | 0.1% |
| Dennis Schroder PR under 14.5 | CLE @ CHA | draftkings | 1.89 | 1.89 | 1.58 | 63.4% | 49.4% | 53.0% | +0.3% | +20.1% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.9–113.6 | CLE 40% | 2.52 / 1.66 | CHA -3.5 | 223.5 | CHA +1.5 covers 63%; o216.5 64% |
| Expected (weighted by chance each plays) | 110.9–112.9 | CLE 44% | 2.26 / 1.79 | CHA -2.5 | 223.5 | CHA +1.5 covers 59%; o216.5 66% |
| if Jarrett Allen plays | 110.6–112.9 | CLE 44% | 2.30 / 1.77 | CHA -2.5 | 223.5 | CHA +1.5 covers 59%; o216.5 64% |
| if Craig Porter Jr. plays | 110.8–113.6 | CLE 42% | 2.38 / 1.72 | CHA -3.5 | 224.5 | CHA +1.5 covers 61%; o216.5 66% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jarrett Allen (CLE) | Questionable | 55% | 30.8 | 12.3 | 7.9 | 1.8 | 0.0 | 0.9 | 1.0 | 1.1 | 22.0 | full tables below |
| Jaylon Tyson (CLE) | Questionable | 55% | 18.9 | 6.4 | 3.0 | 1.4 | 0.8 | 0.5 | 0.2 | 0.8 | 10.8 | small |
| Craig Porter Jr. (CLE) | Questionable | 55% | 20.6 | 4.5 | 3.8 | 3.0 | 0.3 | 0.9 | 0.6 | 0.9 | 11.3 | full tables below |

<details><summary>CLE players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Mitchell | 99% | 38.1<br><sub>35,34,37,36,35</sub> | 28.5<br><sub>18,21,34,24,42</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>4,2,4,3,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 5.8<br><sub>7,6,5,5,9</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>2,2,5,2,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.6 | 0.3 | 2.6 | 38.6 |
| James Harden | 99% | 37.9<br><sub>35,36,36,36,36</sub> | 21.4<br><sub>17,26,29,24,19</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>2,2,5,5,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 7.2<br><sub>7,11,7,4,6</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>3,5,2,3,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.5 | 3.1 | 33.1 |
| Evan Mobley | 99% | 36.1<br><sub>36,33,33,34,32</sub> | 16.8<br><sub>22,14,17,21,21</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 8.2<br><sub>12,10,6,8,10</sub> | 8.5<br><sub>o 43% · u 57%</sub> | 3.7<br><sub>3,4,4,5,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>4,0,0,2,0</sub> | 0.5<br><sub>o 68% · u 32%</sub> | 0.8 | 1.3 | 1.4 | 28.7 |
| Sam Merrill | 99% | 33.3<br><sub>34,30,29,32,31</sub> | 11.0<br><sub>26,8,10,15,8</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>2,1,8,6,6</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.6<br><sub>2,3,2,3,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.2<br><sub>8,2,2,5,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.2 | 0.7 | 17.2 |
| Peyton Watson | 98% | 31.0<br><sub>-,25,23,30,28</sub> | 12.6<br><sub>-,13,3,17,7</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>-,5,3,5,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>-,2,0,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.4<br><sub>-,1,1,3,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.9 | 1.1 | 1.2 | 19.2 |
| Meleek Thomas | 99% | 23.6<br><sub>18,20,17,6,19</sub> | 10.0<br><sub>5,5,9,2,14</sub> |  | 2.9<br><sub>4,3,1,2,3</sub> |  | 1.9<br><sub>3,1,5,0,1</sub> |  | 1.6<br><sub>1,1,1,0,3</sub> |  | 0.9 | 0.2 | 0.9 | 14.7 |
| Thomas Bryant | 88% | 17.1<br><sub>17,15,12,11,6</sub> | 6.9<br><sub>8,11,0,2,2</sub> |  | 4.0<br><sub>2,6,4,1,2</sub> |  | 0.8<br><sub>0,0,1,0,1</sub> |  | 0.9<br><sub>2,2,0,0,0</sub> |  | 0.4 | 0.4 | 0.5 | 11.7 |
| Tyrese Proctor | 67% | 16.6<br><sub>-,-,2,12,1</sub> | 5.8<br><sub>-,-,0,5,0</sub> |  | 2.0<br><sub>-,-,0,1,0</sub> |  | 1.6<br><sub>-,-,1,0,0</sub> |  | 0.7<br><sub>-,-,0,1,0</sub> |  | 0.5 | 0.1 | 0.6 | 9.5 |
| Mario Hezonja | 48% | 15.3<br><sub>-,-,-,-,1</sub> | 6.1<br><sub>-,-,-,-,0</sub> |  | 3.9<br><sub>-,-,-,-,0</sub> |  | 1.2<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 11.1 |
| Khalifa Diop | 47% | 7.9<br><sub>-,-,1,-,-</sub> | 2.7<br><sub>-,-,0,-,-</sub> |  | 1.8<br><sub>-,-,1,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.6 | 5.1 |

</details>

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid | 99% | 34.1<br><sub>36,34,-,31,40</sub> | 19.4<br><sub>23,31,-,20,15</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 8.4<br><sub>9,10,-,10,7</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>4,3,-,5,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>6,3,-,4,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.9 | 2.7 | 31.0 |
| Brandon Miller | 99% | 32.5<br><sub>39,36,36,26,37</sub> | 22.3<br><sub>35,19,33,18,14</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>3,5,5,7,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 3.8<br><sub>3,7,4,4,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>4,2,4,2,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.5 | 2.3 | 30.9 |
| Grayson Allen | 99% | 28.7<br><sub>8,-,34,26,29</sub> | 14.8<br><sub>0,-,24,11,18</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>1,-,6,4,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.4<br><sub>1,-,2,3,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 2.7<br><sub>0,-,4,3,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.2 | 1.6 | 21.2 |
| Moussa Diabate | 97% | 26.8<br><sub>-,-,-,31,23</sub> | 9.6<br><sub>-,-,-,12,8</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 8.6<br><sub>-,-,-,5,6</sub> | 9.5<br><sub>o 43% · u 57%</sub> | 2.4<br><sub>-,-,-,3,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.8 | 0.8 | 1.3 | 20.5 |
| Dennis Schroder | 96% | 26.0<br><sub>26,33,34,28,27</sub> | 10.7<br><sub>19,20,17,13,7</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>3,2,2,4,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 4.7<br><sub>4,5,7,5,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>3,3,1,1,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.8 | 0.1 | 1.8 | 18.0 |
| Christian Anderson | 99% | 21.9<br><sub>23,26,20,25,26</sub> | 9.8<br><sub>2,6,7,18,14</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>2,1,1,0,3</sub> |  | 3.3<br><sub>6,1,6,1,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>0,2,1,3,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.6 | 0.2 | 1.4 | 15.5 |
| Grant Williams | 98% | 21.1<br><sub>26,24,31,23,-</sub> | 8.1<br><sub>20,3,19,2,-</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>1,3,6,2,-</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>1,1,0,1,-</sub> |  | 1.2<br><sub>3,1,4,0,-</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.6 | 0.5 | 1.0 | 12.4 |
| Sion James | 88% | 18.0<br><sub>9,20,15,24,19</sub> | 5.4<br><sub>4,15,8,6,6</sub> |  | 2.8<br><sub>1,2,2,7,1</sub> |  | 1.8<br><sub>3,1,1,0,0</sub> |  | 0.7<br><sub>0,3,2,0,1</sub> |  | 0.6 | 0.1 | 0.7 | 10.0 |
| Ryan Kalkbrenner | 99% | 16.7<br><sub>31,26,28,12,12</sub> | 4.8<br><sub>7,3,6,2,0</sub> |  | 4.5<br><sub>9,5,4,3,2</sub> |  | 1.3<br><sub>6,4,1,3,1</sub> |  | 0.0<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.9 | 0.7 | 10.6 |
| Tidjane Salaun | 91% | 13.9<br><sub>15,12,16,8,17</sub> | 5.6<br><sub>6,0,11,0,6</sub> |  | 3.1<br><sub>2,4,5,2,6</sub> |  | 0.7<br><sub>0,2,0,1,0</sub> |  | 0.8<br><sub>2,0,3,0,2</sub> |  | 0.4 | 0.3 | 0.6 | 9.4 |
| Royce O'Neale | 52% | 11.1<br><sub>-,14,6,-,6</sub> | 3.4<br><sub>-,8,0,-,3</sub> |  | 1.7<br><sub>-,0,0,-,0</sub> |  | 0.7<br><sub>-,1,0,-,0</sub> |  | 0.5<br><sub>-,2,0,-,1</sub> |  | 0.4 | 0.1 | 0.4 | 5.8 |
| Kylan Boswell | 30% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Hannes Steinbach | 80% | 8.7<br><sub>14,16,19,4,2</sub> | 3.1<br><sub>6,6,4,0,2</sub> |  | 2.8<br><sub>4,5,7,2,1</sub> |  | 0.5<br><sub>1,0,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.3 | 0.4 | 6.3 |
| Liam McNeeley | 58% | 6.4<br><sub>1,-,-,3,2</sub> | 2.7<br><sub>0,-,-,0,0</sub> |  | 1.1<br><sub>0,-,-,0,1</sub> |  | 0.5<br><sub>0,-,-,0,1</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.0 | 0.3 | 4.4 |

</details>

<details><summary>if Jarrett Allen plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid (CHA) | 99% | 34.1<br><sub>36,34,-,31,40</sub> | 19.3<br><sub>23,31,-,20,15</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 8.4<br><sub>9,10,-,10,7</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>4,3,-,5,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.7<br><sub>6,3,-,4,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.9 | 2.7 | 30.8 |
| Brandon Miller (CHA) | 99% | 32.5<br><sub>39,36,36,26,37</sub> | 22.2<br><sub>35,19,33,18,14</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>3,5,5,7,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 3.9<br><sub>3,7,4,4,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>4,2,4,2,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.5 | 2.3 | 30.9 |
| Grayson Allen (CHA) | 99% | 28.7<br><sub>8,-,34,26,29</sub> | 14.8<br><sub>0,-,24,11,18</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>1,-,6,4,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.4<br><sub>1,-,2,3,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 2.7<br><sub>0,-,4,3,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.2 | 1.6 | 21.2 |
| Moussa Diabate (CHA) | 97% | 26.8<br><sub>-,-,-,31,23</sub> | 9.5<br><sub>-,-,-,12,8</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 8.6<br><sub>-,-,-,5,6</sub> | 9.5<br><sub>o 43% · u 57%</sub> | 2.4<br><sub>-,-,-,3,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.8 | 0.8 | 1.3 | 20.5 |
| Dennis Schroder (CHA) | 96% | 26.0<br><sub>26,33,34,28,27</sub> | 10.7<br><sub>19,20,17,13,7</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>3,2,2,4,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 4.7<br><sub>4,5,7,5,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>3,3,1,1,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.8 | 0.1 | 1.8 | 18.0 |
| Christian Anderson (CHA) | 99% | 21.9<br><sub>23,26,20,25,26</sub> | 9.8<br><sub>2,6,7,18,14</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>2,1,1,0,3</sub> |  | 3.4<br><sub>6,1,6,1,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>0,2,1,3,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.2 | 1.3 | 15.4 |
| Grant Williams (CHA) | 98% | 21.1<br><sub>26,24,31,23,-</sub> | 8.0<br><sub>20,3,19,2,-</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>1,3,6,2,-</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>1,1,0,1,-</sub> |  | 1.2<br><sub>3,1,4,0,-</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.6 | 0.5 | 1.0 | 12.4 |
| Sion James (CHA) | 88% | 18.1<br><sub>9,20,15,24,19</sub> | 5.3<br><sub>4,15,8,6,6</sub> |  | 2.8<br><sub>1,2,2,7,1</sub> |  | 1.8<br><sub>3,1,1,0,0</sub> |  | 0.7<br><sub>0,3,2,0,1</sub> |  | 0.6 | 0.1 | 0.7 | 10.0 |
| Ryan Kalkbrenner (CHA) | 99% | 16.7<br><sub>31,26,28,12,12</sub> | 4.8<br><sub>7,3,6,2,0</sub> |  | 4.5<br><sub>9,5,4,3,2</sub> |  | 1.3<br><sub>6,4,1,3,1</sub> |  | 0.0<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.9 | 0.7 | 10.6 |
| Tidjane Salaun (CHA) | 91% | 13.9<br><sub>15,12,16,8,17</sub> | 5.5<br><sub>6,0,11,0,6</sub> |  | 3.1<br><sub>2,4,5,2,6</sub> |  | 0.7<br><sub>0,2,0,1,0</sub> |  | 0.8<br><sub>2,0,3,0,2</sub> |  | 0.4 | 0.3 | 0.5 | 9.4 |
| Royce O'Neale (CHA) | 52% | 11.1<br><sub>-,14,6,-,6</sub> | 3.4<br><sub>-,8,0,-,3</sub> |  | 1.7<br><sub>-,0,0,-,0</sub> |  | 0.7<br><sub>-,1,0,-,0</sub> |  | 0.5<br><sub>-,2,0,-,1</sub> |  | 0.4 | 0.1 | 0.4 | 5.8 |
| Hannes Steinbach (CHA) | 80% | 8.7<br><sub>14,16,19,4,2</sub> | 3.1<br><sub>6,6,4,0,2</sub> |  | 2.8<br><sub>4,5,7,2,1</sub> |  | 0.5<br><sub>1,0,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.3 | 0.4 | 6.4 |
| Kylan Boswell (CHA) | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Liam McNeeley (CHA) | 58% | 6.4<br><sub>1,-,-,3,2</sub> | 2.6<br><sub>0,-,-,0,0</sub> |  | 1.1<br><sub>0,-,-,0,1</sub> |  | 0.5<br><sub>0,-,-,0,1</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.0 | 0.3 | 4.3 |
| Donovan Mitchell (CLE) | 99% | 37.2<br><sub>35,34,37,36,35</sub> | 27.1<br><sub>18,21,34,24,42</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>4,2,4,3,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 5.7<br><sub>7,6,5,5,9</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>2,2,5,2,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.5 | 0.3 | 2.7 | 37.0 |
| James Harden (CLE) | 99% | 37.0<br><sub>35,36,36,36,36</sub> | 20.3<br><sub>17,26,29,24,19</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>2,2,5,5,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 7.1<br><sub>7,11,7,4,6</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>3,5,2,3,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.5 | 3.1 | 31.8 |
| Evan Mobley (CLE) | 99% | 34.9<br><sub>36,33,33,34,32</sub> | 16.1<br><sub>22,14,17,21,21</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 8.0<br><sub>12,10,6,8,10</sub> | 8.5<br><sub>o 43% · u 57%</sub> | 3.5<br><sub>3,4,4,5,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>4,0,0,2,0</sub> | 0.5<br><sub>o 68% · u 32%</sub> | 0.7 | 1.3 | 1.4 | 27.6 |
| Jarrett Allen (CLE) | 100% | 30.8<br><sub>32,26,31,27,30</sub> | 12.3<br><sub>11,19,16,10,17</sub> | 11.5 · – | 7.9<br><sub>11,11,10,6,7</sub> | 7.5 | 1.8<br><sub>5,2,2,4,0</sub> | 1.5 | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.0 | 1.1 | 22.0 |
| Sam Merrill (CLE) | 99% | 30.8<br><sub>34,30,29,32,31</sub> | 10.1<br><sub>26,8,10,15,8</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>2,1,8,6,6</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>2,3,2,3,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.0<br><sub>8,2,2,5,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.2 | 0.7 | 15.7 |
| Peyton Watson (CLE) | 98% | 28.0<br><sub>-,25,23,30,28</sub> | 10.9<br><sub>-,13,3,17,7</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>-,5,3,5,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>-,2,0,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>-,1,1,3,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.9 | 0.9 | 1.2 | 16.8 |
| Meleek Thomas (CLE) | 99% | 19.2<br><sub>18,20,17,6,19</sub> | 8.2<br><sub>5,5,9,2,14</sub> |  | 2.3<br><sub>4,3,1,2,3</sub> |  | 1.5<br><sub>3,1,5,0,1</sub> |  | 1.2<br><sub>1,1,1,0,3</sub> |  | 0.7 | 0.1 | 0.8 | 12.1 |
| Thomas Bryant (CLE) | 88% | 12.9<br><sub>17,15,12,11,6</sub> | 5.3<br><sub>8,11,0,2,2</sub> |  | 3.0<br><sub>2,6,4,1,2</sub> |  | 0.6<br><sub>0,0,1,0,1</sub> |  | 0.6<br><sub>2,2,0,0,0</sub> |  | 0.3 | 0.3 | 0.4 | 8.9 |
| Tyrese Proctor (CLE) | 67% | 11.9<br><sub>-,-,2,12,1</sub> | 4.0<br><sub>-,-,0,5,0</sub> |  | 1.4<br><sub>-,-,0,1,0</sub> |  | 1.2<br><sub>-,-,1,0,0</sub> |  | 0.4<br><sub>-,-,0,1,0</sub> |  | 0.3 | 0.1 | 0.5 | 6.6 |
| Mario Hezonja (CLE) | 48% | 10.9<br><sub>-,-,-,-,1</sub> | 4.3<br><sub>-,-,-,-,0</sub> |  | 2.8<br><sub>-,-,-,-,0</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 7.9 |
| Khalifa Diop (CLE) | 47% | 5.7<br><sub>-,-,1,-,-</sub> | 2.0<br><sub>-,-,0,-,-</sub> |  | 1.2<br><sub>-,-,1,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 3.6 |

</details>

<details><summary>if Craig Porter Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Naz Reid (CHA) | 99% | 34.1<br><sub>36,34,-,31,40</sub> | 19.5<br><sub>23,31,-,20,15</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 8.4<br><sub>9,10,-,10,7</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>4,3,-,5,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.7<br><sub>6,3,-,4,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.9 | 2.7 | 31.0 |
| Brandon Miller (CHA) | 99% | 32.6<br><sub>39,36,36,26,37</sub> | 22.4<br><sub>35,19,33,18,14</sub> | 21.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>3,5,5,7,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 3.9<br><sub>3,7,4,4,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>4,2,4,2,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.5 | 2.3 | 31.0 |
| Grayson Allen (CHA) | 99% | 28.6<br><sub>8,-,34,26,29</sub> | 14.7<br><sub>0,-,24,11,18</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>1,-,6,4,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.4<br><sub>1,-,2,3,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 2.7<br><sub>0,-,4,3,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.2 | 1.6 | 21.2 |
| Moussa Diabate (CHA) | 97% | 26.8<br><sub>-,-,-,31,23</sub> | 9.4<br><sub>-,-,-,12,8</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 8.5<br><sub>-,-,-,5,6</sub> | 9.5<br><sub>o 43% · u 57%</sub> | 2.4<br><sub>-,-,-,3,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.8 | 0.8 | 1.3 | 20.4 |
| Dennis Schroder (CHA) | 96% | 26.0<br><sub>26,33,34,28,27</sub> | 10.7<br><sub>19,20,17,13,7</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>3,2,2,4,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 4.6<br><sub>4,5,7,5,3</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.1<br><sub>3,3,1,1,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.8 | 0.1 | 1.8 | 18.0 |
| Christian Anderson (CHA) | 99% | 21.8<br><sub>23,26,20,25,26</sub> | 9.8<br><sub>2,6,7,18,14</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>2,1,1,0,3</sub> |  | 3.3<br><sub>6,1,6,1,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>0,2,1,3,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.2 | 1.3 | 15.4 |
| Grant Williams (CHA) | 98% | 21.0<br><sub>26,24,31,23,-</sub> | 8.0<br><sub>20,3,19,2,-</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>1,3,6,2,-</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>1,1,0,1,-</sub> |  | 1.2<br><sub>3,1,4,0,-</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.6 | 0.5 | 1.0 | 12.3 |
| Sion James (CHA) | 88% | 18.0<br><sub>9,20,15,24,19</sub> | 5.3<br><sub>4,15,8,6,6</sub> |  | 2.8<br><sub>1,2,2,7,1</sub> |  | 1.8<br><sub>3,1,1,0,0</sub> |  | 0.7<br><sub>0,3,2,0,1</sub> |  | 0.6 | 0.1 | 0.7 | 9.9 |
| Ryan Kalkbrenner (CHA) | 99% | 16.8<br><sub>31,26,28,12,12</sub> | 4.8<br><sub>7,3,6,2,0</sub> |  | 4.5<br><sub>9,5,4,3,2</sub> |  | 1.3<br><sub>6,4,1,3,1</sub> |  | 0.0<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.9 | 0.7 | 10.7 |
| Tidjane Salaun (CHA) | 91% | 13.9<br><sub>15,12,16,8,17</sub> | 5.6<br><sub>6,0,11,0,6</sub> |  | 3.1<br><sub>2,4,5,2,6</sub> |  | 0.7<br><sub>0,2,0,1,0</sub> |  | 0.8<br><sub>2,0,3,0,2</sub> |  | 0.4 | 0.3 | 0.5 | 9.4 |
| Royce O'Neale (CHA) | 52% | 11.2<br><sub>-,14,6,-,6</sub> | 3.4<br><sub>-,8,0,-,3</sub> |  | 1.7<br><sub>-,0,0,-,0</sub> |  | 0.8<br><sub>-,1,0,-,0</sub> |  | 0.5<br><sub>-,2,0,-,1</sub> |  | 0.4 | 0.1 | 0.4 | 5.9 |
| Kylan Boswell (CHA) | 30% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Hannes Steinbach (CHA) | 80% | 8.5<br><sub>14,16,19,4,2</sub> | 3.0<br><sub>6,6,4,0,2</sub> |  | 2.7<br><sub>4,5,7,2,1</sub> |  | 0.5<br><sub>1,0,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.3 | 0.4 | 6.2 |
| Liam McNeeley (CHA) | 58% | 6.3<br><sub>1,-,-,3,2</sub> | 2.7<br><sub>0,-,-,0,0</sub> |  | 1.1<br><sub>0,-,-,0,1</sub> |  | 0.5<br><sub>0,-,-,0,1</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.0 | 0.3 | 4.3 |
| Donovan Mitchell (CLE) | 99% | 37.3<br><sub>35,34,37,36,35</sub> | 28.0<br><sub>18,21,34,24,42</sub> | 25.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>4,2,4,3,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 5.5<br><sub>7,6,5,5,9</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>2,2,5,2,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.6 | 0.3 | 2.7 | 37.9 |
| James Harden (CLE) | 99% | 37.2<br><sub>35,36,36,36,36</sub> | 21.3<br><sub>17,26,29,24,19</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>2,2,5,5,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 7.0<br><sub>7,11,7,4,6</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>3,5,2,3,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.5 | 3.1 | 32.8 |
| Evan Mobley (CLE) | 99% | 35.4<br><sub>36,33,33,34,32</sub> | 17.4<br><sub>22,14,17,21,21</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 8.2<br><sub>12,10,6,8,10</sub> | 8.5<br><sub>o 43% · u 57%</sub> | 3.5<br><sub>3,4,4,5,4</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>4,0,0,2,0</sub> | 0.5<br><sub>o 68% · u 32%</sub> | 0.8 | 1.3 | 1.4 | 29.1 |
| Sam Merrill (CLE) | 99% | 31.6<br><sub>34,30,29,32,31</sub> | 10.7<br><sub>26,8,10,15,8</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>2,1,8,6,6</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>2,3,2,3,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.1<br><sub>8,2,2,5,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.2 | 0.7 | 16.4 |
| Peyton Watson (CLE) | 98% | 29.1<br><sub>-,25,23,30,28</sub> | 11.9<br><sub>-,13,3,17,7</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>-,5,3,5,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>-,2,0,2,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>-,1,1,3,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.9 | 1.0 | 1.2 | 18.1 |
| Craig Porter Jr. (CLE) | 100% | 20.6<br><sub>29,20,20,18,22</sub> | 4.5<br><sub>0,8,5,0,5</sub> | 3.5 · – | 3.8<br><sub>8,3,3,2,4</sub> | 3.5 | 3.0<br><sub>3,3,1,1,4</sub> | 2.5 | 0.3<br><sub>0,2,1,0,1</sub> |  | 0.9 | 0.6 | 0.9 | 11.3 |
| Meleek Thomas (CLE) | 99% | 19.9<br><sub>18,20,17,6,19</sub> | 8.7<br><sub>5,5,9,2,14</sub> |  | 2.4<br><sub>4,3,1,2,3</sub> |  | 1.5<br><sub>3,1,5,0,1</sub> |  | 1.3<br><sub>1,1,1,0,3</sub> |  | 0.7 | 0.1 | 0.8 | 12.6 |
| Thomas Bryant (CLE) | 88% | 14.7<br><sub>17,15,12,11,6</sub> | 6.0<br><sub>8,11,0,2,2</sub> |  | 3.4<br><sub>2,6,4,1,2</sub> |  | 0.7<br><sub>0,0,1,0,1</sub> |  | 0.7<br><sub>2,2,0,0,0</sub> |  | 0.3 | 0.4 | 0.4 | 10.1 |
| Tyrese Proctor (CLE) | 67% | 13.6<br><sub>-,-,2,12,1</sub> | 4.7<br><sub>-,-,0,5,0</sub> |  | 1.7<br><sub>-,-,0,1,0</sub> |  | 1.3<br><sub>-,-,1,0,0</sub> |  | 0.5<br><sub>-,-,0,1,0</sub> |  | 0.4 | 0.1 | 0.5 | 7.6 |
| Mario Hezonja (CLE) | 48% | 12.8<br><sub>-,-,-,-,1</sub> | 5.2<br><sub>-,-,-,-,0</sub> |  | 3.2<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 9.3 |
| Khalifa Diop (CLE) | 47% | 6.5<br><sub>-,-,1,-,-</sub> | 2.4<br><sub>-,-,0,-,-</sub> |  | 1.4<br><sub>-,-,1,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 4.3 |

</details>


### NYK @ DEN
Out: Kris Dunn (DEN), Rui Hachimura (DEN), Spencer Jones (DEN), Derrick Jones Jr. (DEN), Jordan Clarkson (NYK), Mohamed Diawara (NYK), Miles McBride (NYK)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trevon Brazile REB under 5.5 | NYK @ DEN | draftkings | 2.06 | 2.04 | 1.69 | 59.3% | 45.4% | 48.9% | +0.8% | +22.2% | 0.2% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.1–114.3 | NYK 41% | 2.44 / 1.70 | DEN -3.5 | 225.5 | DEN -3.5 covers 50%; o226.5 47% |
| Expected (weighted by chance each plays) | 112.2–114.2 | NYK 45% | 2.22 / 1.82 | DEN -2.5 | 226.5 | DEN -3.5 covers 46%; o226.5 49% |
| if OG Anunoby plays | 112.5–114.0 | NYK 46% | 2.19 / 1.84 | DEN -1.5 | 226.5 | DEN -3.5 covers 45%; o226.5 50% |
| if Landry Shamet plays | 112.4–114.5 | NYK 44% | 2.28 / 1.78 | DEN -2.5 | 226.5 | DEN -3.5 covers 47%; o226.5 50% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| OG Anunoby (NYK) | Questionable | 55% | 35.2 | 17.6 | 5.5 | 2.3 | 2.4 | 1.3 | 0.8 | 1.6 | 25.4 | full tables below |
| Tyler Nickel (NYK) | Day-To-Day | 70% | 8.6 | 3.3 | 0.3 | 0.6 | 0.4 | 0.4 | 0.2 | 0.3 | 4.1 | small |
| Landry Shamet (NYK) | Doubtful | 20% | 28.4 | 10.9 | 2.8 | 1.7 | 1.9 | 0.7 | 0.2 | 0.8 | 15.4 | full tables below |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 38.2<br><sub>38,38,36,39,37</sub> | 27.9<br><sub>29,32,27,23,24</sub> | 25.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>2,7,3,4,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 7.2<br><sub>7,5,7,6,6</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>2,1,1,1,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.2 | 2.9 | 38.4 |
| Mikal Bridges | 99% | 36.8<br><sub>40,38,36,33,37</sub> | 16.8<br><sub>27,0,27,14,15</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 3.9<br><sub>1,6,0,1,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>4,5,2,0,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.4<br><sub>7,0,3,2,5</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.6 | 1.5 | 24.6 |
| Karl-Anthony Towns | 99% | 35.8<br><sub>38,35,35,37,32</sub> | 23.6<br><sub>22,15,24,20,24</sub> | 20.5 · –<br><sub>o 52% · u 48%</sub> | 13.5<br><sub>15,11,13,13,20</sub> | 12.5<br><sub>o 54% · u 46%</sub> | 4.7<br><sub>3,2,4,8,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>0,1,2,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.8 | 2.8 | 41.9 |
| Josh Hart | 99% | 35.7<br><sub>41,33,35,35,34</sub> | 11.8<br><sub>11,17,3,15,9</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 7.5<br><sub>7,10,11,7,2</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 5.5<br><sub>9,3,6,6,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>1,3,1,3,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.3 | 0.3 | 1.8 | 24.9 |
| Pacome Dadiet | 88% | 22.0<br><sub>17,10,6,3,31</sub> | 8.6<br><sub>2,4,2,0,12</sub> |  | 2.7<br><sub>1,1,1,0,1</sub> |  | 1.4<br><sub>1,0,0,0,2</sub> |  | 1.2<br><sub>0,0,0,0,2</sub> |  | 0.7 | 0.2 | 0.7 | 12.7 |
| Jose Alvarado | 93% | 21.6<br><sub>16,24,16,13,17</sub> | 8.1<br><sub>6,9,7,2,4</sub> |  | 2.5<br><sub>1,3,2,2,1</sub> |  | 3.1<br><sub>0,1,4,5,1</sub> |  | 1.1<br><sub>2,1,1,0,0</sub> |  | 0.9 | 0.2 | 1.1 | 13.6 |
| James Wiseman | 93% | 21.1<br><sub>8,10,13,8,28</sub> | 8.0<br><sub>5,2,2,6,11</sub> |  | 6.8<br><sub>2,2,5,2,7</sub> |  | 0.8<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.8 | 1.1 | 15.5 |
| Tyler Kolek | 76% | 16.2<br><sub>10,2,1,-,5</sub> | 5.8<br><sub>0,0,0,-,0</sub> |  | 1.9<br><sub>2,1,0,-,0</sub> |  | 3.7<br><sub>2,1,0,-,0</sub> |  | 0.7<br><sub>0,0,0,-,0</sub> |  | 0.5 | 0.1 | 0.8 | 11.4 |
| Dalton Knecht | 58% | 14.8<br><sub>-,-,1,-,3</sub> | 5.8<br><sub>-,-,0,-,0</sub> |  | 2.4<br><sub>-,-,0,-,0</sub> |  | 0.7<br><sub>-,-,0,-,0</sub> |  | 0.8<br><sub>-,-,0,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 8.9 |
| Andre Drummond | 52% | 14.1<br><sub>2,-,-,-,5</sub> | 4.3<br><sub>0,-,-,-,0</sub> |  | 6.0<br><sub>0,-,-,-,0</sub> |  | 0.8<br><sub>0,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.5 | 0.5 | 0.7 | 11.1 |
| Jaden Akins | 38% | 9.1<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 1.2 |

</details>

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 38.0<br><sub>30,37,37,37,37</sub> | 25.6<br><sub>39,27,38,19,32</sub> | 25.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>7,3,4,4,4</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 6.3<br><sub>7,7,3,9,8</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.9<br><sub>8,5,4,1,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.7 | 2.8 | 36.4 |
| Nikola Jokic | 99% | 37.0<br><sub>30,36,30,36,30</sub> | 23.9<br><sub>14,22,24,32,19</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 10.8<br><sub>6,14,7,7,10</sub> | 10.5<br><sub>o 47% · u 53%</sub> | 9.2<br><sub>10,14,12,2,3</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>2,0,1,4,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.7 | 3.8 | 43.9 |
| Christian Braun | 99% | 34.4<br><sub>18,30,20,35,37</sub> | 12.7<br><sub>9,13,9,16,16</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>2,3,4,4,6</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>2,0,2,3,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>1,1,1,4,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.4 | 1.1 | 20.0 |
| Cameron Johnson | 99% | 33.1<br><sub>20,32,28,25,35</sub> | 14.3<br><sub>11,15,6,0,27</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 4.3<br><sub>5,5,3,1,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>4,2,2,1,6</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>1,1,1,0,4</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.0 | 0.3 | 1.1 | 21.1 |
| Julian Strawther | 97% | 25.1<br><sub>21,25,25,26,22</sub> | 12.8<br><sub>15,19,18,9,16</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>6,3,3,1,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>2,2,3,3,0</sub> |  | 1.9<br><sub>3,2,1,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.2 | 1.2 | 17.9 |
| Trevon Brazile | 99% | 22.5<br><sub>-,-,-,-,-</sub> | 6.7<br><sub>-,-,-,-,-</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 5.1<br><sub>-,-,-,-,-</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.7 | 0.7 | 12.4 |
| Marvin Bagley III | 99% | 20.2<br><sub>14,12,15,18,19</sub> | 8.4<br><sub>2,6,6,8,6</sub> |  | 5.6<br><sub>3,3,5,6,6</sub> |  | 0.9<br><sub>1,1,0,1,1</sub> |  | 0.4<br><sub>0,0,0,0,1</sub> |  | 0.4 | 0.8 | 0.7 | 14.9 |
| Bryce Hopkins | 76% | 17.9<br><sub>-,9,14,15,16</sub> | 5.0<br><sub>-,4,4,2,1</sub> |  | 3.9<br><sub>-,5,7,6,2</sub> |  | 0.5<br><sub>-,0,0,0,1</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 9.4 |
| Ryan Nembhard | 80% | 12.6<br><sub>5,-,4,3,8</sub> | 4.2<br><sub>1,-,7,0,2</sub> |  | 1.2<br><sub>1,-,0,0,0</sub> |  | 2.2<br><sub>0,-,1,2,0</sub> |  | 0.3<br><sub>0,-,1,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 7.6 |
| Tyus Jones | 58% | 9.9<br><sub>3,-,3,3,-</sub> | 2.1<br><sub>1,-,0,0,-</sub> |  | 0.9<br><sub>0,-,0,0,-</sub> |  | 1.5<br><sub>0,-,0,0,-</sub> |  | 0.2<br><sub>0,-,0,0,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.6 |
| Cam Whitmore | 58% | 8.9<br><sub>-,-,3,3,-</sub> | 4.2<br><sub>-,-,2,0,-</sub> |  | 1.6<br><sub>-,-,1,0,-</sub> |  | 0.4<br><sub>-,-,1,0,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| Alpha Diallo | 52% | 8.5<br><sub>5,-,3,3,-</sub> | 2.8<br><sub>3,-,0,3,-</sub> |  | 1.3<br><sub>1,-,0,0,-</sub> |  | 0.5<br><sub>1,-,0,0,-</sub> |  | 0.2<br><sub>1,-,0,1,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.6 |
| DaRon Holmes II | 58% | 7.9<br><sub>4,-,3,3,-</sub> | 2.7<br><sub>2,-,0,2,-</sub> |  | 1.6<br><sub>2,-,1,1,-</sub> |  | 0.4<br><sub>0,-,0,0,-</sub> |  | 0.3<br><sub>0,-,0,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.7 |

</details>

<details><summary>if OG Anunoby plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray (DEN) | 99% | 38.0<br><sub>30,37,37,37,37</sub> | 25.5<br><sub>39,27,38,19,32</sub> | 25.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>7,3,4,4,4</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 6.3<br><sub>7,7,3,9,8</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.0<br><sub>8,5,4,1,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.7 | 2.8 | 36.3 |
| Nikola Jokic (DEN) | 99% | 37.0<br><sub>30,36,30,36,30</sub> | 23.7<br><sub>14,22,24,32,19</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 10.8<br><sub>6,14,7,7,10</sub> | 10.5<br><sub>o 47% · u 53%</sub> | 9.2<br><sub>10,14,12,2,3</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>2,0,1,4,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.7 | 3.8 | 43.8 |
| Christian Braun (DEN) | 99% | 34.5<br><sub>18,30,20,35,37</sub> | 12.7<br><sub>9,13,9,16,16</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>2,3,4,4,6</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>2,0,2,3,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>1,1,1,4,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.5 | 1.1 | 20.0 |
| Cameron Johnson (DEN) | 99% | 33.1<br><sub>20,32,28,25,35</sub> | 14.3<br><sub>11,15,6,0,27</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>5,5,3,1,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>4,2,2,1,6</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>1,1,1,0,4</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.0 | 0.3 | 1.1 | 21.1 |
| Julian Strawther (DEN) | 97% | 25.3<br><sub>21,25,25,26,22</sub> | 12.9<br><sub>15,19,18,9,16</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>6,3,3,1,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>2,2,3,3,0</sub> |  | 1.9<br><sub>3,2,1,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.2 | 1.2 | 18.1 |
| Trevon Brazile (DEN) | 99% | 22.6<br><sub>-,-,-,-,-</sub> | 6.7<br><sub>-,-,-,-,-</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>-,-,-,-,-</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.7 | 0.7 | 12.4 |
| Marvin Bagley III (DEN) | 99% | 20.2<br><sub>14,12,15,18,19</sub> | 8.4<br><sub>2,6,6,8,6</sub> |  | 5.6<br><sub>3,3,5,6,6</sub> |  | 0.9<br><sub>1,1,0,1,1</sub> |  | 0.4<br><sub>0,0,0,0,1</sub> |  | 0.4 | 0.8 | 0.7 | 14.9 |
| Bryce Hopkins (DEN) | 76% | 17.7<br><sub>-,9,14,15,16</sub> | 5.0<br><sub>-,4,4,2,1</sub> |  | 3.9<br><sub>-,5,7,6,2</sub> |  | 0.5<br><sub>-,0,0,0,1</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 9.4 |
| Ryan Nembhard (DEN) | 80% | 12.6<br><sub>5,-,4,3,8</sub> | 4.2<br><sub>1,-,7,0,2</sub> |  | 1.2<br><sub>1,-,0,0,0</sub> |  | 2.2<br><sub>0,-,1,2,0</sub> |  | 0.3<br><sub>0,-,1,0,0</sub> |  | 0.4 | 0.1 | 0.7 | 7.6 |
| Tyus Jones (DEN) | 58% | 9.8<br><sub>3,-,3,3,-</sub> | 2.1<br><sub>1,-,0,0,-</sub> |  | 0.9<br><sub>0,-,0,0,-</sub> |  | 1.5<br><sub>0,-,0,0,-</sub> |  | 0.1<br><sub>0,-,0,0,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.5 |
| Cam Whitmore (DEN) | 58% | 8.8<br><sub>-,-,3,3,-</sub> | 4.1<br><sub>-,-,2,0,-</sub> |  | 1.6<br><sub>-,-,1,0,-</sub> |  | 0.4<br><sub>-,-,1,0,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| Alpha Diallo (DEN) | 52% | 8.5<br><sub>5,-,3,3,-</sub> | 2.8<br><sub>3,-,0,3,-</sub> |  | 1.3<br><sub>1,-,0,0,-</sub> |  | 0.5<br><sub>1,-,0,0,-</sub> |  | 0.2<br><sub>1,-,0,1,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.6 |
| DaRon Holmes II (DEN) | 58% | 7.8<br><sub>4,-,3,3,-</sub> | 2.7<br><sub>2,-,0,2,-</sub> |  | 1.5<br><sub>2,-,1,1,-</sub> |  | 0.4<br><sub>0,-,0,0,-</sub> |  | 0.3<br><sub>0,-,0,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.6 |
| Jalen Brunson (NYK) | 99% | 37.7<br><sub>38,38,36,39,37</sub> | 26.2<br><sub>29,32,27,23,24</sub> | 25.5 · –<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>2,7,3,4,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 7.0<br><sub>7,5,7,6,6</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>2,1,1,1,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.2 | 2.7 | 36.5 |
| Mikal Bridges (NYK) | 99% | 36.0<br><sub>40,38,36,33,37</sub> | 15.3<br><sub>27,0,27,14,15</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 3.9<br><sub>1,6,0,1,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>4,5,2,0,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>7,0,3,2,5</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.2 | 0.6 | 1.4 | 22.6 |
| OG Anunoby (NYK) | 100% | 35.2<br><sub>31,36,26,40,-</sub> | 17.6<br><sub>12,8,14,25,-</sub> | 15.5 · – | 5.5<br><sub>4,6,2,8,-</sub> | 5.5 | 2.3<br><sub>3,3,1,2,-</sub> | 1.5 | 2.4<br><sub>2,0,2,3,-</sub> | 2.5 | 1.3 | 0.8 | 1.6 | 25.4 |
| Josh Hart (NYK) | 99% | 35.0<br><sub>41,33,35,35,34</sub> | 11.1<br><sub>11,17,3,15,9</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 7.4<br><sub>7,10,11,7,2</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 5.3<br><sub>9,3,6,6,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>1,3,1,3,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.3 | 0.3 | 1.6 | 23.8 |
| Karl-Anthony Towns (NYK) | 99% | 35.0<br><sub>38,35,35,37,32</sub> | 22.0<br><sub>22,15,24,20,24</sub> | 20.5 · –<br><sub>o 52% · u 48%</sub> | 13.6<br><sub>15,11,13,13,20</sub> | 12.5<br><sub>o 54% · u 46%</sub> | 4.4<br><sub>3,2,4,8,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>0,1,2,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.8 | 2.7 | 40.0 |
| Jose Alvarado (NYK) | 93% | 17.3<br><sub>16,24,16,13,17</sub> | 6.2<br><sub>6,9,7,2,4</sub> |  | 1.9<br><sub>1,3,2,2,1</sub> |  | 2.5<br><sub>0,1,4,5,1</sub> |  | 0.8<br><sub>2,1,1,0,0</sub> |  | 0.7 | 0.2 | 0.8 | 10.6 |
| James Wiseman (NYK) | 93% | 16.3<br><sub>8,10,13,8,28</sub> | 6.1<br><sub>5,2,2,6,11</sub> |  | 5.2<br><sub>2,2,5,2,7</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 0.9 | 11.9 |
| Pacome Dadiet (NYK) | 88% | 15.6<br><sub>17,10,6,3,31</sub> | 5.9<br><sub>2,4,2,0,12</sub> |  | 1.9<br><sub>1,1,1,0,1</sub> |  | 1.0<br><sub>1,0,0,0,2</sub> |  | 0.8<br><sub>0,0,0,0,2</sub> |  | 0.5 | 0.2 | 0.5 | 8.8 |
| Tyler Kolek (NYK) | 76% | 11.3<br><sub>10,2,1,-,5</sub> | 3.8<br><sub>0,0,0,-,0</sub> |  | 1.4<br><sub>2,1,0,-,0</sub> |  | 2.7<br><sub>2,1,0,-,0</sub> |  | 0.4<br><sub>0,0,0,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 7.9 |
| Andre Drummond (NYK) | 52% | 11.2<br><sub>2,-,-,-,5</sub> | 3.4<br><sub>0,-,-,-,0</sub> |  | 4.8<br><sub>0,-,-,-,0</sub> |  | 0.7<br><sub>0,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.4 | 0.4 | 0.6 | 8.9 |
| Dalton Knecht (NYK) | 58% | 9.1<br><sub>-,-,1,-,3</sub> | 3.7<br><sub>-,-,0,-,0</sub> |  | 1.5<br><sub>-,-,0,-,0</sub> |  | 0.5<br><sub>-,-,0,-,0</sub> |  | 0.4<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 5.7 |
| Jaden Akins (NYK) | 38% | 6.6<br><sub>-,-,-,-,-</sub> | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 0.8 |

</details>

<details><summary>if Landry Shamet plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray (DEN) | 99% | 38.0<br><sub>30,37,37,37,37</sub> | 25.6<br><sub>39,27,38,19,32</sub> | 25.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>7,3,4,4,4</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 6.3<br><sub>7,7,3,9,8</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.0<br><sub>8,5,4,1,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.7 | 2.8 | 36.5 |
| Nikola Jokic (DEN) | 99% | 36.9<br><sub>30,36,30,36,30</sub> | 23.8<br><sub>14,22,24,32,19</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 10.8<br><sub>6,14,7,7,10</sub> | 10.5<br><sub>o 47% · u 53%</sub> | 9.2<br><sub>10,14,12,2,3</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>2,0,1,4,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.4 | 0.7 | 3.8 | 43.8 |
| Christian Braun (DEN) | 99% | 34.4<br><sub>18,30,20,35,37</sub> | 12.8<br><sub>9,13,9,16,16</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.8<br><sub>2,3,4,4,6</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>2,0,2,3,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>1,1,1,4,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.5 | 1.1 | 20.1 |
| Cameron Johnson (DEN) | 99% | 33.1<br><sub>20,32,28,25,35</sub> | 14.3<br><sub>11,15,6,0,27</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>5,5,3,1,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>4,2,2,1,6</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>1,1,1,0,4</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.0 | 0.3 | 1.1 | 21.1 |
| Julian Strawther (DEN) | 97% | 25.1<br><sub>21,25,25,26,22</sub> | 12.8<br><sub>15,19,18,9,16</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>6,3,3,1,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>2,2,3,3,0</sub> |  | 1.9<br><sub>3,2,1,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.2 | 1.2 | 17.9 |
| Trevon Brazile (DEN) | 99% | 22.6<br><sub>-,-,-,-,-</sub> | 6.8<br><sub>-,-,-,-,-</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 5.1<br><sub>-,-,-,-,-</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.7 | 0.7 | 12.4 |
| Marvin Bagley III (DEN) | 99% | 20.3<br><sub>14,12,15,18,19</sub> | 8.4<br><sub>2,6,6,8,6</sub> |  | 5.7<br><sub>3,3,5,6,6</sub> |  | 0.9<br><sub>1,1,0,1,1</sub> |  | 0.4<br><sub>0,0,0,0,1</sub> |  | 0.4 | 0.8 | 0.7 | 15.0 |
| Bryce Hopkins (DEN) | 76% | 17.7<br><sub>-,9,14,15,16</sub> | 5.0<br><sub>-,4,4,2,1</sub> |  | 3.8<br><sub>-,5,7,6,2</sub> |  | 0.5<br><sub>-,0,0,0,1</sub> |  | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 9.4 |
| Ryan Nembhard (DEN) | 80% | 12.7<br><sub>5,-,4,3,8</sub> | 4.2<br><sub>1,-,7,0,2</sub> |  | 1.2<br><sub>1,-,0,0,0</sub> |  | 2.2<br><sub>0,-,1,2,0</sub> |  | 0.3<br><sub>0,-,1,0,0</sub> |  | 0.4 | 0.1 | 0.7 | 7.6 |
| Tyus Jones (DEN) | 58% | 9.9<br><sub>3,-,3,3,-</sub> | 2.2<br><sub>1,-,0,0,-</sub> |  | 0.9<br><sub>0,-,0,0,-</sub> |  | 1.6<br><sub>0,-,0,0,-</sub> |  | 0.2<br><sub>0,-,0,0,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.7 |
| Cam Whitmore (DEN) | 58% | 8.9<br><sub>-,-,3,3,-</sub> | 4.1<br><sub>-,-,2,0,-</sub> |  | 1.6<br><sub>-,-,1,0,-</sub> |  | 0.4<br><sub>-,-,1,0,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| Alpha Diallo (DEN) | 52% | 8.5<br><sub>5,-,3,3,-</sub> | 2.8<br><sub>3,-,0,3,-</sub> |  | 1.3<br><sub>1,-,0,0,-</sub> |  | 0.5<br><sub>1,-,0,0,-</sub> |  | 0.2<br><sub>1,-,0,1,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.6 |
| DaRon Holmes II (DEN) | 58% | 7.9<br><sub>4,-,3,3,-</sub> | 2.6<br><sub>2,-,0,2,-</sub> |  | 1.6<br><sub>2,-,1,1,-</sub> |  | 0.4<br><sub>0,-,0,0,-</sub> |  | 0.3<br><sub>0,-,0,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.6 |
| Jalen Brunson (NYK) | 99% | 37.3<br><sub>38,38,36,39,37</sub> | 27.8<br><sub>29,32,27,23,24</sub> | 25.5 · –<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>2,7,3,4,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 7.0<br><sub>7,5,7,6,6</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>2,1,1,1,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.2 | 2.7 | 38.2 |
| Mikal Bridges (NYK) | 99% | 35.4<br><sub>40,38,36,33,37</sub> | 15.5<br><sub>27,0,27,14,15</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 3.9<br><sub>1,6,0,1,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>4,5,2,0,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>7,0,3,2,5</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.6 | 1.4 | 23.0 |
| Karl-Anthony Towns (NYK) | 99% | 34.8<br><sub>38,35,35,37,32</sub> | 22.7<br><sub>22,15,24,20,24</sub> | 20.5 · –<br><sub>o 52% · u 48%</sub> | 13.5<br><sub>15,11,13,13,20</sub> | 12.5<br><sub>o 54% · u 46%</sub> | 4.5<br><sub>3,2,4,8,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>0,1,2,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.8 | 2.8 | 40.7 |
| Josh Hart (NYK) | 99% | 34.0<br><sub>41,33,35,35,34</sub> | 11.0<br><sub>11,17,3,15,9</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 7.4<br><sub>7,10,11,7,2</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>9,3,6,6,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>1,3,1,3,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.3 | 1.6 | 23.4 |
| Landry Shamet (NYK) | 100% | 28.4<br><sub>-,-,23,24,-</sub> | 10.9<br><sub>-,-,6,5,-</sub> |  | 2.8<br><sub>-,-,3,2,-</sub> |  | 1.7<br><sub>-,-,2,0,-</sub> |  | 1.9<br><sub>-,-,2,0,-</sub> |  | 0.7 | 0.2 | 0.8 | 15.4 |
| Pacome Dadiet (NYK) | 88% | 18.8<br><sub>17,10,6,3,31</sub> | 7.4<br><sub>2,4,2,0,12</sub> |  | 2.4<br><sub>1,1,1,0,1</sub> |  | 1.2<br><sub>1,0,0,0,2</sub> |  | 1.1<br><sub>0,0,0,0,2</sub> |  | 0.6 | 0.2 | 0.6 | 10.9 |
| James Wiseman (NYK) | 93% | 17.5<br><sub>8,10,13,8,28</sub> | 6.8<br><sub>5,2,2,6,11</sub> |  | 5.6<br><sub>2,2,5,2,7</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.7 | 1.0 | 13.1 |
| Jose Alvarado (NYK) | 93% | 16.3<br><sub>16,24,16,13,17</sub> | 6.0<br><sub>6,9,7,2,4</sub> |  | 1.9<br><sub>1,3,2,2,1</sub> |  | 2.4<br><sub>0,1,4,5,1</sub> |  | 0.8<br><sub>2,1,1,0,0</sub> |  | 0.7 | 0.2 | 0.8 | 10.2 |
| Andre Drummond (NYK) | 52% | 11.9<br><sub>2,-,-,-,5</sub> | 3.7<br><sub>0,-,-,-,0</sub> |  | 5.1<br><sub>0,-,-,-,0</sub> |  | 0.7<br><sub>0,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.4 | 0.5 | 0.6 | 9.6 |
| Tyler Kolek (NYK) | 76% | 11.6<br><sub>10,2,1,-,5</sub> | 4.2<br><sub>0,0,0,-,0</sub> |  | 1.4<br><sub>2,1,0,-,0</sub> |  | 2.7<br><sub>2,1,0,-,0</sub> |  | 0.4<br><sub>0,0,0,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 8.3 |
| Dalton Knecht (NYK) | 58% | 11.3<br><sub>-,-,1,-,3</sub> | 4.5<br><sub>-,-,0,-,0</sub> |  | 1.8<br><sub>-,-,0,-,0</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.6<br><sub>-,-,0,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 6.9 |
| Jaden Akins (NYK) | 38% | 6.7<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 0.9 |

</details>


### MIN @ IND
Out: Tyrese Haliburton (IND), Quenton Jackson (IND), Ben Sheppard (IND), Joan Beringer (MIN), Jaylen Clark (MIN), Anthony Edwards (MIN), Bones Hyland (MIN), Jonathan Kuminga (MIN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ivica Zubac PR under 23.5 | MIN @ IND | draftkings | 1.95 | 1.94 | 1.61 | 62.3% | 47.9% | 51.5% | +0.7% | +21.6% | 0.2% |
| Ivica Zubac REB under 10.5 | MIN @ IND | draftkings | 1.94 | 1.94 | 1.63 | 61.3% | 48.1% | 51.5% | +0.0% | +19.1% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 113.8–116.5 | MIN 42% | 2.36 / 1.73 | IND -2.5 | 230.5 | IND +2.5 covers 64%; o227.5 56% |
| Expected (weighted by chance each plays) | 114.3–115.8 | MIN 46% | 2.19 / 1.84 | IND -1.5 | 230.5 | IND +2.5 covers 61%; o227.5 56% |
| if Terrence Shannon Jr. plays | 115.1–115.2 | MIN 49% | 2.02 / 1.98 | IND +0.5 | 230.5 | IND +2.5 covers 57%; o227.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Terrence Shannon Jr. (MIN) | Questionable | 55% | 24.1 | 13.5 | 2.8 | 2.5 | 1.3 | 0.6 | 0.1 | 1.4 | 18.8 | full tables below |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels | 97% | 36.9<br><sub>36,36,33,34,37</sub> | 19.0<br><sub>9,22,22,25,16</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>6,5,5,4,4</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 4.0<br><sub>2,3,4,4,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>0,2,2,1,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.9 | 2.1 | 29.3 |
| Ayo Dosunmu | 99% | 36.1<br><sub>36,35,34,33,31</sub> | 20.0<br><sub>14,18,8,16,17</sub> | 16.5 · –<br><sub>o 54% · u 46%</sub> | 4.8<br><sub>2,7,2,9,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.4<br><sub>6,4,6,4,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>0,3,1,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.3 | 0.6 | 2.2 | 29.2 |
| Rudy Gobert | 97% | 35.8<br><sub>40,33,36,36,40</sub> | 13.0<br><sub>23,10,17,17,20</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 13.4<br><sub>18,13,14,20,16</sub> | 12.5<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>3,5,0,6,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.4 | 1.6 | 29.3 |
| LaMelo Ball | 99% | 33.8<br><sub>31,35,32,27,32</sub> | 24.4<br><sub>11,21,15,14,23</sub> | 19.5 · –<br><sub>o 54% · u 46%</sub> | 4.8<br><sub>5,6,5,3,3</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 7.3<br><sub>8,4,6,7,4</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 3.7<br><sub>1,3,2,2,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.3 | 0.3 | 3.5 | 36.5 |
| Donte DiVincenzo | 98% | 27.3<br><sub>-,24,-,21,24</sub> | 12.1<br><sub>-,13,-,8,3</sub> |  | 3.4<br><sub>-,0,-,5,1</sub> |  | 3.3<br><sub>-,3,-,3,4</sub> |  | 2.2<br><sub>-,4,-,2,1</sub> |  | 1.1 | 0.4 | 1.4 | 18.7 |
| Trey Lyles | 99% | 24.7<br><sub>20,27,23,24,15</sub> | 8.5<br><sub>8,9,5,8,5</sub> |  | 5.9<br><sub>3,6,11,4,3</sub> |  | 1.6<br><sub>0,3,2,4,2</sub> |  | 1.2<br><sub>2,1,1,2,1</sub> |  | 0.6 | 0.4 | 0.8 | 16.0 |
| Cody Williams | 58% | 22.5<br><sub>-,-,16,24,30</sub> | 7.3<br><sub>-,-,11,7,19</sub> |  | 3.1<br><sub>-,-,3,5,3</sub> |  | 1.2<br><sub>-,-,0,1,5</sub> |  | 0.7<br><sub>-,-,3,0,3</sub> |  | 0.7 | 0.5 | 1.0 | 11.5 |
| Zyon Pullin | 96% | 20.6<br><sub>5,24,18,17,20</sub> | 7.8<br><sub>0,9,4,5,5</sub> |  | 2.7<br><sub>2,1,2,2,7</sub> |  | 3.2<br><sub>3,1,4,4,5</sub> |  | 0.3<br><sub>0,1,0,1,0</sub> |  | 0.7 | 0.1 | 1.0 | 13.7 |
| Johni Broome | 88% | 12.2<br><sub>-,10,12,12,8</sub> | 4.1<br><sub>-,2,4,10,6</sub> |  | 4.0<br><sub>-,4,1,3,8</sub> |  | 0.6<br><sub>-,2,0,1,0</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.4 | 0.4 | 0.6 | 8.8 |
| Isaiah Evans | 58% | 11.0<br><sub>-,-,18,12,3</sub> | 3.8<br><sub>-,-,7,3,0</sub> |  | 1.6<br><sub>-,-,5,1,0</sub> |  | 0.8<br><sub>-,-,2,2,0</sub> |  | 0.4<br><sub>-,-,1,1,0</sub> |  | 0.3 | 0.3 | 0.4 | 6.2 |
| Rocco Zikarsky | 43% | 7.3<br><sub>3,-,-,-,-</sub> | 2.4<br><sub>0,-,-,-,-</sub> |  | 2.5<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.1 | 0.6 | 0.3 | 5.2 |

</details>

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Pascal Siakam | 99% | 30.5<br><sub>25,34,-,33,25</sub> | 21.7<br><sub>20,20,-,26,9</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>8,5,-,3,4</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 3.3<br><sub>1,8,-,3,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.6<br><sub>1,2,-,2,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.5 | 1.8 | 30.1 |
| Andrew Nembhard | 99% | 29.7<br><sub>27,31,26,33,24</sub> | 12.1<br><sub>4,10,2,10,6</sub> | 13.5 · –<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>5,4,2,0,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 7.2<br><sub>9,6,7,9,5</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>0,1,0,0,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.2 | 2.1 | 22.0 |
| Aaron Nesmith | 98% | 29.3<br><sub>26,34,-,35,25</sub> | 14.5<br><sub>24,18,-,14,20</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>3,1,-,5,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>2,3,-,5,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>3,4,-,2,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.4 | 1.4 | 20.5 |
| Kelly Oubre Jr. | 99% | 26.7<br><sub>26,30,29,33,26</sub> | 12.2<br><sub>6,18,14,19,9</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>7,8,2,2,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>0,0,0,3,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.4<br><sub>1,2,3,4,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.7 | 1.0 | 17.1 |
| Ivica Zubac | 98% | 25.7<br><sub>27,34,25,25,27</sub> | 12.1<br><sub>13,14,13,11,13</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 9.7<br><sub>8,14,11,11,10</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>1,2,2,0,4</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 1.4 | 23.4 |
| Obi Toppin | 99% | 18.8<br><sub>23,17,23,21,18</sub> | 10.8<br><sub>25,6,13,18,4</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>5,2,4,3,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>0,1,2,4,3</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>5,1,3,4,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.6 | 0.3 | 0.9 | 16.1 |
| T.J. McConnell | 91% | 15.5<br><sub>21,17,10,15,17</sub> | 8.2<br><sub>6,10,2,0,14</sub> |  | 2.2<br><sub>4,3,3,3,2</sub> |  | 4.6<br><sub>8,4,5,5,2</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.2 | 1.2 | 15.0 |
| Blake Wesley | 88% | 13.3<br><sub>27,14,19,14,19</sub> | 5.1<br><sub>2,5,2,12,13</sub> |  | 1.6<br><sub>5,0,1,3,2</sub> |  | 1.9<br><sub>6,0,1,2,2</sub> |  | 0.3<br><sub>0,1,0,2,1</sub> |  | 0.5 | 0.2 | 0.9 | 8.6 |
| Jalen Slawson | 99% | 12.6<br><sub>8,7,21,12,11</sub> | 4.3<br><sub>0,3,11,6,8</sub> |  | 2.9<br><sub>1,3,5,4,3</sub> |  | 1.4<br><sub>0,0,3,0,3</sub> |  | 0.3<br><sub>0,1,2,0,0</sub> |  | 0.7 | 0.7 | 0.7 | 8.6 |
| Johnny Furphy | 98% | 11.8<br><sub>10,12,-,9,15</sub> | 3.7<br><sub>2,9,-,4,2</sub> |  | 2.5<br><sub>1,5,-,1,0</sub> |  | 0.9<br><sub>0,0,-,0,2</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.5 | 0.2 | 0.6 | 7.2 |
| Jay Huff | 80% | 11.5<br><sub>5,-,23,3,10</sub> | 5.3<br><sub>2,-,21,0,3</sub> |  | 2.1<br><sub>1,-,3,1,1</sub> |  | 0.7<br><sub>0,-,1,1,1</sub> |  | 0.6<br><sub>0,-,3,0,1</sub> |  | 0.3 | 0.7 | 0.5 | 8.1 |
| Braden Smith | 86% | 10.2<br><sub>-,-,21,-,6</sub> | 2.9<br><sub>-,-,4,-,0</sub> |  | 1.1<br><sub>-,-,2,-,0</sub> |  | 2.2<br><sub>-,-,3,-,4</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.5 | 0.1 | 0.8 | 6.3 |
| Jarace Walker | 58% | 10.1<br><sub>4,-,23,-,5</sub> | 4.4<br><sub>3,-,13,-,6</sub> |  | 2.1<br><sub>1,-,4,-,0</sub> |  | 1.1<br><sub>0,-,4,-,0</sub> |  | 0.4<br><sub>1,-,2,-,2</sub> |  | 0.4 | 0.2 | 0.6 | 7.6 |
| Larry Nance Jr. | 91% | 9.0<br><sub>11,12,6,8,10</sub> | 3.2<br><sub>4,5,2,0,3</sub> |  | 1.8<br><sub>0,3,1,1,1</sub> |  | 0.6<br><sub>0,0,0,0,2</sub> |  | 0.2<br><sub>0,1,0,0,1</sub> |  | 0.4 | 0.2 | 0.4 | 5.6 |
| Kobe Brown | 58% | 8.2<br><sub>-,-,15,-,-</sub> | 3.0<br><sub>-,-,5,-,-</sub> |  | 1.5<br><sub>-,-,5,-,-</sub> |  | 0.7<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.3 |

</details>

<details><summary>if Terrence Shannon Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Pascal Siakam (IND) | 99% | 30.5<br><sub>25,34,-,33,25</sub> | 21.6<br><sub>20,20,-,26,9</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>8,5,-,3,4</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 3.3<br><sub>1,8,-,3,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.6<br><sub>1,2,-,2,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.5 | 1.8 | 30.1 |
| Andrew Nembhard (IND) | 99% | 29.7<br><sub>27,31,26,33,24</sub> | 12.0<br><sub>4,10,2,10,6</sub> | 13.5 · –<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>5,4,2,0,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 7.2<br><sub>9,6,7,9,5</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>0,1,0,0,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.2 | 2.1 | 21.9 |
| Aaron Nesmith (IND) | 98% | 29.4<br><sub>26,34,-,35,25</sub> | 14.4<br><sub>24,18,-,14,20</sub> | 14.5 · –<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>3,1,-,5,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>2,3,-,5,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.8<br><sub>3,4,-,2,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.4 | 1.4 | 20.4 |
| Kelly Oubre Jr. (IND) | 99% | 26.6<br><sub>26,30,29,33,26</sub> | 12.2<br><sub>6,18,14,19,9</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>7,8,2,2,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>0,0,0,3,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.4<br><sub>1,2,3,4,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.7 | 1.0 | 17.1 |
| Ivica Zubac (IND) | 98% | 25.8<br><sub>27,34,25,25,27</sub> | 12.0<br><sub>13,14,13,11,13</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 9.7<br><sub>8,14,11,11,10</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>1,2,2,0,4</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 1.4 | 23.4 |
| Obi Toppin (IND) | 99% | 18.8<br><sub>23,17,23,21,18</sub> | 10.7<br><sub>25,6,13,18,4</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>5,2,4,3,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>0,1,2,4,3</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>5,1,3,4,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.6 | 0.3 | 0.9 | 16.1 |
| T.J. McConnell (IND) | 91% | 15.5<br><sub>21,17,10,15,17</sub> | 8.2<br><sub>6,10,2,0,14</sub> |  | 2.2<br><sub>4,3,3,3,2</sub> |  | 4.6<br><sub>8,4,5,5,2</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.2 | 1.3 | 14.9 |
| Blake Wesley (IND) | 88% | 13.2<br><sub>27,14,19,14,19</sub> | 5.0<br><sub>2,5,2,12,13</sub> |  | 1.6<br><sub>5,0,1,3,2</sub> |  | 1.9<br><sub>6,0,1,2,2</sub> |  | 0.3<br><sub>0,1,0,2,1</sub> |  | 0.5 | 0.2 | 0.9 | 8.4 |
| Jalen Slawson (IND) | 99% | 12.5<br><sub>8,7,21,12,11</sub> | 4.3<br><sub>0,3,11,6,8</sub> |  | 2.8<br><sub>1,3,5,4,3</sub> |  | 1.4<br><sub>0,0,3,0,3</sub> |  | 0.3<br><sub>0,1,2,0,0</sub> |  | 0.6 | 0.7 | 0.7 | 8.5 |
| Johnny Furphy (IND) | 98% | 11.8<br><sub>10,12,-,9,15</sub> | 3.7<br><sub>2,9,-,4,2</sub> |  | 2.5<br><sub>1,5,-,1,0</sub> |  | 0.9<br><sub>0,0,-,0,2</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.5 | 0.2 | 0.6 | 7.2 |
| Jay Huff (IND) | 80% | 11.6<br><sub>5,-,23,3,10</sub> | 5.3<br><sub>2,-,21,0,3</sub> |  | 2.1<br><sub>1,-,3,1,1</sub> |  | 0.7<br><sub>0,-,1,1,1</sub> |  | 0.6<br><sub>0,-,3,0,1</sub> |  | 0.3 | 0.7 | 0.5 | 8.1 |
| Braden Smith (IND) | 86% | 10.2<br><sub>-,-,21,-,6</sub> | 2.8<br><sub>-,-,4,-,0</sub> |  | 1.1<br><sub>-,-,2,-,0</sub> |  | 2.3<br><sub>-,-,3,-,4</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.5 | 0.1 | 0.8 | 6.2 |
| Jarace Walker (IND) | 58% | 10.1<br><sub>4,-,23,-,5</sub> | 4.4<br><sub>3,-,13,-,6</sub> |  | 2.1<br><sub>1,-,4,-,0</sub> |  | 1.1<br><sub>0,-,4,-,0</sub> |  | 0.4<br><sub>1,-,2,-,2</sub> |  | 0.4 | 0.2 | 0.6 | 7.7 |
| Larry Nance Jr. (IND) | 91% | 9.0<br><sub>11,12,6,8,10</sub> | 3.2<br><sub>4,5,2,0,3</sub> |  | 1.8<br><sub>0,3,1,1,1</sub> |  | 0.6<br><sub>0,0,0,0,2</sub> |  | 0.2<br><sub>0,1,0,0,1</sub> |  | 0.4 | 0.2 | 0.4 | 5.5 |
| Kobe Brown (IND) | 58% | 8.2<br><sub>-,-,15,-,-</sub> | 3.0<br><sub>-,-,5,-,-</sub> |  | 1.6<br><sub>-,-,5,-,-</sub> |  | 0.7<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.3 |
| Jaden McDaniels (MIN) | 97% | 35.2<br><sub>36,36,33,34,37</sub> | 17.5<br><sub>9,22,22,25,16</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>6,5,5,4,4</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.5<br><sub>2,3,4,4,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>0,2,2,1,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.9 | 1.9 | 27.1 |
| Ayo Dosunmu (MIN) | 99% | 34.1<br><sub>36,35,34,33,31</sub> | 18.1<br><sub>14,18,8,16,17</sub> | 16.5 · –<br><sub>o 54% · u 46%</sub> | 4.5<br><sub>2,7,2,9,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.1<br><sub>6,4,6,4,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>0,3,1,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.6 | 2.0 | 26.7 |
| Rudy Gobert (MIN) | 97% | 33.9<br><sub>40,33,36,36,40</sub> | 11.9<br><sub>23,10,17,17,20</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 12.6<br><sub>18,13,14,20,16</sub> | 12.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>3,5,0,6,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.4 | 1.5 | 27.4 |
| LaMelo Ball (MIN) | 99% | 32.0<br><sub>31,35,32,27,32</sub> | 22.2<br><sub>11,21,15,14,23</sub> | 19.5 · –<br><sub>o 54% · u 46%</sub> | 4.7<br><sub>5,6,5,3,3</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 6.9<br><sub>8,4,6,7,4</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 3.5<br><sub>1,3,2,2,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.3 | 0.2 | 3.0 | 33.8 |
| Donte DiVincenzo (MIN) | 98% | 24.9<br><sub>-,24,-,21,24</sub> | 10.8<br><sub>-,13,-,8,3</sub> |  | 3.1<br><sub>-,0,-,5,1</sub> |  | 3.0<br><sub>-,3,-,3,4</sub> |  | 2.0<br><sub>-,4,-,2,1</sub> |  | 1.1 | 0.3 | 1.2 | 16.9 |
| Terrence Shannon Jr. (MIN) | 100% | 24.1<br><sub>-,-,-,-,-</sub> | 13.5<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.1 | 1.4 | 18.8 |
| Trey Lyles (MIN) | 99% | 21.5<br><sub>20,27,23,24,15</sub> | 7.1<br><sub>8,9,5,8,5</sub> |  | 5.2<br><sub>3,6,11,4,3</sub> |  | 1.3<br><sub>0,3,2,4,2</sub> |  | 1.0<br><sub>2,1,1,2,1</sub> |  | 0.5 | 0.4 | 0.6 | 13.7 |
| Zyon Pullin (MIN) | 96% | 18.5<br><sub>5,24,18,17,20</sub> | 6.7<br><sub>0,9,4,5,5</sub> |  | 2.4<br><sub>2,1,2,2,7</sub> |  | 3.0<br><sub>3,1,4,4,5</sub> |  | 0.3<br><sub>0,1,0,1,0</sub> |  | 0.6 | 0.1 | 0.9 | 12.1 |
| Cody Williams (MIN) | 58% | 18.2<br><sub>-,-,16,24,30</sub> | 5.7<br><sub>-,-,11,7,19</sub> |  | 2.5<br><sub>-,-,3,5,3</sub> |  | 0.9<br><sub>-,-,0,1,5</sub> |  | 0.6<br><sub>-,-,3,0,3</sub> |  | 0.6 | 0.4 | 0.8 | 9.1 |
| Johni Broome (MIN) | 88% | 9.5<br><sub>-,10,12,12,8</sub> | 3.2<br><sub>-,2,4,10,6</sub> |  | 3.1<br><sub>-,4,1,3,8</sub> |  | 0.5<br><sub>-,2,0,1,0</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 6.8 |
| Isaiah Evans (MIN) | 58% | 8.4<br><sub>-,-,18,12,3</sub> | 2.9<br><sub>-,-,7,3,0</sub> |  | 1.2<br><sub>-,-,5,1,0</sub> |  | 0.7<br><sub>-,-,2,2,0</sub> |  | 0.3<br><sub>-,-,1,1,0</sub> |  | 0.3 | 0.2 | 0.3 | 4.8 |
| Rocco Zikarsky (MIN) | 43% | 6.2<br><sub>3,-,-,-,-</sub> | 2.3<br><sub>0,-,-,-,-</sub> |  | 2.1<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.5 | 0.3 | 4.7 |

</details>


### MIA @ NOP
| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 119.6–113.3 | MIA 67% | 1.49 / 3.06 | NOP +6.5 | 232.5 | NOP +6.5 covers 50%; o231.5 52% |
| Expected (weighted by chance each plays) | 119.2–113.7 | MIA 65% | 1.53 / 2.88 | NOP +5.5 | 233.5 | NOP +6.5 covers 52%; o231.5 53% |
| if Michael Porter Jr. plays | 118.4–113.9 | MIA 62% | 1.60 / 2.66 | NOP +4.5 | 232.5 | NOP +6.5 covers 55%; o231.5 51% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. (NOP) | Questionable | 55% | 29.7 | 17.1 | 6.4 | 2.0 | 2.5 | 0.9 | 0.3 | 1.6 | 25.6 | full tables below |
| Herbert Jones (NOP) | Questionable | 55% | 17.3 | 5.0 | 2.0 | 1.2 | 0.6 | 0.9 | 0.3 | 0.7 | 8.3 | small |
| Jaron Pierre Jr. (NOP) | Questionable | 55% | 11.3 | 4.5 | 1.8 | 0.8 | 0.5 | 0.4 | 0.1 | 0.5 | 7.1 | small |
| Tim Hardaway Jr. (MIA) | Questionable | 55% | 11.0 | 5.2 | 1.2 | 0.6 | 0.7 | 0.3 | 0.1 | 0.3 | 7.0 | small |

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bam Adebayo | 99% | 35.7<br><sub>28,22,36,36,37</sub> | 22.4<br><sub>4,10,26,17,18</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 9.6<br><sub>6,7,10,6,6</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>7,2,6,3,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>0,0,1,1,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.4 | 0.9 | 1.9 | 35.8 |
| Davion Mitchell | 93% | 35.1<br><sub>32,20,37,37,33</sub> | 13.2<br><sub>12,4,11,11,12</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>2,3,2,4,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 8.5<br><sub>9,2,6,9,7</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>1,1,1,2,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.4 | 2.3 | 24.7 |
| Giannis Antetokounmpo | 97% | 34.3<br><sub>25,28,35,34,33</sub> | 28.6<br><sub>28,21,27,12,27</sub> | 28.5 · –<br><sub>o 47% · u 53%</sub> | 13.3<br><sub>9,7,10,9,13</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 5.6<br><sub>3,1,5,4,8</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 0.7<br><sub>2,2,3,0,1</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 1.1 | 1.4 | 3.2 | 47.5 |
| Pelle Larsson | 92% | 26.3<br><sub>24,18,25,18,26</sub> | 10.8<br><sub>11,4,13,10,11</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>0,1,4,3,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>4,0,2,1,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0<br><sub>2,0,1,1,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.8 | 0.2 | 1.6 | 16.6 |
| Klay Thompson | 99% | 25.6<br><sub>23,19,22,26,26</sub> | 13.4<br><sub>14,2,16,13,9</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>3,2,1,1,1</sub> |  | 1.8<br><sub>1,2,0,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>3,0,3,4,3</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.8 | 1.0 | 17.4 |
| Ryan Conwell | 99% | 18.0<br><sub>13,18,26,4,20</sub> | 7.2<br><sub>8,3,9,0,17</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>1,2,1,0,2</sub> |  | 1.4<br><sub>0,4,2,0,1</sub> |  | 1.2<br><sub>2,1,2,0,4</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.1 | 1.0 | 10.1 |
| Andrew Wiggins | 67% | 17.4<br><sub>14,27,24,6,-</sub> | 6.9<br><sub>7,9,8,0,-</sub> |  | 2.4<br><sub>1,3,2,0,-</sub> |  | 1.1<br><sub>1,0,0,1,-</sub> |  | 0.8<br><sub>1,1,2,0,-</sub> |  | 0.5 | 0.5 | 0.8 | 10.4 |
| Nikola Jovic | 96% | 17.4<br><sub>17,18,12,22,21</sub> | 6.2<br><sub>4,5,2,6,4</sub> |  | 3.1<br><sub>2,0,2,4,5</sub> |  | 2.2<br><sub>0,2,3,4,4</sub> |  | 0.8<br><sub>1,1,0,1,0</sub> |  | 0.5 | 0.4 | 0.8 | 11.6 |
| Myron Gardner | 71% | 16.3<br><sub>16,8,-,26,26</sub> | 5.7<br><sub>5,6,-,17,11</sub> | 8.5 · –<br><sub>o 40% · u 60%</sub> | 3.8<br><sub>2,1,-,7,7</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.0<br><sub>1,0,-,1,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>1,2,-,5,3</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.6 | 0.5 | 0.7 | 10.6 |
| Bobby Portis | 76% | 12.2<br><sub>16,20,12,4,-</sub> | 5.5<br><sub>2,8,11,0,-</sub> |  | 3.4<br><sub>4,2,4,0,-</sub> |  | 0.7<br><sub>1,2,1,1,-</sub> |  | 0.7<br><sub>0,2,3,0,-</sub> |  | 0.4 | 0.2 | 0.4 | 9.6 |
| Simone Fontecchio | 52% | 11.4<br><sub>7,4,-,-,17</sub> | 4.9<br><sub>0,0,-,-,0</sub> |  | 2.0<br><sub>2,1,-,-,2</sub> |  | 0.8<br><sub>0,0,-,-,0</sub> |  | 0.6<br><sub>0,0,-,-,0</sub> |  | 0.4 | 0.2 | 0.4 | 7.7 |
| Dru Smith | 63% | 11.0<br><sub>7,24,10,9,-</sub> | 3.0<br><sub>0,7,0,5,-</sub> |  | 1.5<br><sub>0,4,2,1,-</sub> |  | 1.9<br><sub>2,4,6,0,-</sub> |  | 0.2<br><sub>0,1,0,1,-</sub> |  | 0.9 | 0.2 | 0.7 | 6.4 |
| Keshad Johnson | 52% | 6.4<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.6 |
| Nick Richards | 38% | 6.0<br><sub>7,4,-,-,-</sub> | 2.8<br><sub>2,0,-,-,-</sub> |  | 2.2<br><sub>2,1,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 5.2 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 91% | 34.7<br><sub>-,39,30,32,-</sub> | 23.4<br><sub>-,29,12,17,-</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>-,4,3,5,-</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>-,4,2,0,-</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 0.5<br><sub>-,1,0,0,-</sub> |  | 1.3 | 0.8 | 2.6 | 33.0 |
| Jeremiah Fears | 99% | 34.5<br><sub>39,32,29,30,39</sub> | 18.4<br><sub>24,15,14,8,27</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>5,5,4,3,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.7<br><sub>6,4,6,3,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.3<br><sub>2,0,0,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.5 | 0.5 | 2.7 | 28.9 |
| Jalen Green | 99% | 32.8<br><sub>35,19,27,28,39</sub> | 18.3<br><sub>19,11,14,19,24</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>0,1,1,2,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>1,0,1,1,0</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>2,1,1,2,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.4 | 2.3 | 25.5 |
| Saddiq Bey | 92% | 29.1<br><sub>31,25,23,-,31</sub> | 14.9<br><sub>16,17,16,-,13</sub> |  | 4.9<br><sub>6,8,3,-,6</sub> |  | 2.2<br><sub>2,2,2,-,0</sub> |  | 2.1<br><sub>2,2,2,-,0</sub> |  | 0.9 | 0.2 | 0.9 | 22.1 |
| Derik Queen | 99% | 26.7<br><sub>25,15,20,21,34</sub> | 13.0<br><sub>7,8,6,15,20</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 9.2<br><sub>6,5,9,10,10</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>3,2,5,6,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.4<br><sub>1,0,0,0,0</sub> |  | 1.2 | 1.0 | 2.4 | 25.6 |
| Bennedict Mathurin | 88% | 23.3<br><sub>-,-,10,25,27</sub> | 12.0<br><sub>-,-,6,20,20</sub> |  | 3.7<br><sub>-,-,1,3,5</sub> |  | 2.0<br><sub>-,-,1,1,4</sub> |  | 1.0<br><sub>-,-,1,2,2</sub> |  | 0.7 | 0.2 | 1.4 | 17.7 |
| Bryce McGowens | 96% | 22.7<br><sub>23,18,7,27,28</sub> | 7.9<br><sub>9,0,0,2,1</sub> |  | 2.7<br><sub>1,2,0,3,6</sub> |  | 1.6<br><sub>1,0,0,1,5</sub> |  | 0.8<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.3 | 0.8 | 12.2 |
| Trendon Watford | 98% | 18.2<br><sub>22,7,16,20,17</sub> | 5.6<br><sub>5,0,3,2,2</sub> |  | 3.8<br><sub>6,0,2,5,4</sub> |  | 1.5<br><sub>3,0,1,1,0</sub> |  | 0.4<br><sub>0,0,1,0,0</sub> |  | 0.6 | 0.4 | 1.0 | 10.8 |
| Yves Missi | 99% | 15.6<br><sub>19,17,6,7,10</sub> | 4.5<br><sub>2,6,2,2,2</sub> |  | 5.3<br><sub>6,6,2,3,2</sub> |  | 0.9<br><sub>4,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.9 | 0.6 | 10.7 |
| DeAndre Jordan | 58% | 13.6<br><sub>1,17,15,19,-</sub> | 3.2<br><sub>0,2,0,7,-</sub> |  | 5.1<br><sub>0,7,6,5,-</sub> |  | 0.8<br><sub>0,0,0,3,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.5 | 0.6 | 9.1 |
| Terance Mann | 63% | 11.6<br><sub>-,-,8,7,12</sub> | 2.6<br><sub>-,-,6,2,2</sub> |  | 1.4<br><sub>-,-,1,0,2</sub> |  | 1.0<br><sub>-,-,1,0,2</sub> |  | 0.2<br><sub>-,-,2,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 5.0 |
| Karlo Matkovic | 72% | 9.7<br><sub>-,-,3,7,4</sub> | 3.3<br><sub>-,-,2,2,0</sub> |  | 2.3<br><sub>-,-,1,1,1</sub> |  | 0.5<br><sub>-,-,0,1,0</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.4 | 0.4 | 6.2 |

</details>

<details><summary>if Michael Porter Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bam Adebayo (MIA) | 99% | 35.8<br><sub>28,22,36,36,37</sub> | 22.3<br><sub>4,10,26,17,18</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 9.6<br><sub>6,7,10,6,6</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>7,2,6,3,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>0,0,1,1,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.4 | 0.9 | 1.9 | 35.6 |
| Davion Mitchell (MIA) | 93% | 35.1<br><sub>32,20,37,37,33</sub> | 13.2<br><sub>12,4,11,11,12</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>2,3,2,4,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 8.5<br><sub>9,2,6,9,7</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>1,1,1,2,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.3 | 2.3 | 24.7 |
| Giannis Antetokounmpo (MIA) | 97% | 34.3<br><sub>25,28,35,34,33</sub> | 28.6<br><sub>28,21,27,12,27</sub> | 28.5 · –<br><sub>o 47% · u 53%</sub> | 13.3<br><sub>9,7,10,9,13</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 5.6<br><sub>3,1,5,4,8</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 0.7<br><sub>2,2,3,0,1</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 1.1 | 1.4 | 3.2 | 47.4 |
| Pelle Larsson (MIA) | 92% | 26.4<br><sub>24,18,25,18,26</sub> | 10.7<br><sub>11,4,13,10,11</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>0,1,4,3,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>4,0,2,1,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0<br><sub>2,0,1,1,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.8 | 0.2 | 1.6 | 16.5 |
| Klay Thompson (MIA) | 99% | 25.6<br><sub>23,19,22,26,26</sub> | 13.3<br><sub>14,2,16,13,9</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>3,2,1,1,1</sub> |  | 1.8<br><sub>1,2,0,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>3,0,3,4,3</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.8 | 1.0 | 17.3 |
| Ryan Conwell (MIA) | 99% | 18.0<br><sub>13,18,26,4,20</sub> | 7.2<br><sub>8,3,9,0,17</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>1,2,1,0,2</sub> |  | 1.4<br><sub>0,4,2,0,1</sub> |  | 1.2<br><sub>2,1,2,0,4</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.2 | 1.0 | 10.1 |
| Nikola Jovic (MIA) | 96% | 17.3<br><sub>17,18,12,22,21</sub> | 6.2<br><sub>4,5,2,6,4</sub> |  | 3.1<br><sub>2,0,2,4,5</sub> |  | 2.2<br><sub>0,2,3,4,4</sub> |  | 0.8<br><sub>1,1,0,1,0</sub> |  | 0.5 | 0.4 | 0.8 | 11.5 |
| Andrew Wiggins (MIA) | 67% | 17.3<br><sub>14,27,24,6,-</sub> | 6.8<br><sub>7,9,8,0,-</sub> |  | 2.4<br><sub>1,3,2,0,-</sub> |  | 1.1<br><sub>1,0,0,1,-</sub> |  | 0.8<br><sub>1,1,2,0,-</sub> |  | 0.5 | 0.5 | 0.8 | 10.3 |
| Myron Gardner (MIA) | 71% | 16.2<br><sub>16,8,-,26,26</sub> | 5.6<br><sub>5,6,-,17,11</sub> | 8.5 · –<br><sub>o 40% · u 60%</sub> | 3.8<br><sub>2,1,-,7,7</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.0<br><sub>1,0,-,1,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7<br><sub>1,2,-,5,3</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.6 | 0.5 | 0.8 | 10.5 |
| Bobby Portis (MIA) | 76% | 12.2<br><sub>16,20,12,4,-</sub> | 5.6<br><sub>2,8,11,0,-</sub> |  | 3.5<br><sub>4,2,4,0,-</sub> |  | 0.7<br><sub>1,2,1,1,-</sub> |  | 0.7<br><sub>0,2,3,0,-</sub> |  | 0.4 | 0.3 | 0.4 | 9.8 |
| Simone Fontecchio (MIA) | 52% | 11.3<br><sub>7,4,-,-,17</sub> | 4.8<br><sub>0,0,-,-,0</sub> |  | 2.0<br><sub>2,1,-,-,2</sub> |  | 0.8<br><sub>0,0,-,-,0</sub> |  | 0.6<br><sub>0,0,-,-,0</sub> |  | 0.4 | 0.2 | 0.4 | 7.6 |
| Dru Smith (MIA) | 63% | 11.0<br><sub>7,24,10,9,-</sub> | 2.9<br><sub>0,7,0,5,-</sub> |  | 1.5<br><sub>0,4,2,1,-</sub> |  | 1.9<br><sub>2,4,6,0,-</sub> |  | 0.2<br><sub>0,1,0,1,-</sub> |  | 0.9 | 0.2 | 0.7 | 6.3 |
| Keshad Johnson (MIA) | 52% | 6.4<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.6 |
| Nick Richards (MIA) | 38% | 6.0<br><sub>7,4,-,-,-</sub> | 2.8<br><sub>2,0,-,-,-</sub> |  | 2.2<br><sub>2,1,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.0<br><sub>0,0,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 5.2 |
| Zion Williamson (NOP) | 91% | 32.5<br><sub>-,39,30,32,-</sub> | 21.9<br><sub>-,29,12,17,-</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 5.5<br><sub>-,4,3,5,-</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>-,4,2,0,-</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 0.4<br><sub>-,1,0,0,-</sub> |  | 1.2 | 0.7 | 2.4 | 30.6 |
| Jeremiah Fears (NOP) | 99% | 31.9<br><sub>39,32,29,30,39</sub> | 16.5<br><sub>24,15,14,8,27</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>5,5,4,3,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.3<br><sub>6,4,6,3,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.2<br><sub>2,0,0,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.4 | 0.5 | 2.4 | 26.2 |
| Jalen Green (NOP) | 99% | 30.1<br><sub>35,19,27,28,39</sub> | 16.5<br><sub>19,11,14,19,24</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>0,1,1,2,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>1,0,1,1,0</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>2,1,1,2,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.3 | 2.0 | 23.0 |
| Michael Porter Jr. (NOP) | 100% | 29.7<br><sub>28,32,25,-,-</sub> | 17.1<br><sub>11,19,10,-,-</sub> | 16.5 · – | 6.4<br><sub>9,9,0,-,-</sub> | 6.5 | 2.0<br><sub>1,3,2,-,-</sub> | 1.5 | 2.5<br><sub>1,1,2,-,-</sub> | 2.5 | 0.9 | 0.3 | 1.6 | 25.6 |
| Saddiq Bey (NOP) | 92% | 25.6<br><sub>31,25,23,-,31</sub> | 12.5<br><sub>16,17,16,-,13</sub> |  | 4.4<br><sub>6,8,3,-,6</sub> |  | 1.9<br><sub>2,2,2,-,0</sub> |  | 1.7<br><sub>2,2,2,-,0</sub> |  | 0.8 | 0.2 | 0.8 | 18.8 |
| Derik Queen (NOP) | 99% | 22.3<br><sub>25,15,20,21,34</sub> | 10.6<br><sub>7,8,6,15,20</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 7.7<br><sub>6,5,9,10,10</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>3,2,5,6,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 0.3<br><sub>1,0,0,0,0</sub> |  | 1.1 | 0.9 | 2.1 | 21.1 |
| Bennedict Mathurin (NOP) | 88% | 18.9<br><sub>-,-,10,25,27</sub> | 9.6<br><sub>-,-,6,20,20</sub> |  | 3.0<br><sub>-,-,1,3,5</sub> |  | 1.6<br><sub>-,-,1,1,4</sub> |  | 0.8<br><sub>-,-,1,2,2</sub> |  | 0.5 | 0.2 | 1.1 | 14.2 |
| Bryce McGowens (NOP) | 96% | 17.4<br><sub>23,18,7,27,28</sub> | 5.6<br><sub>9,0,0,2,1</sub> |  | 2.1<br><sub>1,2,0,3,6</sub> |  | 1.3<br><sub>1,0,0,1,5</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 9.0 |
| Trendon Watford (NOP) | 98% | 15.0<br><sub>22,7,16,20,17</sub> | 4.4<br><sub>5,0,3,2,2</sub> |  | 3.2<br><sub>6,0,2,5,4</sub> |  | 1.3<br><sub>3,0,1,1,0</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.5 | 0.3 | 0.8 | 8.9 |
| Yves Missi (NOP) | 99% | 12.6<br><sub>19,17,6,7,10</sub> | 3.5<br><sub>2,6,2,2,2</sub> |  | 4.3<br><sub>6,6,2,3,2</sub> |  | 0.7<br><sub>4,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.7 | 0.5 | 8.6 |
| DeAndre Jordan (NOP) | 58% | 11.0<br><sub>1,17,15,19,-</sub> | 2.6<br><sub>0,2,0,7,-</sub> |  | 4.3<br><sub>0,7,6,5,-</sub> |  | 0.7<br><sub>0,0,0,3,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.3 | 0.5 | 7.6 |
| Terance Mann (NOP) | 63% | 8.9<br><sub>-,-,8,7,12</sub> | 2.1<br><sub>-,-,6,2,2</sub> |  | 1.0<br><sub>-,-,1,0,2</sub> |  | 0.8<br><sub>-,-,1,0,2</sub> |  | 0.1<br><sub>-,-,2,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.9 |
| Karlo Matkovic (NOP) | 72% | 7.9<br><sub>-,-,3,7,4</sub> | 2.7<br><sub>-,-,2,2,0</sub> |  | 2.0<br><sub>-,-,1,1,1</sub> |  | 0.4<br><sub>-,-,0,1,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.3 | 0.3 | 0.4 | 5.1 |

</details>


### DAL @ ATL
Out: Mouhamed Gueye (ATL), Jalen Johnson (ATL), Jock Landale (ATL), Asa Newell (ATL), Aaron Wiggins (ATL), Kyrie Irving (DAL), Dereck Lively II (DAL), P.J. Washington (DAL)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 109.0–116.9 | DAL 29% | 3.49 / 1.40 | ATL -7.5 | 225.5 | ATL -6.5 covers 54%; o224.5 53% |
| Expected (weighted by chance each plays) | 109.7–114.1 | DAL 38% | 2.65 / 1.61 | ATL -4.5 | 223.5 | ATL -6.5 covers 44%; o224.5 47% |
| if Caleb Martin plays | 108.4–116.1 | DAL 29% | 3.43 / 1.41 | ATL -7.5 | 224.5 | ATL -6.5 covers 54%; o224.5 50% |
| if Daniel Gafford plays | 107.6–114.7 | DAL 31% | 3.27 / 1.44 | ATL -7.5 | 222.5 | ATL -6.5 covers 52%; o224.5 45% |
| if Cooper Flagg plays | 108.8–115.0 | DAL 33% | 3.07 / 1.48 | ATL -6.5 | 223.5 | ATL -6.5 covers 50%; o224.5 48% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Wilson (ATL) | Questionable | 55% | 15.1 | 6.3 | 2.3 | 1.1 | 0.7 | 0.4 | 0.1 | 0.7 | 9.8 | small |
| Caleb Martin (DAL) | Day-To-Day | 70% | 28.9 | 11.1 | 4.5 | 3.8 | 1.2 | 1.2 | 0.5 | 1.7 | 19.5 | full tables below |
| Daniel Gafford (DAL) | Day-To-Day | 70% | 30.6 | 14.8 | 8.3 | 2.9 | 0.4 | 1.0 | 1.4 | 2.3 | 26.1 | full tables below |
| Cooper Flagg (DAL) | Day-To-Day | 70% | 36.2 | 28.4 | 7.4 | 8.7 | 2.0 | 1.6 | 1.1 | 4.0 | 44.4 | full tables below |

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zaccharie Risacher | 99% | 34.6<br><sub>29,35,20,27,34</sub> | 15.6<br><sub>20,14,3,13,15</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>2,7,2,4,7</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 2.2<br><sub>2,0,1,1,2</sub> |  | 1.5<br><sub>2,0,1,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.8 | 1.8 | 23.6 |
| Santi Aldama | 99% | 33.6<br><sub>19,24,26,32,34</sub> | 18.6<br><sub>6,2,18,24,23</sub> |  | 7.2<br><sub>3,5,3,5,7</sub> |  | 4.0<br><sub>3,2,2,2,5</sub> |  | 1.9<br><sub>0,0,3,4,2</sub> |  | 1.0 | 0.6 | 2.4 | 29.8 |
| Morez Johnson Jr. | 99% | 33.5<br><sub>31,33,30,27,28</sub> | 14.7<br><sub>16,14,8,9,8</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 7.9<br><sub>13,5,10,6,8</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>2,2,2,0,4</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 1.1 | 0.6 | 2.4 | 26.4 |
| Naji Marshall | 88% | 31.0<br><sub>12,-,15,24,27</sub> | 17.4<br><sub>3,-,10,15,14</sub> |  | 4.3<br><sub>0,-,1,3,3</sub> |  | 4.0<br><sub>1,-,1,4,2</sub> |  | 1.3<br><sub>1,-,1,2,0</sub> |  | 1.5 | 0.2 | 2.7 | 25.8 |
| Walter Clayton Jr. | 99% | 29.1<br><sub>17,10,8,9,23</sub> | 14.0<br><sub>3,0,0,1,9</sub> |  | 3.3<br><sub>1,0,0,1,2</sub> |  | 4.8<br><sub>5,2,2,0,8</sub> |  | 1.8<br><sub>1,0,0,0,2</sub> |  | 0.9 | 0.3 | 2.7 | 22.2 |
| Sergio de Larrea | 72% | 29.1<br><sub>-,9,9,9,22</sub> | 12.4<br><sub>-,1,2,4,12</sub> |  | 4.7<br><sub>-,3,2,1,2</sub> |  | 3.4<br><sub>-,1,2,2,3</sub> |  | 1.1<br><sub>-,0,0,0,1</sub> |  | 0.9 | 0.4 | 1.8 | 20.5 |
| Max Christie | 99% | 27.8<br><sub>30,23,22,19,14</sub> | 13.5<br><sub>22,9,11,3,5</sub> |  | 3.4<br><sub>2,2,3,3,2</sub> |  | 1.7<br><sub>3,0,0,2,0</sub> |  | 1.9<br><sub>6,3,3,1,1</sub> |  | 0.7 | 0.4 | 1.7 | 18.5 |
| Marcus Sasser | 52% | 24.3<br><sub>-,2,-,-,28</sub> | 11.0<br><sub>-,0,-,-,20</sub> |  | 2.3<br><sub>-,0,-,-,1</sub> |  | 2.5<br><sub>-,0,-,-,0</sub> |  | 1.6<br><sub>-,0,-,-,1</sub> |  | 0.8 | 0.2 | 1.7 | 15.8 |
| Moussa Cisse | 67% | 21.1<br><sub>5,4,2,-,27</sub> | 6.8<br><sub>0,0,0,-,8</sub> |  | 9.1<br><sub>5,0,0,-,12</sub> |  | 0.8<br><sub>0,0,0,-,1</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.8 | 1.2 | 1.5 | 16.7 |
| Tarik Biberovic | 52% | 18.7<br><sub>-,-,-,-,3</sub> | 0.9<br><sub>-,-,-,-,0</sub> |  | 4.5<br><sub>-,-,-,-,1</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.7 | 0.4 | 0.5 | 6.0 |

</details>

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels | 99% | 35.4<br><sub>31,35,26,36,36</sub> | 12.4<br><sub>2,22,13,18,10</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 8.8<br><sub>6,14,8,15,11</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>6,4,3,7,4</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 0.6<br><sub>0,2,1,0,0</sub> | 0.5<br><sub>o 41% · u 59%</sub> | 3.1 | 0.5 | 1.7 | 27.9 |
| Nickeil Alexander-Walker | 99% | 34.8<br><sub>32,31,26,32,35</sub> | 23.8<br><sub>19,12,7,28,32</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>2,4,1,3,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>5,4,1,3,9</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>1,1,1,6,6</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.6 | 2.4 | 31.3 |
| Onyeka Okongwu | 99% | 33.3<br><sub>26,33,25,29,32</sub> | 17.4<br><sub>21,29,12,15,13</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 8.1<br><sub>5,8,9,8,9</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>2,3,3,0,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>3,3,2,2,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.0 | 1.1 | 1.9 | 28.7 |
| Kingston Flemings | 98% | 32.6<br><sub>26,35,30,30,31</sub> | 13.2<br><sub>11,12,13,16,12</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>2,1,1,3,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 6.7<br><sub>5,8,5,5,7</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 0.9<br><sub>0,0,0,2,1</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.3 | 2.4 | 23.6 |
| Luguentz Dort | 99% | 30.5<br><sub>29,33,23,29,29</sub> | 12.6<br><sub>27,19,2,8,16</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>9,2,3,3,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>4,0,1,1,0</sub> |  | 1.9<br><sub>4,4,0,0,2</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.3 | 1.1 | 18.2 |
| Corey Kispert | 98% | 24.8<br><sub>29,18,-,23,22</sub> | 12.6<br><sub>16,0,-,11,14</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 3.8<br><sub>5,2,-,6,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>0,2,-,2,3</sub> |  | 2.0<br><sub>4,0,-,3,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.2 | 1.2 | 18.3 |
| Zuby Ejiofor | 98% | 24.8<br><sub>21,20,29,26,22</sub> | 9.2<br><sub>13,6,10,9,7</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 5.6<br><sub>9,3,10,5,9</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.6<br><sub>0,3,1,1,1</sub> |  | 1.0<br><sub>2,0,1,1,0</sub> |  | 0.6 | 0.7 | 1.0 | 16.3 |
| CJ McCollum | 99% | 24.0<br><sub>-,-,-,18,18</sub> | 14.0<br><sub>-,-,-,2,13</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>-,-,-,3,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>-,-,-,1,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>-,-,-,0,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.5 | 1.8 | 20.1 |
| RayJ Dennis | 28% | 11.9<br><sub>22,13,23,-,-</sub> | 5.0<br><sub>9,2,9,-,-</sub> |  | 1.7<br><sub>4,2,5,-,-</sub> |  | 1.9<br><sub>5,2,2,-,-</sub> |  | 0.5<br><sub>0,0,1,-,-</sub> |  | 0.4 | 0.2 | 0.8 | 8.6 |
| Dorian Finney-Smith | 48% | 9.4<br><sub>-,8,9,-,-</sub> | 2.5<br><sub>-,0,0,-,-</sub> |  | 1.3<br><sub>-,0,0,-,-</sub> |  | 0.5<br><sub>-,0,1,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.3 |
| Rafael Castro | 28% | 7.2<br><sub>-,-,4,-,-</sub> | 2.4<br><sub>-,-,3,-,-</sub> |  | 1.8<br><sub>-,-,1,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 4.7 |

</details>

<details><summary>if Caleb Martin plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels (ATL) | 99% | 35.3<br><sub>31,35,26,36,36</sub> | 12.4<br><sub>2,22,13,18,10</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 8.8<br><sub>6,14,8,15,11</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>6,4,3,7,4</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 0.6<br><sub>0,2,1,0,0</sub> | 0.5<br><sub>o 41% · u 59%</sub> | 3.1 | 0.5 | 1.7 | 27.8 |
| Nickeil Alexander-Walker (ATL) | 99% | 34.8<br><sub>32,31,26,32,35</sub> | 23.9<br><sub>19,12,7,28,32</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>2,4,1,3,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>5,4,1,3,9</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>1,1,1,6,6</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.6 | 2.4 | 31.5 |
| Onyeka Okongwu (ATL) | 99% | 33.2<br><sub>26,33,25,29,32</sub> | 17.2<br><sub>21,29,12,15,13</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 8.1<br><sub>5,8,9,8,9</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>2,3,3,0,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>3,3,2,2,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.0 | 1.1 | 1.9 | 28.4 |
| Kingston Flemings (ATL) | 98% | 32.7<br><sub>26,35,30,30,31</sub> | 13.1<br><sub>11,12,13,16,12</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>2,1,1,3,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 6.7<br><sub>5,8,5,5,7</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 0.9<br><sub>0,0,0,2,1</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.3 | 2.4 | 23.5 |
| Luguentz Dort (ATL) | 99% | 30.5<br><sub>29,33,23,29,29</sub> | 12.6<br><sub>27,19,2,8,16</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>9,2,3,3,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>4,0,1,1,0</sub> |  | 1.9<br><sub>4,4,0,0,2</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.3 | 1.2 | 18.2 |
| Zuby Ejiofor (ATL) | 98% | 24.9<br><sub>21,20,29,26,22</sub> | 9.2<br><sub>13,6,10,9,7</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 5.6<br><sub>9,3,10,5,9</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.6<br><sub>0,3,1,1,1</sub> |  | 0.9<br><sub>2,0,1,1,0</sub> |  | 0.6 | 0.7 | 1.0 | 16.4 |
| Corey Kispert (ATL) | 98% | 24.7<br><sub>29,18,-,23,22</sub> | 12.5<br><sub>16,0,-,11,14</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 3.8<br><sub>5,2,-,6,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>0,2,-,2,3</sub> |  | 2.0<br><sub>4,0,-,3,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.2 | 1.2 | 18.3 |
| CJ McCollum (ATL) | 99% | 24.1<br><sub>-,-,-,18,18</sub> | 13.9<br><sub>-,-,-,2,13</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>-,-,-,3,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>-,-,-,1,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>-,-,-,0,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.4 | 1.9 | 20.0 |
| RayJ Dennis (ATL) | 28% | 11.8<br><sub>22,13,23,-,-</sub> | 4.9<br><sub>9,2,9,-,-</sub> |  | 1.7<br><sub>4,2,5,-,-</sub> |  | 1.8<br><sub>5,2,2,-,-</sub> |  | 0.5<br><sub>0,0,1,-,-</sub> |  | 0.4 | 0.2 | 0.8 | 8.4 |
| Dorian Finney-Smith (ATL) | 48% | 9.5<br><sub>-,8,9,-,-</sub> | 2.5<br><sub>-,0,0,-,-</sub> |  | 1.3<br><sub>-,0,0,-,-</sub> |  | 0.5<br><sub>-,0,1,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.3 |
| Rafael Castro (ATL) | 28% | 7.3<br><sub>-,-,4,-,-</sub> | 2.4<br><sub>-,-,3,-,-</sub> |  | 1.8<br><sub>-,-,1,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 4.7 |
| Zaccharie Risacher (DAL) | 99% | 33.5<br><sub>29,35,20,27,34</sub> | 14.8<br><sub>20,14,3,13,15</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 5.5<br><sub>2,7,2,4,7</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 2.1<br><sub>2,0,1,1,2</sub> |  | 1.4<br><sub>2,0,1,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.8 | 1.6 | 22.3 |
| Santi Aldama (DAL) | 99% | 32.4<br><sub>19,24,26,32,34</sub> | 17.1<br><sub>6,2,18,24,23</sub> |  | 6.9<br><sub>3,5,3,5,7</sub> |  | 3.9<br><sub>3,2,2,2,5</sub> |  | 1.7<br><sub>0,0,3,4,2</sub> |  | 1.0 | 0.5 | 2.2 | 27.9 |
| Morez Johnson Jr. (DAL) | 99% | 32.0<br><sub>31,33,30,27,28</sub> | 13.3<br><sub>16,14,8,9,8</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 7.4<br><sub>13,5,10,6,8</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>2,2,2,0,4</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 1.1 | 0.5 | 2.2 | 24.3 |
| Naji Marshall (DAL) | 88% | 30.0<br><sub>12,-,15,24,27</sub> | 16.0<br><sub>3,-,10,15,14</sub> |  | 4.0<br><sub>0,-,1,3,3</sub> |  | 4.0<br><sub>1,-,1,4,2</sub> |  | 1.3<br><sub>1,-,1,2,0</sub> |  | 1.5 | 0.2 | 2.5 | 24.0 |
| Caleb Martin (DAL) | 100% | 28.9<br><sub>26,28,34,23,-</sub> | 11.1<br><sub>16,26,13,3,-</sub> |  | 4.5<br><sub>1,6,4,5,-</sub> |  | 3.8<br><sub>4,0,3,2,-</sub> |  | 1.2<br><sub>4,4,2,1,-</sub> |  | 1.2 | 0.5 | 1.7 | 19.5 |
| Walter Clayton Jr. (DAL) | 99% | 25.8<br><sub>17,10,8,9,23</sub> | 11.8<br><sub>3,0,0,1,9</sub> |  | 2.9<br><sub>1,0,0,1,2</sub> |  | 4.4<br><sub>5,2,2,0,8</sub> |  | 1.6<br><sub>1,0,0,0,2</sub> |  | 0.8 | 0.3 | 2.3 | 19.2 |
| Max Christie (DAL) | 99% | 25.6<br><sub>30,23,22,19,14</sub> | 11.6<br><sub>22,9,11,3,5</sub> |  | 3.1<br><sub>2,2,3,3,2</sub> |  | 1.5<br><sub>3,0,0,2,0</sub> |  | 1.7<br><sub>6,3,3,1,1</sub> |  | 0.7 | 0.3 | 1.4 | 16.2 |
| Sergio de Larrea (DAL) | 72% | 25.2<br><sub>-,9,9,9,22</sub> | 10.2<br><sub>-,1,2,4,12</sub> |  | 4.0<br><sub>-,3,2,1,2</sub> |  | 2.8<br><sub>-,1,2,2,3</sub> |  | 0.9<br><sub>-,0,0,0,1</sub> |  | 0.8 | 0.3 | 1.4 | 17.0 |
| Marcus Sasser (DAL) | 52% | 20.7<br><sub>-,2,-,-,28</sub> | 9.0<br><sub>-,0,-,-,20</sub> |  | 1.9<br><sub>-,0,-,-,1</sub> |  | 2.0<br><sub>-,0,-,-,0</sub> |  | 1.2<br><sub>-,0,-,-,1</sub> |  | 0.7 | 0.2 | 1.3 | 12.9 |
| Moussa Cisse (DAL) | 67% | 17.3<br><sub>5,4,2,-,27</sub> | 5.4<br><sub>0,0,0,-,8</sub> |  | 7.1<br><sub>5,0,0,-,12</sub> |  | 0.6<br><sub>0,0,0,-,1</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.7 | 1.0 | 1.1 | 13.2 |
| Tarik Biberovic (DAL) | 52% | 13.6<br><sub>-,-,-,-,3</sub> | 0.7<br><sub>-,-,-,-,0</sub> |  | 3.2<br><sub>-,-,-,-,1</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.3 | 0.4 | 4.4 |

</details>

<details><summary>if Daniel Gafford plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels (ATL) | 99% | 35.3<br><sub>31,35,26,36,36</sub> | 12.3<br><sub>2,22,13,18,10</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 8.8<br><sub>6,14,8,15,11</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>6,4,3,7,4</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 0.6<br><sub>0,2,1,0,0</sub> | 0.5<br><sub>o 41% · u 59%</sub> | 3.1 | 0.5 | 1.7 | 27.7 |
| Nickeil Alexander-Walker (ATL) | 99% | 34.8<br><sub>32,31,26,32,35</sub> | 23.9<br><sub>19,12,7,28,32</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>2,4,1,3,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>5,4,1,3,9</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>1,1,1,6,6</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.6 | 2.4 | 31.4 |
| Onyeka Okongwu (ATL) | 99% | 33.2<br><sub>26,33,25,29,32</sub> | 17.1<br><sub>21,29,12,15,13</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 8.1<br><sub>5,8,9,8,9</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>2,3,3,0,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>3,3,2,2,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.0 | 1.1 | 1.8 | 28.4 |
| Kingston Flemings (ATL) | 98% | 32.7<br><sub>26,35,30,30,31</sub> | 13.1<br><sub>11,12,13,16,12</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>2,1,1,3,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>5,8,5,5,7</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 0.9<br><sub>0,0,0,2,1</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.3 | 2.4 | 23.5 |
| Luguentz Dort (ATL) | 99% | 30.6<br><sub>29,33,23,29,29</sub> | 12.5<br><sub>27,19,2,8,16</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>9,2,3,3,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>4,0,1,1,0</sub> |  | 1.9<br><sub>4,4,0,0,2</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.3 | 1.2 | 18.1 |
| Zuby Ejiofor (ATL) | 98% | 24.9<br><sub>21,20,29,26,22</sub> | 9.2<br><sub>13,6,10,9,7</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 5.6<br><sub>9,3,10,5,9</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.6<br><sub>0,3,1,1,1</sub> |  | 1.0<br><sub>2,0,1,1,0</sub> |  | 0.6 | 0.7 | 1.0 | 16.4 |
| Corey Kispert (ATL) | 98% | 24.7<br><sub>29,18,-,23,22</sub> | 12.4<br><sub>16,0,-,11,14</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 3.8<br><sub>5,2,-,6,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>0,2,-,2,3</sub> |  | 2.0<br><sub>4,0,-,3,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.2 | 1.2 | 18.2 |
| CJ McCollum (ATL) | 99% | 24.1<br><sub>-,-,-,18,18</sub> | 13.8<br><sub>-,-,-,2,13</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>-,-,-,3,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>-,-,-,1,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>-,-,-,0,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.5 | 1.9 | 20.0 |
| RayJ Dennis (ATL) | 28% | 11.8<br><sub>22,13,23,-,-</sub> | 4.7<br><sub>9,2,9,-,-</sub> |  | 1.7<br><sub>4,2,5,-,-</sub> |  | 1.9<br><sub>5,2,2,-,-</sub> |  | 0.5<br><sub>0,0,1,-,-</sub> |  | 0.4 | 0.2 | 0.8 | 8.3 |
| Dorian Finney-Smith (ATL) | 48% | 9.5<br><sub>-,8,9,-,-</sub> | 2.5<br><sub>-,0,0,-,-</sub> |  | 1.3<br><sub>-,0,0,-,-</sub> |  | 0.5<br><sub>-,0,1,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.3 |
| Rafael Castro (ATL) | 28% | 7.3<br><sub>-,-,4,-,-</sub> | 2.4<br><sub>-,-,3,-,-</sub> |  | 1.7<br><sub>-,-,1,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 4.6 |
| Zaccharie Risacher (DAL) | 99% | 33.5<br><sub>29,35,20,27,34</sub> | 14.5<br><sub>20,14,3,13,15</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 5.4<br><sub>2,7,2,4,7</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 2.1<br><sub>2,0,1,1,2</sub> |  | 1.4<br><sub>2,0,1,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.8 | 1.6 | 22.1 |
| Santi Aldama (DAL) | 99% | 32.3<br><sub>19,24,26,32,34</sub> | 16.8<br><sub>6,2,18,24,23</sub> |  | 6.8<br><sub>3,5,3,5,7</sub> |  | 3.9<br><sub>3,2,2,2,5</sub> |  | 1.8<br><sub>0,0,3,4,2</sub> |  | 1.0 | 0.5 | 2.2 | 27.4 |
| Morez Johnson Jr. (DAL) | 99% | 31.8<br><sub>31,33,30,27,28</sub> | 13.1<br><sub>16,14,8,9,8</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 7.3<br><sub>13,5,10,6,8</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>2,2,2,0,4</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 1.1 | 0.5 | 2.1 | 23.9 |
| Daniel Gafford (DAL) | 100% | 30.6<br><sub>33,34,34,32,-</sub> | 14.8<br><sub>13,12,11,4,-</sub> | 12.5 · – | 8.3<br><sub>13,7,7,4,-</sub> | 7.5 | 2.9<br><sub>6,5,0,2,-</sub> | 1.5 | 0.4<br><sub>1,0,0,0,-</sub> | 0.5 | 1.0 | 1.4 | 2.3 | 26.1 |
| Naji Marshall (DAL) | 88% | 29.4<br><sub>12,-,15,24,27</sub> | 15.4<br><sub>3,-,10,15,14</sub> |  | 4.0<br><sub>0,-,1,3,3</sub> |  | 3.9<br><sub>1,-,1,4,2</sub> |  | 1.3<br><sub>1,-,1,2,0</sub> |  | 1.4 | 0.2 | 2.5 | 23.3 |
| Max Christie (DAL) | 99% | 25.6<br><sub>30,23,22,19,14</sub> | 11.3<br><sub>22,9,11,3,5</sub> |  | 3.1<br><sub>2,2,3,3,2</sub> |  | 1.5<br><sub>3,0,0,2,0</sub> |  | 1.8<br><sub>6,3,3,1,1</sub> |  | 0.6 | 0.3 | 1.4 | 15.9 |
| Walter Clayton Jr. (DAL) | 99% | 25.3<br><sub>17,10,8,9,23</sub> | 11.3<br><sub>3,0,0,1,9</sub> |  | 2.9<br><sub>1,0,0,1,2</sub> |  | 4.3<br><sub>5,2,2,0,8</sub> |  | 1.6<br><sub>1,0,0,0,2</sub> |  | 0.8 | 0.2 | 2.2 | 18.6 |
| Sergio de Larrea (DAL) | 72% | 24.2<br><sub>-,9,9,9,22</sub> | 9.3<br><sub>-,1,2,4,12</sub> |  | 3.9<br><sub>-,3,2,1,2</sub> |  | 2.7<br><sub>-,1,2,2,3</sub> |  | 0.9<br><sub>-,0,0,0,1</sub> |  | 0.8 | 0.3 | 1.4 | 16.0 |
| Marcus Sasser (DAL) | 52% | 20.6<br><sub>-,2,-,-,28</sub> | 9.0<br><sub>-,0,-,-,20</sub> |  | 1.9<br><sub>-,0,-,-,1</sub> |  | 2.0<br><sub>-,0,-,-,0</sub> |  | 1.2<br><sub>-,0,-,-,1</sub> |  | 0.7 | 0.2 | 1.3 | 12.8 |
| Moussa Cisse (DAL) | 67% | 17.7<br><sub>5,4,2,-,27</sub> | 5.5<br><sub>0,0,0,-,8</sub> |  | 7.2<br><sub>5,0,0,-,12</sub> |  | 0.7<br><sub>0,0,0,-,1</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.7 | 1.0 | 1.2 | 13.4 |
| Tarik Biberovic (DAL) | 52% | 13.0<br><sub>-,-,-,-,3</sub> | 0.6<br><sub>-,-,-,-,0</sub> |  | 3.0<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.3 | 0.4 | 4.1 |

</details>

<details><summary>if Cooper Flagg plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels (ATL) | 99% | 35.4<br><sub>31,35,26,36,36</sub> | 12.4<br><sub>2,22,13,18,10</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 8.8<br><sub>6,14,8,15,11</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>6,4,3,7,4</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 0.6<br><sub>0,2,1,0,0</sub> | 0.5<br><sub>o 41% · u 59%</sub> | 3.0 | 0.5 | 1.7 | 27.8 |
| Nickeil Alexander-Walker (ATL) | 99% | 34.8<br><sub>32,31,26,32,35</sub> | 23.8<br><sub>19,12,7,28,32</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>2,4,1,3,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>5,4,1,3,9</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>1,1,1,6,6</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.2 | 0.6 | 2.4 | 31.4 |
| Onyeka Okongwu (ATL) | 99% | 33.3<br><sub>26,33,25,29,32</sub> | 17.3<br><sub>21,29,12,15,13</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 8.1<br><sub>5,8,9,8,9</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 3.2<br><sub>2,3,3,0,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.1<br><sub>3,3,2,2,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.0 | 1.1 | 1.9 | 28.6 |
| Kingston Flemings (ATL) | 98% | 32.7<br><sub>26,35,30,30,31</sub> | 13.1<br><sub>11,12,13,16,12</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>2,1,1,3,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 6.7<br><sub>5,8,5,5,7</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 0.9<br><sub>0,0,0,2,1</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 1.1 | 0.3 | 2.4 | 23.6 |
| Luguentz Dort (ATL) | 99% | 30.5<br><sub>29,33,23,29,29</sub> | 12.5<br><sub>27,19,2,8,16</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>9,2,3,3,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>4,0,1,1,0</sub> |  | 1.9<br><sub>4,4,0,0,2</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 1.1 | 0.3 | 1.1 | 18.1 |
| Zuby Ejiofor (ATL) | 98% | 24.8<br><sub>21,20,29,26,22</sub> | 9.2<br><sub>13,6,10,9,7</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 5.5<br><sub>9,3,10,5,9</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.6<br><sub>0,3,1,1,1</sub> |  | 1.0<br><sub>2,0,1,1,0</sub> |  | 0.6 | 0.7 | 1.0 | 16.3 |
| Corey Kispert (ATL) | 98% | 24.8<br><sub>29,18,-,23,22</sub> | 12.4<br><sub>16,0,-,11,14</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 3.8<br><sub>5,2,-,6,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>0,2,-,2,3</sub> |  | 2.0<br><sub>4,0,-,3,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.2 | 1.2 | 18.2 |
| CJ McCollum (ATL) | 99% | 24.0<br><sub>-,-,-,18,18</sub> | 13.9<br><sub>-,-,-,2,13</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>-,-,-,3,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>-,-,-,1,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>-,-,-,0,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.5 | 1.9 | 20.0 |
| RayJ Dennis (ATL) | 28% | 11.9<br><sub>22,13,23,-,-</sub> | 4.9<br><sub>9,2,9,-,-</sub> |  | 1.7<br><sub>4,2,5,-,-</sub> |  | 1.9<br><sub>5,2,2,-,-</sub> |  | 0.5<br><sub>0,0,1,-,-</sub> |  | 0.4 | 0.2 | 0.8 | 8.4 |
| Dorian Finney-Smith (ATL) | 48% | 9.4<br><sub>-,8,9,-,-</sub> | 2.5<br><sub>-,0,0,-,-</sub> |  | 1.3<br><sub>-,0,0,-,-</sub> |  | 0.5<br><sub>-,0,1,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.3 |
| Rafael Castro (ATL) | 28% | 7.3<br><sub>-,-,4,-,-</sub> | 2.4<br><sub>-,-,3,-,-</sub> |  | 1.7<br><sub>-,-,1,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 4.7 |
| Cooper Flagg (DAL) | 100% | 36.2<br><sub>37,38,40,37,-</sub> | 28.4<br><sub>29,39,41,39,-</sub> | 28.5 · – | 7.4<br><sub>8,7,7,11,-</sub> | 6.5 | 8.7<br><sub>7,15,15,10,-</sub> | 8.5 | 2.0<br><sub>3,2,0,5,-</sub> | 1.5 | 1.6 | 1.1 | 4.0 | 44.4 |
| Zaccharie Risacher (DAL) | 99% | 33.0<br><sub>29,35,20,27,34</sub> | 12.8<br><sub>20,14,3,13,15</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>2,7,2,4,7</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 1.7<br><sub>2,0,1,1,2</sub> |  | 1.3<br><sub>2,0,1,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.8 | 1.3 | 19.8 |
| Santi Aldama (DAL) | 99% | 31.8<br><sub>19,24,26,32,34</sub> | 14.9<br><sub>6,2,18,24,23</sub> |  | 6.5<br><sub>3,5,3,5,7</sub> |  | 3.0<br><sub>3,2,2,2,5</sub> |  | 1.8<br><sub>0,0,3,4,2</sub> |  | 0.9 | 0.6 | 1.5 | 24.3 |
| Morez Johnson Jr. (DAL) | 99% | 31.3<br><sub>31,33,30,27,28</sub> | 11.8<br><sub>16,14,8,9,8</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 7.0<br><sub>13,5,10,6,8</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>2,2,2,0,4</sub> |  | 0.4<br><sub>0,0,0,1,0</sub> |  | 1.1 | 0.6 | 1.7 | 21.4 |
| Naji Marshall (DAL) | 88% | 28.8<br><sub>12,-,15,24,27</sub> | 13.5<br><sub>3,-,10,15,14</sub> |  | 3.9<br><sub>0,-,1,3,3</sub> |  | 3.0<br><sub>1,-,1,4,2</sub> |  | 1.2<br><sub>1,-,1,2,0</sub> |  | 1.4 | 0.2 | 1.9 | 20.4 |
| Max Christie (DAL) | 99% | 24.7<br><sub>30,23,22,19,14</sub> | 9.9<br><sub>22,9,11,3,5</sub> |  | 2.9<br><sub>2,2,3,3,2</sub> |  | 1.2<br><sub>3,0,0,2,0</sub> |  | 1.6<br><sub>6,3,3,1,1</sub> |  | 0.6 | 0.4 | 0.9 | 13.9 |
| Walter Clayton Jr. (DAL) | 99% | 23.2<br><sub>17,10,8,9,23</sub> | 8.7<br><sub>3,0,0,1,9</sub> |  | 2.6<br><sub>1,0,0,1,2</sub> |  | 3.7<br><sub>5,2,2,0,8</sub> |  | 1.3<br><sub>1,0,0,0,2</sub> |  | 0.7 | 0.2 | 1.6 | 15.1 |
| Sergio de Larrea (DAL) | 72% | 22.4<br><sub>-,9,9,9,22</sub> | 7.7<br><sub>-,1,2,4,12</sub> |  | 3.7<br><sub>-,3,2,1,2</sub> |  | 2.4<br><sub>-,1,2,2,3</sub> |  | 0.7<br><sub>-,0,0,0,1</sub> |  | 0.7 | 0.3 | 1.1 | 13.8 |
| Marcus Sasser (DAL) | 52% | 19.0<br><sub>-,2,-,-,28</sub> | 7.4<br><sub>-,0,-,-,20</sub> |  | 1.7<br><sub>-,0,-,-,1</sub> |  | 1.7<br><sub>-,0,-,-,0</sub> |  | 1.0<br><sub>-,0,-,-,1</sub> |  | 0.6 | 0.2 | 0.9 | 10.8 |
| Moussa Cisse (DAL) | 67% | 16.2<br><sub>5,4,2,-,27</sub> | 4.5<br><sub>0,0,0,-,8</sub> |  | 6.7<br><sub>5,0,0,-,12</sub> |  | 0.5<br><sub>0,0,0,-,1</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.6 | 0.9 | 0.8 | 11.7 |
| Tarik Biberovic (DAL) | 52% | 11.4<br><sub>-,-,-,-,3</sub> | 0.6<br><sub>-,-,-,-,0</sub> |  | 2.8<br><sub>-,-,-,-,1</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.3 | 0.4 | 3.8 |

</details>


### LAL @ CHI
Out: Tobe Awaka (CHI), Jaylin Sellers (CHI), Jalen Smith (CHI), Dailyn Swain (CHI)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 116.4–113.4 | LAL 59% | 1.70 / 2.42 | CHI +3.5 | 229.5 | CHI +7.5 covers 63%; o231.5 46% |
| Expected (weighted by chance each plays) | 117.2–114.6 | LAL 57% | 1.74 / 2.35 | CHI +2.5 | 231.5 | CHI +7.5 covers 64%; o231.5 49% |
| if Josh Giddey plays | 117.3–115.3 | LAL 56% | 1.80 / 2.25 | CHI +2.5 | 232.5 | CHI +7.5 covers 65%; o231.5 52% |
| if Walker Kessler plays | 117.2–113.7 | LAL 60% | 1.67 / 2.50 | CHI +3.5 | 230.5 | CHI +7.5 covers 61%; o231.5 48% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Chris Manon (LAL) | Day-To-Day | 70% | 5.8 | 1.6 | 1.2 | 0.4 | 0.1 | 0.3 | 0.1 | 0.2 | 3.2 | small |
| Josh Giddey (CHI) | Questionable | 55% | 27.4 | 11.0 | 6.5 | 8.5 | 1.3 | 0.9 | 0.5 | 2.9 | 26.1 | full tables below |
| Walker Kessler (LAL) | Questionable | 55% | 29.7 | 10.1 | 11.4 | 1.9 | 0.0 | 0.8 | 2.5 | 1.5 | 23.4 | full tables below |

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 36.7<br><sub>27,34,36,35,37</sub> | 24.8<br><sub>18,25,40,19,33</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>3,7,3,2,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.8<br><sub>4,6,9,7,8</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>1,1,4,1,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.4 | 2.9 | 35.0 |
| Luka Doncic | 99% | 36.5<br><sub>24,-,-,35,37</sub> | 35.9<br><sub>24,-,-,40,36</sub> | 34.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>2,-,-,3,8</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 8.0<br><sub>8,-,-,10,11</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 4.5<br><sub>4,-,-,6,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.8 | 0.6 | 3.9 | 50.7 |
| Quentin Grimes | 99% | 30.9<br><sub>22,32,36,30,31</sub> | 12.2<br><sub>4,18,23,21,12</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>4,2,3,6,0</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.9<br><sub>2,5,5,3,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>0,3,3,7,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.4 | 1.5 | 18.5 |
| Jake LaRavia | 99% | 26.3<br><sub>18,28,24,18,28</sub> | 7.5<br><sub>4,5,8,15,16</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>3,5,4,4,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>0,1,3,1,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8<br><sub>1,1,1,2,2</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 1.3 | 0.6 | 1.0 | 13.5 |
| Matisse Thybulle | 99% | 22.8<br><sub>16,27,29,24,22</sub> | 5.2<br><sub>0,13,4,0,3</sub> | 5.5 · –<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>4,2,1,2,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1<br><sub>0,0,2,2,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.8<br><sub>0,3,1,0,1</sub> | 1.5<br><sub>o 29% · u 71%</sub> | 2.5 | 0.7 | 0.7 | 8.9 |
| Carson Cooper | 58% | 18.2<br><sub>-,-,14,15,27</sub> | 4.1<br><sub>-,-,0,4,6</sub> |  | 4.9<br><sub>-,-,5,1,7</sub> |  | 1.3<br><sub>-,-,0,1,1</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.5 | 0.6 | 0.8 | 10.3 |
| Sandro Mamukelashvili | 99% | 16.9<br><sub>16,13,16,20,15</sub> | 6.3<br><sub>7,7,6,8,2</sub> |  | 3.6<br><sub>6,1,4,5,2</sub> |  | 1.1<br><sub>0,0,3,2,2</sub> |  | 0.7<br><sub>2,1,0,0,0</sub> |  | 0.6 | 0.4 | 0.6 | 11.1 |
| Ziaire Williams | 99% | 16.6<br><sub>18,19,18,16,12</sub> | 5.4<br><sub>16,4,10,2,0</sub> |  | 2.2<br><sub>1,2,4,1,3</sub> |  | 0.8<br><sub>0,0,2,0,0</sub> |  | 0.7<br><sub>2,0,2,0,0</sub> |  | 0.7 | 0.2 | 0.5 | 8.4 |
| Collin Sexton | 99% | 15.2<br><sub>13,20,20,8,9</sub> | 8.3<br><sub>10,14,11,6,4</sub> |  | 1.7<br><sub>0,4,1,0,4</sub> |  | 1.7<br><sub>1,5,1,3,0</sub> |  | 0.8<br><sub>2,2,1,0,0</sub> |  | 0.7 | 0.2 | 1.1 | 11.7 |
| Kevon Looney | 43% | 10.0<br><sub>7,-,-,-,11</sub> | 2.0<br><sub>2,-,-,-,0</sub> |  | 3.8<br><sub>3,-,-,-,1</sub> |  | 0.6<br><sub>0,-,-,-,0</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.3 | 0.2 | 6.4 |
| Jarred Vanderbilt | 63% | 9.8<br><sub>11,14,-,-,4</sub> | 2.1<br><sub>0,2,-,-,0</sub> |  | 3.1<br><sub>6,6,-,-,0</sub> |  | 0.7<br><sub>2,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.6 | 0.2 | 0.4 | 5.9 |
| Adou Thiero | 91% | 9.6<br><sub>16,9,12,2,9</sub> | 2.9<br><sub>3,0,3,0,4</sub> |  | 2.1<br><sub>6,1,3,0,2</sub> |  | 0.5<br><sub>1,0,0,0,0</sub> |  | 0.1<br><sub>0,0,1,0,0</sub> |  | 0.4 | 0.5 | 0.5 | 5.5 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Cameron Carr | 52% | 7.1<br><sub>12,5,-,-,-</sub> | 3.3<br><sub>11,2,-,-,-</sub> |  | 1.1<br><sub>2,1,-,-,-</sub> |  | 0.4<br><sub>1,1,-,-,-</sub> |  | 0.4<br><sub>3,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.8 |
| Jaden Hardy | 48% | 6.3<br><sub>6,6,-,2,-</sub> | 3.5<br><sub>6,0,-,3,-</sub> |  | 0.7<br><sub>0,0,-,1,-</sub> |  | 0.5<br><sub>2,1,-,0,-</sub> |  | 0.4<br><sub>2,0,-,1,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.7 |
| Bronny James | 52% | 5.8<br><sub>9,6,-,2,-</sub> | 2.0<br><sub>0,7,-,0,-</sub> |  | 0.5<br><sub>0,1,-,0,-</sub> |  | 0.3<br><sub>0,0,-,0,-</sub> |  | 0.1<br><sub>0,1,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.8 |

</details>

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell | 99% | 31.4<br><sub>36,23,31,27,29</sub> | 20.8<br><sub>40,12,21,17,17</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>2,0,1,3,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>3,4,0,0,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.3<br><sub>3,2,1,3,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.2 | 2.4 | 26.3 |
| Matas Buzelis | 99% | 30.1<br><sub>31,22,27,32,29</sub> | 16.2<br><sub>14,12,15,14,16</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>8,4,7,10,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>4,2,6,3,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>2,2,1,0,3</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.7 | 1.0 | 2.3 | 24.2 |
| Nic Claxton | 99% | 26.8<br><sub>32,20,35,27,28</sub> | 10.4<br><sub>17,9,18,12,7</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 7.4<br><sub>9,9,15,10,12</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>3,3,1,5,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.8 | 1.3 | 20.1 |
| Tre Jones | 99% | 25.2<br><sub>20,22,24,21,28</sub> | 14.4<br><sub>12,15,15,13,13</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>5,2,5,1,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 6.1<br><sub>4,6,4,2,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 0.5<br><sub>1,0,0,1,0</sub> | 0.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.2 | 1.9 | 23.6 |
| Isaac Okoro | 99% | 25.2<br><sub>25,21,27,22,17</sub> | 8.2<br><sub>3,12,3,6,8</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>3,1,1,0,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>1,1,1,2,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0<br><sub>1,2,1,0,2</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.9 | 0.3 | 0.9 | 12.7 |
| Caleb Wilson | 98% | 24.3<br><sub>-,-,22,19,22</sub> | 11.9<br><sub>-,-,8,8,3</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>-,-,4,4,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>-,-,2,2,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>-,-,0,2,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.6 | 2.1 | 18.4 |
| Buddy Hield | 98% | 21.3<br><sub>13,20,17,23,22</sub> | 10.3<br><sub>0,25,8,12,10</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>2,4,1,1,6</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>2,3,1,3,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>0,7,2,3,2</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.2 | 1.1 | 15.8 |
| Patrick Williams | 98% | 18.7<br><sub>18,-,-,6,19</sub> | 6.3<br><sub>9,-,-,6,5</sub> |  | 2.8<br><sub>4,-,-,1,2</sub> |  | 1.5<br><sub>0,-,-,1,1</sub> |  | 0.8<br><sub>3,-,-,2,1</sub> |  | 0.8 | 0.4 | 0.8 | 10.6 |
| Noa Essengue | 99% | 15.7<br><sub>14,-,12,16,18</sub> | 6.6<br><sub>9,-,7,2,11</sub> |  | 2.9<br><sub>5,-,2,1,1</sub> |  | 0.7<br><sub>0,-,0,0,0</sub> |  | 0.7<br><sub>1,-,0,0,2</sub> |  | 0.7 | 0.2 | 0.8 | 10.3 |
| Jordan Hawkins | 72% | 13.4<br><sub>-,7,-,-,-</sub> | 5.8<br><sub>-,7,-,-,-</sub> |  | 1.6<br><sub>-,2,-,-,-</sub> |  | 1.1<br><sub>-,2,-,-,-</sub> |  | 0.8<br><sub>-,1,-,-,-</sub> |  | 0.4 | 0.2 | 0.6 | 8.5 |
| Zach Collins | 84% | 13.3<br><sub>5,21,12,18,8</sub> | 4.9<br><sub>2,11,0,6,2</sub> |  | 3.3<br><sub>2,3,5,4,1</sub> |  | 1.4<br><sub>0,3,3,2,1</sub> |  | 0.5<br><sub>0,3,0,2,0</sub> |  | 0.4 | 0.3 | 0.7 | 9.6 |
| Leonard Miller | 48% | 12.9<br><sub>9,20,-,-,-</sub> | 5.9<br><sub>2,14,-,-,-</sub> |  | 3.2<br><sub>2,7,-,-,-</sub> |  | 0.8<br><sub>1,0,-,-,-</sub> |  | 0.5<br><sub>0,1,-,-,-</sub> |  | 0.3 | 0.3 | 0.7 | 9.8 |

</details>

<details><summary>if Josh Giddey plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell (CHI) | 99% | 29.3<br><sub>36,23,31,27,29</sub> | 19.5<br><sub>40,12,21,17,17</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>2,0,1,3,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>3,4,0,0,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.2<br><sub>3,2,1,3,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.2 | 2.1 | 24.4 |
| Matas Buzelis (CHI) | 99% | 28.0<br><sub>31,22,27,32,29</sub> | 15.3<br><sub>14,12,15,14,16</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>8,4,7,10,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>4,2,6,3,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>2,2,1,0,3</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.7 | 1.0 | 2.0 | 22.6 |
| Josh Giddey (CHI) | 100% | 27.4<br><sub>35,23,32,30,20</sub> | 11.0<br><sub>14,5,11,15,8</sub> | 11.5 · – | 6.5<br><sub>10,7,8,11,5</sub> | 7.5 | 8.5<br><sub>14,7,9,12,6</sub> | 8.5 | 1.3<br><sub>2,1,0,2,1</sub> | 1.5 | 0.9 | 0.5 | 2.9 | 26.1 |
| Nic Claxton (CHI) | 99% | 24.3<br><sub>32,20,35,27,28</sub> | 9.4<br><sub>17,9,18,12,7</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 6.7<br><sub>9,9,15,10,12</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>3,3,1,5,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.8 | 1.2 | 18.0 |
| Tre Jones (CHI) | 99% | 22.9<br><sub>20,22,24,21,28</sub> | 13.0<br><sub>12,15,15,13,13</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>5,2,5,1,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 5.2<br><sub>4,6,4,2,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 0.4<br><sub>1,0,0,1,0</sub> | 0.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.2 | 1.7 | 21.0 |
| Caleb Wilson (CHI) | 98% | 22.5<br><sub>-,-,22,19,22</sub> | 11.2<br><sub>-,-,8,8,3</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>-,-,4,4,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>-,-,2,2,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>-,-,0,2,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.6 | 1.9 | 17.2 |
| Isaac Okoro (CHI) | 99% | 22.2<br><sub>25,21,27,22,17</sub> | 7.2<br><sub>3,12,3,6,8</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>3,1,1,0,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>1,1,1,2,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8<br><sub>1,2,1,0,2</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.8 | 0.3 | 0.8 | 11.2 |
| Buddy Hield (CHI) | 98% | 19.0<br><sub>13,20,17,23,22</sub> | 9.2<br><sub>0,25,8,12,10</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>2,4,1,1,6</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>2,3,1,3,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>0,7,2,3,2</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.8 | 0.2 | 1.1 | 14.0 |
| Patrick Williams (CHI) | 98% | 16.9<br><sub>18,-,-,6,19</sub> | 5.7<br><sub>9,-,-,6,5</sub> |  | 2.6<br><sub>4,-,-,1,2</sub> |  | 1.2<br><sub>0,-,-,1,1</sub> |  | 0.7<br><sub>3,-,-,2,1</sub> |  | 0.7 | 0.3 | 0.8 | 9.5 |
| Noa Essengue (CHI) | 99% | 14.3<br><sub>14,-,12,16,18</sub> | 6.3<br><sub>9,-,7,2,11</sub> |  | 2.8<br><sub>5,-,2,1,1</sub> |  | 0.6<br><sub>0,-,0,0,0</sub> |  | 0.6<br><sub>1,-,0,0,2</sub> |  | 0.6 | 0.2 | 0.8 | 9.6 |
| Zach Collins (CHI) | 84% | 11.3<br><sub>5,21,12,18,8</sub> | 4.3<br><sub>2,11,0,6,2</sub> |  | 2.8<br><sub>2,3,5,4,1</sub> |  | 1.1<br><sub>0,3,3,2,1</sub> |  | 0.4<br><sub>0,3,0,2,0</sub> |  | 0.3 | 0.3 | 0.6 | 8.3 |
| Leonard Miller (CHI) | 48% | 9.9<br><sub>9,20,-,-,-</sub> | 4.8<br><sub>2,14,-,-,-</sub> |  | 2.5<br><sub>2,7,-,-,-</sub> |  | 0.6<br><sub>1,0,-,-,-</sub> |  | 0.3<br><sub>0,1,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 7.9 |
| Jordan Hawkins (CHI) | 72% | 8.9<br><sub>-,7,-,-,-</sub> | 4.2<br><sub>-,7,-,-,-</sub> |  | 1.0<br><sub>-,2,-,-,-</sub> |  | 0.7<br><sub>-,2,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.9 |
| Luka Doncic (LAL) | 99% | 36.6<br><sub>24,-,-,35,37</sub> | 36.1<br><sub>24,-,-,40,36</sub> | 34.5 · –<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>2,-,-,3,8</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 8.1<br><sub>8,-,-,10,11</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 4.5<br><sub>4,-,-,6,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.9 | 0.6 | 3.9 | 50.8 |
| Austin Reaves (LAL) | 99% | 36.6<br><sub>27,34,36,35,37</sub> | 24.9<br><sub>18,25,40,19,33</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>3,7,3,2,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.8<br><sub>4,6,9,7,8</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>1,1,4,1,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.4 | 2.8 | 35.1 |
| Quentin Grimes (LAL) | 99% | 31.1<br><sub>22,32,36,30,31</sub> | 12.3<br><sub>4,18,23,21,12</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>4,2,3,6,0</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.9<br><sub>2,5,5,3,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>0,3,3,7,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.4 | 1.5 | 18.6 |
| Jake LaRavia (LAL) | 99% | 26.3<br><sub>18,28,24,18,28</sub> | 7.5<br><sub>4,5,8,15,16</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>3,5,4,4,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>0,1,3,1,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8<br><sub>1,1,1,2,2</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 1.3 | 0.6 | 1.0 | 13.5 |
| Matisse Thybulle (LAL) | 99% | 22.7<br><sub>16,27,29,24,22</sub> | 5.2<br><sub>0,13,4,0,3</sub> | 5.5 · –<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>4,2,1,2,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.2<br><sub>0,0,2,2,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.8<br><sub>0,3,1,0,1</sub> | 1.5<br><sub>o 29% · u 71%</sub> | 2.6 | 0.7 | 0.7 | 9.0 |
| Carson Cooper (LAL) | 58% | 18.2<br><sub>-,-,14,15,27</sub> | 4.2<br><sub>-,-,0,4,6</sub> |  | 4.8<br><sub>-,-,5,1,7</sub> |  | 1.3<br><sub>-,-,0,1,1</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.5 | 0.6 | 0.8 | 10.3 |
| Sandro Mamukelashvili (LAL) | 99% | 16.9<br><sub>16,13,16,20,15</sub> | 6.3<br><sub>7,7,6,8,2</sub> |  | 3.7<br><sub>6,1,4,5,2</sub> |  | 1.1<br><sub>0,0,3,2,2</sub> |  | 0.7<br><sub>2,1,0,0,0</sub> |  | 0.6 | 0.4 | 0.6 | 11.1 |
| Ziaire Williams (LAL) | 99% | 16.6<br><sub>18,19,18,16,12</sub> | 5.5<br><sub>16,4,10,2,0</sub> |  | 2.2<br><sub>1,2,4,1,3</sub> |  | 0.8<br><sub>0,0,2,0,0</sub> |  | 0.7<br><sub>2,0,2,0,0</sub> |  | 0.8 | 0.2 | 0.5 | 8.5 |
| Collin Sexton (LAL) | 99% | 15.2<br><sub>13,20,20,8,9</sub> | 8.3<br><sub>10,14,11,6,4</sub> |  | 1.7<br><sub>0,4,1,0,4</sub> |  | 1.7<br><sub>1,5,1,3,0</sub> |  | 0.8<br><sub>2,2,1,0,0</sub> |  | 0.7 | 0.2 | 1.1 | 11.7 |
| Kevon Looney (LAL) | 43% | 9.9<br><sub>7,-,-,-,11</sub> | 2.0<br><sub>2,-,-,-,0</sub> |  | 3.8<br><sub>3,-,-,-,1</sub> |  | 0.6<br><sub>0,-,-,-,0</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.3 | 0.2 | 6.4 |
| Jarred Vanderbilt (LAL) | 63% | 9.7<br><sub>11,14,-,-,4</sub> | 2.1<br><sub>0,2,-,-,0</sub> |  | 3.0<br><sub>6,6,-,-,0</sub> |  | 0.7<br><sub>2,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.6 | 0.2 | 0.4 | 5.8 |
| Adou Thiero (LAL) | 91% | 9.6<br><sub>16,9,12,2,9</sub> | 2.9<br><sub>3,0,3,0,4</sub> |  | 2.1<br><sub>6,1,3,0,2</sub> |  | 0.5<br><sub>1,0,0,0,0</sub> |  | 0.1<br><sub>0,0,1,0,0</sub> |  | 0.4 | 0.5 | 0.5 | 5.5 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 6.0 |
| AK Okereke (LAL) | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.8 |
| Cameron Carr (LAL) | 52% | 7.2<br><sub>12,5,-,-,-</sub> | 3.4<br><sub>11,2,-,-,-</sub> |  | 1.1<br><sub>2,1,-,-,-</sub> |  | 0.5<br><sub>1,1,-,-,-</sub> |  | 0.4<br><sub>3,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.9 |
| Jaden Hardy (LAL) | 48% | 6.3<br><sub>6,6,-,2,-</sub> | 3.5<br><sub>6,0,-,3,-</sub> |  | 0.7<br><sub>0,0,-,1,-</sub> |  | 0.5<br><sub>2,1,-,0,-</sub> |  | 0.4<br><sub>2,0,-,1,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.7 |
| Bronny James (LAL) | 52% | 5.8<br><sub>9,6,-,2,-</sub> | 2.0<br><sub>0,7,-,0,-</sub> |  | 0.5<br><sub>0,1,-,0,-</sub> |  | 0.3<br><sub>0,0,-,0,-</sub> |  | 0.1<br><sub>0,1,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.8 |

</details>

<details><summary>if Walker Kessler plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell (CHI) | 99% | 31.3<br><sub>36,23,31,27,29</sub> | 20.6<br><sub>40,12,21,17,17</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>2,0,1,3,0</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>3,4,0,0,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.3<br><sub>3,2,1,3,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.2 | 2.4 | 26.2 |
| Matas Buzelis (CHI) | 99% | 30.1<br><sub>31,22,27,32,29</sub> | 16.1<br><sub>14,12,15,14,16</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>8,4,7,10,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>4,2,6,3,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>2,2,1,0,3</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.7 | 1.0 | 2.3 | 24.2 |
| Nic Claxton (CHI) | 99% | 26.9<br><sub>32,20,35,27,28</sub> | 10.4<br><sub>17,9,18,12,7</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 7.4<br><sub>9,9,15,10,12</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>3,3,1,5,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.8 | 1.3 | 20.1 |
| Tre Jones (CHI) | 99% | 25.2<br><sub>20,22,24,21,28</sub> | 14.4<br><sub>12,15,15,13,13</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 3.1<br><sub>5,2,5,1,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 6.1<br><sub>4,6,4,2,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 0.4<br><sub>1,0,0,1,0</sub> | 0.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.2 | 1.9 | 23.6 |
| Isaac Okoro (CHI) | 99% | 25.1<br><sub>25,21,27,22,17</sub> | 8.2<br><sub>3,12,3,6,8</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>3,1,1,0,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>1,1,1,2,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0<br><sub>1,2,1,0,2</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.8 | 0.3 | 0.9 | 12.7 |
| Caleb Wilson (CHI) | 98% | 24.3<br><sub>-,-,22,19,22</sub> | 11.9<br><sub>-,-,8,8,3</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>-,-,4,4,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>-,-,2,2,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>-,-,0,2,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.6 | 2.1 | 18.4 |
| Buddy Hield (CHI) | 98% | 21.4<br><sub>13,20,17,23,22</sub> | 10.4<br><sub>0,25,8,12,10</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>2,4,1,1,6</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>2,3,1,3,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>0,7,2,3,2</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.2 | 1.1 | 15.9 |
| Patrick Williams (CHI) | 98% | 18.7<br><sub>18,-,-,6,19</sub> | 6.3<br><sub>9,-,-,6,5</sub> |  | 2.8<br><sub>4,-,-,1,2</sub> |  | 1.4<br><sub>0,-,-,1,1</sub> |  | 0.9<br><sub>3,-,-,2,1</sub> |  | 0.8 | 0.4 | 0.8 | 10.6 |
| Noa Essengue (CHI) | 99% | 15.7<br><sub>14,-,12,16,18</sub> | 6.6<br><sub>9,-,7,2,11</sub> |  | 2.9<br><sub>5,-,2,1,1</sub> |  | 0.7<br><sub>0,-,0,0,0</sub> |  | 0.7<br><sub>1,-,0,0,2</sub> |  | 0.7 | 0.2 | 0.8 | 10.2 |
| Jordan Hawkins (CHI) | 72% | 13.5<br><sub>-,7,-,-,-</sub> | 5.9<br><sub>-,7,-,-,-</sub> |  | 1.6<br><sub>-,2,-,-,-</sub> |  | 1.1<br><sub>-,2,-,-,-</sub> |  | 0.8<br><sub>-,1,-,-,-</sub> |  | 0.4 | 0.2 | 0.6 | 8.6 |
| Zach Collins (CHI) | 84% | 13.2<br><sub>5,21,12,18,8</sub> | 4.9<br><sub>2,11,0,6,2</sub> |  | 3.3<br><sub>2,3,5,4,1</sub> |  | 1.4<br><sub>0,3,3,2,1</sub> |  | 0.5<br><sub>0,3,0,2,0</sub> |  | 0.4 | 0.3 | 0.7 | 9.6 |
| Leonard Miller (CHI) | 48% | 12.9<br><sub>9,20,-,-,-</sub> | 5.9<br><sub>2,14,-,-,-</sub> |  | 3.2<br><sub>2,7,-,-,-</sub> |  | 0.8<br><sub>1,0,-,-,-</sub> |  | 0.5<br><sub>0,1,-,-,-</sub> |  | 0.3 | 0.3 | 0.7 | 9.9 |
| Luka Doncic (LAL) | 99% | 34.6<br><sub>24,-,-,35,37</sub> | 33.7<br><sub>24,-,-,40,36</sub> | 34.5 · –<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>2,-,-,3,8</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 8.4<br><sub>8,-,-,10,11</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 4.4<br><sub>4,-,-,6,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.8 | 0.5 | 3.9 | 48.5 |
| Austin Reaves (LAL) | 99% | 34.5<br><sub>27,34,36,35,37</sub> | 23.5<br><sub>18,25,40,19,33</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>3,7,3,2,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.8<br><sub>4,6,9,7,8</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>1,1,4,1,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.4 | 2.8 | 33.4 |
| Walker Kessler (LAL) | 100% | 29.7<br><sub>25,28,34,33,-</sub> | 10.1<br><sub>5,7,5,13,-</sub> | 11.5 · – | 11.4<br><sub>4,15,11,14,-</sub> | 11.5 | 1.9<br><sub>0,1,3,3,-</sub> | 1.5 | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.8 | 2.5 | 1.5 | 23.4 |
| Quentin Grimes (LAL) | 99% | 27.9<br><sub>22,32,36,30,31</sub> | 11.4<br><sub>4,18,23,21,12</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>4,2,3,6,0</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.8<br><sub>2,5,5,3,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>0,3,3,7,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.3 | 1.5 | 17.1 |
| Jake LaRavia (LAL) | 99% | 24.2<br><sub>18,28,24,18,28</sub> | 7.3<br><sub>4,5,8,15,16</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>3,5,4,4,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>0,1,3,1,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8<br><sub>1,1,1,2,2</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.6 | 0.9 | 12.8 |
| Matisse Thybulle (LAL) | 99% | 19.9<br><sub>16,27,29,24,22</sub> | 4.8<br><sub>0,13,4,0,3</sub> | 5.5 · –<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>4,2,1,2,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.0<br><sub>0,0,2,2,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.7<br><sub>0,3,1,0,1</sub> | 1.5<br><sub>o 29% · u 71%</sub> | 2.2 | 0.6 | 0.7 | 8.0 |
| Sandro Mamukelashvili (LAL) | 99% | 15.2<br><sub>16,13,16,20,15</sub> | 6.1<br><sub>7,7,6,8,2</sub> |  | 3.3<br><sub>6,1,4,5,2</sub> |  | 1.1<br><sub>0,0,3,2,2</sub> |  | 0.6<br><sub>2,1,0,0,0</sub> |  | 0.5 | 0.4 | 0.5 | 10.5 |
| Ziaire Williams (LAL) | 99% | 14.3<br><sub>18,19,18,16,12</sub> | 5.1<br><sub>16,4,10,2,0</sub> |  | 1.9<br><sub>1,2,4,1,3</sub> |  | 0.7<br><sub>0,0,2,0,0</sub> |  | 0.6<br><sub>2,0,2,0,0</sub> |  | 0.7 | 0.2 | 0.5 | 7.7 |
| Carson Cooper (LAL) | 58% | 13.9<br><sub>-,-,14,15,27</sub> | 3.3<br><sub>-,-,0,4,6</sub> |  | 4.1<br><sub>-,-,5,1,7</sub> |  | 1.0<br><sub>-,-,0,1,1</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.5 | 0.7 | 8.3 |
| Collin Sexton (LAL) | 99% | 13.6<br><sub>13,20,20,8,9</sub> | 8.0<br><sub>10,14,11,6,4</sub> |  | 1.5<br><sub>0,4,1,0,4</sub> |  | 1.8<br><sub>1,5,1,3,0</sub> |  | 0.7<br><sub>2,2,1,0,0</sub> |  | 0.6 | 0.1 | 1.1 | 11.2 |
| Arthur Kaluma (LAL) | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| AK Okereke (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Kevon Looney (LAL) | 43% | 8.1<br><sub>7,-,-,-,11</sub> | 1.8<br><sub>2,-,-,-,0</sub> |  | 3.1<br><sub>3,-,-,-,1</sub> |  | 0.6<br><sub>0,-,-,-,0</sub> |  | 0.0<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.2 | 5.5 |
| Adou Thiero (LAL) | 91% | 7.8<br><sub>16,9,12,2,9</sub> | 2.5<br><sub>3,0,3,0,4</sub> |  | 1.7<br><sub>6,1,3,0,2</sub> |  | 0.5<br><sub>1,0,0,0,0</sub> |  | 0.1<br><sub>0,0,1,0,0</sub> |  | 0.3 | 0.4 | 0.4 | 4.7 |
| Jarred Vanderbilt (LAL) | 63% | 7.3<br><sub>11,14,-,-,4</sub> | 1.6<br><sub>0,2,-,-,0</sub> |  | 2.4<br><sub>6,6,-,-,0</sub> |  | 0.6<br><sub>2,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.4 | 0.1 | 0.3 | 4.5 |
| Jaden Hardy (LAL) | 48% | 5.9<br><sub>6,6,-,2,-</sub> | 3.7<br><sub>6,0,-,3,-</sub> |  | 0.6<br><sub>0,0,-,1,-</sub> |  | 0.6<br><sub>2,1,-,0,-</sub> |  | 0.4<br><sub>2,0,-,1,-</sub> |  | 0.2 | 0.0 | 0.3 | 4.9 |
| Cameron Carr (LAL) | 52% | 5.7<br><sub>12,5,-,-,-</sub> | 2.8<br><sub>11,2,-,-,-</sub> |  | 0.9<br><sub>2,1,-,-,-</sub> |  | 0.4<br><sub>1,1,-,-,-</sub> |  | 0.3<br><sub>3,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.1 |
| Bronny James (LAL) | 52% | 5.3<br><sub>9,6,-,2,-</sub> | 2.1<br><sub>0,7,-,0,-</sub> |  | 0.4<br><sub>0,1,-,0,-</sub> |  | 0.3<br><sub>0,0,-,0,-</sub> |  | 0.1<br><sub>0,1,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.8 |

</details>


### UTA @ OKC
Out: Chet Holmgren (OKC), Ajay Mitchell (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Josh Green (UTA), Jusuf Nurkic (UTA), Darryn Peterson (UTA)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.7–124.6 | UTA 10% | 9.75 / 1.11 | OKC -17.5 | 231.5 | OKC -12.5 covers 65%; o227.5 58% |
| Expected (weighted by chance each plays) | 109.2–123.6 | UTA 16% | 6.33 / 1.19 | OKC -14.5 | 232.5 | OKC -12.5 covers 55%; o227.5 62% |
| if Jaxson Hayes plays | 109.2–123.9 | UTA 15% | 6.64 / 1.18 | OKC -14.5 | 233.5 | OKC -12.5 covers 56%; o227.5 62% |
| if Ace Bailey plays | 109.2–124.1 | UTA 15% | 6.80 / 1.17 | OKC -14.5 | 233.5 | OKC -12.5 covers 57%; o227.5 62% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Harrison Ingram (UTA) | Day-To-Day | 70% | 12.4 | 0.6 | 0.5 | 0.7 | 0.0 | 0.2 | 0.3 | 0.4 | 1.8 | small |
| Jaxson Hayes (UTA) | Day-To-Day | 70% | 23.7 | 9.2 | 6.3 | 1.7 | 0.0 | 0.6 | 1.0 | 1.1 | 17.2 | full tables below |
| Chucky Hepburn (UTA) | Day-To-Day | 70% | 11.5 | 0.5 | 2.6 | 1.2 | 0.0 | 0.3 | 0.2 | 0.5 | 4.4 | small |
| Ace Bailey (UTA) | Day-To-Day | 70% | 30.8 | 14.3 | 4.8 | 2.1 | 1.9 | 0.9 | 0.6 | 1.5 | 21.2 | full tables below |

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 33.6<br><sub>37,35,38,37,28</sub> | 19.2<br><sub>17,17,21,19,14</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>6,3,1,4,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.3<br><sub>17,8,14,11,5</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>1,2,1,2,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.2 | 3.1 | 30.0 |
| Lauri Markkanen | 99% | 33.3<br><sub>40,37,38,35,34</sub> | 19.4<br><sub>30,19,25,24,12</sub> | 19.5 · –<br><sub>o 45% · u 55%</sub> | 6.4<br><sub>5,8,4,8,2</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,2,3,1,2</sub> |  | 3.1<br><sub>7,3,6,5,3</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.5 | 1.8 | 27.6 |
| Svi Mykhailiuk | 93% | 27.0<br><sub>22,21,28,27,29</sub> | 10.5<br><sub>6,6,10,23,14</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>1,0,3,6,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>3,0,1,3,4</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 2.1<br><sub>2,2,2,7,4</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.5 | 0.2 | 1.1 | 15.3 |
| Brice Sensabaugh | 99% | 26.0<br><sub>24,21,10,22,27</sub> | 13.2<br><sub>8,7,0,14,9</sub> |  | 4.2<br><sub>2,1,2,4,6</sub> |  | 2.0<br><sub>0,3,0,1,3</sub> |  | 2.2<br><sub>2,1,0,3,1</sub> |  | 0.7 | 0.3 | 1.6 | 19.4 |
| Jaren Jackson Jr. | 98% | 25.6<br><sub>19,22,21,20,20</sub> | 14.5<br><sub>8,15,7,8,10</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 5.0<br><sub>5,4,7,4,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>1,1,5,2,2</sub> |  | 1.4<br><sub>0,2,1,0,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.9 | 1.1 | 1.9 | 21.5 |
| Mo Bamba | 52% | 24.5<br><sub>-,-,-,28,25</sub> | 7.6<br><sub>-,-,-,6,10</sub> |  | 8.3<br><sub>-,-,-,12,9</sub> |  | 1.3<br><sub>-,-,-,1,1</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.5 | 1.4 | 1.1 | 17.2 |
| Cam Thomas | 98% | 22.5<br><sub>13,24,24,12,23</sub> | 12.6<br><sub>16,18,18,5,17</sub> |  | 2.4<br><sub>4,2,2,0,5</sub> |  | 3.2<br><sub>1,5,4,0,3</sub> |  | 1.5<br><sub>2,2,0,0,1</sub> |  | 0.5 | 0.2 | 1.5 | 18.2 |
| Josh Okogie | 99% | 21.8<br><sub>17,15,10,16,21</sub> | 6.0<br><sub>3,3,5,0,8</sub> |  | 3.8<br><sub>3,5,4,0,4</sub> |  | 1.3<br><sub>1,1,1,0,3</sub> |  | 0.9<br><sub>1,1,1,0,2</sub> |  | 1.0 | 0.4 | 0.9 | 11.0 |
| Isaiah Collier | 71% | 18.5<br><sub>-,6,10,12,18</sub> | 7.8<br><sub>-,4,7,0,6</sub> |  | 2.5<br><sub>-,1,2,1,1</sub> |  | 4.4<br><sub>-,1,4,3,6</sub> |  | 0.5<br><sub>-,0,0,0,1</sub> |  | 0.6 | 0.2 | 1.4 | 14.7 |
| Kyle Filipowski | 52% | 15.6<br><sub>-,-,4,-,10</sub> | 7.5<br><sub>-,-,0,-,5</sub> |  | 5.0<br><sub>-,-,1,-,3</sub> |  | 1.5<br><sub>-,-,0,-,0</sub> |  | 0.6<br><sub>-,-,0,-,1</sub> |  | 0.6 | 0.3 | 1.0 | 14.1 |
| Jonas Aidoo | 63% | 11.0<br><sub>-,-,-,-,2</sub> | 2.2<br><sub>-,-,-,-,2</sub> |  | 2.4<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.3 | 0.5 | 5.6 |

</details>

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 34.0<br><sub>35,38,-,35,37</sub> | 34.7<br><sub>20,38,-,40,40</sub> | 33.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>4,4,-,2,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 6.5<br><sub>4,7,-,9,7</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>3,2,-,3,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.4 | 1.0 | 2.5 | 45.2 |
| Jared McCain | 99% | 31.0<br><sub>34,34,31,32,35</sub> | 20.3<br><sub>22,31,29,16,24</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>5,5,5,1,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>3,1,5,2,3</sub> |  | 3.2<br><sub>4,5,5,3,6</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.2 | 1.4 | 25.9 |
| Isaiah Hartenstein | 80% | 28.4<br><sub>32,32,-,32,26</sub> | 9.7<br><sub>13,8,-,16,0</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 10.3<br><sub>11,9,-,8,5</sub> | 11.5<br><sub>o 43% · u 57%</sub> | 4.0<br><sub>6,2,-,4,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 0.4<br><sub>1,2,-,2,0</sub> |  | 1.1 | 0.8 | 1.4 | 24.0 |
| Aday Mara | 93% | 26.3<br><sub>31,25,29,30,26</sub> | 12.6<br><sub>25,13,13,13,6</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 8.3<br><sub>7,10,6,11,7</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>7,0,2,3,1</sub> |  | 0.1<br><sub>0,0,1,0,0</sub> |  | 0.6 | 1.9 | 1.5 | 23.4 |
| Kenrich Williams | 99% | 25.7<br><sub>32,28,24,23,27</sub> | 10.7<br><sub>10,2,10,5,14</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 4.5<br><sub>8,6,3,1,8</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>5,3,2,0,1</sub> |  | 1.6<br><sub>2,0,1,1,4</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.2 | 0.7 | 17.2 |
| Bennett Stirtz | 99% | 25.1<br><sub>24,18,36,24,25</sub> | 11.7<br><sub>10,2,19,13,12</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>5,1,5,4,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>3,2,8,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>2,0,3,3,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.2 | 0.6 | 16.9 |
| Alex Caruso | 63% | 25.0<br><sub>-,30,-,29,28</sub> | 11.1<br><sub>-,7,-,11,11</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>-,2,-,5,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>-,5,-,6,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>-,0,-,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.5 | 0.6 | 1.2 | 17.9 |
| Jaylin Williams | 58% | 17.1<br><sub>-,-,-,-,16</sub> | 5.4<br><sub>-,-,-,-,3</sub> |  | 4.5<br><sub>-,-,-,-,3</sub> |  | 1.8<br><sub>-,-,-,-,0</sub> |  | 0.8<br><sub>-,-,-,-,1</sub> |  | 0.5 | 0.4 | 0.6 | 11.7 |
| Nikola Topic | 96% | 17.0<br><sub>13,12,22,17,19</sub> | 6.8<br><sub>2,6,20,2,4</sub> |  | 2.2<br><sub>4,2,3,1,3</sub> |  | 3.0<br><sub>2,4,1,2,4</sub> |  | 0.5<br><sub>0,0,5,0,0</sub> |  | 0.7 | 0.1 | 1.4 | 12.0 |
| Micah Peavy | 63% | 13.8<br><sub>4,16,31,-,-</sub> | 3.7<br><sub>0,7,8,-,-</sub> |  | 2.7<br><sub>1,2,7,-,-</sub> |  | 0.7<br><sub>0,1,2,-,-</sub> |  | 0.3<br><sub>0,2,0,-,-</sub> |  | 0.6 | 0.2 | 0.4 | 7.1 |
| Nique Clifford | 72% | 13.1<br><sub>23,7,18,13,-</sub> | 4.4<br><sub>6,0,2,0,-</sub> |  | 2.1<br><sub>2,1,4,1,-</sub> |  | 0.8<br><sub>1,1,0,1,-</sub> |  | 0.3<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.2 | 0.5 | 7.2 |
| Josh Dix | 72% | 11.3<br><sub>11,-,26,4,-</sub> | 2.6<br><sub>0,-,8,0,-</sub> |  | 1.4<br><sub>0,-,6,0,-</sub> |  | 0.8<br><sub>1,-,1,0,-</sub> |  | 0.2<br><sub>0,-,2,0,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.8 |
| Brooks Barnhizer | 66% | 7.2<br><sub>-,-,23,1,-</sub> | 2.6<br><sub>-,-,10,0,-</sub> |  | 1.6<br><sub>-,-,1,0,-</sub> |  | 0.5<br><sub>-,-,1,0,-</sub> |  | 0.1<br><sub>-,-,1,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.8 |

</details>

<details><summary>if Jaxson Hayes plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander (OKC) | 99% | 34.1<br><sub>35,38,-,35,37</sub> | 34.5<br><sub>20,38,-,40,40</sub> | 33.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>4,4,-,2,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 6.5<br><sub>4,7,-,9,7</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>3,2,-,3,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.4 | 1.0 | 2.5 | 45.0 |
| Jared McCain (OKC) | 99% | 31.0<br><sub>34,34,31,32,35</sub> | 20.3<br><sub>22,31,29,16,24</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>5,5,5,1,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>3,1,5,2,3</sub> |  | 3.2<br><sub>4,5,5,3,6</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.2 | 1.4 | 25.8 |
| Isaiah Hartenstein (OKC) | 80% | 28.4<br><sub>32,32,-,32,26</sub> | 9.7<br><sub>13,8,-,16,0</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 10.3<br><sub>11,9,-,8,5</sub> | 11.5<br><sub>o 43% · u 57%</sub> | 4.0<br><sub>6,2,-,4,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 0.4<br><sub>1,2,-,2,0</sub> |  | 1.1 | 0.8 | 1.4 | 24.1 |
| Aday Mara (OKC) | 93% | 26.3<br><sub>31,25,29,30,26</sub> | 12.5<br><sub>25,13,13,13,6</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 8.3<br><sub>7,10,6,11,7</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>7,0,2,3,1</sub> |  | 0.1<br><sub>0,0,1,0,0</sub> |  | 0.6 | 1.9 | 1.4 | 23.3 |
| Kenrich Williams (OKC) | 99% | 25.7<br><sub>32,28,24,23,27</sub> | 10.7<br><sub>10,2,10,5,14</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 4.6<br><sub>8,6,3,1,8</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>5,3,2,0,1</sub> |  | 1.6<br><sub>2,0,1,1,4</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.2 | 0.7 | 17.3 |
| Bennett Stirtz (OKC) | 99% | 25.1<br><sub>24,18,36,24,25</sub> | 11.7<br><sub>10,2,19,13,12</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>5,1,5,4,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>3,2,8,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>2,0,3,3,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.2 | 0.6 | 16.9 |
| Alex Caruso (OKC) | 63% | 25.0<br><sub>-,30,-,29,28</sub> | 11.1<br><sub>-,7,-,11,11</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>-,2,-,5,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>-,5,-,6,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>-,0,-,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.5 | 0.6 | 1.2 | 17.9 |
| Jaylin Williams (OKC) | 58% | 17.1<br><sub>-,-,-,-,16</sub> | 5.4<br><sub>-,-,-,-,3</sub> |  | 4.5<br><sub>-,-,-,-,3</sub> |  | 1.8<br><sub>-,-,-,-,0</sub> |  | 0.8<br><sub>-,-,-,-,1</sub> |  | 0.6 | 0.4 | 0.6 | 11.8 |
| Nikola Topic (OKC) | 96% | 16.9<br><sub>13,12,22,17,19</sub> | 6.8<br><sub>2,6,20,2,4</sub> |  | 2.2<br><sub>4,2,3,1,3</sub> |  | 3.0<br><sub>2,4,1,2,4</sub> |  | 0.5<br><sub>0,0,5,0,0</sub> |  | 0.7 | 0.1 | 1.4 | 11.9 |
| Micah Peavy (OKC) | 63% | 13.7<br><sub>4,16,31,-,-</sub> | 3.7<br><sub>0,7,8,-,-</sub> |  | 2.7<br><sub>1,2,7,-,-</sub> |  | 0.7<br><sub>0,1,2,-,-</sub> |  | 0.3<br><sub>0,2,0,-,-</sub> |  | 0.5 | 0.2 | 0.4 | 7.1 |
| Nique Clifford (OKC) | 72% | 13.1<br><sub>23,7,18,13,-</sub> | 4.4<br><sub>6,0,2,0,-</sub> |  | 2.1<br><sub>2,1,4,1,-</sub> |  | 0.8<br><sub>1,1,0,1,-</sub> |  | 0.3<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.2 | 0.5 | 7.3 |
| Josh Dix (OKC) | 72% | 11.3<br><sub>11,-,26,4,-</sub> | 2.7<br><sub>0,-,8,0,-</sub> |  | 1.4<br><sub>0,-,6,0,-</sub> |  | 0.8<br><sub>1,-,1,0,-</sub> |  | 0.2<br><sub>0,-,2,0,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.8 |
| Brooks Barnhizer (OKC) | 66% | 7.2<br><sub>-,-,23,1,-</sub> | 2.6<br><sub>-,-,10,0,-</sub> |  | 1.7<br><sub>-,-,1,0,-</sub> |  | 0.5<br><sub>-,-,1,0,-</sub> |  | 0.1<br><sub>-,-,1,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.8 |
| Keyonte George (UTA) | 99% | 33.6<br><sub>37,35,38,37,28</sub> | 18.8<br><sub>17,17,21,19,14</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>6,3,1,4,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.6<br><sub>17,8,14,11,5</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>1,2,1,2,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.2 | 3.1 | 30.0 |
| Lauri Markkanen (UTA) | 99% | 32.9<br><sub>40,37,38,35,34</sub> | 18.6<br><sub>30,19,25,24,12</sub> | 19.5 · –<br><sub>o 45% · u 55%</sub> | 6.4<br><sub>5,8,4,8,2</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,2,3,1,2</sub> |  | 2.8<br><sub>7,3,6,5,3</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 0.7 | 0.5 | 1.7 | 26.9 |
| Svi Mykhailiuk (UTA) | 93% | 25.8<br><sub>22,21,28,27,29</sub> | 10.0<br><sub>6,6,10,23,14</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>1,0,3,6,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>3,0,1,3,4</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.9<br><sub>2,2,2,7,4</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.5 | 0.1 | 1.0 | 14.7 |
| Jaxson Hayes (UTA) | 100% | 23.7<br><sub>20,26,27,-,-</sub> | 9.2<br><sub>11,12,10,-,-</sub> |  | 6.3<br><sub>6,6,4,-,-</sub> |  | 1.7<br><sub>1,1,2,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.6 | 1.0 | 1.1 | 17.2 |
| Brice Sensabaugh (UTA) | 99% | 23.3<br><sub>24,21,10,22,27</sub> | 12.4<br><sub>8,7,0,14,9</sub> |  | 3.8<br><sub>2,1,2,4,6</sub> |  | 1.8<br><sub>0,3,0,1,3</sub> |  | 1.9<br><sub>2,1,0,3,1</sub> |  | 0.6 | 0.2 | 1.5 | 18.0 |
| Jaren Jackson Jr. (UTA) | 98% | 22.8<br><sub>19,22,21,20,20</sub> | 12.7<br><sub>8,15,7,8,10</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>5,4,7,4,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>1,1,5,2,2</sub> |  | 1.2<br><sub>0,2,1,0,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.8 | 1.0 | 1.8 | 19.0 |
| Mo Bamba (UTA) | 52% | 21.9<br><sub>-,-,-,28,25</sub> | 6.8<br><sub>-,-,-,6,10</sub> |  | 7.6<br><sub>-,-,-,12,9</sub> |  | 1.1<br><sub>-,-,-,1,1</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.5 | 1.2 | 1.0 | 15.6 |
| Cam Thomas (UTA) | 98% | 20.6<br><sub>13,24,24,12,23</sub> | 11.6<br><sub>16,18,18,5,17</sub> |  | 2.2<br><sub>4,2,2,0,5</sub> |  | 3.1<br><sub>1,5,4,0,3</sub> |  | 1.2<br><sub>2,2,0,0,1</sub> |  | 0.4 | 0.2 | 1.4 | 16.9 |
| Josh Okogie (UTA) | 99% | 18.1<br><sub>17,15,10,16,21</sub> | 5.0<br><sub>3,3,5,0,8</sub> |  | 3.1<br><sub>3,5,4,0,4</sub> |  | 1.1<br><sub>1,1,1,0,3</sub> |  | 0.6<br><sub>1,1,1,0,2</sub> |  | 0.9 | 0.3 | 0.8 | 9.2 |
| Isaiah Collier (UTA) | 71% | 16.6<br><sub>-,6,10,12,18</sub> | 7.0<br><sub>-,4,7,0,6</sub> |  | 2.3<br><sub>-,1,2,1,1</sub> |  | 4.3<br><sub>-,1,4,3,6</sub> |  | 0.4<br><sub>-,0,0,0,1</sub> |  | 0.6 | 0.2 | 1.4 | 13.5 |
| Kyle Filipowski (UTA) | 52% | 13.0<br><sub>-,-,4,-,10</sub> | 6.3<br><sub>-,-,0,-,5</sub> |  | 4.1<br><sub>-,-,1,-,3</sub> |  | 1.3<br><sub>-,-,0,-,0</sub> |  | 0.5<br><sub>-,-,0,-,1</sub> |  | 0.5 | 0.3 | 0.9 | 11.7 |
| Jonas Aidoo (UTA) | 63% | 8.3<br><sub>-,-,-,-,2</sub> | 2.2<br><sub>-,-,-,-,2</sub> |  | 1.9<br><sub>-,-,-,-,0</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 4.7 |

</details>

<details><summary>if Ace Bailey plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander (OKC) | 99% | 34.0<br><sub>35,38,-,35,37</sub> | 34.8<br><sub>20,38,-,40,40</sub> | 33.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>4,4,-,2,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 6.5<br><sub>4,7,-,9,7</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>3,2,-,3,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.4 | 1.0 | 2.4 | 45.2 |
| Jared McCain (OKC) | 99% | 31.0<br><sub>34,34,31,32,35</sub> | 20.2<br><sub>22,31,29,16,24</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>5,5,5,1,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>3,1,5,2,3</sub> |  | 3.3<br><sub>4,5,5,3,6</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.2 | 1.4 | 25.7 |
| Isaiah Hartenstein (OKC) | 80% | 28.4<br><sub>32,32,-,32,26</sub> | 9.7<br><sub>13,8,-,16,0</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 10.3<br><sub>11,9,-,8,5</sub> | 11.5<br><sub>o 43% · u 57%</sub> | 4.0<br><sub>6,2,-,4,5</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 0.4<br><sub>1,2,-,2,0</sub> |  | 1.1 | 0.8 | 1.4 | 23.9 |
| Aday Mara (OKC) | 93% | 26.4<br><sub>31,25,29,30,26</sub> | 12.6<br><sub>25,13,13,13,6</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 8.4<br><sub>7,10,6,11,7</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>7,0,2,3,1</sub> |  | 0.1<br><sub>0,0,1,0,0</sub> |  | 0.6 | 2.0 | 1.4 | 23.6 |
| Kenrich Williams (OKC) | 99% | 25.7<br><sub>32,28,24,23,27</sub> | 10.7<br><sub>10,2,10,5,14</sub> | 8.5 · –<br><sub>o 54% · u 46%</sub> | 4.5<br><sub>8,6,3,1,8</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>5,3,2,0,1</sub> |  | 1.6<br><sub>2,0,1,1,4</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.2 | 0.7 | 17.3 |
| Bennett Stirtz (OKC) | 99% | 25.2<br><sub>24,18,36,24,25</sub> | 11.7<br><sub>10,2,19,13,12</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>5,1,5,4,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>3,2,8,1,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>2,0,3,3,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.2 | 0.6 | 16.9 |
| Alex Caruso (OKC) | 63% | 25.0<br><sub>-,30,-,29,28</sub> | 11.1<br><sub>-,7,-,11,11</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>-,2,-,5,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>-,5,-,6,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>-,0,-,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.4 | 0.6 | 1.2 | 17.9 |
| Jaylin Williams (OKC) | 58% | 17.1<br><sub>-,-,-,-,16</sub> | 5.4<br><sub>-,-,-,-,3</sub> |  | 4.5<br><sub>-,-,-,-,3</sub> |  | 1.8<br><sub>-,-,-,-,0</sub> |  | 0.8<br><sub>-,-,-,-,1</sub> |  | 0.6 | 0.4 | 0.6 | 11.7 |
| Nikola Topic (OKC) | 96% | 16.9<br><sub>13,12,22,17,19</sub> | 6.9<br><sub>2,6,20,2,4</sub> |  | 2.2<br><sub>4,2,3,1,3</sub> |  | 3.0<br><sub>2,4,1,2,4</sub> |  | 0.5<br><sub>0,0,5,0,0</sub> |  | 0.7 | 0.1 | 1.4 | 12.0 |
| Micah Peavy (OKC) | 63% | 13.6<br><sub>4,16,31,-,-</sub> | 3.7<br><sub>0,7,8,-,-</sub> |  | 2.7<br><sub>1,2,7,-,-</sub> |  | 0.7<br><sub>0,1,2,-,-</sub> |  | 0.3<br><sub>0,2,0,-,-</sub> |  | 0.5 | 0.2 | 0.4 | 7.1 |
| Nique Clifford (OKC) | 72% | 13.2<br><sub>23,7,18,13,-</sub> | 4.4<br><sub>6,0,2,0,-</sub> |  | 2.1<br><sub>2,1,4,1,-</sub> |  | 0.8<br><sub>1,1,0,1,-</sub> |  | 0.3<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.2 | 0.6 | 7.3 |
| Josh Dix (OKC) | 72% | 11.2<br><sub>11,-,26,4,-</sub> | 2.6<br><sub>0,-,8,0,-</sub> |  | 1.4<br><sub>0,-,6,0,-</sub> |  | 0.8<br><sub>1,-,1,0,-</sub> |  | 0.2<br><sub>0,-,2,0,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.8 |
| Brooks Barnhizer (OKC) | 66% | 7.2<br><sub>-,-,23,1,-</sub> | 2.6<br><sub>-,-,10,0,-</sub> |  | 1.6<br><sub>-,-,1,0,-</sub> |  | 0.5<br><sub>-,-,1,0,-</sub> |  | 0.1<br><sub>-,-,1,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.7 |
| Keyonte George (UTA) | 99% | 33.3<br><sub>37,35,38,37,28</sub> | 18.2<br><sub>17,17,21,19,14</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>6,3,1,4,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>17,8,14,11,5</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>1,2,1,2,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.2 | 3.1 | 29.2 |
| Lauri Markkanen (UTA) | 99% | 33.0<br><sub>40,37,38,35,34</sub> | 18.2<br><sub>30,19,25,24,12</sub> | 19.5 · –<br><sub>o 45% · u 55%</sub> | 6.5<br><sub>5,8,4,8,2</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,2,3,1,2</sub> |  | 2.8<br><sub>7,3,6,5,3</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.5 | 1.7 | 26.5 |
| Ace Bailey (UTA) | 100% | 30.8<br><sub>31,33,32,32,-</sub> | 14.3<br><sub>22,13,19,12,-</sub> | 13.5 · – | 4.8<br><sub>3,9,6,4,-</sub> | 4.5 | 2.1<br><sub>1,2,0,5,-</sub> |  | 1.9<br><sub>2,1,3,0,-</sub> | 1.5 | 0.9 | 0.6 | 1.5 | 21.2 |
| Svi Mykhailiuk (UTA) | 93% | 25.1<br><sub>22,21,28,27,29</sub> | 9.2<br><sub>6,6,10,23,14</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>1,0,3,6,4</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>3,0,1,3,4</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.8<br><sub>2,2,2,7,4</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.5 | 0.1 | 1.0 | 13.8 |
| Brice Sensabaugh (UTA) | 99% | 23.6<br><sub>24,21,10,22,27</sub> | 12.2<br><sub>8,7,0,14,9</sub> |  | 3.9<br><sub>2,1,2,4,6</sub> |  | 1.8<br><sub>0,3,0,1,3</sub> |  | 1.9<br><sub>2,1,0,3,1</sub> |  | 0.7 | 0.2 | 1.6 | 17.9 |
| Jaren Jackson Jr. (UTA) | 98% | 23.5<br><sub>19,22,21,20,20</sub> | 12.9<br><sub>8,15,7,8,10</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>5,4,7,4,1</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>1,1,5,2,2</sub> |  | 1.2<br><sub>0,2,1,0,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.8 | 1.0 | 1.8 | 19.6 |
| Mo Bamba (UTA) | 52% | 20.6<br><sub>-,-,-,28,25</sub> | 6.2<br><sub>-,-,-,6,10</sub> |  | 7.1<br><sub>-,-,-,12,9</sub> |  | 1.1<br><sub>-,-,-,1,1</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.5 | 1.1 | 1.0 | 14.3 |
| Cam Thomas (UTA) | 98% | 20.0<br><sub>13,24,24,12,23</sub> | 11.0<br><sub>16,18,18,5,17</sub> |  | 2.1<br><sub>4,2,2,0,5</sub> |  | 3.1<br><sub>1,5,4,0,3</sub> |  | 1.1<br><sub>2,2,0,0,1</sub> |  | 0.4 | 0.2 | 1.4 | 16.2 |
| Josh Okogie (UTA) | 99% | 18.1<br><sub>17,15,10,16,21</sub> | 4.9<br><sub>3,3,5,0,8</sub> |  | 3.2<br><sub>3,5,4,0,4</sub> |  | 1.1<br><sub>1,1,1,0,3</sub> |  | 0.6<br><sub>1,1,1,0,2</sub> |  | 0.8 | 0.3 | 0.8 | 9.2 |
| Isaiah Collier (UTA) | 71% | 16.0<br><sub>-,6,10,12,18</sub> | 6.5<br><sub>-,4,7,0,6</sub> |  | 2.2<br><sub>-,1,2,1,1</sub> |  | 4.1<br><sub>-,1,4,3,6</sub> |  | 0.4<br><sub>-,0,0,0,1</sub> |  | 0.5 | 0.2 | 1.3 | 12.8 |
| Kyle Filipowski (UTA) | 52% | 13.2<br><sub>-,-,4,-,10</sub> | 6.5<br><sub>-,-,0,-,5</sub> |  | 4.2<br><sub>-,-,1,-,3</sub> |  | 1.3<br><sub>-,-,0,-,0</sub> |  | 0.5<br><sub>-,-,0,-,1</sub> |  | 0.5 | 0.3 | 0.9 | 12.0 |
| Jonas Aidoo (UTA) | 63% | 7.7<br><sub>-,-,-,-,2</sub> | 2.1<br><sub>-,-,-,-,2</sub> |  | 1.8<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 4.5 |

</details>


### BKN @ GSW
Out: Jimmy Butler III (GSW), De'Anthony Melton (GSW), Gary Payton II (GSW), Brandin Podziemski (GSW), Chaney Johnson (BKN), Drake Powell (BKN), Ben Saraf (BKN), Nolan Traore (BKN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle PRA under 33.5 | BKN @ GSW | draftkings | 1.94 | 1.93 | 1.60 | 62.6% | 48.1% | 51.8% | +0.7% | +21.6% | 0.2% |

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 32.4<br><sub>39,39,30,35,28</sub> | 20.4<br><sub>19,33,23,26,19</sub> | 23.5 · –<br><sub>o 43% · u 57%</sub> | 6.5<br><sub>14,9,7,6,5</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 4.4<br><sub>5,3,2,4,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>0,3,3,3,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.2 | 3.1 | 31.4 |
| Trey Murphy III | 99% | 30.9<br><sub>35,35,26,29,31</sub> | 16.4<br><sub>13,27,9,10,23</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>7,5,3,6,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>1,3,0,1,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.6<br><sub>3,4,0,2,7</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.4 | 1.6 | 23.3 |
| Mikel Brown Jr. | 99% | 28.1<br><sub>36,31,28,28,29</sub> | 15.1<br><sub>12,23,10,13,19</sub> | 16.5 · –<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>1,6,2,1,0</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>5,4,5,1,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.4<br><sub>2,5,1,3,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.2 | 2.3 | 21.4 |
| Day'Ron Sharpe | 99% | 25.6<br><sub>24,29,28,29,26</sub> | 9.0<br><sub>7,6,11,5,7</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 8.3<br><sub>7,8,8,9,9</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 3.8<br><sub>2,5,6,5,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 0.3<br><sub>0,0,1,1,0</sub> |  | 1.2 | 0.9 | 1.5 | 21.1 |
| Danny Wolf | 99% | 23.5<br><sub>22,29,24,27,26</sub> | 9.2<br><sub>7,0,8,14,15</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>4,4,7,2,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>0,2,4,3,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>1,0,2,3,4</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.7 | 0.5 | 1.3 | 16.7 |
| Egor Demin | 99% | 19.1<br><sub>21,17,19,13,19</sub> | 9.1<br><sub>11,9,9,6,13</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>2,0,2,2,1</sub> |  | 2.5<br><sub>0,2,4,2,3</sub> |  | 1.5<br><sub>3,1,3,2,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.3 | 1.4 | 13.6 |
| Joshua Jefferson | 91% | 14.8<br><sub>8,5,5,15,21</sub> | 4.1<br><sub>3,3,0,9,6</sub> |  | 2.4<br><sub>1,1,2,1,1</sub> |  | 1.0<br><sub>1,0,1,2,1</sub> |  | 0.6<br><sub>1,1,0,3,2</sub> |  | 0.4 | 0.2 | 0.6 | 7.5 |
| Jordan Poole | 99% | 14.6<br><sub>9,4,5,19,15</sub> | 7.8<br><sub>5,2,0,17,8</sub> |  | 1.3<br><sub>1,0,0,1,0</sub> |  | 1.9<br><sub>2,0,0,3,4</sub> |  | 1.1<br><sub>1,0,0,2,1</sub> |  | 0.5 | 0.1 | 1.1 | 11.0 |
| Tyler Bilodeau | 80% | 14.6<br><sub>17,23,16,15,15</sub> | 4.8<br><sub>6,9,8,6,4</sub> |  | 2.7<br><sub>3,5,2,4,1</sub> |  | 0.7<br><sub>0,1,0,0,0</sub> |  | 0.7<br><sub>2,2,2,2,0</sub> |  | 0.4 | 0.2 | 0.6 | 8.2 |
| Grant Nelson | 98% | 13.1<br><sub>13,15,12,9,15</sub> | 2.9<br><sub>3,1,2,4,6</sub> |  | 2.8<br><sub>2,6,1,1,4</sub> |  | 2.2<br><sub>2,2,3,2,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.5 | 0.6 | 7.9 |
| Noah Clowney | 99% | 12.3<br><sub>4,9,22,8,3</sub> | 4.7<br><sub>0,0,10,2,3</sub> |  | 2.1<br><sub>3,0,6,2,0</sub> |  | 0.8<br><sub>0,0,0,2,0</sub> |  | 0.6<br><sub>0,0,2,0,1</sub> |  | 0.3 | 0.3 | 0.5 | 7.6 |
| Moritz Wagner | 99% | 11.0<br><sub>11,4,8,11,7</sub> | 5.6<br><sub>4,0,3,6,6</sub> |  | 2.5<br><sub>2,1,1,4,1</sub> |  | 1.1<br><sub>2,2,0,1,1</sub> |  | 0.5<br><sub>0,0,1,1,0</sub> |  | 0.4 | 0.1 | 0.7 | 9.2 |
| Keon Ellis | 80% | 9.3<br><sub>-,-,14,3,3</sub> | 2.7<br><sub>-,-,6,0,0</sub> |  | 0.9<br><sub>-,-,3,0,2</sub> |  | 0.7<br><sub>-,-,1,0,0</sub> |  | 0.2<br><sub>-,-,1,0,0</sub> |  | 0.5 | 0.2 | 0.3 | 4.2 |
| Josh Minott | 52% | 7.0<br><sub>-,-,5,-,3</sub> | 3.6<br><sub>-,-,7,-,0</sub> |  | 1.2<br><sub>-,-,0,-,1</sub> |  | 0.5<br><sub>-,-,0,-,1</sub> |  | 0.4<br><sub>-,-,2,-,0</sub> |  | 0.4 | 0.2 | 0.4 | 5.2 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Yaxel Lendeborg | 99% | 34.1<br><sub>34,36,34,32,36</sub> | 17.9<br><sub>9,15,28,16,19</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 7.0<br><sub>10,7,11,4,7</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 5.1<br><sub>8,8,4,4,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>1,1,4,1,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.8 | 2.9 | 29.9 |
| Anthony Davis | 99% | 31.8<br><sub>-,-,34,-,-</sub> | 19.4<br><sub>-,-,22,-,-</sub> | 21.5 · –<br><sub>o 47% · u 53%</sub> | 11.2<br><sub>-,-,10,-,-</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>-,-,1,-,-</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.5<br><sub>-,-,2,-,-</sub> | 0.5<br><sub>o 47% · u 53%</sub> | 1.2 | 1.9 | 2.1 | 33.3 |
| Stephen Curry | 84% | 30.9<br><sub>31,30,32,-,-</sub> | 26.3<br><sub>32,23,23,-,-</sub> | 24.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>10,3,8,-,-</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>3,2,4,-,-</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>5,4,5,-,-</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.5 | 2.6 | 35.1 |
| Gui Santos | 99% | 27.0<br><sub>23,30,30,28,27</sub> | 10.6<br><sub>2,17,14,5,16</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>1,6,10,3,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>2,3,2,8,3</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.2<br><sub>0,1,4,0,2</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.9 | 0.5 | 1.4 | 18.4 |
| Charles Bassey | 99% | 23.0<br><sub>16,5,6,30,29</sub> | 9.3<br><sub>12,2,2,6,8</sub> |  | 8.4<br><sub>5,2,2,12,11</sub> |  | 1.4<br><sub>0,0,0,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.2 | 1.1 | 19.2 |
| Brandon Williams | 98% | 21.2<br><sub>16,20,16,22,23</sub> | 13.0<br><sub>17,9,7,34,18</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>1,4,3,5,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>2,3,3,5,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 0.9<br><sub>2,0,0,3,1</sub> |  | 0.9 | 0.4 | 1.6 | 18.8 |
| Georges Niang | 99% | 19.2<br><sub>16,12,11,24,22</sub> | 7.3<br><sub>5,7,4,17,10</sub> |  | 2.6<br><sub>4,0,1,5,5</sub> |  | 1.4<br><sub>2,2,0,0,1</sub> |  | 1.1<br><sub>1,1,0,3,2</sub> |  | 0.4 | 0.1 | 1.0 | 11.4 |
| Al Horford | 99% | 18.7<br><sub>13,24,17,-,19</sub> | 6.3<br><sub>0,12,3,-,2</sub> |  | 4.0<br><sub>1,7,2,-,6</sub> |  | 1.9<br><sub>0,2,1,-,3</sub> |  | 0.9<br><sub>0,2,1,-,0</sub> |  | 0.5 | 0.8 | 0.5 | 12.2 |
| Will Richard | 91% | 16.6<br><sub>11,14,12,15,12</sub> | 4.3<br><sub>0,0,0,4,0</sub> | 5.5 · –<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>0,2,2,2,1</sub> |  | 1.1<br><sub>0,2,3,1,0</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.2 | 0.6 | 7.4 |
| Malevy Leons | 52% | 16.1<br><sub>-,-,-,21,26</sub> | 3.6<br><sub>-,-,-,0,4</sub> |  | 3.1<br><sub>-,-,-,4,8</sub> |  | 1.0<br><sub>-,-,-,0,2</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.7 | 0.6 | 0.6 | 7.8 |
| LJ Cryer | 52% | 14.5<br><sub>-,-,-,6,13</sub> | 6.2<br><sub>-,-,-,0,3</sub> |  | 1.3<br><sub>-,-,-,1,2</sub> |  | 1.7<br><sub>-,-,-,2,4</sub> |  | 1.0<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.0 | 0.5 | 9.2 |
| Graham Ike | 52% | 11.3<br><sub>-,-,-,16,-</sub> | 3.9<br><sub>-,-,-,4,-</sub> |  | 2.5<br><sub>-,-,-,5,-</sub> |  | 1.6<br><sub>-,-,-,3,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.4 | 0.5 | 8.0 |

</details>


### SAC @ PHX
Out: Dillon Brooks (PHX), Mark Williams (PHX), Leaky Black (SAC), Ben Simmons (SAC), Gabe Vincent (SAC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jordan Goodwin 3PM under 1.5 | SAC @ PHX | draftkings | 2.13 | 2.13 | 1.78 | 56.2% | 43.9% | 47.0% | +0.2% | +19.8% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 105.0–118.8 | SAC 16% | 6.10 / 1.20 | PHX -13.5 | 223.5 | PHX -13.5 covers 51%; o225.5 46% |
| Expected (weighted by chance each plays) | 105.4–118.7 | SAC 17% | 5.89 / 1.20 | PHX -13.5 | 224.5 | PHX -13.5 covers 49%; o225.5 47% |
| if De'Andre Hunter plays | 105.8–118.7 | SAC 18% | 5.57 / 1.22 | PHX -13.5 | 224.5 | PHX -13.5 covers 49%; o225.5 48% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| De'Andre Hunter (SAC) | Questionable | 55% | 31.6 | 11.9 | 4.2 | 1.9 | 1.5 | 0.8 | 0.2 | 1.6 | 18.0 | full tables below |

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 36.5<br><sub>29,42,36,30,34</sub> | 24.8<br><sub>17,28,37,14,25</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>1,3,0,6,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 7.3<br><sub>6,11,5,5,5</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.7<br><sub>2,6,4,2,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.4 | 3.4 | 35.5 |
| Zach LaVine | 98% | 33.1<br><sub>18,33,36,20,36</sub> | 18.7<br><sub>7,25,19,7,29</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>1,2,5,5,6</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>2,3,4,0,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.6<br><sub>1,3,1,1,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.3 | 2.1 | 24.9 |
| Keegan Murray | 99% | 31.2<br><sub>-,-,-,-,30</sub> | 10.7<br><sub>-,-,-,-,6</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 4.8<br><sub>-,-,-,-,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>-,-,-,-,1</sub> |  | 1.3<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.8 | 1.1 | 17.0 |
| Domantas Sabonis | 99% | 28.3<br><sub>22,36,29,20,15</sub> | 12.6<br><sub>9,14,25,5,8</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 10.6<br><sub>9,7,12,11,7</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>2,2,7,2,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 0.2<br><sub>0,0,2,0,0</sub> |  | 0.6 | 0.3 | 2.6 | 27.1 |
| Precious Achiuwa | 99% | 28.3<br><sub>24,42,33,21,21</sub> | 10.6<br><sub>7,18,8,5,2</sub> |  | 6.4<br><sub>2,7,5,5,5</sub> |  | 1.5<br><sub>3,1,1,0,0</sub> |  | 0.3<br><sub>1,0,0,0,0</sub> |  | 1.0 | 0.7 | 1.5 | 18.4 |
| Maxime Raynaud | 98% | 22.6<br><sub>21,12,18,22,25</sub> | 9.9<br><sub>9,4,6,12,8</sub> |  | 6.2<br><sub>7,1,5,4,7</sub> |  | 2.0<br><sub>4,2,3,3,3</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.4 | 1.4 | 18.1 |
| Malik Monk | 91% | 17.1<br><sub>19,18,13,28,15</sub> | 8.5<br><sub>12,9,7,14,10</sub> |  | 1.6<br><sub>1,0,2,6,1</sub> |  | 2.8<br><sub>4,3,1,8,2</sub> |  | 1.1<br><sub>1,1,1,2,0</sub> |  | 0.5 | 0.2 | 1.4 | 13.0 |
| Alex Karaban | 58% | 16.3<br><sub>-,-,-,16,20</sub> | 3.8<br><sub>-,-,-,8,11</sub> |  | 2.5<br><sub>-,-,-,4,4</sub> |  | 0.8<br><sub>-,-,-,1,1</sub> |  | 0.5<br><sub>-,-,-,2,3</sub> |  | 0.4 | 0.2 | 0.7 | 7.1 |
| Emanuel Sharp | 99% | 15.4<br><sub>26,14,13,22,8</sub> | 4.1<br><sub>3,5,0,0,0</sub> |  | 1.3<br><sub>2,1,0,0,1</sub> |  | 0.8<br><sub>1,0,0,0,2</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 6.2 |
| Daeqwon Plowden | 88% | 14.4<br><sub>10,13,14,8,15</sub> | 4.9<br><sub>1,3,3,8,2</sub> |  | 1.7<br><sub>2,2,5,4,1</sub> |  | 0.7<br><sub>1,1,1,1,1</sub> |  | 0.6<br><sub>0,1,1,1,0</sub> |  | 0.4 | 0.2 | 0.5 | 7.3 |
| Dylan Cardwell | 80% | 13.1<br><sub>15,-,1,15,11</sub> | 3.8<br><sub>10,-,0,8,0</sub> |  | 4.9<br><sub>9,-,0,9,8</sub> |  | 0.7<br><sub>0,-,0,1,1</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.7 | 0.6 | 9.5 |
| Jonathan Mogbo | 58% | 11.6<br><sub>-,-,-,-,4</sub> | 3.1<br><sub>-,-,-,-,2</sub> |  | 1.9<br><sub>-,-,-,-,1</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.2 | 0.5 | 5.5 |
| Sean Pedulla | 48% | 8.7<br><sub>-,-,-,-,4</sub> | 2.8<br><sub>-,-,-,-,2</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.4 | 3.9 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 35.0<br><sub>28,38,39,38,37</sub> | 31.3<br><sub>26,31,32,36,37</sub> | 30.5 · –<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>2,5,1,1,6</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 5.8<br><sub>1,4,4,6,9</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>2,4,5,5,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.2 | 2.8 | 40.4 |
| Miles Bridges | 99% | 33.0<br><sub>27,38,35,40,35</sub> | 18.7<br><sub>8,16,21,33,12</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>4,5,8,6,5</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.2<br><sub>0,4,2,6,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>0,2,1,6,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.9 | 0.5 | 1.3 | 28.2 |
| Collin Gillespie | 99% | 25.9<br><sub>-,27,17,27,29</sub> | 11.9<br><sub>-,14,11,19,8</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>-,3,0,2,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 4.2<br><sub>-,5,2,4,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>-,4,2,3,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.2 | 1.3 | 19.4 |
| Dejounte Murray | 76% | 25.0<br><sub>17,22,30,21,-</sub> | 13.3<br><sub>3,9,23,9,-</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>2,0,2,1,-</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>3,1,6,3,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>1,1,3,1,-</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.3 | 0.2 | 2.2 | 21.3 |
| Jordan Goodwin | 99% | 23.7<br><sub>24,26,23,27,25</sub> | 9.3<br><sub>6,16,1,3,14</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>3,3,5,7,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>2,2,3,1,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>2,3,0,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.4 | 0.3 | 0.7 | 16.6 |
| Oso Ighodaro | 99% | 22.7<br><sub>27,29,18,13,26</sub> | 6.2<br><sub>4,4,4,4,14</sub> |  | 5.0<br><sub>4,1,3,6,8</sub> |  | 2.5<br><sub>3,2,1,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.0 | 13.7 |
| Ryan Dunn | 99% | 20.5<br><sub>21,23,29,20,17</sub> | 6.0<br><sub>6,7,14,3,9</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 4.6<br><sub>5,5,7,5,6</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>0,2,3,2,0</sub> |  | 0.6<br><sub>0,1,1,1,1</sub> |  | 0.9 | 0.4 | 0.6 | 12.1 |
| Khaman Maluach | 99% | 19.5<br><sub>17,18,29,19,14</sub> | 6.9<br><sub>4,10,2,2,0</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 6.7<br><sub>4,6,9,8,5</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 0.8<br><sub>0,0,2,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.3 | 1.0 | 14.4 |
| Luke Kennard | 99% | 17.6<br><sub>13,15,15,21,18</sub> | 6.7<br><sub>0,2,2,9,5</sub> |  | 1.9<br><sub>1,2,1,1,2</sub> |  | 1.6<br><sub>1,0,2,1,1</sub> |  | 0.9<br><sub>0,0,0,3,1</sub> |  | 0.6 | 0.1 | 0.5 | 10.1 |
| Jamaree Bouyea | 67% | 14.3<br><sub>31,-,2,-,20</sub> | 5.9<br><sub>11,-,0,-,16</sub> |  | 1.8<br><sub>4,-,0,-,4</sub> |  | 2.1<br><sub>2,-,0,-,1</sub> |  | 0.4<br><sub>1,-,0,-,4</sub> |  | 0.6 | 0.3 | 0.7 | 9.9 |
| Rasheer Fleming | 93% | 9.5<br><sub>22,4,5,6,8</sub> | 3.4<br><sub>7,0,0,0,5</sub> |  | 2.0<br><sub>5,1,1,2,3</sub> |  | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.3<br><sub>1,0,0,0,1</sub> |  | 0.4 | 0.2 | 0.4 | 5.7 |
| Drew Timme | 88% | 8.7<br><sub>-,-,-,9,8</sub> | 3.3<br><sub>-,-,-,5,0</sub> |  | 1.6<br><sub>-,-,-,2,2</sub> |  | 0.7<br><sub>-,-,-,1,1</sub> |  | 0.2<br><sub>-,-,-,1,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.6 |
| Pat Spencer | 52% | 6.0<br><sub>9,-,-,-,2</sub> | 2.4<br><sub>7,-,-,-,0</sub> |  | 0.9<br><sub>1,-,-,-,0</sub> |  | 1.1<br><sub>1,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.4 |
| Duop Reath | 52% | 5.6<br><sub>4,-,-,-,2</sub> | 2.5<br><sub>0,-,-,-,1</sub> |  | 1.2<br><sub>0,-,-,-,0</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.0 |

</details>

<details><summary>if De'Andre Hunter plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker (PHX) | 99% | 35.0<br><sub>28,38,39,38,37</sub> | 31.3<br><sub>26,31,32,36,37</sub> | 30.5 · –<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>2,5,1,1,6</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 5.7<br><sub>1,4,4,6,9</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>2,4,5,5,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.2 | 2.8 | 40.5 |
| Miles Bridges (PHX) | 99% | 33.0<br><sub>27,38,35,40,35</sub> | 18.6<br><sub>8,16,21,33,12</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>4,5,8,6,5</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.2<br><sub>0,4,2,6,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>0,2,1,6,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.9 | 0.5 | 1.3 | 28.1 |
| Collin Gillespie (PHX) | 99% | 25.9<br><sub>-,27,17,27,29</sub> | 11.9<br><sub>-,14,11,19,8</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>-,3,0,2,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 4.2<br><sub>-,5,2,4,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.2<br><sub>-,4,2,3,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.1 | 1.3 | 19.4 |
| Dejounte Murray (PHX) | 76% | 25.1<br><sub>17,22,30,21,-</sub> | 13.3<br><sub>3,9,23,9,-</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>2,0,2,1,-</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>3,1,6,3,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>1,1,3,1,-</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.3 | 0.2 | 2.2 | 21.3 |
| Jordan Goodwin (PHX) | 99% | 23.6<br><sub>24,26,23,27,25</sub> | 9.2<br><sub>6,16,1,3,14</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>3,3,5,7,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>2,2,3,1,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>2,3,0,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.4 | 0.3 | 0.7 | 16.4 |
| Oso Ighodaro (PHX) | 99% | 22.7<br><sub>27,29,18,13,26</sub> | 6.2<br><sub>4,4,4,4,14</sub> |  | 5.1<br><sub>4,1,3,6,8</sub> |  | 2.4<br><sub>3,2,1,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.0 | 13.8 |
| Ryan Dunn (PHX) | 99% | 20.6<br><sub>21,23,29,20,17</sub> | 6.1<br><sub>6,7,14,3,9</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 4.7<br><sub>5,5,7,5,6</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>0,2,3,2,0</sub> |  | 0.6<br><sub>0,1,1,1,1</sub> |  | 0.9 | 0.4 | 0.6 | 12.2 |
| Khaman Maluach (PHX) | 99% | 19.3<br><sub>17,18,29,19,14</sub> | 6.8<br><sub>4,10,2,2,0</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 6.6<br><sub>4,6,9,8,5</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 0.8<br><sub>0,0,2,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.3 | 1.0 | 14.2 |
| Luke Kennard (PHX) | 99% | 17.6<br><sub>13,15,15,21,18</sub> | 6.7<br><sub>0,2,2,9,5</sub> |  | 1.9<br><sub>1,2,1,1,2</sub> |  | 1.6<br><sub>1,0,2,1,1</sub> |  | 0.9<br><sub>0,0,0,3,1</sub> |  | 0.6 | 0.1 | 0.5 | 10.1 |
| Jamaree Bouyea (PHX) | 67% | 14.1<br><sub>31,-,2,-,20</sub> | 5.9<br><sub>11,-,0,-,16</sub> |  | 1.8<br><sub>4,-,0,-,4</sub> |  | 2.1<br><sub>2,-,0,-,1</sub> |  | 0.4<br><sub>1,-,0,-,4</sub> |  | 0.6 | 0.3 | 0.7 | 9.8 |
| Rasheer Fleming (PHX) | 93% | 9.5<br><sub>22,4,5,6,8</sub> | 3.4<br><sub>7,0,0,0,5</sub> |  | 2.0<br><sub>5,1,1,2,3</sub> |  | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.3<br><sub>1,0,0,0,1</sub> |  | 0.4 | 0.2 | 0.4 | 5.7 |
| Drew Timme (PHX) | 88% | 8.7<br><sub>-,-,-,9,8</sub> | 3.2<br><sub>-,-,-,5,0</sub> |  | 1.6<br><sub>-,-,-,2,2</sub> |  | 0.7<br><sub>-,-,-,1,1</sub> |  | 0.2<br><sub>-,-,-,1,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.6 |
| Pat Spencer (PHX) | 52% | 6.0<br><sub>9,-,-,-,2</sub> | 2.4<br><sub>7,-,-,-,0</sub> |  | 0.9<br><sub>1,-,-,-,0</sub> |  | 1.1<br><sub>1,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.4 |
| Duop Reath (PHX) | 52% | 5.7<br><sub>4,-,-,-,2</sub> | 2.5<br><sub>0,-,-,-,1</sub> |  | 1.2<br><sub>0,-,-,-,0</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.0 |
| Darius Acuff Jr. (SAC) | 99% | 35.2<br><sub>29,42,36,30,34</sub> | 23.5<br><sub>17,28,37,14,25</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>1,3,0,6,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 6.9<br><sub>6,11,5,5,5</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>2,6,4,2,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.4 | 3.2 | 33.6 |
| De'Andre Hunter (SAC) | 100% | 31.6<br><sub>27,25,36,30,-</sub> | 11.9<br><sub>18,5,9,4,-</sub> | 12.5 · – | 4.2<br><sub>5,3,7,2,-</sub> | 4.5 | 1.9<br><sub>1,1,4,0,-</sub> |  | 1.5<br><sub>2,1,1,1,-</sub> | 1.5 | 0.8 | 0.2 | 1.6 | 18.0 |
| Zach LaVine (SAC) | 98% | 31.0<br><sub>18,33,36,20,36</sub> | 17.1<br><sub>7,25,19,7,29</sub> | 17.5 · –<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>1,2,5,5,6</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>2,3,4,0,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.3<br><sub>1,3,1,1,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.3 | 1.9 | 22.8 |
| Keegan Murray (SAC) | 99% | 29.2<br><sub>-,-,-,-,30</sub> | 9.8<br><sub>-,-,-,-,6</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 4.5<br><sub>-,-,-,-,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>-,-,-,-,1</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.7 | 1.0 | 15.7 |
| Domantas Sabonis (SAC) | 99% | 26.4<br><sub>22,36,29,20,15</sub> | 11.6<br><sub>9,14,25,5,8</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 9.8<br><sub>9,7,12,11,7</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>2,2,7,2,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 0.2<br><sub>0,0,2,0,0</sub> |  | 0.6 | 0.3 | 2.4 | 24.8 |
| Precious Achiuwa (SAC) | 99% | 25.1<br><sub>24,42,33,21,21</sub> | 9.2<br><sub>7,18,8,5,2</sub> |  | 5.7<br><sub>2,7,5,5,5</sub> |  | 1.2<br><sub>3,1,1,0,0</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.9 | 0.7 | 1.3 | 16.1 |
| Maxime Raynaud (SAC) | 98% | 19.6<br><sub>21,12,18,22,25</sub> | 8.7<br><sub>9,4,6,12,8</sub> |  | 5.4<br><sub>7,1,5,4,7</sub> |  | 1.6<br><sub>4,2,3,3,3</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.3 | 1.2 | 15.7 |
| Malik Monk (SAC) | 91% | 15.6<br><sub>19,18,13,28,15</sub> | 7.7<br><sub>12,9,7,14,10</sub> |  | 1.5<br><sub>1,0,2,6,1</sub> |  | 2.5<br><sub>4,3,1,8,2</sub> |  | 0.9<br><sub>1,1,1,2,0</sub> |  | 0.5 | 0.2 | 1.2 | 11.8 |
| Emanuel Sharp (SAC) | 99% | 13.1<br><sub>26,14,13,22,8</sub> | 3.4<br><sub>3,5,0,0,0</sub> |  | 1.2<br><sub>2,1,0,0,1</sub> |  | 0.7<br><sub>1,0,0,0,2</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.2 | 0.5 | 5.2 |
| Daeqwon Plowden (SAC) | 88% | 12.4<br><sub>10,13,14,8,15</sub> | 4.4<br><sub>1,3,3,8,2</sub> |  | 1.5<br><sub>2,2,5,4,1</sub> |  | 0.6<br><sub>1,1,1,1,1</sub> |  | 0.5<br><sub>0,1,1,1,0</sub> |  | 0.3 | 0.1 | 0.4 | 6.5 |
| Alex Karaban (SAC) | 58% | 11.7<br><sub>-,-,-,16,20</sub> | 2.8<br><sub>-,-,-,8,11</sub> |  | 1.8<br><sub>-,-,-,4,4</sub> |  | 0.6<br><sub>-,-,-,1,1</sub> |  | 0.3<br><sub>-,-,-,2,3</sub> |  | 0.3 | 0.1 | 0.5 | 5.2 |
| Dylan Cardwell (SAC) | 80% | 11.0<br><sub>15,-,1,15,11</sub> | 3.2<br><sub>10,-,0,8,0</sub> |  | 4.1<br><sub>9,-,0,9,8</sub> |  | 0.6<br><sub>0,-,0,1,1</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.3 | 0.6 | 0.5 | 7.9 |
| Jonathan Mogbo (SAC) | 58% | 7.9<br><sub>-,-,-,-,4</sub> | 2.1<br><sub>-,-,-,-,2</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 3.8 |
| Sean Pedulla (SAC) | 48% | 7.4<br><sub>-,-,-,-,4</sub> | 2.6<br><sub>-,-,-,-,2</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 3.5 |

</details>


### BOS @ POR
Out: Vit Krejci (POR), Shaedon Sharpe (POR), Chris Youngblood (POR)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 110.6–109.0 | BOS 54% | 1.84 / 2.19 | POR +1.5 | 219.5 | POR +1.5 covers 49%; o222.5 44% |
| Expected (weighted by chance each plays) | 112.3–108.3 | BOS 60% | 1.66 / 2.51 | POR +3.5 | 220.5 | POR +1.5 covers 43%; o222.5 46% |
| if Jayson Tatum plays | 112.2–107.8 | BOS 62% | 1.61 / 2.64 | POR +4.5 | 219.5 | POR +1.5 covers 41%; o222.5 44% |
| if Mitchell Robinson plays | 111.3–108.4 | BOS 58% | 1.72 / 2.39 | POR +3.5 | 219.5 | POR +1.5 covers 45%; o222.5 44% |
| if Paul George plays | 111.8–107.9 | BOS 61% | 1.64 / 2.56 | POR +4.5 | 219.5 | POR +1.5 covers 42%; o222.5 44% |
| if Ja Morant plays | 110.2–110.1 | BOS 50% | 1.98 / 2.02 | POR +0.5 | 220.5 | POR +1.5 covers 53%; o222.5 45% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | Day-To-Day | 70% | 36.2 | 29.0 | 7.6 | 6.8 | 3.1 | 1.6 | 0.7 | 3.3 | 43.4 | full tables below |
| Mitchell Robinson (BOS) | Day-To-Day | 70% | 21.4 | 7.1 | 8.0 | 1.0 | 0.0 | 1.0 | 1.1 | 1.1 | 16.2 | full tables below |
| Paul George (BOS) | Day-To-Day | 70% | 33.6 | 21.7 | 5.1 | 3.9 | 3.0 | 2.2 | 0.4 | 2.7 | 30.7 | full tables below |
| Ja Morant (POR) | Questionable | 55% | 33.0 | 18.1 | 3.6 | 6.5 | 1.6 | 0.9 | 0.3 | 3.0 | 28.2 | full tables below |

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Derrick White | 98% | 33.3<br><sub>38,23,33,28,37</sub> | 18.4<br><sub>15,20,12,5,28</sub> | 16.5 · –<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>9,6,3,3,9</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 5.6<br><sub>6,2,7,2,7</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>1,2,2,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.9 | 2.1 | 28.5 |
| Payton Pritchard | 93% | 32.5<br><sub>30,27,34,35,31</sub> | 19.4<br><sub>11,19,28,27,10</sub> | 17.5 · –<br><sub>o 43% · u 57%</sub> | 3.7<br><sub>4,2,3,5,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 5.2<br><sub>2,6,5,3,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>1,3,7,5,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.2 | 2.0 | 28.3 |
| Baylor Scheierman | 91% | 29.1<br><sub>28,16,16,26,31</sub> | 10.9<br><sub>6,13,7,5,4</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 6.4<br><sub>4,4,4,8,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>1,1,4,0,3</sub> |  | 1.7<br><sub>2,3,1,1,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.2 | 1.5 | 19.8 |
| Sam Hauser | 99% | 28.5<br><sub>16,15,17,18,24</sub> | 11.0<br><sub>0,3,6,6,0</sub> |  | 3.9<br><sub>2,1,2,3,1</sub> |  | 1.9<br><sub>2,0,1,0,3</sub> |  | 2.1<br><sub>0,1,2,2,0</sub> |  | 0.8 | 0.2 | 0.6 | 16.8 |
| Neemias Queta | 99% | 25.7<br><sub>27,28,23,20,19</sub> | 14.2<br><sub>17,15,16,11,4</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 8.7<br><sub>16,9,7,5,5</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,3,1,0,1</sub> |  | 0.5<br><sub>3,1,0,1,0</sub> |  | 0.8 | 1.2 | 1.9 | 25.4 |
| Jordan Walsh | 98% | 20.1<br><sub>15,19,18,7,17</sub> | 7.5<br><sub>7,10,8,2,12</sub> |  | 4.2<br><sub>6,7,3,4,3</sub> |  | 0.8<br><sub>2,1,1,0,0</sub> |  | 1.0<br><sub>1,2,2,0,2</sub> |  | 0.8 | 0.4 | 0.6 | 12.5 |
| Luka Garza | 84% | 19.0<br><sub>-,7,5,5,14</sub> | 10.0<br><sub>-,10,3,3,11</sub> |  | 4.1<br><sub>-,5,1,0,4</sub> |  | 1.7<br><sub>-,1,1,0,2</sub> |  | 1.1<br><sub>-,1,1,1,2</sub> |  | 0.5 | 0.5 | 0.8 | 15.8 |
| Hugo Gonzalez | 96% | 18.7<br><sub>4,12,5,9,12</sub> | 6.3<br><sub>0,3,2,5,7</sub> |  | 3.7<br><sub>0,0,1,2,3</sub> |  | 0.8<br><sub>0,0,0,0,0</sub> |  | 0.7<br><sub>0,1,0,1,1</sub> |  | 0.7 | 0.4 | 0.8 | 10.9 |
| Chris Cenac Jr. | 52% | 18.4<br><sub>-,5,-,4,15</sub> | 6.8<br><sub>-,2,-,0,7</sub> |  | 4.9<br><sub>-,2,-,1,4</sub> |  | 1.1<br><sub>-,0,-,0,2</sub> |  | 0.6<br><sub>-,0,-,0,1</sub> |  | 0.8 | 0.4 | 1.0 | 12.8 |
| Mike Conley | 38% | 16.1<br><sub>-,7,-,-,-</sub> | 6.0<br><sub>-,0,-,-,-</sub> |  | 1.9<br><sub>-,1,-,-,-</sub> |  | 2.8<br><sub>-,2,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.8 | 0.2 | 0.8 | 10.7 |
| Ron Harper Jr. | 64% | 15.3<br><sub>-,7,-,1,5</sub> | 5.4<br><sub>-,0,-,0,5</sub> |  | 2.0<br><sub>-,1,-,1,0</sub> |  | 0.8<br><sub>-,1,-,0,0</sub> |  | 0.7<br><sub>-,0,-,0,1</sub> |  | 0.6 | 0.2 | 0.5 | 8.2 |
| Dillon Mitchell | 43% | 12.2<br><sub>-,7,-,-,-</sub> | 9.0<br><sub>-,0,-,-,-</sub> |  | 2.7<br><sub>-,3,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.3 | 0.6 | 12.4 |
| Devin Carter | 44% | 9.7<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.6 | 7.2 |
| Amari Williams | 30% | 9.7<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.5 | 0.6 | 6.0 |

</details>

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija | 98% | 36.9<br><sub>32,44,34,35,36</sub> | 22.9<br><sub>12,27,9,13,34</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 7.7<br><sub>6,12,6,9,9</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 6.9<br><sub>6,9,4,5,7</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>0,1,0,0,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.5 | 4.4 | 37.4 |
| Toumani Camara | 99% | 36.7<br><sub>31,41,35,37,37</sub> | 15.5<br><sub>13,25,16,24,8</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>5,7,7,11,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>1,2,2,3,4</sub> |  | 2.8<br><sub>3,6,2,6,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.4 | 1.7 | 23.0 |
| Jrue Holiday | 88% | 33.3<br><sub>28,36,29,29,30</sub> | 15.9<br><sub>14,15,13,15,23</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>3,2,4,2,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 5.3<br><sub>6,5,4,4,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>3,2,2,3,5</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.1 | 0.2 | 2.6 | 25.6 |
| Damian Lillard | 48% | 30.7<br><sub>-,-,-,-,26</sub> | 18.7<br><sub>-,-,-,-,24</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>-,-,-,-,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 4.4<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.2 | 2.3 | 26.3 |
| Donovan Clingan | 99% | 29.1<br><sub>21,31,24,18,29</sub> | 11.8<br><sub>13,9,22,10,13</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 10.6<br><sub>8,6,14,10,16</sub> | 10.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>0,1,1,0,1</sub> |  | 0.8<br><sub>0,1,0,1,0</sub> |  | 0.6 | 1.6 | 1.3 | 24.4 |
| Scoot Henderson | 99% | 26.8<br><sub>32,37,25,18,14</sub> | 12.6<br><sub>11,7,9,14,0</sub> |  | 2.7<br><sub>3,4,3,1,1</sub> |  | 2.7<br><sub>0,4,0,1,1</sub> |  | 1.7<br><sub>3,1,2,2,0</sub> |  | 0.7 | 0.2 | 1.8 | 18.0 |
| Sidy Cissoko | 99% | 22.6<br><sub>24,27,12,22,11</sub> | 6.7<br><sub>1,11,0,2,5</sub> |  | 2.8<br><sub>1,1,2,2,2</sub> |  | 1.6<br><sub>2,2,1,2,2</sub> |  | 0.9<br><sub>0,3,0,0,1</sub> |  | 0.7 | 0.4 | 0.8 | 11.2 |
| Robert Williams III | 80% | 17.9<br><sub>9,19,17,-,17</sub> | 5.7<br><sub>4,3,6,-,12</sub> |  | 6.3<br><sub>3,8,10,-,4</sub> |  | 0.9<br><sub>0,0,1,-,2</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.5 | 1.0 | 0.7 | 13.0 |
| Gary Trent Jr. | 72% | 16.2<br><sub>-,-,11,16,10</sub> | 6.8<br><sub>-,-,0,3,2</sub> |  | 1.1<br><sub>-,-,2,1,1</sub> |  | 0.7<br><sub>-,-,0,1,0</sub> |  | 1.1<br><sub>-,-,0,1,0</sub> |  | 0.5 | 0.1 | 0.7 | 8.7 |
| Jayson Kent | 51% | 13.4<br><sub>21,16,14,8,-</sub> | 4.8<br><sub>4,0,3,0,-</sub> |  | 1.9<br><sub>3,2,1,3,-</sub> |  | 0.4<br><sub>0,1,0,0,-</sub> |  | 0.7<br><sub>0,0,1,0,-</sub> |  | 0.4 | 0.1 | 0.5 | 7.1 |
| Micah Potter | 58% | 11.2<br><sub>6,15,-,10,-</sub> | 4.0<br><sub>4,7,-,2,-</sub> |  | 3.0<br><sub>2,3,-,4,-</sub> |  | 0.6<br><sub>0,0,-,1,-</sub> |  | 0.4<br><sub>0,2,-,0,-</sub> |  | 0.2 | 0.2 | 0.5 | 7.6 |
| Branden Carlson | 21% | 9.2<br><sub>11,-,-,-,-</sub> | 2.8<br><sub>4,-,-,-,-</sub> |  | 2.1<br><sub>2,-,-,-,-</sub> |  | 0.4<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 5.4 |
| Yang Hansen | 52% | 8.4<br><sub>6,-,3,7,-</sub> | 2.6<br><sub>4,-,0,2,-</sub> |  | 1.9<br><sub>2,-,0,1,-</sub> |  | 0.7<br><sub>2,-,1,0,-</sub> |  | 0.1<br><sub>0,-,0,0,-</sub> |  | 0.2 | 0.2 | 0.5 | 5.1 |
| John Tonje | 28% | 7.3<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.6 |

</details>

<details><summary>if Jayson Tatum plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum (BOS) | 100% | 36.2<br><sub>41,30,34,35,-</sub> | 29.0<br><sub>26,30,22,24,-</sub> | 28.5 · – | 7.6<br><sub>6,4,4,6,-</sub> | 7.5 | 6.8<br><sub>4,9,7,10,-</sub> | 6.5 | 3.1<br><sub>2,5,2,2,-</sub> | 3.5 | 1.6 | 0.7 | 3.3 | 43.4 |
| Derrick White (BOS) | 98% | 33.4<br><sub>38,23,33,28,37</sub> | 15.5<br><sub>15,20,12,5,28</sub> | 16.5 · –<br><sub>o 44% · u 56%</sub> | 4.3<br><sub>9,6,3,3,9</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.7<br><sub>6,2,7,2,7</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>1,2,2,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.9 | 1.6 | 24.4 |
| Payton Pritchard (BOS) | 93% | 32.2<br><sub>30,27,34,35,31</sub> | 16.2<br><sub>11,19,28,27,10</sub> | 17.5 · –<br><sub>o 43% · u 57%</sub> | 3.5<br><sub>4,2,3,5,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 4.3<br><sub>2,6,5,3,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>1,3,7,5,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.2 | 1.5 | 24.0 |
| Baylor Scheierman (BOS) | 91% | 26.5<br><sub>28,16,16,26,31</sub> | 8.4<br><sub>6,13,7,5,4</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>4,4,4,8,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>1,1,4,0,3</sub> |  | 1.3<br><sub>2,3,1,1,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.2 | 1.0 | 16.0 |
| Neemias Queta (BOS) | 99% | 24.6<br><sub>27,28,23,20,19</sub> | 11.7<br><sub>17,15,16,11,4</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 8.1<br><sub>16,9,7,5,5</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>2,3,1,0,1</sub> |  | 0.5<br><sub>3,1,0,1,0</sub> |  | 0.7 | 1.3 | 1.5 | 21.8 |
| Sam Hauser (BOS) | 99% | 24.1<br><sub>16,15,17,18,24</sub> | 8.0<br><sub>0,3,6,6,0</sub> |  | 3.2<br><sub>2,1,2,3,1</sub> |  | 1.3<br><sub>2,0,1,0,3</sub> |  | 1.5<br><sub>0,1,2,2,0</sub> |  | 0.6 | 0.2 | 0.4 | 12.6 |
| Jordan Walsh (BOS) | 98% | 16.4<br><sub>15,19,18,7,17</sub> | 5.3<br><sub>7,10,8,2,12</sub> |  | 3.4<br><sub>6,7,3,4,3</sub> |  | 0.6<br><sub>2,1,1,0,0</sub> |  | 0.6<br><sub>1,2,2,0,2</sub> |  | 0.6 | 0.3 | 0.4 | 9.3 |
| Luka Garza (BOS) | 84% | 15.7<br><sub>-,7,5,5,14</sub> | 7.7<br><sub>-,10,3,3,11</sub> |  | 3.4<br><sub>-,5,1,0,4</sub> |  | 1.2<br><sub>-,1,1,0,2</sub> |  | 0.9<br><sub>-,1,1,1,2</sub> |  | 0.4 | 0.5 | 0.6 | 12.3 |
| Hugo Gonzalez (BOS) | 96% | 14.0<br><sub>4,12,5,9,12</sub> | 3.9<br><sub>0,3,2,5,7</sub> |  | 2.8<br><sub>0,0,1,2,3</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>0,1,0,1,1</sub> |  | 0.5 | 0.4 | 0.6 | 7.4 |
| Mike Conley (BOS) | 38% | 13.1<br><sub>-,7,-,-,-</sub> | 4.1<br><sub>-,0,-,-,-</sub> |  | 1.5<br><sub>-,1,-,-,-</sub> |  | 2.1<br><sub>-,2,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.7 | 0.2 | 0.5 | 7.7 |
| Chris Cenac Jr. (BOS) | 52% | 13.0<br><sub>-,5,-,4,15</sub> | 4.2<br><sub>-,2,-,0,7</sub> |  | 3.6<br><sub>-,2,-,1,4</sub> |  | 0.8<br><sub>-,0,-,0,2</sub> |  | 0.3<br><sub>-,0,-,0,1</sub> |  | 0.6 | 0.3 | 0.6 | 8.6 |
| Ron Harper Jr. (BOS) | 64% | 11.1<br><sub>-,7,-,1,5</sub> | 3.4<br><sub>-,0,-,0,5</sub> |  | 1.4<br><sub>-,1,-,1,0</sub> |  | 0.6<br><sub>-,1,-,0,0</sub> |  | 0.4<br><sub>-,0,-,0,1</sub> |  | 0.5 | 0.2 | 0.3 | 5.3 |
| Devin Carter (BOS) | 44% | 8.3<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.6 | 5.6 |
| Dillon Mitchell (BOS) | 43% | 8.1<br><sub>-,7,-,-,-</sub> | 6.0<br><sub>-,0,-,-,-</sub> |  | 1.8<br><sub>-,3,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 8.2 |
| Amari Williams (BOS) | 30% | 6.3<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.4 | 0.5 | 3.7 |
| Deni Avdija (POR) | 98% | 36.9<br><sub>32,44,34,35,36</sub> | 22.9<br><sub>12,27,9,13,34</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 7.7<br><sub>6,12,6,9,9</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 6.8<br><sub>6,9,4,5,7</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>0,1,0,0,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.5 | 4.4 | 37.4 |
| Toumani Camara (POR) | 99% | 36.8<br><sub>31,41,35,37,37</sub> | 15.3<br><sub>13,25,16,24,8</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.5<br><sub>5,7,7,11,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>1,2,2,3,4</sub> |  | 2.8<br><sub>3,6,2,6,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.4 | 1.7 | 22.9 |
| Jrue Holiday (POR) | 88% | 33.3<br><sub>28,36,29,29,30</sub> | 15.9<br><sub>14,15,13,15,23</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>3,2,4,2,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 5.4<br><sub>6,5,4,4,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>3,2,2,3,5</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.1 | 0.2 | 2.6 | 25.6 |
| Damian Lillard (POR) | 48% | 30.8<br><sub>-,-,-,-,26</sub> | 18.6<br><sub>-,-,-,-,24</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>-,-,-,-,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 4.4<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.2 | 2.3 | 26.3 |
| Donovan Clingan (POR) | 99% | 29.1<br><sub>21,31,24,18,29</sub> | 11.8<br><sub>13,9,22,10,13</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 10.6<br><sub>8,6,14,10,16</sub> | 10.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>0,1,1,0,1</sub> |  | 0.8<br><sub>0,1,0,1,0</sub> |  | 0.6 | 1.6 | 1.4 | 24.3 |
| Scoot Henderson (POR) | 99% | 26.9<br><sub>32,37,25,18,14</sub> | 12.5<br><sub>11,7,9,14,0</sub> |  | 2.7<br><sub>3,4,3,1,1</sub> |  | 2.7<br><sub>0,4,0,1,1</sub> |  | 1.7<br><sub>3,1,2,2,0</sub> |  | 0.7 | 0.2 | 1.8 | 17.9 |
| Sidy Cissoko (POR) | 99% | 22.6<br><sub>24,27,12,22,11</sub> | 6.7<br><sub>1,11,0,2,5</sub> |  | 2.8<br><sub>1,1,2,2,2</sub> |  | 1.6<br><sub>2,2,1,2,2</sub> |  | 0.9<br><sub>0,3,0,0,1</sub> |  | 0.7 | 0.4 | 0.8 | 11.1 |
| Robert Williams III (POR) | 80% | 17.8<br><sub>9,19,17,-,17</sub> | 5.6<br><sub>4,3,6,-,12</sub> |  | 6.3<br><sub>3,8,10,-,4</sub> |  | 0.9<br><sub>0,0,1,-,2</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.5 | 1.0 | 0.7 | 12.9 |
| Gary Trent Jr. (POR) | 72% | 16.1<br><sub>-,-,11,16,10</sub> | 6.7<br><sub>-,-,0,3,2</sub> |  | 1.1<br><sub>-,-,2,1,1</sub> |  | 0.7<br><sub>-,-,0,1,0</sub> |  | 1.1<br><sub>-,-,0,1,0</sub> |  | 0.5 | 0.1 | 0.7 | 8.6 |
| Jayson Kent (POR) | 51% | 13.3<br><sub>21,16,14,8,-</sub> | 4.7<br><sub>4,0,3,0,-</sub> |  | 1.9<br><sub>3,2,1,3,-</sub> |  | 0.4<br><sub>0,1,0,0,-</sub> |  | 0.7<br><sub>0,0,1,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 7.0 |
| Micah Potter (POR) | 58% | 11.0<br><sub>6,15,-,10,-</sub> | 4.0<br><sub>4,7,-,2,-</sub> |  | 3.0<br><sub>2,3,-,4,-</sub> |  | 0.6<br><sub>0,0,-,1,-</sub> |  | 0.5<br><sub>0,2,-,0,-</sub> |  | 0.2 | 0.2 | 0.5 | 7.6 |
| Branden Carlson (POR) | 21% | 9.2<br><sub>11,-,-,-,-</sub> | 2.8<br><sub>4,-,-,-,-</sub> |  | 2.1<br><sub>2,-,-,-,-</sub> |  | 0.4<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 5.3 |
| Yang Hansen (POR) | 52% | 8.3<br><sub>6,-,3,7,-</sub> | 2.6<br><sub>4,-,0,2,-</sub> |  | 1.9<br><sub>2,-,0,1,-</sub> |  | 0.7<br><sub>2,-,1,0,-</sub> |  | 0.1<br><sub>0,-,0,0,-</sub> |  | 0.1 | 0.2 | 0.6 | 5.1 |
| John Tonje (POR) | 28% | 7.4<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.7 |

</details>

<details><summary>if Mitchell Robinson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Derrick White (BOS) | 98% | 32.9<br><sub>38,23,33,28,37</sub> | 18.2<br><sub>15,20,12,5,28</sub> | 16.5 · –<br><sub>o 44% · u 56%</sub> | 4.3<br><sub>9,6,3,3,9</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 6.0<br><sub>6,2,7,2,7</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>1,2,2,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.9 | 2.0 | 28.5 |
| Payton Pritchard (BOS) | 93% | 32.0<br><sub>30,27,34,35,31</sub> | 18.9<br><sub>11,19,28,27,10</sub> | 17.5 · –<br><sub>o 43% · u 57%</sub> | 3.6<br><sub>4,2,3,5,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 5.3<br><sub>2,6,5,3,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>1,3,7,5,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.2 | 1.9 | 27.8 |
| Baylor Scheierman (BOS) | 91% | 27.1<br><sub>28,16,16,26,31</sub> | 10.2<br><sub>6,13,7,5,4</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>4,4,4,8,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>1,1,4,0,3</sub> |  | 1.5<br><sub>2,3,1,1,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.2 | 1.4 | 18.5 |
| Sam Hauser (BOS) | 99% | 26.5<br><sub>16,15,17,18,24</sub> | 10.3<br><sub>0,3,6,6,0</sub> |  | 3.4<br><sub>2,1,2,3,1</sub> |  | 1.8<br><sub>2,0,1,0,3</sub> |  | 1.9<br><sub>0,1,2,2,0</sub> |  | 0.7 | 0.2 | 0.6 | 15.5 |
| Neemias Queta (BOS) | 99% | 24.4<br><sub>27,28,23,20,19</sub> | 13.3<br><sub>17,15,16,11,4</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 8.1<br><sub>16,9,7,5,5</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,3,1,0,1</sub> |  | 0.5<br><sub>3,1,0,1,0</sub> |  | 0.7 | 1.1 | 1.8 | 23.9 |
| Mitchell Robinson (BOS) | 100% | 21.4<br><sub>24,14,20,19,-</sub> | 7.1<br><sub>4,0,10,2,-</sub> |  | 8.0<br><sub>11,6,6,7,-</sub> |  | 1.0<br><sub>0,1,0,1,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 1.0 | 1.1 | 1.1 | 16.2 |
| Jordan Walsh (BOS) | 98% | 17.7<br><sub>15,19,18,7,17</sub> | 7.0<br><sub>7,10,8,2,12</sub> |  | 3.6<br><sub>6,7,3,4,3</sub> |  | 0.8<br><sub>2,1,1,0,0</sub> |  | 0.8<br><sub>1,2,2,0,2</sub> |  | 0.7 | 0.3 | 0.6 | 11.4 |
| Hugo Gonzalez (BOS) | 96% | 15.7<br><sub>4,12,5,9,12</sub> | 5.4<br><sub>0,3,2,5,7</sub> |  | 3.1<br><sub>0,0,1,2,3</sub> |  | 0.8<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>0,1,0,1,1</sub> |  | 0.6 | 0.4 | 0.7 | 9.2 |
| Chris Cenac Jr. (BOS) | 52% | 15.4<br><sub>-,5,-,4,15</sub> | 5.8<br><sub>-,2,-,0,7</sub> |  | 4.1<br><sub>-,2,-,1,4</sub> |  | 1.0<br><sub>-,0,-,0,2</sub> |  | 0.5<br><sub>-,0,-,0,1</sub> |  | 0.7 | 0.3 | 0.8 | 10.9 |
| Luka Garza (BOS) | 84% | 15.2<br><sub>-,7,5,5,14</sub> | 8.6<br><sub>-,10,3,3,11</sub> |  | 3.1<br><sub>-,5,1,0,4</sub> |  | 1.5<br><sub>-,1,1,0,2</sub> |  | 0.9<br><sub>-,1,1,1,2</sub> |  | 0.4 | 0.4 | 0.7 | 13.2 |
| Mike Conley (BOS) | 38% | 14.0<br><sub>-,7,-,-,-</sub> | 5.3<br><sub>-,0,-,-,-</sub> |  | 1.6<br><sub>-,1,-,-,-</sub> |  | 2.6<br><sub>-,2,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.7 | 0.2 | 0.7 | 9.5 |
| Ron Harper Jr. (BOS) | 64% | 12.3<br><sub>-,7,-,1,5</sub> | 4.6<br><sub>-,0,-,0,5</sub> |  | 1.5<br><sub>-,1,-,1,0</sub> |  | 0.7<br><sub>-,1,-,0,0</sub> |  | 0.6<br><sub>-,0,-,0,1</sub> |  | 0.5 | 0.2 | 0.3 | 6.8 |
| Dillon Mitchell (BOS) | 43% | 9.2<br><sub>-,7,-,-,-</sub> | 6.8<br><sub>-,0,-,-,-</sub> |  | 2.0<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 9.4 |
| Devin Carter (BOS) | 44% | 8.1<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.6 | 6.3 |
| Amari Williams (BOS) | 30% | 7.2<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 4.3 |
| Deni Avdija (POR) | 98% | 36.9<br><sub>32,44,34,35,36</sub> | 22.8<br><sub>12,27,9,13,34</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 7.7<br><sub>6,12,6,9,9</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 6.8<br><sub>6,9,4,5,7</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>0,1,0,0,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.5 | 4.4 | 37.3 |
| Toumani Camara (POR) | 99% | 36.7<br><sub>31,41,35,37,37</sub> | 15.4<br><sub>13,25,16,24,8</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>5,7,7,11,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>1,2,2,3,4</sub> |  | 2.8<br><sub>3,6,2,6,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.4 | 1.7 | 22.9 |
| Jrue Holiday (POR) | 88% | 33.3<br><sub>28,36,29,29,30</sub> | 15.9<br><sub>14,15,13,15,23</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>3,2,4,2,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 5.4<br><sub>6,5,4,4,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>3,2,2,3,5</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.1 | 0.2 | 2.6 | 25.6 |
| Damian Lillard (POR) | 48% | 30.6<br><sub>-,-,-,-,26</sub> | 18.6<br><sub>-,-,-,-,24</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>-,-,-,-,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 4.3<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.2 | 2.2 | 26.2 |
| Donovan Clingan (POR) | 99% | 29.1<br><sub>21,31,24,18,29</sub> | 11.8<br><sub>13,9,22,10,13</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 10.6<br><sub>8,6,14,10,16</sub> | 10.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>0,1,1,0,1</sub> |  | 0.8<br><sub>0,1,0,1,0</sub> |  | 0.6 | 1.6 | 1.4 | 24.4 |
| Scoot Henderson (POR) | 99% | 26.8<br><sub>32,37,25,18,14</sub> | 12.5<br><sub>11,7,9,14,0</sub> |  | 2.7<br><sub>3,4,3,1,1</sub> |  | 2.7<br><sub>0,4,0,1,1</sub> |  | 1.7<br><sub>3,1,2,2,0</sub> |  | 0.7 | 0.2 | 1.8 | 17.9 |
| Sidy Cissoko (POR) | 99% | 22.6<br><sub>24,27,12,22,11</sub> | 6.7<br><sub>1,11,0,2,5</sub> |  | 2.8<br><sub>1,1,2,2,2</sub> |  | 1.6<br><sub>2,2,1,2,2</sub> |  | 0.9<br><sub>0,3,0,0,1</sub> |  | 0.7 | 0.4 | 0.8 | 11.1 |
| Robert Williams III (POR) | 80% | 17.9<br><sub>9,19,17,-,17</sub> | 5.7<br><sub>4,3,6,-,12</sub> |  | 6.4<br><sub>3,8,10,-,4</sub> |  | 1.0<br><sub>0,0,1,-,2</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.5 | 1.0 | 0.7 | 13.1 |
| Gary Trent Jr. (POR) | 72% | 16.3<br><sub>-,-,11,16,10</sub> | 6.8<br><sub>-,-,0,3,2</sub> |  | 1.1<br><sub>-,-,2,1,1</sub> |  | 0.7<br><sub>-,-,0,1,0</sub> |  | 1.1<br><sub>-,-,0,1,0</sub> |  | 0.5 | 0.1 | 0.7 | 8.6 |
| Jayson Kent (POR) | 51% | 13.3<br><sub>21,16,14,8,-</sub> | 4.7<br><sub>4,0,3,0,-</sub> |  | 1.9<br><sub>3,2,1,3,-</sub> |  | 0.4<br><sub>0,1,0,0,-</sub> |  | 0.7<br><sub>0,0,1,0,-</sub> |  | 0.4 | 0.1 | 0.5 | 7.0 |
| Micah Potter (POR) | 58% | 11.2<br><sub>6,15,-,10,-</sub> | 4.0<br><sub>4,7,-,2,-</sub> |  | 3.0<br><sub>2,3,-,4,-</sub> |  | 0.6<br><sub>0,0,-,1,-</sub> |  | 0.5<br><sub>0,2,-,0,-</sub> |  | 0.2 | 0.2 | 0.5 | 7.6 |
| Branden Carlson (POR) | 21% | 9.2<br><sub>11,-,-,-,-</sub> | 2.8<br><sub>4,-,-,-,-</sub> |  | 2.1<br><sub>2,-,-,-,-</sub> |  | 0.4<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 5.3 |
| Yang Hansen (POR) | 52% | 8.4<br><sub>6,-,3,7,-</sub> | 2.6<br><sub>4,-,0,2,-</sub> |  | 1.9<br><sub>2,-,0,1,-</sub> |  | 0.7<br><sub>2,-,1,0,-</sub> |  | 0.2<br><sub>0,-,0,0,-</sub> |  | 0.2 | 0.2 | 0.5 | 5.2 |
| John Tonje (POR) | 28% | 7.1<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.4 |

</details>

<details><summary>if Ja Morant plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Derrick White (BOS) | 98% | 33.3<br><sub>38,23,33,28,37</sub> | 18.4<br><sub>15,20,12,5,28</sub> | 16.5 · –<br><sub>o 44% · u 56%</sub> | 4.5<br><sub>9,6,3,3,9</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 5.6<br><sub>6,2,7,2,7</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>1,2,2,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.9 | 2.1 | 28.6 |
| Payton Pritchard (BOS) | 93% | 32.4<br><sub>30,27,34,35,31</sub> | 19.4<br><sub>11,19,28,27,10</sub> | 17.5 · –<br><sub>o 43% · u 57%</sub> | 3.8<br><sub>4,2,3,5,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 5.2<br><sub>2,6,5,3,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>1,3,7,5,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.2 | 2.0 | 28.3 |
| Baylor Scheierman (BOS) | 91% | 29.2<br><sub>28,16,16,26,31</sub> | 10.9<br><sub>6,13,7,5,4</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 6.4<br><sub>4,4,4,8,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>1,1,4,0,3</sub> |  | 1.7<br><sub>2,3,1,1,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.2 | 1.5 | 19.8 |
| Sam Hauser (BOS) | 99% | 28.6<br><sub>16,15,17,18,24</sub> | 11.0<br><sub>0,3,6,6,0</sub> |  | 3.9<br><sub>2,1,2,3,1</sub> |  | 1.9<br><sub>2,0,1,0,3</sub> |  | 2.1<br><sub>0,1,2,2,0</sub> |  | 0.8 | 0.2 | 0.6 | 16.8 |
| Neemias Queta (BOS) | 99% | 25.7<br><sub>27,28,23,20,19</sub> | 14.2<br><sub>17,15,16,11,4</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 8.7<br><sub>16,9,7,5,5</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,3,1,0,1</sub> |  | 0.5<br><sub>3,1,0,1,0</sub> |  | 0.8 | 1.2 | 1.8 | 25.4 |
| Jordan Walsh (BOS) | 98% | 20.2<br><sub>15,19,18,7,17</sub> | 7.5<br><sub>7,10,8,2,12</sub> |  | 4.2<br><sub>6,7,3,4,3</sub> |  | 0.8<br><sub>2,1,1,0,0</sub> |  | 1.0<br><sub>1,2,2,0,2</sub> |  | 0.8 | 0.4 | 0.6 | 12.6 |
| Luka Garza (BOS) | 84% | 18.9<br><sub>-,7,5,5,14</sub> | 9.9<br><sub>-,10,3,3,11</sub> |  | 4.1<br><sub>-,5,1,0,4</sub> |  | 1.7<br><sub>-,1,1,0,2</sub> |  | 1.1<br><sub>-,1,1,1,2</sub> |  | 0.5 | 0.5 | 0.8 | 15.7 |
| Hugo Gonzalez (BOS) | 96% | 18.7<br><sub>4,12,5,9,12</sub> | 6.2<br><sub>0,3,2,5,7</sub> |  | 3.8<br><sub>0,0,1,2,3</sub> |  | 0.8<br><sub>0,0,0,0,0</sub> |  | 0.7<br><sub>0,1,0,1,1</sub> |  | 0.7 | 0.4 | 0.8 | 10.8 |
| Chris Cenac Jr. (BOS) | 52% | 18.4<br><sub>-,5,-,4,15</sub> | 6.7<br><sub>-,2,-,0,7</sub> |  | 4.9<br><sub>-,2,-,1,4</sub> |  | 1.1<br><sub>-,0,-,0,2</sub> |  | 0.6<br><sub>-,0,-,0,1</sub> |  | 0.8 | 0.4 | 1.0 | 12.8 |
| Mike Conley (BOS) | 38% | 16.1<br><sub>-,7,-,-,-</sub> | 5.9<br><sub>-,0,-,-,-</sub> |  | 1.9<br><sub>-,1,-,-,-</sub> |  | 2.8<br><sub>-,2,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.8 | 0.2 | 0.8 | 10.6 |
| Ron Harper Jr. (BOS) | 64% | 15.4<br><sub>-,7,-,1,5</sub> | 5.4<br><sub>-,0,-,0,5</sub> |  | 1.9<br><sub>-,1,-,1,0</sub> |  | 0.8<br><sub>-,1,-,0,0</sub> |  | 0.7<br><sub>-,0,-,0,1</sub> |  | 0.6 | 0.2 | 0.5 | 8.2 |
| Dillon Mitchell (BOS) | 43% | 12.2<br><sub>-,7,-,-,-</sub> | 9.0<br><sub>-,0,-,-,-</sub> |  | 2.8<br><sub>-,3,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.3 | 0.6 | 12.5 |
| Devin Carter (BOS) | 44% | 9.8<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.1 | 0.7 | 7.3 |
| Amari Williams (BOS) | 30% | 9.8<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.5 | 0.6 | 6.1 |
| Deni Avdija (POR) | 98% | 35.9<br><sub>32,44,34,35,36</sub> | 21.6<br><sub>12,27,9,13,34</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 7.7<br><sub>6,12,6,9,9</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>6,9,4,5,7</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>0,1,0,0,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.5 | 3.8 | 35.6 |
| Toumani Camara (POR) | 99% | 35.6<br><sub>31,41,35,37,37</sub> | 14.2<br><sub>13,25,16,24,8</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>5,7,7,11,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>1,2,2,3,4</sub> |  | 2.6<br><sub>3,6,2,6,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.4 | 1.5 | 21.4 |
| Ja Morant (POR) | 100% | 33.0<br><sub>17,-,36,39,31</sub> | 18.1<br><sub>11,-,35,12,11</sub> | 14.5 · – | 3.6<br><sub>1,-,8,3,1</sub> | 2.5 | 6.5<br><sub>5,-,9,6,7</sub> | 5.5 | 1.6<br><sub>1,-,3,0,1</sub> | 1.5 | 0.9 | 0.3 | 3.0 | 28.2 |
| Jrue Holiday (POR) | 88% | 30.6<br><sub>28,36,29,29,30</sub> | 13.5<br><sub>14,15,13,15,23</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>3,2,4,2,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 4.6<br><sub>6,5,4,4,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>3,2,2,3,5</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.2 | 2.1 | 22.0 |
| Damian Lillard (POR) | 48% | 29.1<br><sub>-,-,-,-,26</sub> | 17.4<br><sub>-,-,-,-,24</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>-,-,-,-,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 4.1<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.2 | 2.0 | 24.6 |
| Donovan Clingan (POR) | 99% | 27.0<br><sub>21,31,24,18,29</sub> | 10.6<br><sub>13,9,22,10,13</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 10.1<br><sub>8,6,14,10,16</sub> | 10.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>0,1,1,0,1</sub> |  | 0.7<br><sub>0,1,0,1,0</sub> |  | 0.5 | 1.5 | 1.1 | 22.4 |
| Scoot Henderson (POR) | 99% | 22.2<br><sub>32,37,25,18,14</sub> | 9.7<br><sub>11,7,9,14,0</sub> |  | 2.3<br><sub>3,4,3,1,1</sub> |  | 2.2<br><sub>0,4,0,1,1</sub> |  | 1.3<br><sub>3,1,2,2,0</sub> |  | 0.6 | 0.2 | 1.4 | 14.1 |
| Sidy Cissoko (POR) | 99% | 16.8<br><sub>24,27,12,22,11</sub> | 4.9<br><sub>1,11,0,2,5</sub> |  | 2.1<br><sub>1,1,2,2,2</sub> |  | 1.1<br><sub>2,2,1,2,2</sub> |  | 0.6<br><sub>0,3,0,0,1</sub> |  | 0.5 | 0.3 | 0.6 | 8.2 |
| Robert Williams III (POR) | 80% | 15.8<br><sub>9,19,17,-,17</sub> | 5.1<br><sub>4,3,6,-,12</sub> |  | 5.8<br><sub>3,8,10,-,4</sub> |  | 0.8<br><sub>0,0,1,-,2</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.5 | 0.9 | 0.6 | 11.7 |
| Gary Trent Jr. (POR) | 72% | 12.0<br><sub>-,-,11,16,10</sub> | 4.9<br><sub>-,-,0,3,2</sub> |  | 0.9<br><sub>-,-,2,1,1</sub> |  | 0.5<br><sub>-,-,0,1,0</sub> |  | 0.7<br><sub>-,-,0,1,0</sub> |  | 0.4 | 0.1 | 0.5 | 6.2 |
| Jayson Kent (POR) | 51% | 8.7<br><sub>21,16,14,8,-</sub> | 3.1<br><sub>4,0,3,0,-</sub> |  | 1.2<br><sub>3,2,1,3,-</sub> |  | 0.2<br><sub>0,1,0,0,-</sub> |  | 0.3<br><sub>0,0,1,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.5 |
| Micah Potter (POR) | 58% | 7.5<br><sub>6,15,-,10,-</sub> | 2.8<br><sub>4,7,-,2,-</sub> |  | 2.0<br><sub>2,3,-,4,-</sub> |  | 0.4<br><sub>0,0,-,1,-</sub> |  | 0.2<br><sub>0,2,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.2 |
| Branden Carlson (POR) | 21% | 6.7<br><sub>11,-,-,-,-</sub> | 2.2<br><sub>4,-,-,-,-</sub> |  | 1.6<br><sub>2,-,-,-,-</sub> |  | 0.3<br><sub>1,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 4.0 |
| John Tonje (POR) | 28% | 6.0<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.9 |
| Yang Hansen (POR) | 52% | 5.8<br><sub>6,-,3,7,-</sub> | 1.9<br><sub>4,-,0,2,-</sub> |  | 1.4<br><sub>2,-,0,1,-</sub> |  | 0.5<br><sub>2,-,1,0,-</sub> |  | 0.1<br><sub>0,-,0,0,-</sub> |  | 0.1 | 0.1 | 0.4 | 3.7 |

</details>

<details><summary>if Paul George plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Paul George (BOS) | 100% | 33.6<br><sub>43,25,35,33,35</sub> | 21.7<br><sub>21,6,20,25,33</sub> |  | 5.1<br><sub>3,3,8,5,8</sub> |  | 3.9<br><sub>1,2,6,3,4</sub> |  | 3.0<br><sub>3,2,4,4,4</sub> |  | 2.2 | 0.4 | 2.7 | 30.7 |
| Derrick White (BOS) | 98% | 33.0<br><sub>38,23,33,28,37</sub> | 16.5<br><sub>15,20,12,5,28</sub> | 16.5 · –<br><sub>o 44% · u 56%</sub> | 4.2<br><sub>9,6,3,3,9</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 5.2<br><sub>6,2,7,2,7</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>1,2,2,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.9 | 1.9 | 25.9 |
| Payton Pritchard (BOS) | 93% | 31.8<br><sub>30,27,34,35,31</sub> | 17.1<br><sub>11,19,28,27,10</sub> | 17.5 · –<br><sub>o 43% · u 57%</sub> | 3.5<br><sub>4,2,3,5,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 4.8<br><sub>2,6,5,3,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>1,3,7,5,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.2 | 1.7 | 25.4 |
| Baylor Scheierman (BOS) | 91% | 26.4<br><sub>28,16,16,26,31</sub> | 9.0<br><sub>6,13,7,5,4</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>4,4,4,8,5</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>1,1,4,0,3</sub> |  | 1.4<br><sub>2,3,1,1,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.2 | 1.2 | 16.9 |
| Neemias Queta (BOS) | 99% | 24.6<br><sub>27,28,23,20,19</sub> | 12.3<br><sub>17,15,16,11,4</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 8.2<br><sub>16,9,7,5,5</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>2,3,1,0,1</sub> |  | 0.5<br><sub>3,1,0,1,0</sub> |  | 0.8 | 1.2 | 1.6 | 22.7 |
| Sam Hauser (BOS) | 99% | 24.5<br><sub>16,15,17,18,24</sub> | 8.6<br><sub>0,3,6,6,0</sub> |  | 3.3<br><sub>2,1,2,3,1</sub> |  | 1.5<br><sub>2,0,1,0,3</sub> |  | 1.6<br><sub>0,1,2,2,0</sub> |  | 0.6 | 0.2 | 0.5 | 13.4 |
| Jordan Walsh (BOS) | 98% | 16.6<br><sub>15,19,18,7,17</sub> | 5.7<br><sub>7,10,8,2,12</sub> |  | 3.5<br><sub>6,7,3,4,3</sub> |  | 0.7<br><sub>2,1,1,0,0</sub> |  | 0.7<br><sub>1,2,2,0,2</sub> |  | 0.6 | 0.3 | 0.5 | 9.8 |
| Luka Garza (BOS) | 84% | 15.9<br><sub>-,7,5,5,14</sub> | 8.4<br><sub>-,10,3,3,11</sub> |  | 3.4<br><sub>-,5,1,0,4</sub> |  | 1.4<br><sub>-,1,1,0,2</sub> |  | 0.9<br><sub>-,1,1,1,2</sub> |  | 0.4 | 0.5 | 0.7 | 13.2 |
| Hugo Gonzalez (BOS) | 96% | 14.2<br><sub>4,12,5,9,12</sub> | 4.3<br><sub>0,3,2,5,7</sub> |  | 2.9<br><sub>0,0,1,2,3</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>0,1,0,1,1</sub> |  | 0.6 | 0.4 | 0.6 | 7.8 |
| Chris Cenac Jr. (BOS) | 52% | 13.7<br><sub>-,5,-,4,15</sub> | 4.5<br><sub>-,2,-,0,7</sub> |  | 3.8<br><sub>-,2,-,1,4</sub> |  | 0.8<br><sub>-,0,-,0,2</sub> |  | 0.3<br><sub>-,0,-,0,1</sub> |  | 0.6 | 0.3 | 0.7 | 9.1 |
| Mike Conley (BOS) | 38% | 13.1<br><sub>-,7,-,-,-</sub> | 4.5<br><sub>-,0,-,-,-</sub> |  | 1.5<br><sub>-,1,-,-,-</sub> |  | 2.3<br><sub>-,2,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.7 | 0.2 | 0.6 | 8.3 |
| Ron Harper Jr. (BOS) | 64% | 11.4<br><sub>-,7,-,1,5</sub> | 3.6<br><sub>-,0,-,0,5</sub> |  | 1.4<br><sub>-,1,-,1,0</sub> |  | 0.6<br><sub>-,1,-,0,0</sub> |  | 0.4<br><sub>-,0,-,0,1</sub> |  | 0.5 | 0.2 | 0.3 | 5.6 |
| Devin Carter (BOS) | 44% | 7.9<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.6 | 5.5 |
| Dillon Mitchell (BOS) | 43% | 7.8<br><sub>-,7,-,-,-</sub> | 6.0<br><sub>-,0,-,-,-</sub> |  | 1.7<br><sub>-,3,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 8.1 |
| Amari Williams (BOS) | 30% | 6.6<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 3.9 |
| Deni Avdija (POR) | 98% | 36.9<br><sub>32,44,34,35,36</sub> | 22.9<br><sub>12,27,9,13,34</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 7.7<br><sub>6,12,6,9,9</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 6.9<br><sub>6,9,4,5,7</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>0,1,0,0,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.5 | 4.4 | 37.4 |
| Toumani Camara (POR) | 99% | 36.8<br><sub>31,41,35,37,37</sub> | 15.4<br><sub>13,25,16,24,8</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>5,7,7,11,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>1,2,2,3,4</sub> |  | 2.8<br><sub>3,6,2,6,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.4 | 1.7 | 22.9 |
| Jrue Holiday (POR) | 88% | 33.3<br><sub>28,36,29,29,30</sub> | 15.9<br><sub>14,15,13,15,23</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>3,2,4,2,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 5.4<br><sub>6,5,4,4,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>3,2,2,3,5</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.1 | 0.2 | 2.6 | 25.6 |
| Damian Lillard (POR) | 48% | 30.7<br><sub>-,-,-,-,26</sub> | 18.7<br><sub>-,-,-,-,24</sub> | 17.5 · –<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>-,-,-,-,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 4.4<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.2 | 2.3 | 26.3 |
| Donovan Clingan (POR) | 99% | 29.1<br><sub>21,31,24,18,29</sub> | 11.8<br><sub>13,9,22,10,13</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 10.6<br><sub>8,6,14,10,16</sub> | 10.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>0,1,1,0,1</sub> |  | 0.8<br><sub>0,1,0,1,0</sub> |  | 0.6 | 1.6 | 1.4 | 24.4 |
| Scoot Henderson (POR) | 99% | 26.8<br><sub>32,37,25,18,14</sub> | 12.5<br><sub>11,7,9,14,0</sub> |  | 2.7<br><sub>3,4,3,1,1</sub> |  | 2.7<br><sub>0,4,0,1,1</sub> |  | 1.7<br><sub>3,1,2,2,0</sub> |  | 0.7 | 0.2 | 1.8 | 17.9 |
| Sidy Cissoko (POR) | 99% | 22.5<br><sub>24,27,12,22,11</sub> | 6.7<br><sub>1,11,0,2,5</sub> |  | 2.8<br><sub>1,1,2,2,2</sub> |  | 1.6<br><sub>2,2,1,2,2</sub> |  | 0.9<br><sub>0,3,0,0,1</sub> |  | 0.7 | 0.4 | 0.8 | 11.1 |
| Robert Williams III (POR) | 80% | 18.0<br><sub>9,19,17,-,17</sub> | 5.7<br><sub>4,3,6,-,12</sub> |  | 6.4<br><sub>3,8,10,-,4</sub> |  | 1.0<br><sub>0,0,1,-,2</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.5 | 1.0 | 0.7 | 13.1 |
| Gary Trent Jr. (POR) | 72% | 16.3<br><sub>-,-,11,16,10</sub> | 6.8<br><sub>-,-,0,3,2</sub> |  | 1.1<br><sub>-,-,2,1,1</sub> |  | 0.7<br><sub>-,-,0,1,0</sub> |  | 1.1<br><sub>-,-,0,1,0</sub> |  | 0.6 | 0.1 | 0.7 | 8.6 |
| Jayson Kent (POR) | 51% | 13.3<br><sub>21,16,14,8,-</sub> | 4.7<br><sub>4,0,3,0,-</sub> |  | 1.9<br><sub>3,2,1,3,-</sub> |  | 0.4<br><sub>0,1,0,0,-</sub> |  | 0.6<br><sub>0,0,1,0,-</sub> |  | 0.4 | 0.1 | 0.5 | 6.9 |
| Micah Potter (POR) | 58% | 11.0<br><sub>6,15,-,10,-</sub> | 4.0<br><sub>4,7,-,2,-</sub> |  | 2.9<br><sub>2,3,-,4,-</sub> |  | 0.6<br><sub>0,0,-,1,-</sub> |  | 0.5<br><sub>0,2,-,0,-</sub> |  | 0.2 | 0.2 | 0.5 | 7.5 |
| Branden Carlson (POR) | 21% | 9.1<br><sub>11,-,-,-,-</sub> | 2.7<br><sub>4,-,-,-,-</sub> |  | 2.1<br><sub>2,-,-,-,-</sub> |  | 0.4<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 5.2 |
| Yang Hansen (POR) | 52% | 8.3<br><sub>6,-,3,7,-</sub> | 2.5<br><sub>4,-,0,2,-</sub> |  | 1.9<br><sub>2,-,0,1,-</sub> |  | 0.7<br><sub>2,-,1,0,-</sub> |  | 0.2<br><sub>0,-,0,0,-</sub> |  | 0.2 | 0.2 | 0.5 | 5.1 |
| John Tonje (POR) | 28% | 7.1<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.5 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2027-01-02/`._
