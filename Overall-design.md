This project is an attempt to reimagine Deadball, but with a lens towards streamlining the process, and improving the accuracy of MLB teams, or teams of any existing league. 

Deadball is a baseball simulation engine created by W.K.Akers, and it is a very elegant and versatile engine, excellent for running fictional leagues. But while researching various things, I found some interesting facts that could allow for more accurate MLB-like play.

TODO: Fix licence to include Akers' Made By requirements.

The general plan is to start with the first edition of the book, but make a few different design choices to better account for the facets of the engine.

1. Instead of BT and OBT being batter traits, linked to Avg and OBP, they will be merged into HT (hit target). It will be tied to wOBA, the hit chart, and traits that affect the hit chart.
2. The hit chart will be modified to handle walks, while the DEF charts will handle reaching on errors.
3. Pitchers will be balanced around the average pitcher being a +d4 pitch dice, making the typical range +d12/+d8/+d4/0/-d4.
4. Hitters will be given a buff to account for the fact that pitchers generally add to MSS, and that only pitchers get a boost due to platoon matchups. The average hitter will likely be around 38 HT, and this should be true regardless of era.
5. DEF checks will include both range plays and fielding errors. Will look at including more catcher plays (WP/PB) to ensure they're being tested outside of SB attempts.
6. For traits, we will focus on the basics, and see what needs to be added after. Batters will have power, speed, and defense. Pitchers will have strikeouts, control, and GB ability. Contact might be added if I need to tweak Avg or SO. Ideally, each trait will impact the hit chart, and some related auxiliary rolls.
7. Traits will tentatively be designed around 10% of PA being from positive trait players, and 10% of PA being from negative trait players, if appropriate. This should match the original design, but strangely, because bad players play less, it would generate more bad traits than good traits, if they are to cancel out. Will look at an unbalanced trait setup, where more good traits exist than bad traits. But this needs to be accounted for, as they will no longer cancel out.
8. Pitcher stamina may come in the form of "positions". Starters and relievers should have expected IP/G for their role, but swingmen will also exist who can play in either role. I'm also considering whether I want starters to play their expected stint entirely at full strength, or weaken throughout their start. If they do weaken, then their PD will be buffed to account for the fact that half their start will be at full power, and half about one dice down. Relievers will have no such bonus as they're always assumed to pitch at full strength, and swingmen will have a partial bonus, depending on how often they pitched deep. This will be baked into the ratings, so it shouldn't cause complexity in game.

This takes an intentional step to move away from Avg as the key rating for batters. Given how PD worked, Avg was always running low. The hope is that while I may lose Avg precision, it might be more accurate, due to focusing on wOBA, and shaping the hitting line using traits.

The hit charts will be designed to match a specific era, and the overall results on the chart will directly link to the league average hitting line. This means the average hitter and pitcher should have the same HT/PD regardless of era. This gives us cross-era play for free, as shifting the hit chart will reshape the expected lines to match the era. The plan is for the "average" era to have a chart wOBA of about .914, though this may vary with testing. 

These design notes should allow us to start implementing the 1.5e prototype with the following steps:
1. Craft a hit chart for our "base" era.
2. Rate a league's worth of players or teams, using spreadsheets.
3. Divvy up traits based on quotas, and look at their impact on resulting wOBA, to determine how they should affect charts.
4. Test both in automated fashion, and with playtesting. Automated should simulate seasonal play, and verify that stats are hitting targets.
5. Build up the updated handbook to explain the changes.

Once the basics are in play, more complex things can be added, to reproduce the full experience:
1. Generating players, based off distributions of existing leagues.
2. Aging players, based off historical precedent.
3. Ways to quickly simulate games, based off team and player ability.
4. Eventually, have ways to simulate large swaths of seasons, either to get to a 9-game pennant, or simulate in parts.
5. Eventually, have an optional contract/offseason mode, based off my 15 💵 model.