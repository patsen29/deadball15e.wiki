This page is to describe how I rate players for Deadball 2

## Hitters

- Main ratings are what you'd expect. BT/OBT and PD are done by the book, assuming they have 250 PA/50 IP.
- If they don't, then I start filling in the gaps using "career numbers" partial credit.
- I do this because an established player not playing is generally due to injury or age (debuting or retiring).
- If a player doesn't have 500 career PA or 200 career IP, I fill in the career numbers with generic stats, so the numbers stay sensible.
- BT = (H + addAB × careerAvg × seasonFactor) / (AB + addAB) × 100
- OBT = (H + BB + addPA × careerOBP × seasonFactor) / (AB + BB + addPA) × 100
- addAB = addPA = if (pa < 250) 250 - pa else 0
- seasonFactor = .79 + .00065 × pa

- careerAvg = (H + .23 × careerAdd) / (AB + careerAdd)
- careerOBP = (H + BB + .314 × careerAdd) / (AB + BB + careerAdd)

## Pitchers

- effERA = (ER + addInn × careerR/IP × seasonFactor) / (IP + addInn) × 9
- addInn = if (IP < 50) 50 - IP else 0
- seasonFactor = 1.46 - .0093 × IP
- careerER/IP = (ER + .15 × careerAddIPO) / (careerIPO + careerAddIPO) × 3
- IPO = IP × 3 (I usually use IPO instead of innings to avoid fraction issues)
- careerAddIPO = if (careerIPO < 600) 600 - careerIPO else 0

Also, as a hedge against not using book values unless necessary, this is a table using wOBA to xERA estimations to derive expected ERA by PD, centered around a league average:

| Dice | Exp'd | wOBA | xERA | Range?       |
|------|------:|------|------|--------------|
| +d20 |  10.5 | .175 | 2.08 | up to 2.50   |
| +d12 |   6.5 | .212 | 3.05 | 2.51 to 3.30 |
| +d8  |   4.5 | .231 | 3.60 | 3.31 to 3.90 |
| +d4  |   2.5 | .249 | 4.20 | 3.91 to 4.60 |
| none |     0 | .272 | 5.01 | 4.61 to 5.50 |
| -d4  |  -2.5 | .295 | 5.90 | 5.51 to 6.25 |
| -d8  |  -4.5 | .313 | 6.65 | 6.26 to 7.00 |
| -d12 |  -6.5 | .332 | 7.46 | 7.01 to 8.25 |
| -d20 | -10.5 | .369 | 9.20 | 8.26 and up  |

- wOBA = [(25 - expd) × .92 + 6 × .7] / 100, assuming 25 BT and 31 OBT, and chart wOBA around .920
- xERA = lgERA × (wOBA / lgwOBA)^2
- Assuming +d4 is league average. Implies -d20 is good for position players pitching.


## Traits

For traits, I was hoping to have general guidelines per era, but the year-to-year varies too much, such as getting way too many W- in 2000. So I pick a stat, compare to league average, and then picked adjusted guidelines to get the 10-80-10 split by playing time, roughly. This is based on 2010-2024 data.
- iso# = (2B + 2×3B + 3×HR) / AB / lgIso
- con# = (SO / 2B) / lgCon
- spd# = SB / PA / lgSpd
- bb# = (BB/9) / lgBB/9
- so# = (SO/9) / lgSO/9
- when iso# > 2.1 then P++, iso# > 1.54 then P+, iso# < .63 then P-
- when con# > 1.53 then C+, con# < .52 then C-
- when spd# > 2.62 then S+, spd# < .06 then S-
- when bb# < .6 then CN+, bb# > 1.3 then W-
- when so# > 1.3 then K+

I am also doing similar career adjustments for low PA/IP players, mostly to make sure short season players tend to their career average, instead of just getting "gap years". I'm not doing the season adjustment.

## Pitcher hitting

Pitcher hitting is also a cute one. If they have 50 PA, I use their stats verbatim. Otherwise, I fill to 50 PA with career stats. If they don't have 100 career PA, then I fill career hitting with a formula based on year and IP/G, as to give starters more credit.
- BT = (H + addH% × addAB) / (AB + addAB) × 100
- OBT = (H + BB + (addH% + addBB%) × addPA) / (AB + BB + addPA) × 100
- addAB = addPA = 50 - PA, min 0
- addH% = (careerH + careerAdd × regressAvg) / (careerAB + careerBB + careerAdd)
- addBB% = (careerBB + .035 × careerAdd) / (careerAB + careerBB + careerAdd)
- careerAdd = 100 - careerPA, min 0
- regressAvg = .087 + .0085 × IP/G - .001245 × (year - 2010)

Is regressAvg wrong? I also have val regAmount = .115 + .005×ipG - .0006×(year - 1985)

## Positions

I generally want to keep positions to one thing, though I will consider "secondary positions" as something akin to a trait, so limited to 10% of players. Maybe that's too few.

- Assign games into pools of C, 1B, IF (2B-3B-SS), OF (LF-CF-RF), and DH.
- If their most represented position pool has 70% of their games or more, assign them that pool. Otherwise, assign the top two pools (they're a utility player).
- Within a position pool, we need to decide whether to list a specific position (2B-3B-SS-LF-CF-RF) or a general position (IF-OF). We want about a 7:4 ratio (two catchers, 7 other starters and 4 bench players).
- For an infielder, if 75% of their infield games are at one position, list that position. Otherwise list IF, or maybe a combination like 2B/SS.
- For an outfielder, if 65% of their outfield games are at one position, list that position, otherwise list OF? I kind of want to limit OF to players who can play CF though, as LF/RF are easier and more interchangeable.
- DH is generally not a useful position, as it limits where you can play. I'd only assign a player as DH if they played over 90% of their games there.

I fear that only having 10% utility players is missing some 2B/LF types. I may have to experiment here.

## Defense

I'd love a way to integrate positional bonuses in here, but the 10-80-10 guideline doesn't give us a lot of room. Will likely give D+ to top 10% by RTot and D- to bottom 10%, once I do some studies.

## Live series

The playing time based fallbacks are fine for historical seasons, but work less well for rookie players.

Playing time per slot:
- Hitters: 607 585 624 575 521 474 439 456 444, 413 298 231 158
- Pitchers: 171 156 146 136 115, 64 69 64 60 56 61 78 103

Or maybe go over debuts by year, tied by slot, and fallback directly to that?

## Prospect grades
Based off Fangraphs FV reviews, this tries to map WAR in years until FA eligible to grades.

- Player is evaluated in the year they graduate from the prospect list. That is when they get 130 PA/50 IP/service time.
- So for 19 grade, we evaluate up to 2025 (so grad+6, unless FA)
- Catchers actual WAR is about 80% of expected WAR, so we should give them a bonus in grade to account for difficulty of position.
- Grades consistently have decent WAR scale, so we can grade players' careers retrospectively.
- Can go through lists trying to find decent cutoffs.
Source: https://blogs.fangraphs.com/hows-my-driving-2019-top-100-audit/

| Grade |  n |  WAR | Examples          |
|-------|---:|-----:|-------------------|
| 80    |  2 | 40.9 | Ohtani 40, 41     |
| 70    |  5 | 27.8 | Soto 36, Acuña 28, Tatis 27, Tucker 25, W.Smith 22 c |
| 65    |  3 | 25.2 | Chapman 27, Olson 25, Alvarez 24                     |
| 60    | 18 | 20.4 | Nimmo 22 to Albies 19, Buehler 15 |
| 55    | 17 | 15.6 |
| 50    | 25 | 11.8 |
| 45+   | 12 |  9.3 |
| 45    | 10 |  8.9 |
| 40+   | 26 |  3.5 |
| 40    | 19 |  2.8 |
| 35+   | 24 |  0.4 |
| 35    |  4 | -0.4 |
| Org   | 13 | -1.2 |
| Inj   |  7 |  0.4 |
| Bust  |  3 |  0.1 |

## Career outcomes
Grades for overall careers (Source: https://bsky.app/profile/jjcoop36.bsky.social/post/3mcx4kqlhws2n)
- 🟦 Superstar: 50+ WAR
- 🟩 Star: 20-50 WAR
- 🟩 Solid regular: 10-20 WAR
- 🟨 Contributor: 3-10 WAR
- 🟧 Cup of coffee: <3 WAR
- 🟥 Bust: <1 WAR or no MLB

Compare with BA rank buckets:
- Top 1-3, top 4-10, top 11-25, top 26-50, top 51-100, unranked

## TODO

- Add examples
