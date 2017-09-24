# Feeling Lucky

The base URL is 
https://r6db.com/api/v2/feelinglucky

## Query parameters:
* platform (pc, ps4 or xbox)
* id (id of the player)
* name (name of player)
* template (default `_name_ | level _level_ | _rank_ | WLR _rankedwlr_ KD _rankedkd_`)

Suitable keys for template string are:
* **\_name\_** - Current name of the player
* **\_level\_** - Clearance level
* **\_globalleaderboard\_** - Placement on the global leaderboard
* **\_apacleaderboard\_** - Placement on APAC leaderboard
* **\_emealeaderboard\_** - Placement on EMEA leaderboard
* **\_ncsaleaderboard\_** - Placement on NCSA leaderboard
* **\_rank\_** - highest current rank from any region
* **\_mmr\_** - highest mmr from any region
* **\_rankapac\_** - current rank in APAC
* **\_mmrapac\_** - current mmr in APAC
* **\_rankemea\_** - current rank in EMEA
* **\_mmremea\_** - current mmr in EMEA
* **\_rankncsa\_** - current rank in NCSA
* **\_mmrncsa\_** - current rank in NCSA
* **\_rankedwlr\_** - Ranked WLR from all regions / seasons
* **\_rankedkd\_** - Ranked KD from all regions / seasons
* **\_lastplayed\_** - Day when the user last played

Examples

Using id with default template:
https://r6db.com/api/v2/feelinglucky/?id=1b50085a-8a20-4ce6-b75f-db6a00e4d718

Name search with custom template:
[https://r6db.com/api/v2/feelinglucky/?name=acceptfaith&template=_name_%20|%20Rank:%20_rank_%20|%20Global%20%23_globalleaderboard_](https://r6db.com/api/v2/feelinglucky/?name=acceptfaith&template=_name_%20|%20Rank:%20_rank_%20|%20Global%20%23_globalleaderboard_)