The database feature/enhancement that I created for this part of the project is the immaculate-grid. Be sure to check [this README](https://github.com/kevincow/COSC61-Final-Project/blob/main/Milestone-4/immaculate-grid/README.md) out for some additional documentation related more specifically to it, including game description, rules, how to run the game, and extensive implementation/implementation logic notes.

## Timeline and Implementation Notes
Here is the general timeline of how I implemented the Immaculate Grid game, listed in the general order of my workflows:
* (8/20) - Storing the data on AWS RDS
    * Involved creating an export of my database that has already been created in MySQL and then importing that database to a MySQL Connection to RDS. 
    * Took around 8 hours to implement due to an issue with the Route Table associated with the VPC that was blocking all IP addresses from connecting to RDS. I found online that the default settings regarding the Route Table and the VPC should allow for this connection, but this clearly was not the case and the main takeaway is to check everything related to the security group if a connection cannot be successfully established. 
* (8/22) - Creation of a basic user interface
    * Focus on the establishment of an HTML file `index.HTML` that stored how I wanted the game to look like to the user, in addition to a simple CSS file `styles.css`. I have zero experience in web-development (or with pretty much any of the languages used in my final project besides SQL) so much of the time spent on this was learning how HTML worked. 
    * Took around 6 hours to implement; most of the time was spent learning about how HTML and CSS worked, and the actual writing of the files did not involve that much time at this point.
* (8/23) - Creation of a backend and modifying the interface to cooperate with the backend
    * Creation of the PHP files `db.php` and `check_answer.php`. `db.php` was simple and very similar to the example script done in classy and all it did was establish a connection to my database in RDS. `check_answer.php` was far more sophisticated because it had to take input and send a message back depending on the results of a query from the input; much of the SQL parts of the file were expanded-on versions of what was done in class, and I also had to spend a lot of time figuring out how to communicate between this file and my JS file `script.js`. The only experience I had using PHP was through the labs done during this class, so it took a lot of time for me to learn how this worked. At this time, I merely hard-coded the prompts used by `check_answer.php`.
    * Creation of the JS file `script.js`. This file handled the interactive parts of the game. I did not know any JS besides `console.log()` before doing this project, so I also spent a lot of time first understanding how JS worked and particularly how I could have it interact with both HTML and PHP files through JSON or other means. 
    * Modification of the HTML file to support user interaction and have it collaborate with my JS file. Again, I had zero knowledge of how to do this, so much of my time was spent figuring out how this could be done. 
    * Took 12 hours to get a basic working game using hard-coded prompts. Most of the time was devoted towards understanding JS and getting it to interact with the HTML and PHP files. 
<p align="center">
<img src=https://github.com/kevincow/COSC61-Final-Project/assets/23646234/f01ba95f-13b4-486f-a27d-7f5a5ba8a1a2 alt="mov1")>
<img src=https://github.com/kevincow/COSC61-Final-Project/assets/23646234/789c02d1-78d3-4280-9bd8-85983c1d6853 alt="mov2")>
</p>

* (8/25) - Randomization of Prompts
    * Until now, the prompts were hard-coded in and the game was essentially the same game that was being played each time a new game was initiated. I created a database of prompts (which can be seen through the `prompts.sql` script in the subdirectory) with strategically-chosen attributes, which were prompt_id, prompt_name, sql_condition, image_name. With these attributes, I would be able to choose random prompts via a simple call to the random function in JS and also obtain the displayed prompt name (which will also be used to match prompts during communication between different files), the template SQL condition associated with the prompt, and also an image if there is an associated image for the prompt (e.g. the path an image of the New York Yankees logo in the images folder). 
    * Created a new `prompts.php` file that retrieves all of the prompts stored on RDS and encodes it in JSON form, sending it over to `script.js`.
    * In `script.js`, this meant creating new functions `fetch_prompt()` and `updateTable()` that will be called every single time that the prompt was initialized. `fetch_prompt()` decodes the JSON message sent from `prompts.php` and stores this data in an array/dictionary. `updateTable()` uses this array of prompts in order to 1) randomly select 6 prompts that will be used for the rows and columns of the game and 2) update the interface based on the selected prompts.
    * Creating a new `images` subdirectory, which stores all of the MLB logos possibly needed for the interface. It did not take long finding good images, but some time was spent trying to resize those images so that the sizes and proportions would look good inside a grid.
    * Took 8 hours doing this. 2 hours were spent creating the `prompts.sql` file since it involved typing out all the entire table by hand through an INSERT statement. Most of the remaining time was spent writing, debugging, and figuring out how to `updateTable()` correctly, which admittedly was pretty frustrating.
* (8/27) - Debugging and Updating the Interface
    * Now that the game generally worked, I could now focus on extensive testing/debugging any issues in addition to making the interface look cooler.
    * Updated `styles.css` to its current form. Changed fonts, colors, and the scalings/sizes of certain objects in the interface so that it all looked more visually appealing.
    * The game ran pretty well sometimes, but there were often moments when the JSON encoding/decoding functions somehow mess up, making it sometimes impossible transferring data between my JS and PHP files. Checking the console logs, I get the following error. It should be noted that I used `console.log()` on the JSON encoded message in addition to analyzing the network packet itself and there appears to be nothing wrong syntactically with the JSON message. If I try to JSON decode this message, I get a NULL array and an error, causing my code to crash.
    * In order to side-step this issue, I created a back-up plan when I try fetching. In addition to directly decoding the JSON message (which often produces errors), I also write the JSON-encoded message to a .txt file and ensure that the contents of the file is properly trimmed (e.g. no spaces or new-lines, though this wasn't really necessary). Then I read and copy the string from the .txt file, and then using substring/parsing techniques I am able to extract the data from the file and store them into variables. The first few lines of `check_answer.php` demonstrate this. When I send the response back to JS from PHP, I write the response to another .txt file, and have the catch statement of the JSON fetch in my JS file use the data that was written to this other .txt file. 
        * It should be noted that pure JS does not allow for reading/writing to files due to security issues, and I did not have a thorough understanding of how node.js worked at this point in time in order to use it to sidestep this issue. Instead, I created the file `JSON_alternative.php` that has a simple function that does this job for `script.js`. It essentially reads the .txt file that was just created and then sends over the contents to `script.js`. 
    * This took 24 hours. Most of this time was in an attempt to understand why JSON failed to encode at times. I tried going through the internet to see if there was anything I was doing wrong, and it seemed that everything was fine. Even when I analyze the JSON message that is being sent, there is valid JSON syntax being used. 
<p align="center">
  <img src="https://github.com/kevincow/COSC61-Final-Project/assets/23646234/2f6a07f0-7aff-4f5e-b2a1-c74aeb013505" alt="IMG_2322">
</p>

## Final Result
The link to a video with around 20 minutes of my gameplay is way too large to be stored here, but it can be found [here](https://drive.google.com/file/d/1SUqj6fXK3nTCg7GRLq4a85wilPRJ7OyH/view?usp=sharing).
<p align="center">
  <img src=https://github.com/kevincow/COSC61-Final-Project/assets/23646234/e97d4a32-11a1-4a8d-8747-bfc6d11b55dc alt="IMG3">
</p>

## References and Resources
I knew virtually no HTML, JS, PHP, or CSS coming into this project. In addition to the course notes regarding the usage of mysqli in PHP files, I give credit and thanks to the following resources for teaching me:
* Importing MySQL database to AWS RDS
    * Daniel Lubliner for his walkthrough on how he was able to successfully do it
        * https://aws.amazon.com/tutorials/move-to-managed/migrate-my-sql-to-amazon-rds/
        * https://www.youtube.com/watch?v=fX4-YiXxTn0
        * https://stackoverflow.com/questions/15644697/mysqlworkbench-giving-version-error-on-exporting-database
        * https://www.youtube.com/watch?v=7st8lYP_mJs
        * https://stackoverflow.com/questions/65210574/mysql-workbench-wont-connect-to-aws-rds-db-error-unable-to-connect-to-local
    * The dozens of StackOverflow forums for helping me figure out the issue with my Route Table
* HTML
    * https://www.w3schools.com/html/html_tables.asp
    * https://developer.mozilla.org/en-US/docs/Learn/HTML/Tables/Basics
    * https://www.canto.com/blog/insert-image-html/
    * https://www.w3schools.com/tags/tag_button.asp
    * https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button
    * https://www.geeksforgeeks.org/how-to-use-php-in-html/
    * https://www.digitalocean.com/community/tutorials/how-to-add-javascript-to-html
    * https://www.hostinger.com/tutorials/add-javascript-to-html
    * https://www.w3schools.com/html/html_css.asp
* PHP
    * https://www.w3schools.com/php/php_functions.asp
    * https://www.w3schools.com/php/php_file_create.asp
    * https://www.php.net/manual/en/function.substr.php
    * https://www.w3schools.com/php/func_string_substr.asp
    * https://www.w3schools.com/php/php_echo_print.asp
    * https://www.php.net/manual/en/function.print.php
    * https://www.w3schools.com/php/php_json.asp
    * https://www.php.net/manual/en/book.json.php
    * https://www.nidup.io/blog/manipulate-json-files-in-php
* CSS
    * https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/CSS_basics
    * https://www.w3schools.com/cssref/sel_hover.php
    * https://developer.mozilla.org/en-US/docs/Web/CSS/:active
    * https://www.w3schools.com/css/css_pseudo_classes.asp
    * https://www.w3schools.com/css/css3_buttons.asp
    * https://blog.hubspot.com/website/change-text-color-css
* JS
    * https://www.w3schools.com/js/js_scope.asp 
    * https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify
    * https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/JavaScript_basics
    * https://www.w3schools.com/js/
    * https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions
    * https://www.tutorialsteacher.com/javascript/javascript-function
    * https://www.freecodecamp.org/news/understanding-functions-in-javascript/
    * https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch
    * https://www.w3schools.com/jsref/api_fetch.asp
    * https://www.geeksforgeeks.org/javascript-fetch-method/
    * https://www.jefersonsilva.me/articles/concurrency-with-fetch
    * https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementById
    * https://www.programiz.com/javascript/json
    * https://www.educative.io/answers/what-is-documentgetelementbyid-in-javascript
    * https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector
    * https://www.w3schools.com/jsref/met_loc_reload.asp

## Answers to Questions
It should first be pointed out that there will be some visualizations to help aid the answer to these questions. These visualizations are written in python and can be found in [this Jupyter notebook file](https://github.com/kevincow/COSC61-Final-Project/blob/main/Milestone-4/visualizations/visualization.ipynb). All of these questions utilize a SQL query, and for those with python visualizations, we export a .csv file from the query results and upload it as a dataframe via pandas.  

### 1. How important is home-team advantage? How many times has the home team won and how many times has the away team won?
Before we directly query the number of times the home and away teams have won, we first need to write a SQL function that helps us return the total score of a game from its linescore. While the linescore on first glance may appear to be an integer, it is actually string composed of numbers that where each digit represents the number of runs scored in an inning (and innings with double-digit runs also have parentheses surrounding them). We write this function SumDigits() in order to retrieve the number of runs a team scores in a game from its linescore:
```
DELIMITER //
CREATE FUNCTION SumDigits(str TEXT) RETURNS INT
DETERMINISTIC
BEGIN
	DECLARE i INT DEFAULT 1;
    DECLARE sum INT DEFAULT 0;
    DECLARE currentChar CHAR(1);
    DECLARE strLength INT;
    
    SET strLength = CHAR_LENGTH(str);
    
    WHILE i <= strLength DO
		SET currentChar = SUBSTRING(str, i, 1);
        IF currentChar REGEXP '^[0-9]$' THEN
			SET sum = sum + CAST(currentChar AS UNSIGNED);
		END IF;
        SET i = i + 1;
	END WHILE;
    
    RETURN SUM;
END //
DELIMITER ;
```

Now we can retrieve separately the number of times the home and away teams have won. The following query retrieves the total number of times the home team has won:
```
SELECT COUNT(*) AS home_wins
FROM game
JOIN game_stats home_stats ON game.home_team_id = home_stats.team_id AND game.game_id = home_stats.game_id
JOIN game_stats away_stats ON game.visit_team_id = away_stats.team_id AND game.game_id = away_stats.game_id
WHERE SumDigits(home_stats.line_score) > SumDigits(away_stats.line_score);
```
We make a slight modification in order to retrieve the number of away team wins:
```
SELECT COUNT(*) AS away_wins
FROM game
JOIN game_stats home_stats ON game.home_team_id = home_stats.team_id AND game.game_id = home_stats.game_id
JOIN game_stats away_stats ON game.visit_team_id = away_stats.team_id AND game.game_id = away_stats.game_id
WHERE SumDigits(home_stats.line_score) < SumDigits(away_stats.line_score);
```

Here are the results:

<img width="86" alt="image" src="https://github.com/kevincow/COSC61-Final-Project/assets/23646234/1cefa4b5-d259-4ae3-9932-e435e1abe3ce">
<img width="103" alt="image" src="https://github.com/kevincow/COSC61-Final-Project/assets/23646234/76d80429-b4bd-490c-995b-c508cb464b16">


Additionally, we can look at this question from an expected value standpoint. Using the following query, we can find the expected value of runs the home team will outscore the away team in any given game: 
```
SELECT AVG(SumDigits(home_stats.line_score) - SumDigits(away_stats.line_score)) AS expected_run_advantage
FROM game
JOIN game_stats home_stats ON game.home_team_id = home_stats.team_id AND game.game_id = home_stats.game_id
JOIN game_stats away_stats ON game.visit_team_id = away_stats.team_id AND game.game_id = away_stats.game_id;
```

Here is the result for this approach:

<img width="165" alt="image" src="https://github.com/kevincow/COSC61-Final-Project/assets/23646234/57b72258-36c4-46c6-88fd-3bdd4e21c972">


Evidently the home team has an advantage over the away team, winning almost 13,000 more games than the away team and scoring on average 0.15 more runs. If we look at this proportionally, the home team has won around 55% of all professional games played, while the away team has won only 45% of all games played. While this may not seem a lot, we should remember that given the extremely large sample size of games, we should expect the law-of-large-numbers to hold if the outcome of the game has no bias between the home or away team (so it should be split 50-50 with a 0 expected run advantage without any preference toward either side). A 55% to 45% split with our dataset's sample size of around 150,000 games is considerably large. It might help to think of it similar to presidential elections: we consider a 55-45 popular vote margin as a landslide victory for the winning candidate.

### 2. Is there a relationship between game lengths and the attendance of a game?
In order to find the relationship between game lengths and the attendance, this simple query would be a good start:
```
SELECT attendance, length_minutes 
FROM game
WHERE attendance <> 0
ORDER BY length_minutes DESC;
```
Note that we filter out any games in which attendance was 0 since the attendance being 0 for these were caused by special reasons, such as COVID protocols and union strikes, and absolutely not due to the length of the game. The result of this query is too long to be fit in a single screenshot, but the .csv file displaying the results can be found [here](https://github.com/kevincow/COSC61-Final-Project/blob/main/Milestone-4/visualizations/attendance_vs_length.csv). It is difficult to pick-up on any relationship in the data with just the naked eye, so we try leaning into a more statistical analysis. While there is no built in correlation or OLS regression function in SQL, we can hardcode it as such:
```
SELECT
    (COUNT(*) * SUM(attendance * length_minutes) - SUM(attendance) * SUM(length_minutes)) /
    SQRT((COUNT(*) * SUM(attendance * attendance) - SUM(attendance) * SUM(attendance)) * (COUNT(*) * SUM(length_minutes * length_minutes) - SUM(length_minutes) * SUM(length_minutes))) AS correlation,
    (COUNT(*) * SUM(length_minutes * attendance) - SUM(length_minutes) * SUM(attendance)) /
    (COUNT(*) * SUM(length_minutes * length_minutes) - SUM(length_minutes) * SUM(length_minutes)) AS OLS_slope
FROM game
WHERE attendance <> 0;
```
The result of this is quite surprising. 

<img width="202" alt="image" src="https://github.com/kevincow/COSC61-Final-Project/assets/23646234/f54e487b-1f9e-4698-aa01-61b4fb705158">


There seems to be a weak, _positive_ correlation between the attendance of a game and the length of the game, which completely contradicts the narrative the Commissioner of Baseball Rob Manfred that people are too bored and no longer have the attention spans of long baseball games. In fact, the OLS slope line suggests that with each minute a baseball game is longer, 127 more people will attend the game. However, it must be stressed that there definitely are many confounding variables that are time-linked. For example, baseball has grown in game length over the years due to change in playing philosophy since the early days (e.g. it is better to warm up and use more pitchers instead of having your starter out there the entire game), and baseballs stadiums have also expanded in size over time as well.  

In an effort to control the affects of large long-term trends on the analysis of our relationship, we now reanalyze this but limiting the results to just the past 30 years. We can modify both queries by adding a `date >= '1983-01-01'` condition in the WHERE clause. The overall results of the modified first query are once again in .csv format [here](https://github.com/kevincow/COSC61-Final-Project/blob/main/Milestone-4/visualizations/attendance_vs_length_30yr.csv), and the modified second query's results are displayed here:

<img width="198" alt="image" src="https://github.com/kevincow/COSC61-Final-Project/assets/23646234/6a64f2e8-0da1-4bcb-aa47-5413de0922d1">

By narrowing the time of our analysis, we can see this relationship is now weaker, yet it is _still positive_. It is now 47 more people will attend the game for each minute a game is longer.

We can now visualize the relationship with the help of python. 

<p align="center">

  <img src="https://github.com/kevincow/COSC61-Final-Project/assets/23646234/414b4a34-56a2-437a-844c-871e28a9df5d" alt="question2.1">

  <img src="https://github.com/kevincow/COSC61-Final-Project/assets/23646234/7fb2cfd0-1ae1-4ca7-922a-cf4c23fb8e41" alt="question2.2">

</p>

Evidently, it's pretty difficult to find a strong relationship between the two, and with the presence of confounding variables, we can't demonstrate causality between game length and attendance. However, this analysis does serve as evidence against what the MLB commissioner's claim is regarding longer games and decreased attendance. 

### 3. Do the Yankees, on average, score more runs when Derek Jeter is leading off, relative to when he is in the lineup but not leading off?
Questions like these are often hotly debated amongst baseball analytics enthusiasts as many are interested in seeing how much of an impact the order of a lineup can have on the outcome of a game. Similar to question 1, we need the help of the `sumDigits()` function in order to calculate the total runs scored. We use the following query:
```
SELECT
    A.avg_runs AS average_runs_Jeter_leadoff,
    B.avg_runs AS average_runs_Jeter_not_leadoff
FROM
(
    SELECT AVG(SumDigits(line_score)) AS avg_runs
    FROM game_stats
    JOIN game ON game_stats.game_id = game.game_id
    JOIN game_lineup ON game_stats.game_id = game_lineup.game_id
    WHERE p1_id =
        (SELECT playermanager_id
        FROM playermanager
        WHERE first_name = "Derek" AND last_name = "Jeter")
        AND game_stats.team_id = 
        (SELECT team_id 
        FROM team 
        WHERE team_name = "New York Yankees")
) A
CROSS JOIN
(
    SELECT AVG(SumDigits(line_score)) AS avg_runs
    FROM game_stats
    JOIN game ON game_stats.game_id = game.game_id
    JOIN game_lineup ON game_stats.game_id = game_lineup.game_id
    JOIN playermanager ON 
        (playermanager.playermanager_id IN (p2_id, p3_id, p4_id, p5_id, p6_id, p7_id, p8_id, p9_id))
        AND playermanager.first_name = "Derek" AND playermanager.last_name = "Jeter"
    WHERE game_stats.team_id = 
        (SELECT team_id 
        FROM team 
        WHERE team_name = "New York Yankees")
) B;
```
This is the result:

![image](https://github.com/kevincow/COSC61-Final-Project/assets/23646234/208aed1a-e3ee-4bc1-bda7-19d58219cfd9)

From this result, we find that the New York Yankees score approximately 0.25 more runs on average with Derek Jeter leading off than when he is not leading off (but still in the lineup). This may be attributed to a few different factors. One, Derek Jeter may simply be more comfortable as a leadoff hitter than he is elsewhere in the lineup. Second, the type of hitter Derek Jeter is, which is highly contact-oriented, would cause Jeter to be more productive as a leadoff hitter than elsewhere in the lineup. The power hitters come up directly after the leadoff man, so it may be better to have a player who can simply get on base more so that there are more run-creation opportunities once the power hitters come to the plate directly afterward. Third, Derek Jeter, with his hitting ability, would be better at setting the tone for the offense than other players would have been as the leadoff hitter. 

### 4. Are strikeouts becoming more common at the professional level?
There are quite a few ways to approach this given my dataset but here is one way:
```
SELECT SUM(strikeouts) / SUM(games) AS strikeouts_per_game, season
FROM hitting_stats JOIN stint ON hitting_stats.stint_id = stint.stint_id
GROUP BY season
ORDER BY strikeouts_per_game DESC;
```

One can think of the strikeouts_per_game as the expected number of times a player will strikeout in one single game. The query groups this value by year so the yearly trend can be analyzed. The result of the query is too long to be captured in one screenshot, but [here](https://github.com/kevincow/COSC61-Final-Project/blob/main/Milestone-4/visualizations/strikeouts_over_time.csv) is a csv file with the exported query results. Additionally, through Jupyter Notebook, I was able to obtain the following visualization of the query results which demonstrate a clear result:

<p align="center">

  <img src="https://github.com/kevincow/COSC61-Final-Project/assets/23646234/4d11d1db-c6d8-4259-88a3-11af65754c13" alt="question3">

</p>

One could look at this plot and see that there is a very evident trend where the number of strikeouts per game is increasing. From these results, strikeouts are becoming more common at the professional level as the seasons that come up at the top of the results are all from recent years. This increase in strikeouts, however, was not a gradual increase, as we do not see a general trend where the all of the earlier years have the lowest strikeouts per game. Rather, this increase was a sudden spike that occurred starting 2009ish onwards. This can definitely be attributed to changing hitting philosophies, as the launch-angle approach that championed the three-true outcomes (homers, strikeouts, or walks) was adopted in-large by professional hitters while the more traditional contact-based approach (which leads to less strikeouts) was dropped. Moreover, the widespread popularization of the shift at around 2010 may have also contributed to this increase in strikeouts as contact-hitting became less effective because players resorted to swinging for the fences (since the only way to beat the shift for many players was to hit over them, which will also increase strikeout rates since players now focused on power instead of contact). 

### 5. Which franchises have been the most successful (in terms of winning games, not necessarily championships)?
From looking at a pure win standpoint, we use the following query to see which teams have won the most:
```
SELECT franchise.franchise_id AS franchise_id, franchise.franchise_name AS franchise, SUM(wins) AS wins 
FROM team
	JOIN team_season ON team.team_id = team_season.team_id
    JOIN franchise ON team.franchise_id = franchise.franchise_id
GROUP BY franchise.franchise_id
ORDER BY wins DESC;
```

The output can be found here in [this .csv file](https://github.com/kevincow/COSC61-Final-Project/blob/main/Milestone-4/visualizations/franchise_wins.csv). Interestingly enough, the list goes Giants, Dodgers, and Cubs as the top 3, and the 27-time World Series Champions the Yankees place 7th on this list. It should be noted that this query merely sums up the number of wins, which means that franchises that have existed for longer will have an advantage since they had a head-start in accumulating wins. We can modify the query to adjust for this by looking at the win percentage instead:
```
SELECT franchise.franchise_id AS franchise_id, franchise.franchise_name AS franchise, SUM(wins) / (SUM(wins) + SUM(losses)) AS win_percentage
FROM team
	JOIN team_season ON team.team_id = team_season.team_id
    JOIN franchise ON team.franchise_id = franchise.franchise_id
GROUP BY franchise.franchise_id
ORDER BY win_percentage DESC;
```

The results of this query can be found here in [this .csv file](https://github.com/kevincow/COSC61-Final-Project/blob/main/Milestone-4/visualizations/franchise_win_percentage.csv). At a quick glance, we see that the most successful franchises are franchises that the average MLB follower would not recognize (the best team is the Boston Red Stockings, which were a 19th century team that the modern day Red Sox took name inspiration from). This is because the database includes short-lived teams that no longer exist. When a team only plays for a single season, they can amass a much larger winning percentage (or a much smaller one) due to the smaller sample size of games. The best currently-existing franchise on the list is the Milwaukee Brewers who have won 58% of games (not to be confused with an old Milwaukee Brewers with a 66.7% win-rate that was discontinued). The New York Yankees finish second out of current franchises with a 56.8% win percentage. Thus, using this metric, the Brewers and Yankees are the most successful currently-existing franchises. However, the results of the query demonstrate the flaw of this metric in the sense that having an extremely high win-rate does not equate long-term success as many of the top franchises from this query no longer exist. In order to truly quantify how successful a team has been historically, we need to strike a balance between the proportion of wins with the number of games/wins the team has. 

## Reflections
Overall, building a database with the intent of learning from the data is a multifaceted process that involves meticulous planning and continuous refinement. The results, nevertheless, are rewarding once the database is constructed fully and all sorts of analytics can be conducted from all sorts of different angles. I felt that over time, as I spent more time constructing the database from the dataset, I got to understand the dataset a lot stronger than I did when I first took an extensive look at it. Here are some takeaways from this project that I felt were important:
* Data relationships - A well-designed and normalized relational database is phenomenal at capturing the relationships between data. Constructing the relationships through either the ER diagram or actually building the database help me foster a much stronger understanding of the data such that it was pretty easy generating strong queries to answer the questions proposed in Milestone 1. 
* The importance of planning - I don't think I would have been able to successfully build a good database without spending a lot of time thinking about the raw data and how I wanted to design my ER diagram. The time spent preparing is most certainly not wasted as I got to understand the nuances of my data a lot better as I spent more time thinking instead of acting without thinking. 
* The importance of clear objectives - Having a well-defined goal helped guide me through my data collection and organization efforts.
* The importance of documentation - Writing documentation is helpful not only for others to understand what is going on, but also for myself to understand what is going on. With particular regards to database construction, it was nice that I could rely on my own documentation whenever I ever became confused about anything. 
