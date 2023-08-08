## Pre-import manipulation/transformation
While the .csv files need to be cleaned, any manipulation and transformation on the original datasets can be done after they are imported into MySQL. The files are importable the way they are right now.

## Import processes
* Create a new database schema (CREATE DATABASE baseball)
* Select the newly created database schema and use the “Table Data Import Wizard” to import all necessary .csv files (game_logs.csv, Batting.csv, Fielding.csv, Managers.csv, Parks.csv, People.csv, Pitching.csv, Teams.csv, TeamsFranchises.csv). 

## Post-import data cleaning
* Delete all columns from each table that I will not be using. 
* game_logs.csv and all of the other .csv files are from two different datasets. The first thing we want to do is ensure that the shared keys (park_id, team_id, and all of the player/manager ids) are unified so that there are no discrepancies across the datasets.
  * Almost all of the keys should be consistent across the tables in spite of being from different datasets. In order to find keys that are not consistent, we can do a full outer join using game_logs and each of the tables produced by the other .csv files. 
  * In order to change these inconsistent primary keys, we can use the fact that there are multiple superkeys besides the id primary key in each dataset. We can reverse engineer finding the id primary key by finding these other attributes that match across datasets. 
    * For example, let’s say there are two different player_ids for the same player. In that case, we can look for matching names, teams, seasons, and positions in the two datasets, and copy over one of the player_ids onto the other player_id so that they are now consistent. 
* RENAME columns so that they are more aligned with the naming conventions used in the ER diagram.

## Creation of tables
* CREATE a new team table that SELECTS a distinct teamID, name, and franchID FROM the table produced by Teams.csv
  * SET team_id as the primary key of this table and franchise_id as a foreign key that references franchise
* CREATE a league table that SELECTS distinct lgID FROM the table produced by Teams.csv
  * The explicit league names are not written anywhere in the dataset, but we can manually add a new column to this table and manually insert corresponding values to the lgID values. 
  * SET league_id (we renamed lgID to league_id) as the primary key.
* For the table created by Parks.csv, SET park_id (we renamed park.key to park_id) as the primary key.
* CREATE a team_season table that SELECTS team_id, season (renamed from year), park_id, league_id, division, rank, wins, losses, league_championship (renamed from LgWin), and world_series FROM the table created by Teams.csv. 
  * SET team_id and season as a composite primary key, and SET team_id, park_id, and league_id as foreign keys. 
* CREATE a player table that SELECTS FROM the table created by People.csv (use the columns from the ER diagram). 
  * SET player_id as the primary key
* CREATE a new stint table with a primary key stint_id that auto_increments. 
  * INSERT into the stint_table the following subquery: (SELECT distinct player_id, year_id, and stint values FROM the table created after JOINING the tables created by Batting.csv, Pitching.csv, and Fielding.csv). 
  * SET player_id and team_id as foreign keys.
* CREATE a new hitting_stats table FROM the table created by JOINING stint and the table created by Batting.csv.
  * DELETE the player_id, year, stint, and team_id columns in this new table
  * SET stint_id as both a primary key and a foreign key that references stint
* CREATE a new pitching_stats table similar to how the hitting_stats table was created, but instead we use the table created by Pitching.csv instead of Batting.csv. 
* CREATE a new fielding_stats table similar to how hitting_stats and pitching_stats were created, but instead we use the table created by Fielding.csv. Moreover, SET pos as a primary key. 
* We use the table created by Managers.csv for the manager_stats table. 
  * SET player_id and season (year) as primary keys
  * SET player_id and team_id as foreign keys
* CREATE a new umpire table that SELECTS unique umpire_ids and names FROM the table created by games_logs.csv. 
  * SET umpire_id as the primary key
* CREATE a new game table with an attribute game_id that serves as a primary key which is auto_incremented. 
  * INSERT into the game table the right attributes (see ER diagram) FROM the table created by game_log.csv. 
  * SET visitor_id, home_id as foreign keys which both reference team_id from the team table, and SET the four umpire_ids as foreign keys which each reference the umpire_id from umpire
* CREATE a new game_stats table in the following manner:
  * SELECT game JOINED on the columns denoting the home team and their game stats (see ER diagram to see what is considered as game stats) from the table created by game_log.csv.
  * UNION this with the same SELECT statement except we use the visiting team and their game stats.
  * Filter out/rename the appropriate columns (see ER diagram), which should give us the data we need for our game_stats table. 
  * SET game_id as the primary key and also a foreign key which references game_id from game. 
  * SET team_id as another primary key (which should be the remnant of visitor_id or home_id from the game table), and SET it as a foreign key which references team_id from team.
* CREATE a new game_lineup table that is created in a similar fashion as game_stats, except we select the attributes pertaining to the starting lineup from game_log.csv instead of the game stats. 
* DELETE any tables that will no longer be used in the database.
