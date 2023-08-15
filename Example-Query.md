Here is the example query, which answers one of the sample questions on the front page of the wiki

## Question

Are strikeouts becoming more common at the professional level? 

## Query

There are quite a few ways to approach this given my dataset but here is one way:
```
SELECT SUM(strikeouts) / SUM(games) AS strikeouts_per_game, season
FROM hitting_stats JOIN stint ON hitting_stats.stint_id = stint.stint_id
GROUP BY season
ORDER BY strikeouts_per_game DESC;
```

One can think of the strikeouts_per_game as the expected number of times a player will strikeout in one single game. The query groups this value by year so the yearly trend can be analyzed.

## Results

<img width="216" alt="image" src="https://github.com/kevincow/COSC61-Final-Project/assets/23646234/d133f57c-5b01-4f75-abe4-0740df49123a">

## Findings
From this results of this query, strikeouts are becoming more common at the professional level. This increase in strikeouts, however, was not a gradual increase, as we do not see a general trend where the all of the earlier years have the lowest strikeouts per game. Rather, this increase was a sudden spike that occurred starting 2009ish onwards. This can definitely be attributed to changing hitting philosophies, as the launch-angle approach that championed the three-true outcomes (homers, strikeouts, or walks) was adopted in-large by professional hitters while the more traditional contact-based approach (which leads to less strikeouts) was dropped. Moreover, the widespread popularization of the shift at around 2010 may have also contributed to this increase in strikeouts as contact-hitting became less effective because players resorted to swinging for the fences (since the only way to beat the shift for many players was to hit over them, which will also increase strikeout rates since players now focused on power instead of contact). 