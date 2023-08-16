# Welcome to the COSC61-Final-Project wiki!

Info about datasets: https://github.com/kevincow/COSC61-Final-Project/wiki/Dataset

Database build plan: https://github.com/kevincow/COSC61-Final-Project/wiki/Database-Build-Plan

## Potential Questions
1. How important is home-team advantage? How many times has the home team won and how many times has the away team won?
2. Which franchises have been the most successful (in terms of winning games, not necessarily championships)?
3. Are strikeouts becoming more common at the professional level? Which decades have had the highest average number of strikeouts per game?
4. Just looking at the past thirty years, have game lengths increased? Is there a relationship between game lengths and the attendance of a game?

## ER Diagram
The .mwb file for this diagram can be found [here](https://github.com/kevincow/COSC61-Final-Project/blob/main/baseball-db.mwb).
In addition, [here](https://github.com/kevincow/COSC61-Final-Project/blob/main/ER-diagram.png) is my diagram but in better resolution. I also elaborate more on my ER diagram [here](https://github.com/kevincow/COSC61-Final-Project/blob/main/baseball-ER.md). 

![image](https://github.com/kevincow/COSC61-Final-Project/assets/23646234/9b2c3c7f-49af-4c5c-a9fb-328b8910222b)

## Implemented Schema
The script to produce this schema can be found [here](https://github.com/kevincow/COSC61-Final-Project/blob/main/create-baseball-schema.sql).

![image](https://github.com/kevincow/COSC61-Final-Project/assets/23646234/0aa3d894-1cd7-4005-b47d-29cb7ada324c)

Output displaying the schema using the `SHOW TABLES` command:

![image](https://github.com/kevincow/COSC61-Final-Project/assets/23646234/682e00f3-d068-4b9f-8cd8-c51aca4e3051)

Table schema displayed using the `DESCRIBE` command:

### fielding_stats
![image](https://github.com/kevincow/COSC61-Final-Project/assets/23646234/812599e8-2ed9-4afa-b7aa-a4776b3183c3)

### franchise
![image](https://github.com/kevincow/COSC61-Final-Project/assets/23646234/03c005cf-3c7d-4b62-beb3-b62d688d83c8)

### game
![image](https://github.com/kevincow/COSC61-Final-Project/assets/23646234/40fcf9d4-6003-4606-a3f5-7cbc4ca8ceac)

### game_lineup
![image](https://github.com/kevincow/COSC61-Final-Project/assets/23646234/312e1353-9ac7-4e82-aeb1-0894d2e26f70)

### game_stats
![image](https://github.com/kevincow/COSC61-Final-Project/assets/23646234/3c311bbd-e7a6-4a29-ab6b-bd23d08f4a78)

### hitting_stats
![image](https://github.com/kevincow/COSC61-Final-Project/assets/23646234/1a259620-ce8b-4c82-a76a-c23b92d05cb6)

### league
![image](https://github.com/kevincow/COSC61-Final-Project/assets/23646234/e4b579a7-eaed-44c1-8e25-dd25e9f89144)

### park
![image](https://github.com/kevincow/COSC61-Final-Project/assets/23646234/37a97fe2-5484-442b-a5ab-ce6ab8d84d55)

### pitching_stats
![image](https://github.com/kevincow/COSC61-Final-Project/assets/23646234/752fb8a5-e7f7-4abb-a68b-fa84bdde5888)

### playermanager
![image](https://github.com/kevincow/COSC61-Final-Project/assets/23646234/de4e0df4-9c0a-4808-a62b-87fff546d4ca)

### stint
![image](https://github.com/kevincow/COSC61-Final-Project/assets/23646234/25982877-1367-4a0c-a9c2-992c2ef803ee)

### team
![image](https://github.com/kevincow/COSC61-Final-Project/assets/23646234/50252493-dde3-431d-84c2-e96817853c2b)

### team_season
![image](https://github.com/kevincow/COSC61-Final-Project/assets/23646234/ef523c08-a507-4ed5-9892-9cd348a5930e)

### umpire
![image](https://github.com/kevincow/COSC61-Final-Project/assets/23646234/240bb275-3451-4e79-960c-75da4f3b43e1)








