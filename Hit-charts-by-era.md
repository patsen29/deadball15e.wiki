# Game eras

MLB history will be divided into specific eras, based off overall scoring, and general hitting and pitching trends of the time. The eras were originally based off the defunct Netshrine eras, but have been adjusted for the current trend in power and strikeouts.

I am keeping an eye on changes in current play, but "Manfred era" ball still has similar scoring to the rest of the strikeout era. If his rules actually do something, I may split off a new era, once I have enough evidence.

I will also focus on current Strikeout era play for research, but the logic should be extendable to any era. I am currently ignoring 19th century ball, and hope to research the Negro Leagues further.

1. Deadball era (1901-1920) - 3.95 R/G
2. Liveball era (1921-1941) - 4.95 R/G
3. Integration era (1942-1960) - 4.39 R/G
4. Expansion era (1961-1976) - 4.05 R/G
5. Free agency era (1977-1993) - 4.31 R/G
6. Longball era (1994?-2009) - 4.81 R/G
7. Strikeout era (2010-current) - 4.42 R/G

<img width="720" alt="Chart of league scoring by year, divided into eras" src="https://github.com/user-attachments/assets/d70a447b-67ae-46c1-be34-17ba51a9787d" />


## Hit charts
The plan is to create a hit chart for every era of the game. The charts will be balanced so that an average hitter facing an average pitcher should hit for league average for their era. 

Historically, modern baseball (1920-pres) tends to hover around 4.5 R/G, and while the current strikeout era is rather extreme, it still evens out to roughly match the hitting baseline. So I will focus on the current era, but all eras should be extensible from this baseline.

The plan is for the "base" hit chart to have an overall wOBA of about .912. This means that if an average hitter rolls on the hit chart 34% of the time, the hit chart has wOBA .912, and the out chart has wOBA 0, then the league average is .310, which is roughly the current and baseline era wOBA.

| Roll  | Result  |
|-------|---------|
| 1-9   | Single  |
| 10-14 | Walk    |
| 15    | Flyout (productive) |
| 16-18 | Double  |
| 19-20 | Homerun |

This is roughly a wOBA of .968, so DEF checks will need to lower this down to .912. Traits may also adjust this, but even if they're unbalanced, they should ideally cancel out, as both batter and pitcher traits will impact the chart. The flyout might get absorbed by the DEF charts as well.


Sources:
- https://web.archive.org/web/20060707171302/http://www.netshrine.com:80/era.html
