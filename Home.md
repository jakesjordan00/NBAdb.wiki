Welcome to the NBAdb wiki! Below you'll find a quick walkthrough of my C#/ASP.net web app, the NBA endpoints I use, and the SQL that, as Chuck would say, drives the Bus!

If you'd prefer a video walkthrough, please see the short video below. If not, a Text and Image walkthrough will follow. Thank you for your time!
# UI Video Demo

# UI Walkthrough
## [Header/Master Page](https://github.com/jakesjordan00/NBAdb/blob/master/Site.Master.cs)
![Header & Scoreboard](https://raw.githubusercontent.com/jakesjordan00/NBAdb/refs/heads/master/Documentation/header2.PNG)

## [Bus Driver](https://github.com/jakesjordan00/NBAdb/blob/master/BusDriver.aspx.cs)
This page is how I go about obtaining the vast majority of the data for this project. Here, we see two sections; Current Database Status and Load Settings.
### Current Database Status
Shows a grid of all User-made tables, with their respective row count and the total amount of tables. Beneath that, a list of all Views is displayed, as well as the total amount.
![Database Status](https://raw.githubusercontent.com/jakesjordan00/NBAdb/refs/heads/master/Documentation/Database%20Status.PNG)
### Load Settings
Provides a checkbox list for the 2020/21-2024/25 seasons for 'first time load', as well as an option to delete the current season's data. After selecting a season or multiple seasons, clicking the Load button will pass us to the [FirstTimeLoad.cs](https://github.com/jakesjordan00/NBAdb/blob/master/FirstTimeLoad.cs) file, which populates our SQL database. In order to retrieve that data, my code utilizes multiple API endpoints published by the NBA. [scheduleLeagueV2_1](https://cdn.nba.com/static/json/staticData/scheduleLeagueV2_1.json) is used to retrieve the current season's game schedule. [BoxScore](https://cdn.nba.com/static/json/liveData/boxscore/boxscore_0022400001.json) is used to populate Team and Player Box Scores, as well as the Game, Player, Team, Official, Arena, and PlayerTeam tables. [PlayByPlay](https://cdn.nba.com/static/json/liveData/playbyplay/playbyplay_0022400196.json) is used to populate all tables relating to PlayByPlay data. Upon completion, you will see a short summary of the 'Build Log', with the duration to complete the data population.

![Load Settings](https://raw.githubusercontent.com/jakesjordan00/NBAdb/refs/heads/master/Documentation/Load%20Settings.PNG) ![Status message](https://raw.githubusercontent.com/jakesjordan00/NBAdb/refs/heads/master/Documentation/Load%20Settings%202.PNG)