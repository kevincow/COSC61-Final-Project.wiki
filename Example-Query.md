Here are two example queries, the first of which answer one of the sample questions on the front page of the wiki and the second of which also demonstrates a good, sophisticated example of the database's application towards analytics.

## Question #1

Are strikeouts becoming more common at the professional level? 

## Query #1

There are quite a few ways to approach this given my dataset but here is one way:
```
SELECT SUM(strikeouts) / SUM(games) AS strikeouts_per_game, season
FROM hitting_stats JOIN stint ON hitting_stats.stint_id = stint.stint_id
GROUP BY season
ORDER BY strikeouts_per_game DESC;
```

One can think of the strikeouts_per_game as the expected number of times a player will strikeout in one single game. The query groups this value by year so the yearly trend can be analyzed.

## Results #1

<img width="216" alt="image" src="https://github.com/kevincow/COSC61-Final-Project/assets/23646234/d133f57c-5b01-4f75-abe4-0740df49123a">

## Findings #1
From this results of this query, strikeouts are becoming more common at the professional level as the seasons that come up at the top of the results are all from recent years. This increase in strikeouts, however, was not a gradual increase, as we do not see a general trend where the all of the earlier years have the lowest strikeouts per game. Rather, this increase was a sudden spike that occurred starting 2009ish onwards. This can definitely be attributed to changing hitting philosophies, as the launch-angle approach that championed the three-true outcomes (homers, strikeouts, or walks) was adopted in-large by professional hitters while the more traditional contact-based approach (which leads to less strikeouts) was dropped. Moreover, the widespread popularization of the shift at around 2010 may have also contributed to this increase in strikeouts as contact-hitting became less effective because players resorted to swinging for the fences (since the only way to beat the shift for many players was to hit over them, which will also increase strikeout rates since players now focused on power instead of contact). 

## Question #2

Do the Yankees, on average, score more runs when Derek Jeter is leading off, relative to when he is in the lineup but not leading off?

## Query #2

First, we need the help of the function to help obtain the total runs from the linescore stored in string form. 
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

## Results #2

![image](https://github.com/kevincow/COSC61-Final-Project/assets/23646234/208aed1a-e3ee-4bc1-bda7-19d58219cfd9)

## Findings #2

The New York Yankees score approximately 0.25 more runs on average with Derek Jeter leading off than when he is not leading off (but still in the lineup). This may be attributed to a few different factors. One, Derek Jeter may simply be more comfortable as a leadoff hitter than he is elsewhere in the lineup. Second, the type of hitter Derek Jeter is, which is highly contact-oriented, would cause Jeter to be more productive as a leadoff hitter than elsewhere in the lineup. The power hitters come up directly after the leadoff man, so it may be better to have a player who can simply get on base more so that there are more run-creation opportunities once the power hitters come to the plate directly afterward. Third, Derek Jeter, with his hitting ability, would be better at setting the tone for the offense than other players would have been as the leadoff hitter. 
