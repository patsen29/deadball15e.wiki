## Contracts and offseason play
An optional feature is to have abstracted contracts for players, which can be used for offseason signings, or overall trade value. 

The idea is that the average team will have 15 💵 of payroll, but teams can be above or below that, based on market, owner, recent history, or whatever. In 2024 values, the average payroll was $170M, so each 💵 represents roughly $11.3M. This conversion rate will fluctuate per year, but in game, we will only focus on 💵 values. It will handle inflation for us, as the league will hover around an average of 15 💵 per team.

In general, we want to assign players ⭐ ratings such that on the free agent market, one 💵 equals one ⭐. Players on long term contract will need to have some kind of projection to discount their future value as they age. Hopefully a table or spreadsheet can handle that, as it's similar to existing contract estimation tools. We also don't need to measure this unless a player hits free agency, or is to be evaluated for a trade.

The maths boil down that 1.25 WAR = 1 ⭐, which reasonably represents $/WAR over time. We want to allow for half stars for player talent, but  💵 icons cannot be split, and must be whole numbers. So the discrepancy can fuel uncertainty in signing. NPC teams will probably have a simpler process to just pick a rounded amount.

This also means a lot of players will cost 0 💵, which is fine. This represents most pre-arb players, and players who can't justify a significant contract.

We would need some quick estimate of service time, but if we just count seasons on the roster, that should be good enough. As long as a player stays, their arbitration and free agency years should be rather predictable, so we only need to adjust if players bounce somehow (non-tenders or whatnot). It also doesn't matter once they have their 6 years, as they have full free agent rights thereafter.

Players in arbitration will have a discount, and we might implement that as a roll to add uncertainty. NPC teams can likely just round to the nearest number as a simplification.

We can assume that most lineup players will have 600 PA, and bench players will have 200 PA each. Similarly, starting pitchers will have 195 IP, while relievers have 65 IP. Both of these are conveniently 3:1 ratios, and would impact their WAR calculation. Hopefully they doesn't matter much for position players, as very few bench players would get a contract for 💵. If they do, it should only be for one year.

## Roster churn
As an abstraction, we want to keep to 25-26 person rosters, and abstract away most of the lesser played callups. In current eras, we expect about 5 players to debut for their teams per year. This means 5 players will also be non-tendered or released as a result.

During the offseason, the free agent list will have a lot of solid players, but they should mostly be signed during the offseason to fill gaps. The remaining players will be waiver wire fodder that can be signed cheaply if needed.

I'll want to rate a league's worth of players for a long period of time, and see how qualified players fluctuate over time. Generally, it takes about 200 PA to qualify as a hitter, 15 GS or 75 IP to qualify as a starting pitcher, or about 30 G or IP to qualify as a reliever.

I see players falling into three categories:
1. Stars and solid players: Players who qualify for multiple seasons and have meaningful playing time over their career.
2. Players who qualify in a minor role for a single season or two, and have modest career playing time.
3. Players who never qualify, and have limited career playing time.

Category 1 should be simple, as they'll always be active, from their debut to their final season (short cups of coffee at the start or end are generally ignored for qualification purposes, but they may be extended as extra players if needed.)

Category 3 is also simple, as they never become relevant to our league.

Category 2 is where things are interesting, and I'll need to do more research on what their careers look like. They may be the waiver wire fodder, especially if they're traded or cut a lot.

## Ring of Honour
Players can accumulate ring score throughout their career, and get elected at or after the end of their careers.

The design is similar to the Hall of Stats, such that we use a mix of adjusted WAR and WAA to determine Hall score. However, the plan is to abstract that down. The cutoff for the Hall of Stats is designed to be 100 Hall score, and I intend to use 10 rings to represent that same cutoff. Ideally, we only work in halves of rings, so each season will have no ring, half a ring, a full ring, or as many as needed.

* wWAR = WAR + 1.8(adjWAA), such that adjWAA is never less than 0.
* Hall score = 0.94(wWAR)
* Ring score = 0.094(wWAR)
* Catcher/reliever bonus: 20%?

I'll see how rounding works, and provide ring scores for historical players.

From there, either we do the simple 10 rings = inducted thing, or we have each player "roll" for how the voters interpret their career.