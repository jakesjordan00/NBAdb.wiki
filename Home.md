Welcome to the NBAdb wiki! Below you'll find a quick walkthrough of my C#/ASP.net web app, the NBA endpoints I use, and the SQL that, as Chuck would say, drives the Bus!

If you'd prefer a video walkthrough, please see the short video below. If not, a Text and Image walkthrough will follow. Thank you for your time!
# UI Video Demo
<iframe width="560" height="315" src="https://www.youtube.com/embed/THm5T9SssSk?si=2JJlvoFOC7t6-OAy" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

# UI Walkthrough
## [Header/Master Page](https://github.com/jakesjordan00/NBAdb/blob/master/Site.Master.cs)
![Header & Scoreboard](https://raw.githubusercontent.com/jakesjordan00/NBAdb/refs/heads/master/Documentation/header.PNG)
Uses [todaysScoreboard_00](https://cdn.nba.com/static/json/liveData/scoreboard/todaysScoreboard_00.json) to retrieve today's games. To retrieve the next day's games, we query our SQL database for data that was originally retrieved from the [scheduleLeagueV2_1](https://cdn.nba.com/static/json/staticData/scheduleLeagueV2_1.json) endpoint. Each time a page is refreshed, it checks to see if we've landed on a new page or not. If we have, it will hit the end point and cache the values we see. In an effort to reduce loading time, if it is postback, we will instead just pull from those cached values. 

This code will also go to the [Broadcasts.cs](https://github.com/jakesjordan00/NBAdb/blob/master/Broadcasts.cs) file, which utilizes the [channels_00](https://cdn.nba.com/static/json/liveData/channels/v2/channels_00.json) endpoint, to determine whether the game should be streamed on League Pass, ESPN or TNT(HBO/MAX). Depending on which, the 'LP' ('ESPN', 'TNT' respectively) will link to the corresponding service. If it is League Pass, we are able to link directly to the game using its game_id. 

The code follows the same load time reduction principles as it travels to the [Sportsbooks.cs](https://github.com/jakesjordan00/NBAdb/blob/master/Sportsbooks.cs) file, which in turn, utilizes the [odds_todaysGames](https://cdn.nba.com/static/json/liveData/odds/odds_todaysGames.json) endpoint to pull the FanDuel moneyline odds. Since they come in decimal format, I coded a quick block that converts the odds to American format using a math equation.

## [Bus Driver](https://github.com/jakesjordan00/NBAdb/blob/master/BusDriver.aspx.cs)
This page is how I go about obtaining the vast majority of the data for this project. Here, we see two sections; Current Database Status and Load Settings.
### Current Database Status
Shows a grid of all User-made tables, with their respective row count and the total amount of tables. Beneath that, a list of all Views is displayed, as well as the total amount.
![Database Status](https://raw.githubusercontent.com/jakesjordan00/NBAdb/refs/heads/master/Documentation/Database%20Status.PNG)
### Load Settings
Provides a checkbox list for the 2020/21-2024/25 seasons for 'first time load', as well as an option to delete the current season's data. After selecting a season or multiple seasons, clicking the Load button will pass us to the [FirstTimeLoad.cs](https://github.com/jakesjordan00/NBAdb/blob/master/FirstTimeLoad.cs) file, which populates our SQL database. In order to retrieve that data, my code utilizes multiple API endpoints published by the NBA. [scheduleLeagueV2_1](https://cdn.nba.com/static/json/staticData/scheduleLeagueV2_1.json) is used to retrieve the current season's game schedule. [BoxScore](https://cdn.nba.com/static/json/liveData/boxscore/boxscore_0022400001.json) is used to populate Team and Player Box Scores, as well as the Game, Player, Team, Official, Arena, and PlayerTeam tables. [PlayByPlay](https://cdn.nba.com/static/json/liveData/playbyplay/playbyplay_0022400196.json) is used to populate all tables relating to PlayByPlay data. Upon completion, you will see a short summary of the 'Build Log', with the duration to complete the data population.

![Load Settings](https://raw.githubusercontent.com/jakesjordan00/NBAdb/refs/heads/master/Documentation/Load%20Settings.PNG) ![Status message](https://raw.githubusercontent.com/jakesjordan00/NBAdb/refs/heads/master/Documentation/Load%20Settings%202.PNG)


## [Playoffs](https://github.com/jakesjordan00/NBAdb/blob/master/Playoffs.aspx.cs)
This page is functionally the same as BusDriver, but formatted for Playoff data. It utilizes two PlayoffBracket endpoints, [Playoffs](https://stats.nba.com/stats/playoffbracket?LeagueID=00&SeasonYear=2024&State=2) and [Play-In](https://stats.nba.com/stats/playoffbracket?LeagueID=00&SeasonYear=2024&State=1). These two are linked to 2024, but are dynamic within the code.

![Playoffs](https://github.com/jakesjordan00/NBAdb/blob/master/Documentation/Playoffs.PNG)

## [Prop Toolbox](https://github.com/jakesjordan00/NBAdb/blob/master/PropToolbox.aspx)
Based off historical data, this page will show you the likelihood up to 8 players meeting the values you choose for up to ten different props. It also allows for selecting up to 3 DNP players. After selecting the desired players, props and values, and DNP players, the code will use the Box Score data to find the games in which all specified players were designated as Active AND logged over half their average Minutes/game. If there are DNPs selected, it will look for games in which the Active players meet the above conditions, and if the DNP players were labeled as Inactive OR logged LESS than half their average Minutes/game. It will then check each player's respective props to see if they met the conditions you specified in that pool of games. 

**Player Select and Implied Odds** ![Player Select and Implied Odds](https://raw.githubusercontent.com/jakesjordan00/NBAdb/refs/heads/master/Documentation/toolbox1v2.PNG)

If you wanted to instead set your props to look for Unders, simply check the corresponding checkbox next to each prop! After selecting more than one player or DNP player, click Smart Fill and the minimum prop values for each prop will be filled in for all games in which your selected players have played/DNP.

**Player Averages and NBA media Team Notes**
![Player Averages and NBA media Team Notes](https://github.com/jakesjordan00/NBAdb/blob/master/Documentation/Toolbox3.PNG)

**Team Stats and Starting Lineups** 

![Team Stats and Starting Lineups](https://raw.githubusercontent.com/jakesjordan00/NBAdb/refs/heads/master/Documentation/Toolbox2.PNG)
## [First Baskets](https://github.com/jakesjordan00/NBAdb/blob/master/FirstBaskets.aspx.cs)
This page will return the implied probability of a specified player recording the first made basket of a game, taking into account starting lineups, matchups and opponent starting lineups. In order to determine which baskets were actually the first recorded basket of a particular game, I created the SQL code found [here](https://github.com/jakesjordan00/NBAdb/tree/master/SQL/FirstBaskets), which parses the PlayByPlay data to find what we need.
![First Baskets](https://raw.githubusercontent.com/jakesjordan00/NBAdb/refs/heads/master/Documentation/First%20Baskets.PNG)
## [Admin](https://github.com/jakesjordan00/NBAdb/blob/master/Admin.aspx.cs)
This page executes a few routine administrator processes.
### [Game Notes](https://github.com/jakesjordan00/NBAdb/tree/master/Game%20Notes)
This process pulls the Name for all 30 teams, then navigates to nba.com/gamenotes/team.pdf, downloads the file and saves it to the repository. Here's a link to my favorite team, the [Pelicans](https://www.nba.com/gamenotes/pelicans.pdf). In the case of the 76ers and Trail Blazers, their links are changed to use sixers and blazers.
### [Injury Report](https://github.com/jakesjordan00/NBAdb/tree/master/Injury%20Report)
This process gets the current datetime to find the most recent Injury Report posted by the [NBA Official's website](https://official.nba.com/nba-injury-report-2024-25-season/), which it then saves it to the repository. A new Injury Report is posted every hour, bottom of. Here is the most recent Injury report as of [5:44pm 1/8/2025](https://ak-static.cms.nba.com/referee/injury/Injury-Report_2025-01-08_05PM.pdf)
### Game Schedule
Leveraging the [scheduleLeagueV2_1](https://cdn.nba.com/static/json/staticData/scheduleLeagueV2_1.json) endpoint, this process updates the database with the current season's schedule. If any changes were or weren't made, this process will account for it.
### Data Refresh
This process updates our entire database with any new data. To do so, it finds the largest date in our game table, stores it, then deletes everything from the game, teamBox and playerBox tables. After that, it queries the GameSchedule table for all games since our stored date and current datetime, hits the BoxScore and PlayByPlay endpoints for the most recent data, then inserts into the aforementioned tables.
### Starting Lineups
This process immediately throws itself to the [StartingLineups.cs](https://github.com/jakesjordan00/NBAdb/blob/master/StartingLineups.cs) file and grabs every distinct date from the GameSchedule Table that isn't a PreSeason game. It formats the date as YYYYMMDD, but as a string. 

It then executes the [StarterUpdateCheck](https://github.com/jakesjordan00/NBAdb/blob/master/SQL/Admin/StarterUpdateCheck.sql) procedure, which pulls the date, as well as each game_id. For each date in the table, it will hit the 00_daily_lineups endpoint and either insert new data for each game, or update an existing lineup depending on if the current game_id is found in the list we pulled from StarterUpdateCheck. 

Here is the link for today's starting lineups, [Jan 8, 2025](https://stats.nba.com/js/data/leaders/00_daily_lineups_20250108.json).

