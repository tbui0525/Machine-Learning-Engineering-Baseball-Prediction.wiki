# Baseball Feature Engineering

In this wiki, I'll go over the process I did to create the current logistic regression model I have currently.

First, we have the baseball.sql dataset. I decided to make my features based on this Wikipedia page: _______________

From here, I decided to focus on a lot of starting pitcher statistics. I know that the starting pitcher is very key to the success of a team. If a pitcher has to swap out after a few innings, that team is probably performing poorly and wanted a fresh pitcher. Likewise, if a pitcher goes 8-9 innings, strikes many batters out, and maybe throws no-hitters, that team is probably going to win. Thus, nearly half of my features are based on starting pitcher statistics.
I decided to do a rolling average over the course of a year instead of 100 days to account for the ends of seasons, player injuries, etc. Thus, I have clipped the data in Python to match the bottom and top 10 percent. This way, we don't have batting average differences of 0.5 or similar extreme values in the other features. 