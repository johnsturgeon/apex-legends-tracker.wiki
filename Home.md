# What's this project about?
## A bit of background
I have been playing Apex Legends for a short time, and am interested in gather stats for analysis and comparison with friends.  I found the fantastic site [Apex Legends API](http://apexlegendsapi.com) and wrote a [python library](https://github.com/johnsturgeon/apex-legends-api) for it.  I want this repository to be a web site that can be easily deployed with a light database for keeping some state.

See the [FAQ](FAQ) for more info.

## Brainstorm / dump of objectives for the website
* Provide a player a site where they can view their stats (there's a million of those.. right)
* Allow the user to add themselves as a 'tracked' player
* Present the trackers that can be tracked
* Analyze the player's trackers for missing data
* Walk the player the ability to 'fix' their tracker issues
* Allow the users to compare their stats with other players

## Player data / profile page
* Provide charts and graphs analyzing the player's data

## Long term ideas
* Allow players to choose a 'team'

## Data that can be tracked (totals, and over time)
### Generic (all legends)
* Level
* Rank
* Kills (kills over time, kill / game ratio)
* Damage 
* Wins
* Games Played

### Game data
* length of games
* XP progression
* Rank Score progression
* Tracker data (three possible from any of the above, or legend specific)

## Other fun things possible with data
* Rank legend effectiveness with all metrics
* all data / match or per day, or per week, per month, per session
